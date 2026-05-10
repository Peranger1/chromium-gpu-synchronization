# Chromium SharedImage Service 层

这篇文档解释 GPU 进程里 SharedImage 的三层结构：

- `SharedImageFactory` 负责创建
- `SharedImageManager` 负责登记和持有 backing
- `SharedImageRepresentation` 负责把 backing 安全暴露给不同 API

## 总图

```mermaid
flowchart LR
  A["SharedImageFactory"] --> B["SharedImageBacking"]
  B --> C["SharedImageManager"]
  C --> D["SharedImageRepresentation"]
  D --> E["GL / Skia / Dawn / Raster / Video"]
```

## 1. `SharedImageBacking` 是什么

`SharedImageBacking` 是 SharedImage 的真实存储体。

它代表的不是某个 API 视图，而是底层存储本身，例如：

- GL texture
- VkImage
- GpuMemoryBuffer
- IOSurface
- AHardwareBuffer
- D3D backing

### 它负责什么

- 持有 format / size / color space / usage
- 接收更新和读回
- 管理 cleared state
- 处理 purgeable / context lost / memory dump

### 它不负责什么

- 它不直接暴露给上层 API 作为可随意访问对象
- 它不负责“以某种 API 语义安全读写”

这就是为什么 representation 必须存在。

## 2. `SharedImageFactory` 的职责

`SharedImageFactory` 是 service 端的创建入口。

它负责：

- 根据 usage / format / size 选择 backing factory
- 创建并注册 `SharedImageBacking`
- 给 mailbox 建立服务端生命周期管理
- 提供 `UpdateSharedImage(...)` 和 `DestroySharedImage(...)`

### `GetFactoryByUsage`

这个函数体现了一个核心思想：

- 不同 usage 对 backing 的要求不同
- 所以创建 SharedImage 不是“选一种统一后端”就完了

例如：

- 只读 / 只写 / overlay / video / Vulkan / WebGPU
- thread-safe / display-thread-safe
- 是否支持 scanout / detiling / external access

### `RegisterBacking`

创建成功后，factory 会把 backing 注册进自己的表里。

这意味着：

- mailbox 变成了一个可查找的服务端对象键
- 后续更新、销毁、导出 representation 都靠它找到 backing

## 3. `SharedImageManager` 的职责

`SharedImageManager` 是更底层的 service 侧 registry。

它维护：

- `Mailbox -> SharedImageBacking`
- shared image 的 memory dump / ref / secondary ref
- 各种 representation 的生产入口

### 它和 Factory 的区别

- `Factory` 更像“创建与配置层”
- `Manager` 更像“登记与访问仲裁层”

你可以把它理解为：

- factory 负责“造出来”
- manager 负责“纳管住”

## 4. `SharedImageRepresentation` 是什么

Representation 是 SharedImage 的“受控视图”。

它不是 backing 本身，而是某个 API 对 backing 的合法访问句柄。

例如：

- `GLTextureImageRepresentation`
- `GLTexturePassthroughImageRepresentation`
- `SkiaImageRepresentation`
- `DawnImageRepresentation`
- `OverlayImageRepresentation`
- `MemoryImageRepresentation`
- `RasterImageRepresentation`
- `VideoImageRepresentation`

### 核心意义

Representation 解决的是：

- 同一 backing 如何被不同 API 安全使用
- 哪些 API 可以读、哪些可以写
- 何时开始访问、何时结束访问

## 5. AccessMode 和 Scoped Access

`shared_image_representation.h` 里最重要的机制是 `RepresentationAccessMode`：

- `kNone`
- `kRead`
- `kWrite`

以及对应的 scoped access 对象。

### 为什么重要

它直接把“并发访问控制”嵌到了 representation 生命周期里：

- 进入访问时，access mode 从 `kNone` 变成 `kRead` 或 `kWrite`
- 退出访问时，自动回到 `kNone`

这意味着：

- 同一个 representation 不会被随意重入
- 读写切换受到强约束
- 很多 API 层并发 bug 会在这里被 DCHECK 掉

## 6. `SharedImageManager::Produce*` 的含义

`ProduceGLTexture / ProduceSkia / ProduceDawn / ProduceRaster / ProduceVideo ...`

这些接口不是“复制一个 backing”，而是：

- 为同一 mailbox 生成一个面向特定 API 的合法视图
- 同时建立相应的引用和访问保护

也就是说：

- 一个 backing 可以对应多个 representation
- 但每个 representation 都是受控的、带访问模式的

## 7. 生产和销毁如何闭环

### 生产

1. `SharedImageFactory` 创建 backing
2. `SharedImageManager` 注册 backing
3. 某个 API 调用 `Produce*`
4. 创建 representation

### 销毁

1. representation 析构
2. manager 收到 `OnRepresentationDestroyed`
3. backing 引用减少
4. 如果没有引用了，backing 才能真正退出

这说明 SharedImage 的生命周期不是“factory 创建、随便使用、外部 delete”。

它是一个有明确引用与访问阶段的对象图。

## 8. `SharedImageBacking` 和 `Representation` 的边界

### Backing

- 存储
- format / size / color / usage
- purgeable / readback / upload / update

### Representation

- API-specific access wrapper
- access mode 控制
- scoped begin/end access
- 在访问开始或结束时做额外的同步或状态提交

一句话：

- backing 是资源本体
- representation 是访问协议

## 9. 为什么 service 层必须这样设计

因为 Chromium 不是单一图形 API：

- GL
- Skia
- Dawn/WebGPU
- Raster
- Video
- Vulkan
- Overlay

如果没有 representation 这一层：

- 同一 backing 的访问规则会散落在各处
- 并发读写很容易失控
- 不同 API 的同步语义会互相污染

## 10. 读这一层最重要的结论

SharedImage service 层的真实核心不是 factory，而是：

- `Mailbox` 作为 key
- `SharedImageBacking` 作为实体
- `SharedImageRepresentation` 作为受控视图
- `SharedImageManager` 作为纳管和仲裁点

这四者组合，才让 Chromium 能把同一个共享资源安全地暴露给多个 API。
