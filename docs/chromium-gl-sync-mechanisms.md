# Chromium GL 同步原语拆解

## 1. 单个 `GLContext`

如果共享资源的读写都发生在同一个 `GLContext` 内，Chromium 不需要显式同步。

- 同一上下文内，GL 天然保证命令按提交顺序处理。
- 这条规则对本地 GL 上下文和单个 command buffer 内部都成立。
- 因此单上下文场景下的同步重点不是 fence，而是避免无意义的额外 flush。

## 2. `GLFence`

`GLFence` 是驱动级 GL 同步对象的 Chromium 封装，适用于同一 share group 内的上下文间同步。

- `ClientWait`：阻塞 CPU 线程。
- `ServerWait`：让 GPU 后续命令排在 fence 之后执行。
- 适合本地上下文之间的真实 GPU 顺序约束。

典型模式：

1. 上下文 A 写入共享纹理。
2. A 插入 `GLFence`。
3. 上下文 B 对该 fence 做 `ServerWait` 或 `ClientWait`。
4. B 再读取该共享资源。

## 3. 同线程多驱动级上下文的隐含风险

Chromium 文档特别指出：同线程切换多个驱动级上下文时，很多平台“看起来”会按线程顺序执行，但这不属于统一标准保证。

- 某些驱动基于 per-thread queue，看起来天然有序。
- 某些驱动基于 per-context queue，切换上下文后顺序未必符合 Chromium 高层假设。
- Chromium 为了安全和正确性，不能把这种经验行为当成稳定契约。

因此 Chromium 会按平台采取不同手段：

- 在某些平台的 `MakeCurrent` 切换点主动 `glFlush`。
- 在某些平台使用 context virtualization。
- 在某些平台依赖底层实现本身更强的顺序性质。

## 4. `SyncToken`

`SyncToken` 是 command buffer 体系的逻辑同步句柄，核心字段是：

- `namespace_id`
- `command_buffer_id`
- `release_count`
- `verified_flush`

它表示某个 command buffer 的某个 release 点，而不是一个“已经完成的 GPU 任务”。

### unverified / verified

- 同一进程内，`GenUnverifiedSyncTokenCHROMIUM` 通常足够。
- 跨进程必须使用 verified token。
- `GenSyncTokenCHROMIUM` 会在需要时触发浅 flush。

### 同一 stream 与不同 stream

在 command buffer 世界里，是否需要 `SyncToken`，首先取决于 stream 是否相同。

- 同一 command buffer 内：不需要额外同步。
- 同一 stream 的多个 command buffer：通常用 `OrderingBarrierCHROMIUM` 即可。
- 不同 stream：必须用 `SyncToken` 建立显式依赖。

### `OrderingBarrierCHROMIUM` 的意义

它是同一 stream 内多个 command buffer 的轻量顺序工具。

- 它不是跨 stream 的等待机制。
- 它不负责跨进程传播依赖。
- 它的价值在于避免在同一调度域里过度使用 token。

### 语义边界

`WaitSyncTokenCHROMIUM` 只保证 command buffer 侧的顺序，不保证与本地驱动级 GL 上下文天然互通。

### `ShallowFlushCHROMIUM` 的位置

verified token 的关键不是“更强的 GPU fence”，而是“service 端已经能看见这个 release”。

- `ShallowFlushCHROMIUM` 只把待处理 GL 命令压入 service 的任务队列。
- 它不等待这些任务真正执行完成。
- 它的价值是给后续 gpu control task 和跨 channel 同步建立可见顺序。

这体现了 Chromium 的一贯策略：做最便宜但足够正确的同步。

## 5. `GpuFence` / `GpuFenceHandle`

`GpuFence` 用于把一个原生 fence 通过可传输句柄跨进程或跨上下文传递。

- `GpuFenceHandle` 负责 IPC 传输。
- Android / ChromeOS 上常依赖 native fence sync 路径。
- 适合 local GL context 与 command buffer context 的桥接。

它主要覆盖两类桥接：

1. 本地 GL 先写，command buffer 后读。
2. command buffer 先写，本地 GL 后读。

这类场景里，单纯 `SyncToken` 不够，因为它只在 command buffer 语义域内成立。

## 6. 为什么不全用原生 GL fence

Chromium 不能假设所有驱动都有同样的上下文调度行为，因此：

- 某些平台要靠 per-thread 顺序假设。
- 某些平台要靠 context virtualization。
- command buffer 侧需要比原生 fence 更轻量的逻辑依赖。

进一步说：

- 原生 fence 过重，不适合每个 command buffer 依赖都下沉到驱动层。
- command buffer 体系本身有独立的 stream、IPC、scheduler 语义。
- Chromium 需要的是“跨客户端可传播的 release 标识”，而不是“所有地方都阻塞等 GPU 完成”。

## 结论

Chromium 的同步机制本质上是“语义分层”：

- `GLFence` 解决驱动级顺序。
- `SyncToken` 解决 command buffer 级依赖。
- `GpuFence` 解决跨进程/跨域传输。
