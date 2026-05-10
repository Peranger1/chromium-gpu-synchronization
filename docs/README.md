# Chromium GL 同步机制整理

## 文档结构

- [总览](./chromium-gl-sync-overview.md)
- [同步原语拆解](./chromium-gl-sync-mechanisms.md)
- [SyncToken 生命周期](./chromium-gl-sync-synctoken-lifecycle.md)
- [服务端实现映射](./chromium-gl-sync-implementation-map.md)
- [源码导读](./chromium-gl-sync-source-walkthrough.md)
- [调用链与调试关注点](./chromium-gl-sync-callchain-and-debug.md)
- [SharedImage / Mailbox / 同步关系](./chromium-sharedimage-mailbox-sync.md)
- [SharedImage 读写与生命周期](./chromium-sharedimage-mailbox-readwrite-lifecycle.md)
- [Viz 资源流转专题](./chromium-viz-resource-flow.md)
- [Viz 资源流转调试指南](./chromium-viz-resource-flow-debug.md)
- [SharedImage 服务层](./chromium-sharedimage-service-layer.md)
- [SharedImage 服务层调试指南](./chromium-sharedimage-service-layer-debug.md)

## 参考来源

- [官方设计文档](https://chromium.googlesource.com/chromium/src/+/master/docs/design/gpu_synchronization.md)
- [CHROMIUM_sync_point 规范](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/GLES2/extensions/CHROMIUM/CHROMIUM_sync_point.txt)
- [CHROMIUM_gpu_fence 规范](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/GLES2/extensions/CHROMIUM/CHROMIUM_gpu_fence.txt)
- [gl::GLFence](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/ui/gl/gl_fence.h)
- [SyncToken](https://source.chromium.org/chromium/chromium/src/+/main:gpu/command_buffer/common/sync_token.h)
- [SyncPointManager](https://source.chromium.org/chromium/chromium/src/+/main:gpu/command_buffer/service/sync_point_manager.h)
