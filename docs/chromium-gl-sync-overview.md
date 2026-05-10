# Chromium GL 同步总览

Chromium 的同步设计核心不是“只有一种 fence 机制”，而是按作用域分层处理。

## 分层模型

1. 单个 `GLContext` 内，不需要显式同步。
2. 同一 share group 的多个驱动级上下文，用 `GLFence`。
3. command buffer 客户端之间，用 `SyncToken`。
4. 跨进程或本地 GL 与 command buffer 互通时，用 `GpuFence` / `GpuFenceHandle`。

```mermaid
flowchart LR
  A["Single GLContext"] -->|"no explicit sync"| B["ordered submission"]
  C["Driver-level contexts in same share group"] -->|"GLFence"| D["client/server wait"]
  E["Command buffer streams"] -->|"SyncToken"| F["release_count / verified flush"]
  G["Cross-process / local GL bridge"] -->|"GpuFence"| H["GpuFenceHandle transport"]
```

## 适用范围判断

| 场景 | 推荐机制 | 说明 |
| --- | --- | --- |
| 同一 `GLContext` 内先写后读 | 无需显式同步 | GL 保证同一上下文内命令按提交顺序生效 |
| 多个驱动级上下文，共享同一 share group | `GLFence` | 真实驱动级 fence，适合本地上下文间同步 |
| 同一 stream 上的多个 command buffer | `OrderingBarrierCHROMIUM` | 只做顺序屏障，不必引入跨 stream token |
| 不同 stream、同一进程内的 command buffer | unverified `SyncToken` | 不必立即 flush 到 service |
| 不同 IPC channel / 跨进程的 command buffer | verified `SyncToken` | 需要确认 release 已 flush 到 service |
| 本地 GL 上下文与 command buffer 上下文交互 | `GpuFence` / `GpuFenceHandle` | 用平台原生 fence 做桥接 |

## 设计目标

- 保证共享资源的可见性顺序。
- 尽量避免昂贵的全量 flush。
- 区分“逻辑上可见”与“GPU 物理执行完毕”。
- 支持进程间传递同步点。

## “完成”在 Chromium 里的含义

设计文档强调，“完成”通常不是指 GPU 把所有底层绘制动作都彻底跑完，而是指：

- 后续把该资源当作输入时，效果等价于前序写入已经可见。
- Chromium 只在必要时才把逻辑依赖提升为驱动级或跨进程级同步。
- 因此很多同步点本质是顺序保证，不是“让 GPU 全部空闲”。

## 关键结论

Chromium 把同步做成“可传递的依赖关系”，而不是简单的“等待 GPU 完成”。这也是它能同时兼容多上下文、多 stream、跨进程和平台特定 fence 的原因。
