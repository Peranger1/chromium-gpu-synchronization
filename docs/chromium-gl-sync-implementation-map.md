# Chromium GL 同步实现映射

## 核心文件

- `gpu/command_buffer/common/sync_token.h`
- `gpu/command_buffer/service/sync_point_manager.h`
- `gpu/command_buffer/service/sync_point_manager.cc`
- `ui/gl/gl_fence.h`
- `gpu/GLES2/extensions/CHROMIUM/CHROMIUM_sync_point.txt`
- `gpu/GLES2/extensions/CHROMIUM/CHROMIUM_gpu_fence.txt`

## `SyncPointManager` 的职责

它维护 command buffer 的 release / wait 关系，并把同步点映射成可验证的状态机。

### 关键对象

- `SyncPointOrderData`：按 `SequenceId` 组织的全局顺序上下文。
- `OrderFence`：`order_num + release_count + callback` 的等待项。
- `SyncPointClientState`：某个 client 的 fence 状态和回调队列。

### 关键状态

- `processed_order_num`
- `last_unprocessed_order_num`
- `fence_sync_release`
- `client_fence_sync_release`

## 对象关系

```mermaid
flowchart TD
  A["SyncToken"] --> B["SyncPointClientState"]
  B --> C["release_count state"]
  D["SyncPointOrderData"] --> E["SequenceId / order_num"]
  E --> B
  F["Wait callback queue"] --> B
  G["Scheduler / TaskGraph"] --> D
```

## 运行时逻辑

1. 生成待处理 order number。
2. 创建 release/wait 关系。
3. 在 release 到达时执行回调。
4. 若 wait 无效，走强制释放逻辑避免死锁。

## `WaitForRelease` 的意义

当某个任务等待 `SyncToken` 时，Chromium 不会直接阻塞线程去轮询 GPU。

- 它先检查该 `release_count` 是否已经释放。
- 如果没有，就把回调放进按 `release_count` 排序的队列。
- 一旦 `EnsureFenceSyncReleased` 推进到对应 release，就批量唤醒满足条件的等待项。

这说明服务端同步的本质是“事件驱动的 release 回调”，而不是“同步调用等完成”。

## `EnsureFenceSyncReleased` 的意义

release 到达时，`SyncPointManager` 会：

- 更新当前 client 已释放的最大 `release_count`。
- 校验 release 是否倒退或越序。
- 弹出所有 `release_count <= 当前值` 的等待回调。

这使得 release 语义天然是单调递增的。

## 防死锁与错误恢复

设计和实现里都能看出 Chromium 对无效 wait 很警惕。

- wait 不应永久依赖一个永远不会出现的 release。
- 当顺序验证判断 wait 已经不可能成立时，实现会强制结束 wait。
- 这是一种“宁可报告错误并释放等待，也不让 GPU 调度链死锁”的策略。

## 为什么它重要

Chromium 不只是“等一个 token”，而是在 GPU 服务进程里维护一张顺序图：

- 防止 wait 越过 release。
- 防止 out-of-order 破坏安全性。
- 尽量让同步只发生在真正需要的位置。

## 你可以怎么读它

把它理解成两层：

- 上层是 `SyncToken` 的协议语义。
- 下层是 `SyncPointManager` 的调度与校验实现。

二者合起来，才构成 Chromium 的 GL 同步模型。
