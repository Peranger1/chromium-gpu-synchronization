# Chromium 中 SharedImage、Mailbox 与同步的关系

这份文档回答一个常见误区：Chromium 的同步问题往往不是“某个 GL fence 没等到”，而是“一个共享资源在不同 API / 进程 / stream 之间何时才真正可见、可读、可销毁、可复用”。

## 一句话关系图

```mermaid
flowchart LR
  A["SharedImage backing"] --> B["Mailbox"]
  B --> C["Imported by GLES / Raster / Display / WebGPU"]
  C --> D["Operations happen on different streams or processes"]
  D --> E["SyncToken / GpuFence establish visibility order"]
```

## 1. `SharedImage` 是什么

`SharedImage` 可以理解成 Chromium GPU 栈中的共享图像资源抽象。

它的关键目标不是“就是一张纹理”，而是：

- 同一底层图像数据可以被不同图形 API 导入。
- 同一资源可以跨组件、跨进程共享。
- 共享时必须带上明确的可见性和生命周期同步规则。

从 `SharedImageInterface` 的注释就能看出这一点：

- 它是 thread-safe 且近似无状态的客户端接口。
- service 端执行是异步的。
- 同步要靠 `SyncToken`。

## 2. `Mailbox` 是什么

`Mailbox` 不是图像内容本身，而是一个不可猜测的资源名字。

从 `mailbox.h` 的定义可以得出：

- 它本质上是一段随机字节。
- 它引用一个 `SharedImage`。
- 它可以跨进程传递。

所以：

- `SharedImage` 是资源实体。
- `Mailbox` 是资源标识。

## 3. 为什么只有 `Mailbox` 不够

只有 `Mailbox`，你只能知道“要访问哪一个共享资源”，但你并不知道：

- 资源的前序写入是否已经对你可见。
- 这个资源当前是不是还在被另一个 API 写。
- 这个资源现在是否可以安全销毁或复用。

因此 Chromium 需要把资源名字和同步点一起使用。

这也是为什么很多高层资源传递模型最终都会变成：

- `Mailbox`
- `SyncToken`
- 有时还要带 `texture_target` 或平台 fence

## 4. `SharedImageInterface` 暴露了什么契约

`SharedImageInterface` 是理解这套模型最关键的接口之一。

从它的接口可以直接看出几个同步契约：

### 创建

`CreateSharedImage(...)`

- 创建一个共享图像。
- 返回 `ClientSharedImage`，其中持有 `Mailbox`。
- 后续各 API 通过对应 shared image 导入函数引用它。

### 更新

`UpdateSharedImage(sync_token, mailbox)`

- 表示在 `sync_token` 释放之后，对应 `mailbox` 所标识的共享图像可以被更新或重新可见。
- 这说明更新不是立即生效的同步点，而是依附于已有 release 顺序。

还有一个重载版本接受 `GpuFence`：

- 如果资源被 CPU 或外部设备改动，
- 且有平台 acquire fence，
- Chromium 会把这个 fence 插入 GPU 命令流并先做 server wait。

### 拷贝到 GpuMemoryBuffer

`CopyToGpuMemoryBuffer(sync_token, mailbox)`

- 也是“等到 sync token 之后再做”。
- 说明 SharedImage 和底层可映射缓冲区之间的同步也不是独立于 token 的。

### 销毁

`DestroySharedImage(sync_token, mailbox)`

- 不是立刻销毁。
- 而是等 `sync_token` 释放后，才注销 mailbox 对共享图像的引用关系。

这非常关键：

- 销毁在 Chromium 里也是一个同步动作。
- 很多资源生命周期 bug，本质就是 destroy 时机不对。

### 生成和验证 SyncToken

`SharedImageInterface` 还直接暴露：

- `GenUnverifiedSyncToken()`
- `GenVerifiedSyncToken()`
- `VerifySyncToken()`
- `VerifyFlush()`
- `WaitSyncToken()`

