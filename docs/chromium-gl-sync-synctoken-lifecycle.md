# Chromium SyncToken 生命周期

## 核心问题

`SyncToken` 在 Chromium 里不是“某个 API 返回的随机句柄”，而是 command buffer service 维护的一次 release 记录。

一个 token 至少回答三个问题：

- 这个同步点是谁创建的。
- 这个同步点对应哪个 release count。
- 这个同步点是否已经完成跨 channel 可见的 flush。

## 结构字段

`SyncToken` 的关键字段包括：

- `namespace_id`
- `command_buffer_id`
- `release_count`
- `verified_flush`

它们组合起来，唯一标识一个可等待的 release。

## 生成阶段

### `GenUnverifiedSyncTokenCHROMIUM`

适用于同一 client / 同一进程内。

- 插入内部 fence sync。
- 生成 token。
- 不要求立即对其他 IPC channel 可见。

### `GenSyncTokenCHROMIUM`

适用于需要跨 IPC channel 或跨进程传播的场景。

- 插入内部 fence sync。
- 必要时触发 shallow flush。
- 返回 verified token。

## 等待阶段

`WaitSyncTokenCHROMIUM` 的本质是“后续命令不能越过这个 release”。

- 它是 service-side wait。
- 它不保证底层驱动级 GL 命令已经真正跑完。
- 它主要约束 command buffer 调度和提交顺序。

## 验证阶段

`VerifySyncTokensCHROMIUM` 允许把多个 unverified token 批量升级为 verified。

这样做的价值是：

- 避免每生成一个 token 就单独 flush。
- 把跨 channel 可见性的成本合并。
- 更符合 Chromium 追求最小同步开销的思路。

## 失效与错误边界

如果 wait 指向一个不存在、无效或顺序上不可能成立的 release：

- `SyncPointManager` 不会盲目永久等待。
- 实现里会做顺序校验。
- 必要时会强制结束 wait，避免系统死锁。

## 实际理解方式

把 `SyncToken` 理解为：

- 它不是驱动原生 fence。
- 它是 Chromium GPU service 中登记过的 release 编号。
- 它只有和 `SyncPointManager`、stream、flush 可见性一起看，语义才完整。
