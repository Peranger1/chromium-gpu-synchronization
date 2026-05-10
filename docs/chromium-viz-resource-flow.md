# Chromium Viz 资源流转专题

这篇文档把 Chromium Viz 里的共享资源链路串成一条完整路径：

- producer 创建 `SharedImage`
- producer 通过 `Mailbox + SyncToken` 导出资源
- compositor / display 侧导入并等待
- 资源使用完后通过 `ReturnedResource` 返回
- return 阶段再决定何时可以复用或销毁

## 总图

```mermaid
flowchart LR
  A["ClientResourceProvider"] -->|"PrepareSendToParent"| B["TransferableResource"]
  B -->|"Mailbox + SyncToken"| C["DisplayResourceProvider"]
  C -->|"WaitSyncToken / ResourceFence"| D["Display usage"]
  D -->|"ReturnedResource / GpuFenceHandle"| E["ClientResourceProvider"]
  E -->|"release callbacks"| F["resource reusable or destroyed"]
```

## 1. Producer 侧：`ClientResourceProvider`

`ClientResourceProvider` 的作用是把本地资源整理成可以发给 parent / display compositor 的形式。

关键接口：

- `PrepareSendToParent(...)`
- `ReceiveReturnsFromParent(...)`
- `ImportResource(...)`
- `RemoveImportedResource(...)`
- `ReleaseAllExportedResources(...)`

### `PrepareSendToParent`

这个接口做的不是简单“复制一个对象”，而是：

- 把资源移动成 `TransferableResource`
- 绑定 `Mailbox`
- 携带 `SyncToken`
- 标记资源已经进入 exported 状态

这一步说明：

- producer 不能随便改写正在外发的资源。
- exported 状态本身就是生命周期控制的一部分。

### `ReceiveReturnsFromParent`

当 parent 把资源返回回来时，producer 会收到：

- `ReturnedResource`
- 其中带回 `sync_token`
- 有时还带 `release_fence`

这里最重要的含义是：

- 资源不是“立刻归还可复用”
- 而是“带着最后一个 consumer 的同步信息回到 producer”

## 2. 传输载体：`TransferableResource`

`TransferableResource` 是 Viz 里跨模块/跨进程发送资源时的核心载体。

它同时携带：

- `Mailbox`
- `SyncToken`
- `texture_target`
- `SharedImageUsage`
- `ResourceSource`
- `SynchronizationType`

### `SynchronizationType`

这一字段非常关键，因为它告诉 display 侧“这个资源应该用什么方式判断可回收”：

- `kSyncToken`
- `kGpuCommandsCompleted`
- `kReleaseFence`

这意味着：

- 并不是所有资源都用同一种同步语义。
- 资源类型和使用路径会决定 return 条件。

## 3. Consumer 侧：`DisplayResourceProvider`

`DisplayResourceProvider` 是 display compositor 接收和使用资源的核心实现。

它负责：

- 接收来自 child 的 `TransferableResource`
- 管理内部 `ResourceId`
- 追踪 resource 的使用状态
- 决定何时可以返回给 child

### `ReceiveFromChild`

这个函数的核心行为是：

- 通过 `Mailbox` 导入资源
- 读取 `SyncToken`
- 如果 token 存在，就先 wait
- 再把资源加入 working set

所以 display 侧的“消费”并不是直接画，而是先把同步前提补齐。

### `DeclareUsedResourcesFromChild`

这个接口说明 display 侧还要进一步声明：

- 哪些资源当前真正被 frame 使用
- 哪些可以释放回 child

也就是说：

- `ReceiveFromChild` 只是接收
- `DeclareUsedResourcesFromChild` 才是显式声明“本帧用哪些”

## 4. 资源归还：`ReturnedResource`

`ReturnedResource` 是 child compositor 收到的返回结果。

它通常携带：

- `id`
- `sync_token`
- `release_fence`
- `count`
- `lost`

### `sync_token` 的含义

`ReturnedResource::sync_token` 说明：

- parent/compositor 侧已经提交完对该资源的使用
- child 侧在再次复用它之前，必须先 wait 这个 token

### `release_fence` 的含义

这是给 CPU / 外部操作准备的更底层同步句柄。

它和 `sync_token` 的分工不同：

- `sync_token` 负责 command buffer 语义域内的顺序
- `release_fence` 负责外部可等待的硬同步

### `count` 的含义

一个资源可能被多个 compositor frame 引用。

`count` 告诉 child：

- 这次返还了多少引用
- 是否已经可以减少内部引用计数

### `lost`

如果资源 lost：

- 说明返回方无法再提供可靠同步和状态保证
- 受方只能把它当作失效资源处理

## 5. `SkiaRenderer` 在哪里 wait

`SkiaRenderer` 的代码里明确写着：

- 在绘制前会对 quad resources 执行 `WaitSyncTokenCHROMIUM`

这说明 display 侧的关键 wait 点有两个：

1. 接收资源时的 wait
2. 真正消费绘制前的 wait

其中第二个是为了保证绘制时资源已经可用，不会出现上下文切换干扰。

## 6. overlay 路径为什么也要收集 sync tokens

`SkiaRenderer` 的 overlay 路径里会把 resource lock 的 `sync_token` 收集起来，再传给 `ScheduleOverlays(...)`。

这说明 overlay 不是绕过同步，而是：

- 先确认 overlay 资源可用
- 再把这些 token 交给 output surface 统一调度

所以 overlay 只是不同的呈现路径，不是不同的同步原则。

## 7. `ResourceFence` 的角色

`DisplayResourceProvider` 里有 `ResourceFence`。

它是一个更偏 display 侧生命周期管理的 fence：

- 可以用来判断 resource 是否已经可以返回
- 可以表示 read lock 或 release fence

所以 display 侧除了 token 之外，还有一层“资源是否还被 display 使用”的状态管理。

## 8. 一条完整的 Viz 流

可以把典型链路理解为：

1. Producer 创建 `SharedImage`
2. Producer 用 `PrepareSendToParent(...)` 导出 `TransferableResource`
3. `Mailbox + SyncToken` 发送给 display
4. `DisplayResourceProvider::ReceiveFromChild(...)` 导入并 wait
5. `SkiaRenderer` 在绘制前再次 wait 相关 token
6. 资源使用完成后生成 `ReturnedResource`
7. Child 收到返回，更新自己的引用与 release callback
8. 若无后续使用，资源最终可复用或销毁

## 9. 这条链里最容易出错的地方

### 错误 1：只传 Mailbox，不传 token

结果是资源身份到了，但可见性没到。

### 错误 2：token 没有被 verified

结果是跨 channel 或跨进程时，service 端不一定真正看到了 release。

### 错误 3：return 太早

结果是 child 以为资源已经可复用，实际上 display 侧还在用。

### 错误 4：把 `release_fence` 和 `sync_token` 混为一谈

结果是 CPU / 外部设备同步和 command buffer 顺序同步被错误替代。

## 10. 这条线的本质

Viz 资源流转的本质不是“资源传递”，而是：

- 资源身份传递
- 资源可见性同步
- 资源使用完毕后的回收同步

换句话说，`Mailbox` 解决“是谁”，`SyncToken` 解决“何时”，`ReturnedResource` 解决“何时归还”。
