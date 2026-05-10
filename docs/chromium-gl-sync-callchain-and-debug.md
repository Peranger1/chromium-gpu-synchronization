# Chromium GL 同步调用链与调试关注点

## 调用链总图

```mermaid
flowchart TD
  A["Client issues GL commands"] --> B["Generate SyncToken"]
  B --> C["SyncToken(namespace, command_buffer_id, release_count)"]
  C --> D["Service receives wait or release"]
  D --> E["SyncPointManager"]
  E --> F["SyncPointClientState"]
  F --> G["release_callback_queue"]
  G --> H["dependent task unblocked"]
```

## `SyncToken` 路径

### 生成侧

从阅读角度，生成路径应理解为：

1. 客户端提交前序 GL 命令。
2. 插入内部 fence sync。
3. 生成 `SyncToken`。
4. 如需跨 channel 可见，则 verified flush。

这里最容易误解的地方是：

- verified 不是“GPU 已经真的完成”。
- verified 主要表示 service 端已经能观察到该 release。

### 等待侧

等待路径应理解为：

1. 下游任务拿到 `SyncToken`。
2. service 端解析出 release 所属 client。
3. 检查 wait 是否在顺序上合法。
4. 若未 release，则登记 callback。
5. release 到达后唤醒 callback。

## `GpuFence` 路径

### 本地 GL -> command buffer

1. 本地 GL 上下文写资源。
2. 创建本地 `GLFence`。
3. 转成 `GpuFence`。
4. 在 command buffer 侧 `CreateClientGpuFenceCHROMIUM`。
5. `WaitGpuFenceCHROMIUM` 后继续读。

### command buffer -> 本地 GL

1. command buffer 侧创建 service-side gpu fence。
2. 请求 `GpuFenceHandle`。
3. 本地 GL 侧用 handle 还原 `GLFence`。
4. 本地上下文对该 fence 做 `ServerWait`。
5. 后续本地 GL 读取资源。

## 调试时要先判断的四个问题

### 1. 当前同步是不是发生在同一个 `GLContext`

如果是，就不应优先怀疑 sync token。

### 2. 当前依赖是不是跨 stream

如果不是跨 stream，很多时候更该看 `OrderingBarrierCHROMIUM`。

### 3. 当前问题是不是跨进程 / 跨 IPC channel

如果是，就要重点关注：

- token 是否 verified
- 是否发生 shallow flush
- release 是否已对 service 可见

### 4. 当前问题是不是本地 GL 与 command buffer 的桥接

如果是，重点就不在 `WaitSyncTokenCHROMIUM`，而在：

- `GpuFence`
- `GpuFenceHandle`
- 本地 `GLFence::ServerWait()`

## 常见误区

### 误区 1：`WaitSyncTokenCHROMIUM` 等价于 GPU 完成

不是。

它主要保证 command buffer 世界里的顺序依赖，不等价于驱动层完全执行结束。

### 误区 2：verified token 等价于强同步

不是。

verified 主要是可见性保证，不是“强制等所有前序 GPU 工作结束”。

### 误区 3：所有共享资源同步都该落到 `GLFence`

不是。

Chromium 正是为了避免这种过重做法，才引入 `SyncToken` 作为更轻量的逻辑同步层。

### 误区 4：wait 一定会永久等到 release

不是。

`SyncPointManager` 会校验顺序合法性；如果 wait 已经不可能成立，Chromium 会强制结束 wait 以避免死锁。

## 读日志和加埋点时该看什么

如果你后续要自己进 Chromium 源码继续看，建议优先围绕这些点做搜索或埋点：

- `release_count`
- `verified_flush`
- `SequenceId`
- `order_num`
- `WaitForRelease`
- `EnsureFenceSyncReleased`
- `EnsureWaitReleased`

这些字段和函数基本就是同步问题的主轴。

## 最后一个实用判断

如果你遇到的是“下游读到了旧内容/空内容/闪烁”，先不要直接问“是不是 fence 没等到”，而是先判断：

- 当前缺的是 release 可见性；
- 还是 stream 顺序；
- 还是本地 GL / command buffer 的跨域桥接；
- 还是驱动上下文切换顺序假设失效。

这个判断决定你应该去看哪一层实现。
