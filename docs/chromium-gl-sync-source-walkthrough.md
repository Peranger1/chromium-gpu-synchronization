# Chromium GL 同步源码导读

这份文档不再停留在概念解释，而是按源码阅读顺序梳理 Chromium GPU 同步机制。

## 推荐阅读顺序

1. `gpu/GLES2/extensions/CHROMIUM/CHROMIUM_sync_point.txt`
2. `gpu/command_buffer/common/sync_token.h`
3. `gpu/command_buffer/service/sync_point_manager.h`
4. `gpu/command_buffer/service/sync_point_manager.cc`
5. `ui/gl/gl_fence.h`
6. `gpu/GLES2/extensions/CHROMIUM/CHROMIUM_gpu_fence.txt`

这个顺序的原因是：

- 先读协议语义。
- 再读 token 数据结构。
- 再读 service 端状态机。
- 最后再看本地 GL fence 和跨进程桥接。

## 第一层：协议定义

### `CHROMIUM_sync_point.txt`

先抓三个关键词：

- `GenSyncTokenCHROMIUM`
- `GenUnverifiedSyncTokenCHROMIUM`
- `WaitSyncTokenCHROMIUM`

读这一层时要先建立一个判断：

- `SyncToken` 不是驱动原生 fence。
- 它描述的是 command buffer 世界里的 release 点。
- wait 的语义是“后续命令不能越过这个 release”。

### `CHROMIUM_gpu_fence.txt`

这一层补的是另一个空白：

- 本地 GL context 和 command buffer context 如何互相同步。
- 为什么 `SyncToken` 不能单独覆盖这个场景。
- 为什么 Chromium 需要可 IPC 传递的 `GpuFenceHandle`。

## 第二层：`SyncToken` 数据结构

### `sync_token.h`

看 `SyncToken` 时，先只关注四个字段：

- `namespace_id`
- `command_buffer_id`
- `release_count`
- `verified_flush`

阅读重点：

- `namespace_id + command_buffer_id` 用来定位 release 来自哪个 client。
- `release_count` 是单调推进的 release 编号。
- `verified_flush` 标记这个 token 是否已经具备跨 channel 可见性。

这一步要建立的认识是：

- token 本身不是“同步对象”。
- token 是同步对象在 Chromium GPU service 里的可传递索引。

## 第三层：`SyncPointOrderData`

### 它解决什么问题

`SyncPointOrderData` 负责维护 sequence 上的处理顺序。

你可以把它理解为：

- 每条执行序列有自己的 `SequenceId`。
- sequence 内部会分配 `order_num`。
- Chromium 用它判断某个 wait 在顺序上是否还成立。

### 阅读重点

源码里建议重点看这些接口：

- `GenerateUnprocessedOrderNumber()`
- `BeginProcessingOrderNumber()`
- `PauseProcessingOrderNumber()`
- `FinishProcessingOrderNumber()`
- `ValidateReleaseOrderNumber()`

它们共同定义了一个顺序模型：

- 有哪些 order 已经开始执行。
- 哪些还在等待。
- 当前 wait 对应的 release 是否仍然可能发生。

## 第四层：`SyncPointClientState`

### 它解决什么问题

`SyncPointClientState` 对应单个 command buffer client 的 release 状态。

关键成员：

- `fence_sync_release_`
- `client_fence_sync_release_`
- `release_callback_queue_`

### 关键理解

这里的实现不是“阻塞等 fence”，而是：

1. 记录当前最大已释放 `release_count`。
2. 把未来要满足的 wait 放入优先队列。
3. release 到达时批量触发对应回调。

### 必读函数

- `IsFenceSyncReleased()`
- `WaitForRelease()`
- `EnsureFenceSyncReleased()`
- `EnsureWaitReleased()`
- `DestroyAndReturnCallbacks()`

### `WaitForRelease()`

这个函数体现了 Chromium 的等待模型：

