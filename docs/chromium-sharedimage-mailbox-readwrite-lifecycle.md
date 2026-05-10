# Chromium SharedImage 的读写与生命周期同步

这份文档把 SharedImage 当作“可共享资源对象”来读，重点分析它何时可读、何时可写、何时可复用、何时可销毁。

## 生命周期总图

```mermaid
flowchart TD
  A["CreateSharedImage"] --> B["Get Mailbox"]
  B --> C["Producer writes"]
  C --> D["Generate SyncToken"]
  D --> E["Consumer waits"]
  E --> F["Consumer reads/writes"]
  F --> G["Generate final SyncToken"]
  G --> H["DestroySharedImage or reuse"]
```

## 1. 创建阶段

`CreateSharedImage(...)` 的意义不仅是“分配资源”，还包括：

- 为资源建立一个全局可传递的 `Mailbox`
- 按 `SharedImageUsage` 约束后续 API 访问方式
- 把资源纳入 GPU service 可管理的生命周期

创建完之后，资源不等于立刻就能被任何下游安全使用。

## 2. producer 写入阶段

producer 可以是：

- GLES2
- Raster
- Display compositor
- WebGPU
- CPU / 外部设备

写入之后必须回答一个问题：

- 下游何时可以把这个资源当作已完成输入？

在 Chromium 里，这个答案通常不是“立刻”，而是：

- 生成一个 `SyncToken`
- 或者在跨原生同步域时附加 `GpuFence`

## 3. consumer 获取资源阶段

consumer 拿到的通常不是原始 backing，而是：

- 一个 `Mailbox`
- 以及与之对应的同步信息

这意味着：

- `Mailbox` 只负责定位资源
- consumer 的第一步不是立刻读，而是确认同步前提

## 4. 为什么“拿到 Mailbox”不等于“可以安全读”

这是 SharedImage 模型里最重要的点之一。

原因有三个：

### 4.1 producer 可能还没把写入对 service 可见

如果 token 还没 verified 或前序命令还没 flush 到 service，下游拿到 mailbox 也还不能正确消费。

### 4.2 producer 可能只完成了逻辑提交，没有完成跨域桥接

如果资源经过本地 GL、CPU 或外部设备改写，还需要 `GpuFence` 或 acquire fence 路径补上跨域同步。

### 4.3 资源可能仍处于上游独占写阶段

即便 backing 还活着，也不代表当前 consumer 已经拥有合法读取时机。

## 5. consumer 读取阶段

标准读路径可以抽象成：

1. 拿到 `Mailbox`
2. 等待 `SyncToken` 或 `GpuFence`
3. 通过对应 API 导入 shared image
4. 把它作为纹理、图像、surface 或 buffer 使用

这里要特别区分：

- “资源存在”
- “资源已可见”

SharedImage 的同步基本都是在解决后者。

## 6. consumer 再写阶段

如果 consumer 不是只读，而是继续写这个 SharedImage，那么它会变成新的 producer。

于是必须重新建立同步链：

1. consumer 完成当前写入
2. 生成新的 `SyncToken`
3. 再把 `Mailbox + 新 token` 交给下一跳

因此 SharedImage 的同步不是一次性的，而是沿着资源流转不断续写的。

## 7. 复用阶段

很多池化或复用逻辑的关键不是“资源对象还在不在”，而是：

- 这张图像的前序 consumer 是否全部完成
- backing 是否已经重新回到可写或可分配状态

在 Chromium 里，这通常要靠最终 `SyncToken` 来判断“上一次使用链是否已经结束”。

如果少了这一步，就容易出现：

- 复用太早
- 新帧覆盖旧帧仍在读的内容
- 闪烁或破帧

## 8. 销毁阶段

`DestroySharedImage(sync_token, mailbox)` 的接口设计已经说明：

- 销毁不是立即行为
- 而是一个“等到指定同步点之后再销毁”的动作

也就是说，销毁和创建一样，都是生命周期同步的一部分。

这非常符合 Chromium 的整体设计：

- 资源管理要挂在同步链上
- 而不是独立于同步系统之外单独处理

## 9. CPU / 外部设备参与时会发生什么

一旦 SharedImage 不只是被 command buffer API 访问，而是还会被：

- CPU 修改
- 外部设备写入
- 平台 buffer / fence 机制控制

就必须引入 `GpuFence` 或 acquire fence 路径。

在 `SharedImageInterface::UpdateSharedImage(...)` 的带 fence 重载里，这一点表达得很明确：

- acquire fence 被插入 GPU 命令流
- 在任何引用该 shared image 的 GPU 命令执行前，先做 server wait

这说明 SharedImage 的同步边界天然比 `SyncToken` 更广。

## 10. SharedImage 视角下对 `SyncToken` 的最佳理解

如果从 SharedImage 而不是从 command buffer 角度来理解：

- `SyncToken` 不是单纯“某条 GL 命令的完成标记”
- 它更像是“这个共享资源前一阶段使用完成”的 release 证据

因此它经常出现在：

- `UpdateSharedImage`
- `CopyToGpuMemoryBuffer`
- `DestroySharedImage`
- producer/consumer 资源交接

## 11. SharedImage 视角下的排障顺序

如果后续你要排查 SharedImage 相关同步问题，建议按这个顺序看：

1. 资源通过哪个 API 创建，usage 是什么。
2. `Mailbox` 是否稳定地传给了正确 consumer。
3. consumer 使用前是否等待了正确的 `SyncToken`。
4. 如果跨 CPU / 本地 GL / 外部设备，是否还缺 `GpuFence`。
5. 是否过早复用或过早 `DestroySharedImage`。

## 12. 最后结论

从 SharedImage 视角看，Chromium 的同步模型可以归纳成一句话：

- `Mailbox` 负责资源身份，
- `SyncToken` 负责资源可见性顺序，
- `GpuFence` 负责跨原生同步域桥接，
- `DestroySharedImage` / 复用逻辑负责把生命周期也纳入同步链。

这也是为什么在 Chromium 里，“共享资源同步”永远不只是一个 fence 调用，而是一整条资源流转协议。
