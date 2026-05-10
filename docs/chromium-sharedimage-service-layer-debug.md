# Chromium SharedImage Service 层调试指南

这篇文档用于排查 SharedImage service 层的问题。

## 调试总图

```mermaid
flowchart TD
  A["SharedImage missing / access failure"] --> B["Was backing registered in manager?"]
  B --> C["Did factory pick the right backing for usage?"]
  C --> D["Was the right representation produced?"]
  D --> E["Did scoped access begin/end correctly?"]
  E --> F["Was context lost / purgeable / destroy handled?"]
```

## 1. 资源不见了，先看 manager 里有没有

第一步不是看 drawing code，而是确认：

- mailbox 是否已经注册到 `SharedImageManager`
- `SharedImageFactory` 是否真的创建成功
- `HasSharedImage(mailbox)` 是否为真

如果 manager 里都没有，后面的 representation 当然拿不到。

## 2. 创建失败时先看 usage 是否匹配

很多问题根本不是同步，而是 backing 选择失败。

优先检查：

- usage 是否和实际 API 使用一致
- format 是否支持
- size / buffer type 是否兼容
- 是否要求 thread-safe / display-thread-safe backing

如果 usage 不对，factory 可能压根不会选中合适的 backing。

## 3. representation 失败时看是不是访问类型不对

`ProduceGLTexture / ProduceSkia / ProduceDawn / ProduceOverlay ...`

每种 representation 都有自己的合法前提。

如果你想：

- 用 GL representation 访问但 backing 不支持
- 用 Skia 写入但当前 access mode 不允许
- 用 Dawn 但设备 / backend type 不兼容

就会出现无法产出 representation 或访问被拒。

## 4. 访问异常时看 scoped access

representation 的访问必须经过 scoped access。

排障时优先看：

- 有没有正确 begin access
- 有没有按顺序 end access
- 写入和读取是否同时持有了不该持有的访问
- 是否触发了 `kNone -> kRead/kWrite -> kNone` 以外的非法状态

很多 DCHECK / 访问冲突都发生在这里。

## 5. context lost / purgeable / destruction

如果出现资源突然失效，常见要看：

- `OnContextLost()`
- `SetPurgeable()`
- `MarkForDestruction()`
- `OnRepresentationDestroyed()`

这些会影响：

- backing 是否还可用
- 是否还能继续 produce representation
- 引用是否已经归零

## 6. 常见 bug 模式

### 模式 A：manager 注册成功，但 representation 产不出来

通常是 backing 选择和 usage 不匹配。

### 模式 B：representation 可以产出，但访问后出现错误内容

通常是：

- access mode 不对
- cleared state 没处理好
- 上游同步还没完成

### 模式 C：资源被提前销毁

通常是：

- 引用管理不对
- secondary reference 丢失
- destroy 时机早于最后一个 representation 释放

## 7. 搜日志时优先看什么

优先关键词：

- `Register`
- `Produce`
- `OnRepresentationDestroyed`
- `UpdateSharedImage`
- `DestroySharedImage`
- `BeginScopedAccess`
- `EndAccess`
- `HasSharedImage`

这些基本就能把 service 层行为串起来。

## 8. 结论

SharedImage service 层的问题，大多数不是“同步原语本身坏了”，而是：

- 创建时 backing 选错了
- representation 用错了
- access mode 违例了
- 引用或销毁链条断了

所以调试时应该先确认对象图，再确认同步。