这说明 SharedImage 的读写同步并不是附属能力，而是这个接口的核心契约之一。

## 5. `Mailbox` 为什么总和 `SyncToken` 一起出现

从工程角度，你可以把这对组合理解成：

- `Mailbox` 回答“是哪一个资源”
- `SyncToken` 回答“从什么时候开始你可以安全地用它”

缺一不可。

### 典型传递模型

上游写资源：

1. 上游拿到 `SharedImage`。
2. 用某种 API 写入它。
3. 生成一个 `SyncToken`。
4. 把 `Mailbox + SyncToken` 传给下游。

下游消费资源：

1. 下游拿到 `Mailbox`，知道资源身份。
2. 下游先 `WaitSyncToken(...)`。
3. 再把 `Mailbox` 导入自己的 API 语义域里读或继续写。

## 6. 为什么 `SharedImageUsage` 会影响同步思路

`shared_image_usage.h` 列出的 usage flags 很多，看起来像“资源权限位”，但它实际上也影响同步模型。

例如：

- `GLES2_READ / GLES2_WRITE`
- `RASTER_READ / RASTER_WRITE`
- `DISPLAY_READ / DISPLAY_WRITE`
- `WEBGPU_READ / WEBGPU_WRITE`
- `SCANOUT`
- `CPU_WRITE_ONLY`
- `CPU_READ`
- `CONCURRENT_READ_WRITE`

这些 usage 告诉 Chromium：

- 这个资源会在哪些 API 域里使用。
- 是读多还是写多。
- 是否涉及 CPU 或显示控制器。
- 是否可能出现并发访问。

也因此决定了：

- 是否只需要 `SyncToken`
- 是否需要平台 fence
- 是否需要更严格的导入/导出顺序

## 7. `SharedImage` 里的“同步”本质是什么

SharedImage 场景里，同步本质上是在保证三类顺序：

1. 写入顺序
2. 可见性顺序
3. 生命周期顺序

### 写入顺序

前一个 producer 的写不能被后一个 consumer 越过。

### 可见性顺序

下游虽然拿到了 `Mailbox`，但只有在对应 `SyncToken` 或 `GpuFence` 满足后，才能把资源视为有效输入。

### 生命周期顺序

资源不能在下游仍可能访问它时被 `DestroySharedImage()` 提前回收。

## 8. `SyncToken` 和 `GpuFence` 在 SharedImage 场景中的分工

### `SyncToken`

适合：

- command buffer 语义域内部
- 跨 stream
- 跨 IPC channel
- 资源的逻辑可见性与使用顺序控制

### `GpuFence`

适合：

- CPU / 外部设备 / 本地 GL 与 GPU 命令流桥接
- 本地 acquire fence 注入 GPU 执行顺序
- command buffer 世界之外的原生同步对象传递

所以 SharedImage 场景里常见的判断是：

- 如果只是 GPU command buffer client 之间共享，优先看 `SyncToken`。
- 如果资源被本地 GL、CPU、系统缓冲区或平台设备直接修改，再看 `GpuFence`。

## 9. 为什么很多渲染闪烁问题会落到这里

当共享资源同步出问题时，最常见现象不是崩溃，而是：

- 读到旧内容
- 读到空白内容
- 某些帧闪烁
- 销毁后偶发访问错误

这是因为 SharedImage 的大多数 bug 都是“资源名字已经拿到了，但内容还没真正对当前消费者可见”。

## 10. 读这条线时最有用的判断法

遇到 SharedImage 相关问题时，先按顺序问：

1. 资源是不是通过 `Mailbox` 传递的？
2. 下游拿到资源时有没有配套 `SyncToken`？
3. 这个 token 是不是 verified，是否需要跨 channel 可见？
4. 资源是否经过 CPU / 外部设备 / 本地 GL 修改，需要 `GpuFence`？
5. `DestroySharedImage()` 是否等到了最后一个真实 consumer 完成？

这五个问题基本就覆盖了 SharedImage 同步问题的主轴。
