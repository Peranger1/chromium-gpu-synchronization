[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/ [shared\_image](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image)/shared\_image\_manager.h

blob: 1be09efecc0aacf34c5e131cf2449f32592de996 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image/shared_image_manager.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/shared_image/shared_image_manager.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_MANAGER\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_MANAGER\_H\_ |
|  |  |
|  | #include<optional> |
|  |  |
|  | #include"base/memory/scoped\_refptr.h" |
|  | #include"base/synchronization/lock.h" |
|  | #include"base/task/single\_thread\_task\_runner.h" |
|  | #include"base/threading/thread\_checker.h" |
|  | #include"base/trace\_event/memory\_dump\_provider.h" |
|  | #include"build/build\_config.h" |
|  | #include"gpu/command\_buffer/common/mailbox.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_usage.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_backing.h" |
|  | #include"gpu/gpu\_gles2\_export.h" |
|  | #include"gpu/vulkan/buildflags.h" |
|  | #include"third\_party/abseil-cpp/absl/container/flat\_hash\_map.h" |
|  |  |
|  | namespace viz { |
|  | classVulkanContextProvider; |
|  | }// namespace viz |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | namespace gfx { |
|  | class D3DSharedFence; |
|  | } |
|  | #endif |
|  |  |
|  | namespace gpu { |
|  | classDXGISharedHandleManager; |
|  | classSharedImageRepresentationFactoryRef; |
|  |  |
|  | class GPU\_GLES2\_EXPORT SharedImageManager |
|  | :publicbase::trace\_event::MemoryDumpProvider{ |
|  | public: |
|  | // If \|thread\_safe\| is set, the manager itself can be safely accessed from |
|  | // other threads but the backings themselves may not be thread-safe so |
|  | // representations should not be created on other threads. When |
|  | // \|display\_context\_on\_another\_thread\| is set, we make sure that all |
|  | // SharedImages that will be used in the display context have thread-safe |
|  | // backings and therefore it is safe to create representations on the thread |
|  | // that holds the display context. |
|  | explicitSharedImageManager( |
|  | bool thread\_safe =false, |
|  | bool display\_context\_on\_another\_thread =false, |
|  | viz::VulkanContextProvider\* vulkan\_context\_provider =nullptr, |
|  | scoped\_refptr<base::SingleThreadTaskRunner> io\_runner =nullptr); |
|  |  |
|  | SharedImageManager(constSharedImageManager&)=delete; |
|  | SharedImageManager&operator=(constSharedImageManager&)=delete; |
|  |  |
|  | ~SharedImageManager()override; |
|  |  |
|  | #if BUILDFLAG(IS\_OZONE) |
|  | voidSetSupportsOverlays(bool supports\_overlays){ |
|  | supports\_overlays\_on\_ozone\_ = supports\_overlays; |
|  | } |
|  | #endif |
|  |  |
|  | // base::trace\_event::MemoryDumpProvider implementation: |
|  | boolOnMemoryDump(constbase::trace\_event::MemoryDumpArgs& args, |
|  | base::trace\_event::ProcessMemoryDump\* pmd)override; |
|  |  |
|  | // Registers a SharedImageBacking with the manager and returns a |
|  | // SharedImageRepresentationFactoryRef which holds a ref on the SharedImage. |
|  | // The factory should delete this object to release the ref. |
|  | std::unique\_ptr<SharedImageRepresentationFactoryRef>Register( |
|  | std::unique\_ptr<SharedImageBacking> backing, |
|  | MemoryTypeTracker\*ref); |
|  |  |
|  | std::unique\_ptr<SharedImageRepresentationFactoryRef>AddSecondaryReference( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker); |
|  |  |
|  | // Accessors which return a SharedImageRepresentation. Representations also |
|  | // take a ref on the mailbox, releasing it when the representation is |
|  | // destroyed. |
|  | std::unique\_ptr<GLTextureImageRepresentation>ProduceGLTexture( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref); |
|  | std::unique\_ptr<GLTexturePassthroughImageRepresentation> |
|  | ProduceGLTexturePassthrough(constMailbox& mailbox,MemoryTypeTracker\*ref); |
|  | std::unique\_ptr<SkiaImageRepresentation>ProduceSkia( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  |  |
|  | // ProduceDawn must also be called using same \|device\| if |
|  | // using the same \|mailbox\|. This is because the underlying shared image |
|  | // compatibility also depends on the WGPUAdapter which ProduceDawn does not |
|  | // associate with the representation. |
|  | // TODO(crbug.com/40730564): Revisit this in the future for WebGPU |
|  | // multi-adapter support. |
|  | std::unique\_ptr<DawnImageRepresentation>ProduceDawn( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | std::vector<wgpu::TextureFormat> view\_formats, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | std::unique\_ptr<DawnBufferRepresentation>ProduceDawnBuffer( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | std::unique\_ptr<WebNNTensorRepresentation>ProduceWebNNTensor( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref); |
|  | std::unique\_ptr<OverlayImageRepresentation>ProduceOverlay( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref); |
|  | std::unique\_ptr<MemoryImageRepresentation>ProduceMemory( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref); |
|  | std::unique\_ptr<RasterImageRepresentation>ProduceRaster( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref); |
|  | std::unique\_ptr<VideoImageRepresentation>ProduceVideo( |
|  | VideoDevice device, |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref); |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | std::unique\_ptr<VulkanImageRepresentation>ProduceVulkan( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref, |
|  | gpu::VulkanDeviceQueue\* vulkan\_device\_queue, |
|  | gpu::VulkanImplementation& vulkan\_impl, |
|  | bool needs\_detiling); |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | std::unique\_ptr<LegacyOverlayImageRepresentation>ProduceLegacyOverlay( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\*ref); |
|  | #endif |
|  |  |
|  | boolUpdateSharedImage(constMailbox& mailbox, |
|  | std::unique\_ptr<gfx::GpuFence> in\_fence); |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | voidUpdateExternalFence(constMailbox& mailbox, |
|  | scoped\_refptr<gfx::D3DSharedFence> external\_fence); |
|  | #endif |
|  |  |
|  | // Provides the usage flags supported by the given \|mailbox\|. Returns nullopt |
|  | // if no backing is registered for \`mailbox\`. |
|  | std::optional<SharedImageUsageSet>GetUsageForMailbox(constMailbox& mailbox); |
|  |  |
|  | // Called by SharedImageRepresentation in the destructor. |
|  | voidOnRepresentationDestroyed(constMailbox& mailbox, |
|  | SharedImageRepresentation\* representation); |
|  |  |
|  | voidSetPurgeable(constMailbox& mailbox,bool purgeable); |
|  |  |
|  | bool is\_thread\_safe()const{return!!lock\_;} |
|  |  |
|  | bool display\_context\_on\_another\_thread()const{ |
|  | return display\_context\_on\_another\_thread\_; |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | scoped\_refptr<base::SingleThreadTaskRunner> io\_runner(){return io\_runner\_;} |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_OZONE) |
|  | viz::VulkanContextProvider\* vulkan\_context\_provider(){ |
|  | return vulkan\_context\_provider\_.get(); |
|  | } |
|  | #endif |
|  |  |
|  | boolSupportsScanoutImages(); |
|  | voidQueryMultiplanarTextureSamplingSupport(); |
|  | boolSupportsNV12TextureSampling(); |
|  | boolSupportsP010TextureSampling(); |
|  |  |
|  | // Returns the NativePixmap backing \|mailbox\|. Returns null if the SharedImage |
|  | // doesn't exist or is not backed by a NativePixmap. The caller is not |
|  | // expected to read from or write into the provided NativePixmap because it |
|  | // can be modified by the client at any time. The primary purpose of this |
|  | // method is to facilitate pageflip testing on the viz thread. |
|  | scoped\_refptr<gfx::NativePixmap>GetNativePixmap(const gpu::Mailbox& mailbox); |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | const scoped\_refptr<DXGISharedHandleManager>& dxgi\_shared\_handle\_manager() |
|  | const{ |
|  | return dxgi\_shared\_handle\_manager\_; |
|  | } |
|  | #endif |
|  |  |
|  | private: |
|  | classAutoLock; |
|  |  |
|  | SharedImageBacking\*GetBacking(const gpu::Mailbox& mailbox)const |
|  | EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  |  |
|  | // The lock for protecting \|images\_\|. |
|  | std::optional<base::Lock> lock\_; |
|  |  |
|  | absl::flat\_hash\_map<gpu::Mailbox, std::unique\_ptr<SharedImageBacking>> images\_ |
|  | GUARDED\_BY(lock\_); |
|  |  |
|  | constbool display\_context\_on\_another\_thread\_; |
|  |  |
|  | bool is\_registered\_as\_memory\_dump\_provider\_ =false; |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | scoped\_refptr<DXGISharedHandleManager> dxgi\_shared\_handle\_manager\_; |
|  | scoped\_refptr<base::SingleThreadTaskRunner> io\_runner\_; |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_CHROMEOS) \|\| BUILDFLAG(IS\_FUCHSIA) |
|  | bool supports\_ycbcr\_nv12\_sampling\_ =false; |
|  | bool supports\_ycbcr\_p010\_sampling\_ =false; |
|  | bool is\_texture\_sampling\_queried\_ GUARDED\_BY(lock\_)=false; |
|  | #endif// BUILDFLAG(IS\_CHROMEOS) \|\| BUILDFLAG(IS\_FUCHSIA) |
|  |  |
|  | #if BUILDFLAG(IS\_OZONE) |
|  | bool supports\_overlays\_on\_ozone\_ =false; |
|  | scoped\_refptr<viz::VulkanContextProvider> vulkan\_context\_provider\_; |
|  | #endif// BUILDFLAG(IS\_OZONE) |
|  |  |
|  | THREAD\_CHECKER(thread\_checker\_); |
|  | }; |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_MANAGER\_H\_ |