- 如果 release 已经满足，直接返回，不挂 callback。
- 如果 release 还没满足，先校验 wait 是否合法。
- 合法才把 callback 丢进按 `release_count` 排序的队列。

换句话说，wait 是“登记一个未来回调”，不是“现场阻塞等待 GPU”。

### `EnsureFenceSyncReleased()`

这个函数体现了 release 的推进模型：

- 更新当前最大 release。
- 检查 client 是否出现 out-of-order release。
- 把所有小于等于当前 release 的等待回调弹出并执行。

这决定了 release 必须整体保持单调推进。

### `EnsureWaitReleased()`

这个函数是错误恢复路径。

它不是真的 release fence，而是：

- 结束某个已经不可能成立的 wait。
- 避免整个依赖链永久挂住。

这是 Chromium 防死锁设计的重要体现。

## 第五层：`SyncPointManager`

### 它是系统总控

`SyncPointManager` 管的是全局映射关系：

- `SequenceId -> SyncPointOrderData`
- `namespace_id + command_buffer_id -> SyncPointClientState`

### 必读函数

- `CreateSyncPointOrderData()`
- `CreateSyncPointClientState()`
- `Wait()`
- `EnsureFenceSyncReleased()`
- `IsSyncTokenReleased()`
- `GetSyncTokenReleaseSequenceId()`

### `CreateSyncPointOrderData()`

这一步创建新的 sequence，并分配新的 `SequenceId`。

从这里可以看出 Chromium 的同步不是“只有 token”，还依赖 sequence 维度的调度顺序。

### `CreateSyncPointClientState()`

这一步把某个 command buffer client 注册到全局表中。

后面任何 `SyncToken` 的 release / wait，最终都要落到这个 client state。

### `Wait()`

`Wait()` 是 service 端消费 token 的核心入口。

它做三件事：

1. 检查 release sequence 和当前 wait sequence 是否相同。
2. 找到 token 对应的 `SyncPointClientState`。
3. 调用 `WaitForRelease()` 把依赖登记进去。

这里有个重要边界：

- 同一 `SequenceId` 上不会用这种方式形成自等待。
- 这也是它先检查 release sequence 的原因。

### `EnsureFenceSyncReleased()`

这是 release 真正推进全局状态的入口。

它的职责不是自己执行 callback 队列逻辑，而是：

- 解析 token 对应的 client。
- 定位 client state。
- 把具体推进动作交给 `SyncPointClientState::EnsureFenceSyncReleased()`。

也就是说：

- `SyncPointManager` 负责全局索引。
- `SyncPointClientState` 负责单 client 状态推进。

### `IsSyncTokenReleased()`

这个接口适合回答一个直接问题：

- 这个 token 所指向的 release，现在是不是已经满足了。

如果对应 client 已不存在，当前实现把它视作已满足。

## 第六层：本地 GL fence 抽象

### `gl_fence.h`

读 `gl::GLFence` 时，只要抓住两个事实：

- 它属于驱动级 / 平台级同步抽象。
- 它和 `SyncToken` 不是同一层语义。

关键接口：

- `Create()`
- `ClientWait()`
- `ServerWait()`
- `CreateForGpuFence()`
- `CreateFromGpuFence()`
- `GetGpuFence()`

### 实际定位

如果你在分析的是 command buffer 之间的同步，优先看 `SyncPointManager`。

如果你分析的是本地 GL 上下文之间，或本地 GL 与 command buffer 的桥接，再看 `GLFence` / `GpuFence`。

## 第七层：如何带着问题读

读 Chromium GL 同步代码时，最有效的问题顺序通常是：

1. 当前资源在哪个语义域里共享？
2. 依赖发生在单 context、同一 stream、不同 stream，还是跨进程？
3. 当前同步点是逻辑 release，还是驱动级 fence？
4. 当前等待是登记 callback，还是必须借助平台原生 fence？

只要这四个问题先回答清楚，读代码时就不容易把 `GLFence`、`SyncToken`、`GpuFence` 混在一起。
