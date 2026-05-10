# Chromium Viz 资源流转调试指南

这篇文档是对 Viz 资源流转专题的排障版。

## 排查顺序

```mermaid
flowchart TD
  A["Resource missing / blank / flicker"] --> B["Is Mailbox valid?"]
  B --> C["Is SyncToken attached and waited?"]
  C --> D["Is token verified if cross-channel?"]
  D --> E["Is resource still in use by display?"]
  E --> F["Was ReturnedResource consumed correctly?"]
```

## 1. 先看资源是否真的到了

先确认：

- `Mailbox` 是否存在
- `ResourceId` 是否在双方映射中一致
- `TransferableResource` 是否真的被导入

如果这一步都不对，后面同步再正确也没用。

## 2. 再看 wait 是否发生在正确的位置

常见 wait 点有：

- `DisplayResourceProvider::ReceiveFromChild`
- `SkiaRenderer` 绘制前的 `WaitSyncTokenCHROMIUM`
- overlay 调度时的 token 收集

如果资源“偶尔可见、偶尔空白”，常见原因是：

- wait 发生得太晚
- wait 发生在错误的消费路径
- token 没有被传到真正用资源的那一层

## 3. 检查 return 的语义

return 不只是“回收通知”，而是：

- 说明 parent 已经不再需要这个资源
- 可能携带最后一个可见性 token
- 可能携带 release fence

如果 return 没被正确消费，child 可能会：

- 过早复用资源
- 误删还没完成返回的资源
- 让 release callback 提前触发

## 4. 典型 bug 模式

### 模式 A：资源名到了，但内容没到

表现：

- 黑块
- 旧帧
- 闪烁

通常是 `Mailbox` 有了，但 `SyncToken` 没等。

### 模式 B：资源在 display 侧被过早返回

表现：

- 资源偶尔被复用成别的内容
- overlay / compositor 竞争导致的撕裂感

通常是 `ReturnedResource` 的 consumption 不对，或者 `count` / reference 语义处理错误。

### 模式 C：跨进程同步偶发失效

表现：

- 只在某些平台 / 某些 channel 上出问题

通常要检查：

- token 是否 verified
- 是否有 verify flush
- 是否用了错误的同步类型

## 5. 看日志时优先搜什么

优先关键词：

- `Mailbox`
- `TransferableResource`
- `ReturnedResource`
- `sync_token`
- `release_fence`
- `WaitSyncTokenCHROMIUM`
- `PrepareSendToParent`
- `ReceiveFromChild`

这些关键词基本就能把资源流转链找出来。

## 6. 这条线的判断原则

如果你面对的是 Viz 相关闪烁或资源异常，第一反应不该是“某个 fence 坏了”，而应该分层判断：

- 资源身份是否正确
- 可见性是否已建立
- 返回/复用是否过早
- 生命周期是否和同步链一致

这个顺序比直接查 GPU fence 更有效。
