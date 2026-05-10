[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/ [shared\_image](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image)/shared\_image\_backing.h

blob: ae9eacf56611eca56448413d9751d5948529fb53 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image/shared_image_backing.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/shared_image/shared_image_backing.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_BACKING\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_BACKING\_H\_ |
|  |  |
|  | #include<dawn/webgpu\_cpp.h> |
|  |  |
|  | #include<memory> |
|  | #include<optional> |
|  |  |
|  | #include"base/memory/raw\_ptr.h" |
|  | #include"base/memory/raw\_ptr\_exclusion.h" |
|  | #include"base/memory/scoped\_refptr.h" |
|  | #include"base/memory/stack\_allocated.h" |
|  | #include"base/synchronization/lock.h" |
|  | #include"base/threading/thread\_checker.h" |
|  | #include"base/trace\_event/memory\_allocator\_dump.h" |
|  | #include"base/trace\_event/memory\_allocator\_dump\_guid.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/resources/shared\_image\_format.h" |
|  | #include"gpu/command\_buffer/common/mailbox.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_info.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_pool\_id.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_usage.h" |
|  | #include"gpu/gpu\_gles2\_export.h" |
|  | #include"gpu/vulkan/buildflags.h" |
|  | #include"third\_party/skia/include/core/SkImageInfo.h" |
|  | #include"third\_party/skia/include/core/SkPixmap.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/GrTypes.h" |
|  | #include"ui/gfx/color\_space.h" |
|  | #include"ui/gfx/geometry/rect.h" |
|  | #include"ui/gfx/geometry/size.h" |
|  | #include"ui/gfx/gpu\_memory\_buffer\_handle.h" |
|  | #include"ui/gfx/native\_pixmap.h" |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | #include<d3d11.h> |
|  | #include<wrl/client.h> |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | #include"gpu/vulkan/vulkan\_device\_queue.h" |
|  | #include"gpu/vulkan/vulkan\_image.h" |
|  | #include"gpu/vulkan/vulkan\_implementation.h" |
|  | #endif |
|  |  |
|  | namespacebase{ |
|  | namespace trace\_event { |
|  | classProcessMemoryDump; |
|  | }// namespace trace\_event |
|  | }// namespace base |
|  |  |
|  | namespace gfx { |
|  | class D3DSharedFence; |
|  | classGpuFence; |
|  | }// namespace gfx |
|  |  |
|  | namespace gpu { |
|  | classSharedContextState; |
|  | classSharedImageManager; |
|  | classSharedImageRepresentation; |
|  | classGLTextureImageRepresentation; |
|  | classGLTexturePassthroughImageRepresentation; |
|  | classSkiaGaneshImageRepresentation; |
|  | classSkiaGraphiteImageRepresentation; |
|  | classSkiaImageRepresentation; |
|  | classDawnImageRepresentation; |
|  | classDawnBufferRepresentation; |
|  | classLegacyOverlayImageRepresentation; |
|  | classOverlayImageRepresentation; |
|  | classMemoryImageRepresentation; |
|  | classRasterImageRepresentation; |
|  | classMemoryTracker; |
|  | classVideoImageRepresentation; |
|  | classMemoryTypeTracker; |
|  | classWebNNTensorRepresentation; |
|  |  |
|  | // Forward declaration for SharedImageAccessStream, which is defined in |
|  | // gpu/command\_buffer/common/shared\_image\_usage.h. |
|  | enumclassSharedImageAccessStream; |
|  |  |
|  | // A struct to hold parameters for shared image access. This allows passing |
|  | // context-specific information to backings so they can determine if they |
|  | // can support a given access request. |
|  | structAccessParams{ |
|  | AccessParams(); |
|  | AccessParams(constAccessParams&); |
|  | AccessParams&operator=(constAccessParams&); |
|  | ~AccessParams(); |
|  |  |
|  | scoped\_refptr<SharedContextState> context\_state =nullptr; |
|  | wgpu::Device wgpu\_device =nullptr; |
|  | // Other context types can be added here in the future. |
|  | }; |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | classVulkanImageRepresentation; |
|  | #endif |
|  |  |
|  | // These values are persisted to logs. Entries should not be renumbered and |
|  | // numeric values should never be reused. |
|  | enumclassSharedImageBackingType{ |
|  | kTest =0, |
|  | kExternalVkImage =1, |
|  | kD3D =2, |
|  | kEGLImage =3, |
|  | kAHardwareBuffer =4, |
|  | kAngleVulkan =5, |
|  | // kGLImage = 6, // no longer used after GLImage removal |
|  | kGLTexture =7, |
|  | kOzone =8, |
|  | kRawDraw =9, |
|  | kSharedMemory =10, |
|  | kVideo =11, |
|  | kWrappedSkImage =12, |
|  | kCompound =13, |
|  | kDCOMPSurfaceProxy =14, |
|  | kIOSurface =15, |
|  | kDCompSurface =16, |
|  | kDXGISwapChain =17, |
|  | kWrappedGraphiteTexture =18, |
|  | kDawn =19, |
|  | kMaxValue = kDawn |
|  | }; |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | usingVideoDevice=Microsoft::WRL::ComPtr<ID3D11Device>; |
|  | #else |
|  | // This parameter is only used on Windows so null is expected. |
|  | usingVideoDevice=void\*; |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | // Represents the actual storage (GL texture, VkImage, GMB) for a SharedImage. |
|  | // Should not be accessed directly, instead is accessed through a |
|  | // SharedImageRepresentation. |
|  | class GPU\_GLES2\_EXPORT SharedImageBacking{ |
|  | public: |
|  | SharedImageBacking( |
|  | constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | size\_t estimated\_size, |
|  | bool is\_thread\_safe, |
|  | std::optional<gfx::BufferUsage> buffer\_usage = std::nullopt); |
|  |  |
|  | virtual~SharedImageBacking(); |
|  |  |
|  | viz::SharedImageFormat format()const{return format\_;} |
|  | const gfx::Size& size()const{return size\_;} |
|  | const gfx::ColorSpace& color\_space()const{return color\_space\_;} |
|  | GrSurfaceOrigin surface\_origin()const{return surface\_origin\_;} |
|  | SkAlphaType alpha\_type()const{return alpha\_type\_;} |
|  | SharedImageUsageSet usage()const{return usage\_;} |
|  | constMailbox& mailbox()const{return mailbox\_;} |
|  | bool is\_thread\_safe()const{return!!lock\_;} |
|  | bool is\_ref\_counted()const{return is\_ref\_counted\_;} |
|  | std::optional<gfx::BufferUsage> buffer\_usage()const{return buffer\_usage\_;} |
|  | const std::string& debug\_label()const{return debug\_label\_;} |
|  |  |
|  | virtualvoidOnContextLost(); |
|  |  |
|  | // Creates SkImageInfo matching backing size, format, alpha and color space |
|  | // for the specified \`plane\_index\`. |
|  | SkImageInfoAsSkImageInfo(size\_t plane\_index =0)const; |
|  |  |
|  | // Disables reference counting for backing. No references should be added, |
|  | // either before or after this is called. |
|  | voidSetNotRefCounted(); |
|  |  |
|  | // Concrete functions to manage a ref count. |
|  | voidAddRef(SharedImageRepresentation\* representation); |
|  | voidReleaseRef(SharedImageRepresentation\* representation); |
|  | boolHasAnyRefs()const; |
|  |  |
|  | // Returns the memory tracker this backing is registering memory with. |
|  | constMemoryTracker\*GetMemoryTracker()const; |
|  |  |
|  | // Sets the SharedImagePoolId on the backing. |
|  | voidSetSharedImagePoolId(SharedImagePoolId pool\_id); |
|  | SharedImagePoolId pool\_id()const{return pool\_id\_.value();} |
|  |  |
|  | // Returns string corresponding to GetType() for logging purposes. |
|  | constchar\*GetName()const; |
|  |  |
|  | virtualSharedImageBackingTypeGetType()const=0; |
|  |  |
|  | // Returns the initialized / cleared region of the SharedImage. |
|  | virtual gfx::RectClearedRect()const=0; |
|  |  |
|  | // Marks the provided rect as cleared. |
|  | virtualvoidSetClearedRect(const gfx::Rect& cleared\_rect)=0; |
|  |  |
|  | // Indicate that the image is purgeable. When an image is purgeable, its |
|  | // contents may be discarded at any time. Before the image can be used again, |
|  | // it must be set to be not-purgeable. This is intended to be lighter-weight |
|  | // than allocating and freeing the image. See investigation in |
|  | // https://crbug.com/1347282. |
|  | virtualvoidSetPurgeable(bool purgeable){} |
|  | virtualboolIsPurgeable()const; |
|  |  |
|  | virtualvoidUpdate(std::unique\_ptr<gfx::GpuFence> in\_fence); |
|  |  |
|  | // Uploads pixels from memory into GPU texture. \`pixmaps\` should have one |
|  | // pixmap per plane. Backings must implement this if they support |
|  | // \`SHARED\_IMAGE\_USAGE\_CPU\_UPLOAD\`. |
|  | virtualboolUploadFromMemory(const std::vector<SkPixmap>& pixmaps); |
|  |  |
|  | // Reads back pixels from GPU texture into memory. \`pixmaps\` should have one |
|  | // pixmap per plane. |
|  | virtualboolReadbackToMemory(const std::vector<SkPixmap>& pixmaps); |
|  |  |
|  | // Performs asynchronous readback of pixels from GPU texture into memory. |
|  | // \`pixmaps\` should have one pixmap per plane. |
|  | virtualvoidReadbackToMemoryAsync(const std::vector<SkPixmap>& pixmaps, |
|  | base::OnceCallback<void(bool)> callback); |
|  |  |
|  | // Copy from the backing's GPU texture to its GpuMemoryBuffer if present. |
|  | // Returns whether the copy was successful. The copy, if successful, is |
|  | // complete when this returns. This is needed on Windows where the renderer |
|  | // process can only create shared memory GMBs and an explicit copy is needed. |
|  | virtualboolCopyToGpuMemoryBuffer(); |
|  |  |
|  | // Copy from the backing's GPU texture to its GpuMemoryBuffer if present. |
|  | // Runs \`callback\` with copy success status. The copy, if successful, is |
|  | // complete when the callback runs. Necessary on platforms like Windows where |
|  | // we use shared memory GMBs for readback from D3D texture shared images. |
|  | // Returns true on success. |
|  | virtualvoidCopyToGpuMemoryBufferAsync( |
|  | base::OnceCallback<void(bool)> callback); |
|  |  |
|  | virtualvoidMarkForDestruction(){} |
|  |  |
|  | // Called when secondary reference is added to the SharedImage. Used by |
|  | // CompoundImageBacking to make sure it can create necessary backings after |
|  | // original ref (and potentially SharedImageFactory) is gone. |
|  | // TODO(vasilyt): We need a better way to make it work for |
|  | // multithreading/multigpu support |
|  | virtualvoidOnAddSecondaryReference(){} |
|  |  |
|  | // Produces a MemoryAllocatorDump with \`dump\_name\` and creates a shared |
|  | // ownership edge to \`client\_guid\`. Subclasses can extend this function to |
|  | // add additional ownership edges linked to \`client\_guid\` but they must call |
|  | // SharedImageBacking::OnMemoryDump() first (or do something equivalent) to |
|  | // create a MemoryAllocatorDump and ownership edge. |
|  | virtualbase::trace\_event::MemoryAllocatorDump\*OnMemoryDump( |
|  | const std::string& dump\_name, |
|  | base::trace\_event::MemoryAllocatorDumpGuid client\_guid, |
|  | base::trace\_event::ProcessMemoryDump\* pmd, |
|  | uint64\_t client\_tracing\_id); |
|  |  |
|  | // Gets the estimated size of the backing. This is the value recorded for peak |
|  | // GPU memory tracking. |
|  | size\_tGetEstimatedSize()const LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // Reports the estimated size of the backing for the purpose of memory-infra |
|  | // dumps. By default this is the same value reported by GetEstimatedSize(). |
|  | // Backings that must query for an accurate size can override this to provide |
|  | // a more accurate estimated size for memory dumps. |
|  | virtualsize\_tGetEstimatedSizeForMemoryDump()const; |
|  |  |
|  | // Returns the NativePixmap backing the SharedImageBacking. Returns null if |
|  | // the SharedImage is not backed by a NativePixmap. |
|  | virtual scoped\_refptr<gfx::NativePixmap>GetNativePixmap(); |
|  |  |
|  | // Returns the GpuMemoryBufferHandle if present. |
|  | virtual gfx::GpuMemoryBufferHandleGetGpuMemoryBufferHandle(); |
|  |  |
|  | // True for images in Ash that were imported from Exo clients. |
|  | virtualboolIsImportedFromExo(); |
|  |  |
|  | // Helper to determine if the entire SharedImage is cleared. |
|  | boolIsCleared()const{returnClearedRect()== gfx::Rect(size());} |
|  |  |
|  | // Marks the entire image as cleared. |
|  | voidSetCleared(){SetClearedRect(gfx::Rect(size()));} |
|  |  |
|  | // New virtual method to check for access support based on stream and context. |
|  | // Backings can override this to implement context-aware selection logic. |
|  | // The default implementation returns true for backward compatibility. |
|  | virtualboolSupportsAccess(SharedImageAccessStream stream, |
|  | constAccessParams&params)const; |
|  |  |
|  | protected: |
|  | // Used by SharedImageManager. |
|  | friendclassSharedImageManager; |
|  | friendclassCompoundImageBacking; |
|  |  |
|  | virtual std::unique\_ptr<GLTextureImageRepresentation>ProduceGLTexture( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker); |
|  | virtual std::unique\_ptr<GLTexturePassthroughImageRepresentation> |
|  | ProduceGLTexturePassthrough(SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker); |
|  | std::unique\_ptr<SkiaImageRepresentation>ProduceSkia( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | // Returns a SkiaGaneshImageRepresentation created using the Skia Ganesh |
|  | // backend. |
|  | virtual std::unique\_ptr<SkiaGaneshImageRepresentation>ProduceSkiaGanesh( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | // Returns a SkiaGraphiteImageRepresentation created using the Skia Graphite |
|  | // backend. |
|  | virtual std::unique\_ptr<SkiaGraphiteImageRepresentation>ProduceSkiaGraphite( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | virtual std::unique\_ptr<DawnImageRepresentation>ProduceDawn( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | std::vector<wgpu::TextureFormat> view\_formats, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | virtual std::unique\_ptr<DawnBufferRepresentation>ProduceDawnBuffer( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | scoped\_refptr<SharedContextState> context\_state); |
|  | virtual std::unique\_ptr<WebNNTensorRepresentation>ProduceWebNNTensor( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker); |
|  | virtual std::unique\_ptr<OverlayImageRepresentation>ProduceOverlay( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker); |
|  | virtual std::unique\_ptr<MemoryImageRepresentation>ProduceMemory( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker); |
|  | virtual std::unique\_ptr<RasterImageRepresentation>ProduceRaster( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker); |
|  | // Take void\* device for resource generated from different devices. E.g video |
|  | // decoder starts using its own device on a separate thread. |
|  | virtual std::unique\_ptr<VideoImageRepresentation>ProduceVideo( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker, |
|  | VideoDevice device); |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | virtual std::unique\_ptr<VulkanImageRepresentation>ProduceVulkan( |
|  | SharedImageManager\* manager, |
|  | MemoryTypeTracker\* tracker, |
|  | gpu::VulkanDeviceQueue\* vulkan\_device\_queue, |
|  | gpu::VulkanImplementation& vulkan\_impl, |
|  | bool needs\_detiling); |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | virtual std::unique\_ptr<LegacyOverlayImageRepresentation> |
|  | ProduceLegacyOverlay(SharedImageManager\* manager,MemoryTypeTracker\* tracker); |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | virtualvoidUpdateExternalFence( |
|  | scoped\_refptr<gfx::D3DSharedFence> external\_fence); |
|  | #endif |
|  |  |
|  | // Updates the estimated size if memory usage changes after creation. |
|  | voidUpdateEstimatedSize(size\_t estimated\_size\_bytes) |
|  | EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  |  |
|  | // Used by subclasses during destruction. |
|  | bool have\_context()const EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  |  |
|  | voidAssertLockAcquired()const{ |
|  | if(lock\_){ |
|  | lock\_->AssertAcquired(); |
|  | } |
|  | } |
|  |  |
|  | // Helper class used by subclasses to acquire \|lock\_\| if it exists. |
|  | class SCOPED\_LOCKABLE GPU\_GLES2\_EXPORT AutoLock{ |
|  | STACK\_ALLOCATED(); |
|  |  |
|  | public: |
|  | explicitAutoLock(constSharedImageBacking\* shared\_image\_backing) |
|  | EXCLUSIVE\_LOCK\_FUNCTION(shared\_image\_backing->lock\_); |
|  | ~AutoLock() UNLOCK\_FUNCTION(); |
|  |  |
|  | AutoLock(constAutoLock&)=delete; |
|  | AutoLock&operator=(constAutoLock&)=delete; |
|  |  |
|  | staticbase::Lock\*InitializeLock( |
|  | constSharedImageBacking\* shared\_image\_backing); |
|  |  |
|  | private: |
|  | base::AutoLockMaybe auto\_lock\_; |
|  | }; |
|  |  |
|  | // Protects non-const members here and in derived classes. Protected access |
|  | // to allow GUARDED\_BY macros in derived classes. Should not be used |
|  | // directly. Use AutoLock instead. |
|  | mutable std::optional<base::Lock> lock\_; |
|  |  |
|  | private: |
|  | constMailbox mailbox\_; |
|  | const viz::SharedImageFormat format\_; |
|  | const gfx::Size size\_; |
|  | const gfx::ColorSpace color\_space\_; |
|  | constGrSurfaceOrigin surface\_origin\_; |
|  | constSkAlphaType alpha\_type\_; |
|  | constSharedImageUsageSet usage\_; |
|  | const std::string debug\_label\_; |
|  | size\_t estimated\_size\_ GUARDED\_BY(lock\_); |
|  |  |
|  | // Note that this will be eventually removed and merged into SharedImageUsage. |
|  | const std::optional<gfx::BufferUsage> buffer\_usage\_; |
|  |  |
|  | // An optional SharedImagePoolId if the backing was created via a client side |
|  | // SharedImagePool. It will be null for backings which are not created via a |
|  | // SharedImagePool. This pool\_id\_ will be set by SharedImageFactory while |
|  | // registering the backing. |
|  | std::optional<SharedImagePoolId> pool\_id\_; |
|  |  |
|  | bool is\_ref\_counted\_ =true; |
|  |  |
|  | // Bound to the thread on which the backing is created. The \|factory\_\| |
|  | // can only be used from this thread. |
|  | THREAD\_CHECKER(factory\_thread\_checker\_); |
|  |  |
|  | bool have\_context\_ GUARDED\_BY(lock\_)=true; |
|  |  |
|  | // A vector of SharedImageRepresentations which hold references to this |
|  | // backing. The first reference is considered the owner, and the vector is |
|  | // ordered by the order in which references were taken. |
|  | // RAW\_PTR\_EXCLUSION: Performance reasons (based on analysis of MotionMark). |
|  | RAW\_PTR\_EXCLUSION std::vector<SharedImageRepresentation\*> refs\_ |
|  | GUARDED\_BY(lock\_); |
|  | }; |
|  |  |
|  | // Helper implementation of SharedImageBacking which tracks a simple |
|  | // rectangular clear region. Classes which do not need more complex |
|  | // implementations of SetClearedRect and ClearedRect can inherit from this. |
|  | class GPU\_GLES2\_EXPORT ClearTrackingSharedImageBacking |
|  | :publicSharedImageBacking{ |
|  | public: |
|  | ClearTrackingSharedImageBacking( |
|  | constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | size\_t estimated\_size, |
|  | bool is\_thread\_safe, |
|  | std::optional<gfx::BufferUsage> buffer\_usage = std::nullopt); |
|  |  |
|  | gfx::RectClearedRect()constoverride; |
|  | voidSetClearedRect(const gfx::Rect& cleared\_rect)override; |
|  |  |
|  | protected: |
|  | gfx::RectClearedRectInternal()const EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  | voidSetClearedRectInternal(const gfx::Rect& cleared\_rect) |
|  | EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  | voidSetClearedInternal() EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  | boolIsClearedInternal()const EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  |  |
|  | private: |
|  | gfx::Rect cleared\_rect\_ GUARDED\_BY(lock\_); |
|  | }; |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_BACKING\_H\_ |