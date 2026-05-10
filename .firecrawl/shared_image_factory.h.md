[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/ [shared\_image](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image)/shared\_image\_factory.h

blob: de897a764976e86c22dacf0b73bba2ad217b25cd \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image/shared_image_factory.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/shared_image/shared_image_factory.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_FACTORY\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_FACTORY\_H\_ |
|  |  |
|  | #include<memory> |
|  | #include<string> |
|  | #include<vector> |
|  |  |
|  | #include"base/memory/advanced\_memory\_safety\_checks.h" |
|  | #include"base/memory/raw\_ptr.h" |
|  | #include"base/memory/ref\_counted.h" |
|  | #include"base/memory/scoped\_refptr.h" |
|  | #include"base/memory/weak\_ptr.h" |
|  | #include"base/synchronization/lock.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/resources/shared\_image\_format.h" |
|  | #include"gpu/command\_buffer/common/mailbox.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_capabilities.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_info.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_usage.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_manager.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_pool\_service.h" |
|  | #include"gpu/config/gpu\_driver\_bug\_workarounds.h" |
|  | #include"gpu/config/gpu\_preferences.h" |
|  | #include"gpu/gpu\_gles2\_export.h" |
|  | #include"gpu/ipc/common/shared\_image\_pool\_client\_interface.mojom.h" |
|  | #include"gpu/ipc/common/surface\_handle.h" |
|  | #include"third\_party/abseil-cpp/absl/container/flat\_hash\_map.h" |
|  | #include"ui/gfx/buffer\_types.h" |
|  | #include"ui/gfx/gpu\_extra\_info.h" |
|  | #include"ui/gfx/gpu\_memory\_buffer\_handle.h" |
|  | #include"ui/gl/gl\_bindings.h" |
|  |  |
|  | namespace gpu { |
|  | classMemoryTracker; |
|  | classSharedContextState; |
|  | classSharedImageBackingFactory; |
|  | classSharedImageCopyManager; |
|  | structGpuFeatureInfo; |
|  | structGpuPreferences; |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | classAHardwareBufferImageBackingFactory; |
|  | #endif |
|  |  |
|  | classSharedImageFactory; |
|  |  |
|  | // A thread-safe reference holder for SharedImageFactory. This allows |
|  | // CompoundImageBacking to safely access the factory from any thread without |
|  | // risking a use-after-free. |
|  | class GPU\_GLES2\_EXPORT SharedImageFactoryRef |
|  | :publicbase::RefCountedThreadSafe<SharedImageFactoryRef>{ |
|  | public: |
|  | explicitSharedImageFactoryRef(SharedImageFactory\* factory); |
|  |  |
|  | // Called by SharedImageFactory in its destructor to safely invalidate the |
|  | // pointer. |
|  | voidInvalidate(){ |
|  | base::AutoLocklock(lock\_); |
|  | factory\_ =nullptr; |
|  | } |
|  |  |
|  | // Executes the provided callback with the factory if it's still valid. |
|  | // The callback is executed while holding the lock, ensuring the factory |
|  | // is not destroyed during the operation. |
|  | template<typename F> |
|  | voidExecute(F callback){ |
|  | base::AutoLocklock(lock\_); |
|  | if(factory\_){ |
|  | callback(factory\_); |
|  | } |
|  | } |
|  |  |
|  | private: |
|  | friendclassbase::RefCountedThreadSafe<SharedImageFactoryRef>; |
|  | ~SharedImageFactoryRef(); |
|  |  |
|  | base::Lock lock\_; |
|  | raw\_ptr<SharedImageFactory> factory\_ GUARDED\_BY(lock\_); |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT SharedImageFactory{ |
|  | // TODO(crbug.com/497136403): Remove this macro once the bug gets fixed. |
|  | ADVANCED\_MEMORY\_SAFETY\_CHECKS(); |
|  |  |
|  | public: |
|  | // All objects passed are expected to outlive this class. |
|  | SharedImageFactory(constGpuPreferences& gpu\_preferences, |
|  | constGpuDriverBugWorkarounds& workarounds, |
|  | constGpuFeatureInfo& gpu\_feature\_info, |
|  | SharedContextState\* context\_state, |
|  | SharedImageManager\* manager, |
|  | scoped\_refptr<MemoryTracker> memory\_tracker, |
|  | bool is\_for\_display\_compositor); |
|  | ~SharedImageFactory(); |
|  |  |
|  | boolCreateSharedImage( |
|  | constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | SurfaceHandle surface\_handle, |
|  | std::optional<SharedImagePoolId> pool\_id = std::nullopt); |
|  | boolCreateSharedImage(constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | SurfaceHandle surface\_handle, |
|  | gfx::BufferUsage buffer\_usage); |
|  | boolCreateSharedImage(constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | base::span<constuint8\_t> pixel\_data); |
|  | boolCreateSharedImage( |
|  | constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | gfx::GpuMemoryBufferHandle buffer\_handle, |
|  | std::optional<SharedImagePoolId> pool\_id = std::nullopt); |
|  | boolUpdateSharedImage(constMailbox& mailbox, |
|  | std::unique\_ptr<gfx::GpuFence> in\_fence); |
|  | boolDestroySharedImage(constMailbox& mailbox); |
|  | voidSetSharedImagePurgeable(constMailbox& mailbox,bool purgeable); |
|  | boolHasImages()const{return!shared\_images\_.empty();} |
|  | voidDestroyAllSharedImages(bool have\_context); |
|  |  |
|  | #if BUILDFLAG(IS\_FUCHSIA) |
|  | voidRegisterSysmemBufferCollection(zx::eventpair service\_handle, |
|  | zx::channel sysmem\_token, |
|  | const viz::SharedImageFormat& format, |
|  | gfx::BufferUsage usage, |
|  | bool register\_with\_image\_pipe); |
|  | #endif// BUILDFLAG(IS\_FUCHSIA) |
|  |  |
|  | boolRegisterBacking(std::unique\_ptr<SharedImageBacking> backing, |
|  | std::optional<SharedImagePoolId> pool\_id = std::nullopt); |
|  | boolAddSecondaryReference(const gpu::Mailbox& mailbox); |
|  |  |
|  | // Returns the usage for the shared image backing. If no backing is registered |
|  | // for \`mailbox\` this will return 0. This can only get usages for mailboxes |
|  | // registered on this factory. If you need to query all mailboxes use |
|  | // \|SharedImageManager::GetUsageForMailbox\|. |
|  | SharedImageUsageSetGetUsageForMailbox(constMailbox& mailbox); |
|  |  |
|  | boolCopyToGpuMemoryBuffer(constMailbox& mailbox); |
|  |  |
|  | // Creation of native buffer handles is not supported on Android (the |
|  | // only way that a non-null GpuMemoryBufferHandle can be created on |
|  | // Android is by importing an external AHB). |
|  | #if !BUILDFLAG(IS\_ANDROID) |
|  | // Creates a native GpuMemoryBufferHandle for MappableSI. |
|  | gfx::GpuMemoryBufferHandleCreateNativeGpuMemoryBufferHandle( |
|  | const gfx::Size& size, |
|  | viz::SharedImageFormat format, |
|  | gfx::BufferUsage usage); |
|  | #endif |
|  |  |
|  | // Fills \|shared\_memory\| with the contents of the provided |
|  | // \|buffer\_handle\|. Returns whether the operation succeeded. |
|  | boolCopyNativeBufferToSharedMemoryAsync( |
|  | gfx::GpuMemoryBufferHandle buffer\_handle, |
|  | base::UnsafeSharedMemoryRegion shared\_memory); |
|  | #if BUILDFLAG(IS\_WIN) |
|  | boolCopyToGpuMemoryBufferAsync(constMailbox& mailbox, |
|  | base::OnceCallback<void(bool)> callback); |
|  | #endif |
|  |  |
|  | voidSetGpuExtraInfo(const gfx::GpuExtraInfo& gpu\_info); |
|  | boolGetGpuMemoryBufferHandleInfo(constMailbox& mailbox, |
|  | gfx::GpuMemoryBufferHandle& handle, |
|  | gfx::BufferUsage& buffer\_usage); |
|  |  |
|  | boolCreateSharedImagePool( |
|  | constSharedImagePoolId& pool\_id, |
|  | mojo::PendingRemote<mojom::SharedImagePoolClientInterface> client\_remote); |
|  | boolDestroySharedImagePool(constSharedImagePoolId& pool\_id); |
|  |  |
|  | voidRegisterSharedImageBackingFactoryForTesting( |
|  | SharedImageBackingFactory\* factory); |
|  |  |
|  | gpu::SharedImageCapabilitiesMakeCapabilities(); |
|  |  |
|  | boolHasSharedImage(constMailbox& mailbox)const; |
|  |  |
|  | SharedContextState\* shared\_context\_state(){return context\_state\_.get();} |
|  | const scoped\_refptr<SharedImageCopyManager>& copy\_manager(); |
|  |  |
|  | staticboolIsNativeBufferSupported(viz::SharedImageFormat format, |
|  | gfx::BufferUsage usage, |
|  | const gfx::GpuExtraInfo& gpu\_extra\_info); |
|  |  |
|  | base::WeakPtr<SharedImageFactory>GetWeakPtr(); |
|  | scoped\_refptr<SharedImageFactoryRef>GetFactoryRef(); |
|  |  |
|  | private: |
|  | friendclassCompoundImageBacking; |
|  |  |
|  | boolIsSharedBetweenThreads(gpu::SharedImageUsageSet usage); |
|  |  |
|  | SharedImageRepresentationFactoryRef\*GetFactoryRef( |
|  | constMailbox& mailbox)const; |
|  |  |
|  | // Returns the first factory that can create a shared image with the given |
|  | // params. \`stream\` and \`params\` are optional and are used to further |
|  | // filter the factories based on the access stream requirements. This is |
|  | // currently used for dynamic allocation of backings for |
|  | // CompoundImageBacking. |
|  | SharedImageBackingFactory\*GetFactoryByUsage( |
|  | SharedImageUsageSet usage, |
|  | viz::SharedImageFormat format, |
|  | const gfx::Size& size, |
|  | base::span<constuint8\_t> pixel\_data, |
|  | gfx::GpuMemoryBufferType gmb\_type, |
|  | std::optional<SharedImageAccessStream> stream, |
|  | constAccessParams\*params); |
|  | voidLogGetFactoryFailed(gpu::SharedImageUsageSet usage, |
|  | viz::SharedImageFormat format, |
|  | gfx::GpuMemoryBufferType gmb\_type, |
|  | const gfx::Size& size, |
|  | const std::string& debug\_label); |
|  | #if BUILDFLAG(IS\_WIN) |
|  | boolIsD3DSharedImageSupported()const; |
|  | #endif |
|  |  |
|  | raw\_ptr<SharedImageManager> shared\_image\_manager\_; |
|  | const scoped\_refptr<SharedContextState> context\_state\_; |
|  | std::unique\_ptr<MemoryTypeTracker> memory\_type\_tracker\_; |
|  | scoped\_refptr<SharedImageCopyManager> copy\_manager\_; |
|  |  |
|  | // This is used if the factory is created on display compositor to check for |
|  | // sharing between threads. |
|  | constbool is\_for\_display\_compositor\_; |
|  |  |
|  | // This is \|context\_state\_\|'s GrContextType or GrContextType::kNone if there |
|  | // is no shared context. |
|  | constGrContextType gr\_context\_type\_; |
|  |  |
|  | // The set of SharedImages which have been created (and are being kept alive) |
|  | // by this factory. |
|  | absl::flat\_hash\_map<gpu::Mailbox, |
|  | std::unique\_ptr<SharedImageRepresentationFactoryRef>> |
|  | shared\_images\_; |
|  |  |
|  | // Map of all the SharedImagePoolService objects corresponding to its unique |
|  | // pool id. |
|  | absl::flat\_hash\_map<SharedImagePoolId, |
|  | std::unique\_ptr<SharedImagePoolService>> |
|  | shared\_image\_pool\_map\_; |
|  |  |
|  | // Array of all the backing factories to choose from for creating shared |
|  | // images. |
|  | std::vector<std::unique\_ptr<SharedImageBackingFactory>> factories\_; |
|  |  |
|  | gfx::GpuExtraInfo gpu\_extra\_info\_; |
|  | gpu::GpuPreferences gpu\_preferences\_; |
|  | #if BUILDFLAG(IS\_MAC) |
|  | uint32\_t texture\_target\_for\_io\_surfaces\_; |
|  | #endif |
|  | gpu::GpuDriverBugWorkarounds workarounds\_; |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | raw\_ptr<AHardwareBufferImageBackingFactory> ahb\_factory\_ =nullptr; |
|  | #endif |
|  |  |
|  | raw\_ptr<SharedImageBackingFactory> backing\_factory\_for\_testing\_ =nullptr; |
|  |  |
|  | scoped\_refptr<SharedImageFactoryRef> factory\_ref\_; |
|  | base::WeakPtrFactory<SharedImageFactory> weak\_ptr\_factory\_{this}; |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT SharedImageRepresentationFactory{ |
|  | public: |
|  | // All arguments must outlive this object. |
|  | SharedImageRepresentationFactory(SharedImageManager\* manager, |
|  | scoped\_refptr<MemoryTracker> memory\_tracker); |
|  | ~SharedImageRepresentationFactory(); |
|  |  |
|  | // Helpers which call similar classes on SharedImageManager, providing a |
|  | // MemoryTypeTracker. |
|  | // NOTE: This object \*must\* outlive all objects created via the below methods, |
|  | // as the \|memory\_type\_tracker\_\| instance variable that it supplies to them is |
|  | // used in their destruction process. |
|  | std::unique\_ptr<GLTextureImageRepresentation>ProduceGLTexture( |
|  | constMailbox& mailbox); |
|  | std::unique\_ptr<GLTexturePassthroughImageRepresentation> |
|  | ProduceGLTexturePassthrough(constMailbox& mailbox); |
|  | std::unique\_ptr<SkiaImageRepresentation>ProduceSkia( |
|  | constMailbox& mailbox, |
|  | scoped\_refptr<SharedContextState> context\_State); |
|  | std::unique\_ptr<DawnImageRepresentation>ProduceDawn( |
|  | constMailbox& mailbox, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | std::vector<wgpu::TextureFormat> view\_formats, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | std::unique\_ptr<DawnBufferRepresentation>ProduceDawnBuffer( |
|  | constMailbox& mailbox, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | std::unique\_ptr<OverlayImageRepresentation>ProduceOverlay( |
|  | constMailbox& mailbox); |
|  | std::unique\_ptr<MemoryImageRepresentation>ProduceMemory( |
|  | constMailbox& mailbox); |
|  | std::unique\_ptr<RasterImageRepresentation>ProduceRaster( |
|  | constMailbox& mailbox); |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | std::unique\_ptr<LegacyOverlayImageRepresentation>ProduceLegacyOverlay( |
|  | constMailbox& mailbox); |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) && BUILDFLAG(IS\_OZONE) |
|  | std::unique\_ptr<VulkanImageRepresentation>ProduceVulkan( |
|  | constMailbox& mailbox, |
|  | gpu::VulkanDeviceQueue\* vulkan\_device\_queue, |
|  | gpu::VulkanImplementation& vulkan\_impl, |
|  | bool needs\_detiling); |
|  | #endif |
|  |  |
|  | private: |
|  | const raw\_ptr<SharedImageManager> manager\_; |
|  | std::unique\_ptr<MemoryTypeTracker> memory\_type\_tracker\_; |
|  | }; |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_FACTORY\_H\_ |