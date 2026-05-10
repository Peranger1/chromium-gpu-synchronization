[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/ [shared\_image](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image)/shared\_image\_representation.h

blob: ac4713affe8ffe158cbd84abebdfaba19f9c024c \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image/shared_image_representation.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/shared_image/shared_image_representation.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_REPRESENTATION\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_REPRESENTATION\_H\_ |
|  |  |
|  | #include<dawn/dawn\_proc\_table.h> |
|  | #include<dawn/webgpu\_cpp.h> |
|  |  |
|  | #include<memory> |
|  |  |
|  | #include"base/functional/callback.h" |
|  | #include"base/memory/raw\_ptr.h" |
|  | #include"base/memory/raw\_ptr\_exclusion.h" |
|  | #include"base/memory/ref\_counted.h" |
|  | #include"base/memory/scoped\_refptr.h" |
|  | #include"base/types/pass\_key.h" |
|  | #include"build/build\_config.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_usage.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_backing.h" |
|  | #include"gpu/gpu\_gles2\_export.h" |
|  | #include"gpu/vulkan/buildflags.h" |
|  | #include"skia/buildflags.h" |
|  | #include"third\_party/skia/include/core/SkImage.h" |
|  | #include"third\_party/skia/include/core/SkSurface.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/GrDirectContext.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/SkImageGanesh.h" |
|  | #include"third\_party/skia/include/gpu/graphite/BackendTexture.h" |
|  | #include"third\_party/skia/include/private/chromium/GrPromiseImageTexture.h" |
|  | #include"ui/gfx/color\_space.h" |
|  | #include"ui/gfx/geometry/rect.h" |
|  | #include"ui/gfx/geometry/size.h" |
|  | #include"ui/gfx/gpu\_fence.h" |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | #include<vulkan/vulkan\_core.h> |
|  |  |
|  | namespace gpu { |
|  | classVulkanDeviceQueue; |
|  | classVulkanImage; |
|  | classVulkanImplementation; |
|  | }// namespace gpu |
|  | #endif// BUILDFLAG(ENABLE\_VULKAN) |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | #include<d3d11.h> |
|  | #include<d3d12.h> |
|  | #include<wrl/client.h> |
|  |  |
|  | #include"ui/gl/dc\_layer\_overlay\_image.h" |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | #include"ui/gfx/mac/io\_surface.h" |
|  | #include"ui/gfx/mac/mtl\_shared\_event\_fence.h" |
|  | #endif// BUILDFLAG(IS\_APPLE) |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | #include"base/android/scoped\_hardware\_buffer\_fence\_sync.h" |
|  |  |
|  | extern"C"typedefstructAHardwareBufferAHardwareBuffer; |
|  | #endif// BUILDFLAG(IS\_ANDROID) |
|  |  |
|  | typedefunsignedintGLenum; |
|  | namespace skgpu { |
|  | classMutableTextureState; |
|  | } |
|  |  |
|  | namespace cc { |
|  | classPaintOpBuffer; |
|  | }// namespace cc |
|  |  |
|  | namespace gfx { |
|  | classNativePixmap; |
|  | }// namespace gfx |
|  |  |
|  | namespace gpu { |
|  | classSharedImageManager; |
|  | classTextureBase; |
|  |  |
|  | namespace gles2 { |
|  | classTexture; |
|  | classTexturePassthrough; |
|  | }// namespace gles2 |
|  |  |
|  | enumclassRepresentationAccessMode{ |
|  | kNone, |
|  | kRead, |
|  | kWrite, |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SharedImageRepresentation |
|  |  |
|  | // A representation of a SharedImageBacking for use with a specific use case / |
|  | // api. |
|  | class GPU\_GLES2\_EXPORT SharedImageRepresentation{ |
|  | public: |
|  | usingAccessMode=RepresentationAccessMode; |
|  |  |
|  | // Used by derived classes. |
|  | enumclassAllowUnclearedAccess{ kYes, kNo }; |
|  |  |
|  | SharedImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker); |
|  | virtual~SharedImageRepresentation(); |
|  |  |
|  | viz::SharedImageFormat format()const{return backing\_->format();} |
|  | const gfx::Size& size()const{return backing\_->size();} |
|  | const gfx::ColorSpace& color\_space()const{return backing\_->color\_space();} |
|  | GrSurfaceOrigin surface\_origin()const{return backing\_->surface\_origin();} |
|  | SkAlphaType alpha\_type()const{return backing\_->alpha\_type();} |
|  | SharedImageUsageSet usage()const{return backing\_->usage();} |
|  | const gpu::Mailbox& mailbox()const{return backing\_->mailbox();} |
|  | const std::string& debug\_label()const{return backing\_->debug\_label();} |
|  | constchar\* backing\_name()const{return backing\_->GetName();} |
|  | MemoryTypeTracker\* tracker(){return tracker\_;} |
|  | boolIsCleared()const; |
|  | voidSetCleared(); |
|  | virtual gfx::RectClearedRect()const; |
|  | virtualvoidSetClearedRect(const gfx::Rect& cleared\_rect); |
|  |  |
|  | // Indicates that the underlying graphics context has been lost, and the |
|  | // backing should be treated as destroyed. |
|  | voidOnContextLost(){ |
|  | has\_context\_ =false; |
|  | backing\_->OnContextLost(); |
|  | } |
|  |  |
|  | // Returns the number of image planes expected based on the backing format. |
|  | size\_tNumPlanesExpected()const; |
|  |  |
|  | protected: |
|  | SharedImageManager\* manager()const{return manager\_;} |
|  | SharedImageBacking\* backing()const{return backing\_;} |
|  | bool has\_context()const{return has\_context\_;} |
|  |  |
|  | // Helper class for derived classes' Scoped\*Access objects. Has tracking to |
|  | // ensure a Scoped\*Access does not outlive the representation it's associated |
|  | // with. |
|  | template<typenameRepresentationClass> |
|  | classScopedAccessBase{ |
|  | public: |
|  | ScopedAccessBase(RepresentationClass\* representation, |
|  | AccessMode access\_mode) |
|  | : representation\_(representation){ |
|  | CHECK\_EQ(representation\_->access\_mode\_,AccessMode::kNone); |
|  | representation\_->access\_mode\_ = access\_mode; |
|  | } |
|  |  |
|  | ScopedAccessBase(constScopedAccessBase&)=delete; |
|  | ScopedAccessBase&operator=(constScopedAccessBase&)=delete; |
|  |  |
|  | ~ScopedAccessBase(){ |
|  | CHECK\_NE(representation\_->access\_mode\_,AccessMode::kNone); |
|  | representation\_->access\_mode\_ =AccessMode::kNone; |
|  | } |
|  |  |
|  | RepresentationClass\* representation(){return representation\_;} |
|  | constRepresentationClass\* representation()const{ |
|  | return representation\_; |
|  | } |
|  |  |
|  | private: |
|  | // RAW\_PTR\_EXCLUSION: Performance reasons (based on analysis of MotionMark). |
|  | RAW\_PTR\_EXCLUSION RepresentationClass\*const representation\_ =nullptr; |
|  | }; |
|  |  |
|  | private: |
|  | // RAW\_PTR\_EXCLUSION: Performance reasons (based on analysis of MotionMark). |
|  | RAW\_PTR\_EXCLUSION SharedImageManager\*const manager\_ =nullptr; |
|  | RAW\_PTR\_EXCLUSION SharedImageBacking\* backing\_ =nullptr; |
|  | RAW\_PTR\_EXCLUSION MemoryTypeTracker\*const tracker\_ =nullptr; |
|  | bool has\_context\_ =true; |
|  | AccessMode access\_mode\_ =AccessMode::kNone; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SharedImageRepresentationFactoryRef |
|  | classSharedImageRepresentationFactoryRef:publicSharedImageRepresentation{ |
|  | public: |
|  | SharedImageRepresentationFactoryRef(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker, |
|  | bool is\_primary); |
|  |  |
|  | ~SharedImageRepresentationFactoryRef()override; |
|  |  |
|  | constMailbox& mailbox()const{return backing()->mailbox();} |
|  | boolCopyToGpuMemoryBuffer(){return backing()->CopyToGpuMemoryBuffer();} |
|  | voidCopyToGpuMemoryBufferAsync(base::OnceCallback<void(bool)> callback){ |
|  | backing()->CopyToGpuMemoryBufferAsync(std::move(callback)); |
|  | } |
|  | voidGetGpuMemoryBufferHandleInfo(gfx::GpuMemoryBufferHandle& handle, |
|  | gfx::BufferUsage& buffer\_usage){ |
|  | handle = backing()->GetGpuMemoryBufferHandle(); |
|  | buffer\_usage = backing()->buffer\_usage().value(); |
|  | } |
|  | voidSetSharedImagePoolId(SharedImagePoolId pool\_id){ |
|  | backing()->SetSharedImagePoolId(std::move(pool\_id)); |
|  | } |
|  |  |
|  | private: |
|  | constbool is\_primary\_; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // GLTextureImageRepresentationBase |
|  |  |
|  | class GPU\_GLES2\_EXPORT GLTextureImageRepresentationBase |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | staticconstexprGLenum kReadAccessMode =0x8AF6; |
|  |  |
|  | classScopedAccess |
|  | :publicScopedAccessBase<GLTextureImageRepresentationBase>{ |
|  | public: |
|  | ScopedAccess(base::PassKey<GLTextureImageRepresentationBase> pass\_key, |
|  | GLTextureImageRepresentationBase\* representation, |
|  | AccessMode access\_mode) |
|  | :ScopedAccessBase(representation, access\_mode){} |
|  | ~ScopedAccess(){ |
|  | representation()->UpdateClearedStateOnEndAccess(); |
|  | representation()->EndAccess(); |
|  | } |
|  | }; |
|  |  |
|  | GLTextureImageRepresentationBase(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess( |
|  | GLenum mode, |
|  | AllowUnclearedAccess allow\_uncleared); |
|  |  |
|  | // Gets the texture associated with the \`plane\_index\` for SharedImageFormat. |
|  | virtual gpu::TextureBase\*GetTextureBase(size\_t plane\_index)=0; |
|  | // Calls GetTextureBase with \`plane\_index\` = 0 for single planar formats eg. |
|  | // RGB. |
|  | gpu::TextureBase\*GetTextureBase(); |
|  |  |
|  | protected: |
|  | friendclassSkiaGLImageRepresentation; |
|  | friendclassDawnEGLImageRepresentation; |
|  | friendclassDawnGLTextureRepresentation; |
|  | friendclassGLTextureGLCommonRepresentation; |
|  |  |
|  | // Can be overridden to handle clear state tracking when GL access begins or |
|  | // ends. |
|  | virtualvoidUpdateClearedStateOnBeginAccess(){} |
|  | virtualvoidUpdateClearedStateOnEndAccess(){} |
|  |  |
|  | virtualboolBeginAccess(GLenum mode)=0; |
|  | virtualvoidEndAccess()=0; |
|  |  |
|  | virtualboolSupportsMultipleConcurrentReadAccess(); |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // GLTextureImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT GLTextureImageRepresentation |
|  | :publicGLTextureImageRepresentationBase{ |
|  | public: |
|  | GLTextureImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :GLTextureImageRepresentationBase(manager, backing, tracker){} |
|  |  |
|  | // Gets the texture associated with the \`plane\_index\` for SharedImageFormat. |
|  | virtual gles2::Texture\*GetTexture(size\_t plane\_index)=0; |
|  | // Calls GetTexture with \`plane\_index\` = 0 for single planar formats eg. RGB. |
|  | gles2::Texture\*GetTexture(); |
|  |  |
|  | gpu::TextureBase\*GetTextureBase(size\_t plane\_index)override; |
|  |  |
|  | protected: |
|  | friendclassWrappedGLTextureCompoundImageRepresentation; |
|  |  |
|  | voidUpdateClearedStateOnBeginAccess()override; |
|  | voidUpdateClearedStateOnEndAccess()override; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // GLTexturePassthroughImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT GLTexturePassthroughImageRepresentation |
|  | :publicGLTextureImageRepresentationBase{ |
|  | public: |
|  | GLTexturePassthroughImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :GLTextureImageRepresentationBase(manager, backing, tracker){} |
|  |  |
|  | // Gets the passthrough texture associated with the \`plane\_index\` for |
|  | // SharedImageFormat. |
|  | virtualconst scoped\_refptr<gles2::TexturePassthrough>&GetTexturePassthrough( |
|  | size\_t plane\_index)=0; |
|  | // Calls GetTexturePassthrough with \`plane\_index\` = 0 for single planar |
|  | // formats eg. RGB. |
|  | const scoped\_refptr<gles2::TexturePassthrough>&GetTexturePassthrough(); |
|  |  |
|  | gpu::TextureBase\*GetTextureBase(size\_t plane\_index)override; |
|  |  |
|  | // Returns true if access must be suspended in between GL decoder tasks due to |
|  | // DXGI keyed mutex. Only implemented for D3D GL representation. |
|  | virtualboolNeedsSuspendAccessForDXGIKeyedMutex()const; |
|  |  |
|  | private: |
|  | friendclassWrappedGLTexturePassthroughCompoundImageRepresentation; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SkiaImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT SkiaImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | // Object that holds skgpu::graphite::BackendTexture. |
|  | class GPU\_GLES2\_EXPORT GraphiteTextureHolder |
|  | :publicbase::RefCountedThreadSafe<GraphiteTextureHolder>{ |
|  | public: |
|  | explicitGraphiteTextureHolder(skgpu::graphite::BackendTexture texture); |
|  |  |
|  | const skgpu::graphite::BackendTexture& texture(){return texture\_;} |
|  |  |
|  | protected: |
|  | friendclassbase::RefCountedThreadSafe<GraphiteTextureHolder>; |
|  | virtual~GraphiteTextureHolder(); |
|  |  |
|  | skgpu::graphite::BackendTexture texture\_; |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedWriteAccess |
|  | :publicScopedAccessBase<SkiaImageRepresentation>{ |
|  | public: |
|  | virtual~ScopedWriteAccess(); |
|  |  |
|  | // NOTE: All references to the returned SkSurface(s) must be destroyed |
|  | // before ScopedWriteAccess is destroyed. |
|  | bool has\_surfaces()const{return!surfaces\_.empty();} |
|  | SkSurface\* surface()const{ |
|  | // Writes do not support external sampler. |
|  | CHECK(representation()->format().is\_single\_plane()); |
|  | return surface(0); |
|  | } |
|  | SkSurface\* surface(size\_t plane\_index)const{ |
|  | return surfaces\_\[plane\_index\].get(); |
|  | } |
|  |  |
|  | GrPromiseImageTexture\* promise\_image\_texture(size\_t plane\_index)const{ |
|  | return promise\_image\_textures\_\[plane\_index\].get(); |
|  | } |
|  |  |
|  | skgpu::graphite::BackendTexture graphite\_texture(size\_t plane\_index)const{ |
|  | return graphite\_texture\_holder(plane\_index)->texture(); |
|  | } |
|  |  |
|  | const scoped\_refptr<GraphiteTextureHolder>& graphite\_texture\_holder( |
|  | size\_t plane\_index)const{ |
|  | return graphite\_texture\_holders\_\[plane\_index\]; |
|  | } |
|  |  |
|  | // Return the representations's implementation. |
|  | boolNeedGraphiteContextSubmit(); |
|  |  |
|  | // NOTE: Implemented only for Ganesh. |
|  | // Checks if there's a need to apply skgpu::MutableTextureState. |
|  | virtualboolHasBackendSurfaceEndState()=0; |
|  | // NOTE: Implemented only for Ganesh. |
|  | // Applies the skgpu::MutableTextureState for Vulkan layout and external |
|  | // queue transitions needed for Vulkan/GL interop. |
|  | virtualvoidApplyBackendSurfaceEndState()=0; |
|  |  |
|  | protected: |
|  | ScopedWriteAccess(SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<SkSurface>> surfaces); |
|  | ScopedWriteAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures); |
|  | ScopedWriteAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures); |
|  |  |
|  | // A vector of surfaces, promise textures and graphite backend textures |
|  | // corresponding to the number of planes in SharedImageFormat. |
|  | std::vector<sk\_sp<SkSurface>> surfaces\_; |
|  | // NOTE: Used only for Ganesh. |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures\_; |
|  | // NOTE: Used only for Graphite. |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_texture\_holders\_; |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedReadAccess |
|  | :publicScopedAccessBase<SkiaImageRepresentation>{ |
|  | public: |
|  | virtual~ScopedReadAccess(); |
|  |  |
|  | GrPromiseImageTexture\* promise\_image\_texture()const{ |
|  | CHECK\_EQ(representation()->NumPlanesExpected(),1u); |
|  | return promise\_image\_texture(0); |
|  | } |
|  | GrPromiseImageTexture\* promise\_image\_texture(size\_t plane\_index)const{ |
|  | return promise\_image\_textures\_\[plane\_index\].get(); |
|  | } |
|  |  |
|  | skgpu::graphite::BackendTexture graphite\_texture()const{ |
|  | CHECK\_EQ(representation()->NumPlanesExpected(),1u); |
|  | return graphite\_texture(0); |
|  | } |
|  | skgpu::graphite::BackendTexture graphite\_texture(size\_t plane\_index)const{ |
|  | return graphite\_texture\_holder(plane\_index)->texture(); |
|  | } |
|  |  |
|  | const scoped\_refptr<GraphiteTextureHolder>& graphite\_texture\_holder( |
|  | size\_t plane\_index)const{ |
|  | return graphite\_texture\_holders\_\[plane\_index\]; |
|  | } |
|  |  |
|  | // Return the representations's implementation. |
|  | boolNeedGraphiteContextSubmit(); |
|  |  |
|  | // Creates an SkImage from BackendTexture for single planar formats or if |
|  | // format prefers external sampler. Creates an SkImage from |
|  | // YUVABackendTexture for multiplanar formats. |
|  | virtual sk\_sp<SkImage>CreateSkImage( |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc =nullptr, |
|  | SkImages::ReleaseContext release\_context =nullptr)=0; |
|  | // Creates an SkImage for the given \`plane\_index\` for |
|  | // multiplanar formats. |
|  | virtual sk\_sp<SkImage>CreateSkImageForPlane( |
|  | size\_t plane\_index, |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc =nullptr, |
|  | SkImages::ReleaseContext release\_context =nullptr)=0; |
|  |  |
|  | // NOTE: Implemented only for Ganesh. |
|  | // Checks if there's a need to apply skgpu::MutableTextureState. |
|  | virtualboolHasBackendSurfaceEndState()=0; |
|  | // Applies the skgpu::MutableTextureState for Vulkan layout and external |
|  | // queue transitions needed for Vulkan/GL interop. |
|  | virtualvoidApplyBackendSurfaceEndState()=0; |
|  |  |
|  | protected: |
|  | ScopedReadAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures); |
|  | ScopedReadAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures); |
|  |  |
|  | // A vector of promise textures and graphite backend textures corresponding |
|  | // to the number of planes in SharedImageFormat. NOTE: Used only for Ganesh. |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures\_; |
|  | // NOTE: Used only for Graphite. |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_texture\_holders\_; |
|  | }; |
|  |  |
|  | SkiaImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker); |
|  | ~SkiaImageRepresentation()override; |
|  |  |
|  | // Note: See BeginWriteAccess below for a description of the semaphore |
|  | // parameters. |
|  | virtual std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const gfx::Rect& update\_rect, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)=0; |
|  | virtual std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)=0; |
|  | virtual std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)=0; |
|  |  |
|  | // Note: See BeginReadAccess below for a description of the semaphore |
|  | // parameters. |
|  | virtual std::unique\_ptr<ScopedReadAccess>BeginScopedReadAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores)=0; |
|  |  |
|  | // Return whether we need to submit graphite's commands before EndAccess. |
|  | // NOTE: Implemented only for Graphite. |
|  | boolNeedGraphiteContextSubmitBeforeEndAccess(); |
|  |  |
|  | virtualboolSupportsMultipleConcurrentReadAccess(); |
|  |  |
|  | protected: |
|  | // Return whether the graphite context submission can be deferred even after |
|  | // the backing is destroyed. |
|  | virtualboolSupportsDeferredGraphiteSubmit(); |
|  |  |
|  | virtualvoidEndWriteAccess()=0; |
|  | virtualvoidEndReadAccess()=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SkiaGaneshImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT SkiaGaneshImageRepresentation |
|  | :publicSkiaImageRepresentation{ |
|  | public: |
|  | class GPU\_GLES2\_EXPORT ScopedGaneshWriteAccess:publicScopedWriteAccess{ |
|  | public: |
|  | ScopedGaneshWriteAccess( |
|  | base::PassKey<SkiaGaneshImageRepresentation> pass\_key, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<SkSurface>> surfaces, |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state); |
|  | ScopedGaneshWriteAccess( |
|  | base::PassKey<SkiaGaneshImageRepresentation> pass\_key, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures, |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state); |
|  | ~ScopedGaneshWriteAccess()override; |
|  |  |
|  | // Checks if there's a need to apply skgpu::MutableTextureState. |
|  | boolHasBackendSurfaceEndState()override; |
|  | // Applies the skgpu::MutableTextureState for Vulkan layout and external |
|  | // queue transitions needed for Vulkan/GL interop. |
|  | voidApplyBackendSurfaceEndState()override; |
|  |  |
|  | private: |
|  | SkiaGaneshImageRepresentation\* ganesh\_representation(){ |
|  | returnstatic\_cast<SkiaGaneshImageRepresentation\*>(representation()); |
|  | } |
|  |  |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state\_; |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedGaneshReadAccess:publicScopedReadAccess{ |
|  | public: |
|  | ScopedGaneshReadAccess( |
|  | base::PassKey<SkiaGaneshImageRepresentation> pass\_key, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures, |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state); |
|  | ~ScopedGaneshReadAccess()override; |
|  |  |
|  | // Creates an SkImage from GrBackendTexture for single planar formats or if |
|  | // format prefers external sampler. Creates an SkImage from |
|  | // GrYUVABackendTexture for multiplanar formats. |
|  | sk\_sp<SkImage>CreateSkImage( |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc =nullptr, |
|  | SkImages::ReleaseContext release\_context =nullptr)override; |
|  | // Creates an SkImage for the given \`plane\_index\` from GrBackendTexture for |
|  | // multiplanar formats. |
|  | sk\_sp<SkImage>CreateSkImageForPlane( |
|  | size\_t plane\_index, |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc =nullptr, |
|  | SkImages::ReleaseContext release\_context =nullptr)override; |
|  |  |
|  | // Checks if there's a need to apply skgpu::MutableTextureState. |
|  | boolHasBackendSurfaceEndState()override; |
|  | // Applies the skgpu::MutableTextureState for Vulkan layout and external |
|  | // queue transitions needed for Vulkan/GL interop. |
|  | voidApplyBackendSurfaceEndState()override; |
|  |  |
|  | private: |
|  | SkiaGaneshImageRepresentation\* ganesh\_representation(){ |
|  | returnstatic\_cast<SkiaGaneshImageRepresentation\*>(representation()); |
|  | } |
|  |  |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state\_; |
|  | }; |
|  |  |
|  | SkiaGaneshImageRepresentation(GrDirectContext\* gr\_context, |
|  | SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker); |
|  |  |
|  | GrDirectContext\* gr\_context()const{return gr\_context\_;} |
|  |  |
|  | // Note: See BeginWriteAccess below for a description of the semaphore |
|  | // parameters. |
|  | std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const gfx::Rect& update\_rect, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)override; |
|  |  |
|  | std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)override; |
|  |  |
|  | std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)override; |
|  |  |
|  | // Note: See BeginReadAccess below for a description of the semaphore |
|  | // parameters. |
|  | std::unique\_ptr<ScopedReadAccess>BeginScopedReadAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores)override; |
|  |  |
|  | protected: |
|  | friendclassWrappedSkiaGaneshCompoundImageRepresentation; |
|  |  |
|  | // Begin the write access. |
|  | // |
|  | // update\_rect is a hint to the backend about the portion of the image that |
|  | // will be drawn to. Callers shouldn't draw outside of this area, but aren't |
|  | // required to overwrite every pixel inside it. |
|  | // |
|  | // The implementations should insert semaphores into begin\_semaphores vector |
|  | // which client will wait on before writing the backing. The ownership of |
|  | // begin\_semaphores is not passed to client. The implementations can also |
|  | // optionally insert semaphores into end\_semaphores. If using end\_semaphores, |
|  | // the client must submit them with drawing operations which use the backing. |
|  | // The ownership of end\_semaphores are not passed to client. And client must |
|  | // submit the end\_semaphores before calling EndWriteAccess(). |
|  | // |
|  | // The backing can assign end\_state, and the caller must reset backing's state |
|  | // to the end\_state before calling EndWriteAccess(). |
|  | // Returns an empty vector on failure. |
|  | virtual std::vector<sk\_sp<SkSurface>>BeginWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const gfx::Rect& update\_rect, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | std::unique\_ptr<skgpu::MutableTextureState>\* end\_state)=0; |
|  | virtual std::vector<sk\_sp<GrPromiseImageTexture>>BeginWriteAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | std::unique\_ptr<skgpu::MutableTextureState>\* end\_state)=0; |
|  |  |
|  | // Begin the read access. The implementations should insert semaphores into |
|  | // begin\_semaphores vector which client will wait on before reading the |
|  | // backing. The ownership of begin\_semaphores is not passed to client. |
|  | // The implementations can also optionally insert semaphores into |
|  | // end\_semaphores. If using end\_semaphores, the client must submit them with |
|  | // drawing operations which use the backing. The ownership of end\_semaphores |
|  | // are not passed to client. And client must submit the end\_semaphores before |
|  | // calling EndReadAccess(). |
|  | // The backing can assign end\_state, and the caller must reset backing's state |
|  | // to the end\_state before calling EndReadAccess(). |
|  | // Returns an empty vector on failure. |
|  | virtual std::vector<sk\_sp<GrPromiseImageTexture>>BeginReadAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | std::unique\_ptr<skgpu::MutableTextureState>\* end\_state)=0; |
|  |  |
|  | private: |
|  | raw\_ptr<GrDirectContext> gr\_context\_ =nullptr; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SkiaGraphiteImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT SkiaGraphiteImageRepresentation |
|  | :publicSkiaImageRepresentation{ |
|  | public: |
|  | class GPU\_GLES2\_EXPORT ScopedGraphiteWriteAccess:publicScopedWriteAccess{ |
|  | public: |
|  | ScopedGraphiteWriteAccess( |
|  | base::PassKey<SkiaGraphiteImageRepresentation> pass\_key, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<SkSurface>> surfaces); |
|  | ScopedGraphiteWriteAccess( |
|  | base::PassKey<SkiaGraphiteImageRepresentation> pass\_key, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures); |
|  | ~ScopedGraphiteWriteAccess()override; |
|  |  |
|  | boolHasBackendSurfaceEndState()override; |
|  | voidApplyBackendSurfaceEndState()override; |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedGraphiteReadAccess:publicScopedReadAccess{ |
|  | public: |
|  | ScopedGraphiteReadAccess( |
|  | base::PassKey<SkiaGraphiteImageRepresentation> pass\_key, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures); |
|  | ~ScopedGraphiteReadAccess()override; |
|  |  |
|  | // Creates an SkImage from BackendTexture for single planar formats or if |
|  | // format prefers external sampler. Creates an SkImage from |
|  | // YUVABackendTexture for multiplanar formats. |
|  | sk\_sp<SkImage>CreateSkImage( |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc =nullptr, |
|  | SkImages::ReleaseContext release\_context =nullptr)override; |
|  | // Creates an SkImage for the given \`plane\_index\` from BackendTexture for |
|  | // multiplanar formats. |
|  | sk\_sp<SkImage>CreateSkImageForPlane( |
|  | size\_t plane\_index, |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc =nullptr, |
|  | SkImages::ReleaseContext release\_context =nullptr)override; |
|  |  |
|  | boolHasBackendSurfaceEndState()override; |
|  | voidApplyBackendSurfaceEndState()override; |
|  | }; |
|  |  |
|  | SkiaGraphiteImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker); |
|  |  |
|  | // Note: See BeginWriteAccess below for a description of the semaphore |
|  | // parameters. |
|  | std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const gfx::Rect& update\_rect, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)override; |
|  |  |
|  | std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)override; |
|  |  |
|  | std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface =true)override; |
|  |  |
|  | // Note: See BeginReadAccess below for a description of the semaphore |
|  | // parameters. |
|  | std::unique\_ptr<ScopedReadAccess>BeginScopedReadAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores)override; |
|  |  |
|  | protected: |
|  | friendclassWrappedSkiaGraphiteCompoundImageRepresentation; |
|  |  |
|  | std::stringWrappedTextureDebugLabel(int plane)const; |
|  |  |
|  | // Begin the write access. Returns an empty vector on failure. |
|  | // |
|  | // update\_rect is a hint to the backend about the portion of the image that |
|  | // will be drawn to. Callers shouldn't draw outside of this area, but aren't |
|  | // required to overwrite every pixel inside it. |
|  | virtual std::vector<sk\_sp<SkSurface>>BeginWriteAccess( |
|  | constSkSurfaceProps& surface\_props, |
|  | const gfx::Rect& update\_rect)=0; |
|  |  |
|  | // Returns a vector of ref counted GraphiteTextureHolder that holds |
|  | // skgpu::graphite::BackendTexture which graphite can use for writing. |
|  | // Notes: |
|  | // \- If \`NeedGraphiteContextSubmitBeforeEndAccess()\` returns true: it's only |
|  | // safe to use the contained BackendTexture within the access' scope. |
|  | // \- If \`NeedGraphiteContextSubmitBeforeEndAccess()\` returns false: the |
|  | // contained BackendTexture is safe to be used as long as the holder is |
|  | // intact. For example, in some scenarios the BackendTexture would be used in |
|  | // a command buffer, but its submission needs to be deferred later, even after |
|  | // the SI's backing is destroyed. In those cases, we can pass |
|  | // refptr<GraphiteTextureHolder> to Graphite's release proc in order to keep |
|  | // the BackendTexture alive until Graphite finishes using it. |
|  | // \- This function will return an empty vector on failure. |
|  | virtual std::vector<scoped\_refptr<GraphiteTextureHolder>> |
|  | BeginWriteAccess()=0; |
|  |  |
|  | // Same as above but return holders of skgpu::graphite::BackendTexture for |
|  | // reading in graphite. |
|  | virtual std::vector<scoped\_refptr<GraphiteTextureHolder>> |
|  | BeginReadAccess()=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // DawnImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT DawnImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | staticconstexpr wgpu::TextureUsage kWriteUsage = |
|  | wgpu::TextureUsage::CopyDst\| wgpu::TextureUsage::RenderAttachment\| |
|  | wgpu::TextureUsage::StorageBinding; |
|  |  |
|  | DawnImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedAccess |
|  | :publicScopedAccessBase<DawnImageRepresentation>{ |
|  | public: |
|  | ScopedAccess(base::PassKey<DawnImageRepresentation> pass\_key, |
|  | DawnImageRepresentation\* representation, |
|  | wgpu::Texture texture, |
|  | AccessMode access\_mode); |
|  | ~ScopedAccess(); |
|  |  |
|  | // Get the unowned texture handle. The caller should take a reference |
|  | // if necessary by doing wgpu::Texture texture(access->texture()); |
|  | const wgpu::Texture& texture()const{return texture\_;} |
|  |  |
|  | private: |
|  | wgpu::Texture texture\_; |
|  | }; |
|  |  |
|  | // Calls BeginAccess and returns a ScopedAccess object which will EndAccess |
|  | // when it goes out of scope. The Representation must outlive the returned |
|  | // ScopedAccess. |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess( |
|  | wgpu::TextureUsage usage, |
|  | AllowUnclearedAccess allow\_uncleared); |
|  |  |
|  | // Allawos passing internal usages to the created Dawn texture. |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess( |
|  | wgpu::TextureUsage usage, |
|  | wgpu::TextureUsage internal\_usage, |
|  | AllowUnclearedAccess allow\_uncleared); |
|  |  |
|  | // For write usage, the update\_rect is a hint to the backend about the portion |
|  | // of the image that will be drawn to. Callers shouldn't draw outside of this |
|  | // area, but aren't required to overwrite every pixel inside it. |
|  | // For non-write usage, the update\_rect can be ignored. |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess( |
|  | wgpu::TextureUsage usage, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | const gfx::Rect& update\_rect); |
|  |  |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess( |
|  | wgpu::TextureUsage usage, |
|  | wgpu::TextureUsage internal\_usage, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | const gfx::Rect& update\_rect); |
|  |  |
|  | private: |
|  | friendclassWrappedDawnCompoundImageRepresentation; |
|  |  |
|  | // This can return null in case of a Dawn validation error, for example if |
|  | // usage is invalid. |
|  | virtual wgpu::TextureBeginAccess(wgpu::TextureUsage usage, |
|  | wgpu::TextureUsage internal\_usage)=0; |
|  | virtual wgpu::TextureBeginAccess(wgpu::TextureUsage usage, |
|  | wgpu::TextureUsage internal\_usage, |
|  | const gfx::Rect& update\_rect); |
|  | virtualvoidEndAccess()=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // DawnBufferRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT DawnBufferRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | DawnBufferRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedAccess |
|  | :publicScopedAccessBase<DawnBufferRepresentation>{ |
|  | public: |
|  | ScopedAccess(base::PassKey<DawnBufferRepresentation> pass\_key, |
|  | DawnBufferRepresentation\* representation, |
|  | wgpu::Buffer buffer, |
|  | AccessMode access\_mode); |
|  | ~ScopedAccess(); |
|  |  |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess(wgpu::BufferUsage usage); |
|  |  |
|  | const wgpu::Buffer& buffer()const{return buffer\_;} |
|  |  |
|  | private: |
|  | wgpu::Buffer buffer\_; |
|  | }; |
|  |  |
|  | // Allows passing usages to the created Dawn buffer. |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess(wgpu::BufferUsage usage); |
|  |  |
|  | protected: |
|  | friendclassWrappedDawnBufferCompoundImageRepresentation; |
|  | virtual wgpu::BufferBeginAccess(wgpu::BufferUsage usage)=0; |
|  | virtualvoidEndAccess()=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // WebNNTensorRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT WebNNTensorRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | WebNNTensorRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedAccess |
|  | :publicScopedAccessBase<WebNNTensorRepresentation>{ |
|  | public: |
|  | ScopedAccess(base::PassKey<WebNNTensorRepresentation> pass\_key, |
|  | WebNNTensorRepresentation\* representation, |
|  | AccessMode access\_mode); |
|  | ~ScopedAccess(); |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | scoped\_refptr<gfx::D3DSharedFence>GetAcquireFence()const; |
|  | voidSetReleaseFence(scoped\_refptr<gfx::D3DSharedFence> release\_fence); |
|  | #endif |
|  | }; |
|  |  |
|  | bool is\_thread\_safe()const; |
|  |  |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess(); |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | virtualMicrosoft::WRL::ComPtr<ID3D12Resource>GetD3D12Buffer()const; |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | virtualIOSurfaceRefGetIOSurface()const; |
|  | #endif// BUILDFLAG(IS\_APPLE) |
|  | protected: |
|  | friendclassWrappedWebNNTensorCompoundImageRepresentation; |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | virtual scoped\_refptr<gfx::D3DSharedFence>GetAcquireFence()const=0; |
|  | virtualvoidSetReleaseFence( |
|  | scoped\_refptr<gfx::D3DSharedFence> release\_fence)=0; |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  | virtualboolBeginAccess()=0; |
|  | virtualvoidEndAccess()=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // OverlayImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT OverlayImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | OverlayImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedReadAccess |
|  | :publicScopedAccessBase<OverlayImageRepresentation>{ |
|  | public: |
|  | ScopedReadAccess(base::PassKey<OverlayImageRepresentation> pass\_key, |
|  | OverlayImageRepresentation\* representation, |
|  | gfx::GpuFenceHandle acquire\_fence); |
|  | ~ScopedReadAccess(); |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | AHardwareBuffer\*GetAHardwareBuffer(){ |
|  | return representation()->GetAHardwareBuffer(); |
|  | } |
|  | // Deprecated. All code should use GetAHardwareBuffer() above, this function |
|  | // will be deleted when GLSurfaceEGLSurface control will be able to deliver |
|  | // fences via EndAccess. |
|  | std::unique\_ptr<base::android::ScopedHardwareBufferFenceSync> |
|  | GetAHardwareBufferFenceSync(){ |
|  | return representation()->GetAHardwareBufferFenceSync(); |
|  | } |
|  | #elif BUILDFLAG(IS\_OZONE) |
|  | scoped\_refptr<gfx::NativePixmap>GetNativePixmap(){ |
|  | return representation()->GetNativePixmap(); |
|  | } |
|  | #elif BUILDFLAG(IS\_WIN) |
|  | std::optional<gl::DCLayerOverlayImage>GetDCLayerOverlayImage(){ |
|  | return representation()->GetDCLayerOverlayImage(); |
|  | } |
|  | #elif BUILDFLAG(IS\_APPLE) |
|  | gfx::ScopedIOSurfaceGetIOSurface()const{ |
|  | return representation()->GetIOSurface(); |
|  | } |
|  | std::vector<gfx::MTLSharedEventFence>GetBackpressureFences()const{ |
|  | return representation()->GetBackpressureFences(); |
|  | } |
|  | boolIsInUseByWindowServer()const{ |
|  | return representation()->IsInUseByWindowServer(); |
|  | } |
|  | #endif |
|  |  |
|  | gfx::GpuFenceHandleTakeAcquireFence(){return std::move(acquire\_fence\_);} |
|  | voidSetReleaseFence(gfx::GpuFenceHandle release\_fence){ |
|  | // Note: We overwrite previous fence. In case if window manager uses fence |
|  | // for each frame we schedule overlay and the same image is scheduled for |
|  | // multiple frames this will be updated after each frame. It's safe to |
|  | // wait only for the last frame's fence. |
|  | release\_fence\_ = std::move(release\_fence); |
|  | } |
|  |  |
|  | private: |
|  | gfx::GpuFenceHandle acquire\_fence\_; |
|  | gfx::GpuFenceHandle release\_fence\_; |
|  | }; |
|  |  |
|  | std::unique\_ptr<ScopedReadAccess>BeginScopedReadAccess(); |
|  |  |
|  | protected: |
|  | friendclassWrappedOverlayCompoundImageRepresentation; |
|  |  |
|  | // Notifies the backing that an access will start. Returns false if there is a |
|  | // conflict. Otherwise, returns true and: |
|  | // \- Set a gpu fence to \|acquire\_fence\| that should be waited on before the |
|  | // SharedImage is ready to be displayed. This fence is fired when the gpu |
|  | // has finished writing. |
|  | virtualboolBeginReadAccess(gfx::GpuFenceHandle& acquire\_fence)=0; |
|  |  |
|  | // \|release\_fence\| is a fence that will be signaled when the image can be |
|  | // safely re-used. Note, on some platforms window manager doesn't support |
|  | // release fences and return image when it's already safe to re-use. |
|  | // \|release\_fence\| will be null in that case. |
|  | virtualvoidEndReadAccess(gfx::GpuFenceHandle release\_fence)=0; |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | virtualAHardwareBuffer\*GetAHardwareBuffer(); |
|  | virtual std::unique\_ptr<base::android::ScopedHardwareBufferFenceSync> |
|  | GetAHardwareBufferFenceSync(); |
|  | #elif BUILDFLAG(IS\_OZONE) |
|  | scoped\_refptr<gfx::NativePixmap>GetNativePixmap(); |
|  | #elif BUILDFLAG(IS\_WIN) |
|  | virtual std::optional<gl::DCLayerOverlayImage>GetDCLayerOverlayImage(); |
|  | #elif BUILDFLAG(IS\_APPLE) |
|  | virtual gfx::ScopedIOSurfaceGetIOSurface()const; |
|  | virtual std::vector<gfx::MTLSharedEventFence>GetBackpressureFences()const; |
|  | // Return true if the macOS WindowServer is currently using the underlying |
|  | // storage for the image. |
|  | virtualboolIsInUseByWindowServer()const; |
|  | #endif |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // LegacyOverlayImageRepresentation |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | class GPU\_GLES2\_EXPORT LegacyOverlayImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | LegacyOverlayImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | // Renders shared image to SurfaceView/Dialog overlay. Should only be called |
|  | // if the image already promoted to overlay. |
|  | virtualvoidRenderToOverlay()=0; |
|  |  |
|  | // Notifies legacy overlay system about overlay promotion. |
|  | virtualvoidNotifyOverlayPromotion(bool promotion, |
|  | const gfx::Rect& bounds)=0; |
|  | }; |
|  | #endif |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // MemoryImageRepresentation |
|  |  |
|  | class GPU\_GLES2\_EXPORT MemoryImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | class GPU\_GLES2\_EXPORT ScopedReadAccess |
|  | :publicScopedAccessBase<MemoryImageRepresentation>{ |
|  | public: |
|  | ScopedReadAccess(base::PassKey<MemoryImageRepresentation> pass\_key, |
|  | MemoryImageRepresentation\* representation, |
|  | SkPixmap pixmap); |
|  | ~ScopedReadAccess(); |
|  |  |
|  | SkPixmap pixmap(){return pixmap\_;} |
|  |  |
|  | private: |
|  | SkPixmap pixmap\_; |
|  | }; |
|  |  |
|  | MemoryImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | std::unique\_ptr<ScopedReadAccess>BeginScopedReadAccess(); |
|  |  |
|  | protected: |
|  | friendclassWrappedMemoryCompoundImageRepresentation; |
|  |  |
|  | virtualSkPixmapBeginReadAccess()=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // RasterImageRepresentation |
|  |  |
|  | // Representation of a SharedImageBacking for raster work. |
|  | // This representation is used for raster work and compositor. The raster work |
|  | // will be converted to a cc::PaintOpBuffer and stored in the |
|  | // SharedImageBacking. And then the the compositor will access the stored |
|  | // cc::PaintOpBuffer and execute paint ops in it. |
|  | class GPU\_GLES2\_EXPORT RasterImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | class GPU\_GLES2\_EXPORT ScopedReadAccess |
|  | :publicScopedAccessBase<RasterImageRepresentation>{ |
|  | public: |
|  | ScopedReadAccess(base::PassKey<RasterImageRepresentation> pass\_key, |
|  | RasterImageRepresentation\* representation, |
|  | const cc::PaintOpBuffer\* paint\_op\_buffer, |
|  | const std::optional<SkColor4f>& clear\_color); |
|  | ~ScopedReadAccess(); |
|  |  |
|  | const cc::PaintOpBuffer\* paint\_op\_buffer()const{ |
|  | return paint\_op\_buffer\_; |
|  | } |
|  | const std::optional<SkColor4f>& clear\_color()const{return clear\_color\_;} |
|  |  |
|  | private: |
|  | const raw\_ptr<const cc::PaintOpBuffer> paint\_op\_buffer\_; |
|  | std::optional<SkColor4f> clear\_color\_; |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedWriteAccess |
|  | :publicScopedAccessBase<RasterImageRepresentation>{ |
|  | public: |
|  | ScopedWriteAccess(base::PassKey<RasterImageRepresentation> pass\_key, |
|  | RasterImageRepresentation\* representation, |
|  | cc::PaintOpBuffer\* paint\_op\_buffer); |
|  | ~ScopedWriteAccess(); |
|  |  |
|  | cc::PaintOpBuffer\* paint\_op\_buffer(){return paint\_op\_buffer\_;} |
|  | // An optional callback which will be called when the all paint ops in the |
|  | // \|paint\_op\_buffer\_\| are released. |
|  | void set\_callback(base::OnceClosure callback){ |
|  | DCHECK(!callback\_); |
|  | DCHECK(callback); |
|  | callback\_ = std::move(callback); |
|  | } |
|  |  |
|  | private: |
|  | const raw\_ptr<cc::PaintOpBuffer> paint\_op\_buffer\_; |
|  | base::OnceClosure callback\_; |
|  | }; |
|  |  |
|  | RasterImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | std::unique\_ptr<ScopedReadAccess>BeginScopedReadAccess(); |
|  |  |
|  | std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess( |
|  | scoped\_refptr<SharedContextState> context\_state, |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const std::optional<SkColor4f>& clear\_color, |
|  | bool visible); |
|  |  |
|  | protected: |
|  | virtual cc::PaintOpBuffer\*BeginReadAccess( |
|  | std::optional<SkColor4f>& clear\_color)=0; |
|  | virtualvoidEndReadAccess()=0; |
|  | virtual cc::PaintOpBuffer\*BeginWriteAccess( |
|  | scoped\_refptr<SharedContextState> context\_state, |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const std::optional<SkColor4f>& clear\_color, |
|  | bool visible)=0; |
|  | virtualvoidEndWriteAccess(base::OnceClosure callback)=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // VideoImageRepresentation |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | // Holds a D3D11 texture array, and index into it. |
|  | struct GPU\_GLES2\_EXPORT D3D11TextureAndArrayIndex { |
|  | D3D11TextureAndArrayIndex(Microsoft::WRL::ComPtr<ID3D11Texture2D> texture, |
|  | size\_t array\_index); |
|  | D3D11TextureAndArrayIndex(const D3D11TextureAndArrayIndex& other); |
|  | D3D11TextureAndArrayIndex(D3D11TextureAndArrayIndex&& other); |
|  |  |
|  | ~D3D11TextureAndArrayIndex(); |
|  |  |
|  | Microsoft::WRL::ComPtr<ID3D11Texture2D> texture; |
|  | size\_t array\_index =0; |
|  | }; |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | class GPU\_GLES2\_EXPORT VideoImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | class GPU\_GLES2\_EXPORT ScopedWriteAccess |
|  | :publicScopedAccessBase<VideoImageRepresentation>{ |
|  | public: |
|  | ScopedWriteAccess(base::PassKey<VideoImageRepresentation> pass\_key, |
|  | VideoImageRepresentation\* representation); |
|  | ~ScopedWriteAccess(); |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | D3D11TextureAndArrayIndex GetD3D11Texture()const{ |
|  | return representation()->GetD3D11Texture(); |
|  | } |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  | }; |
|  |  |
|  | class GPU\_GLES2\_EXPORT ScopedReadAccess |
|  | :publicScopedAccessBase<VideoImageRepresentation>{ |
|  | public: |
|  | ScopedReadAccess(base::PassKey<VideoImageRepresentation> pass\_key, |
|  | VideoImageRepresentation\* representation); |
|  | ~ScopedReadAccess(); |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | D3D11TextureAndArrayIndex GetD3D11Texture()const{ |
|  | return representation()->GetD3D11Texture(); |
|  | } |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | AHardwareBuffer\*GetAHardwareBuffer()const{ |
|  | return representation()->GetAHardwareBuffer(); |
|  | } |
|  | #endif// BUILDFLAG(IS\_ANDROID) |
|  | }; |
|  |  |
|  | VideoImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker); |
|  | ~VideoImageRepresentation()override; |
|  |  |
|  | virtual std::unique\_ptr<ScopedWriteAccess>BeginScopedWriteAccess(); |
|  | virtual std::unique\_ptr<ScopedReadAccess>BeginScopedReadAccess(); |
|  |  |
|  | protected: |
|  | friendclassWrappedVideoCompoundImageRepresentation; |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | virtual D3D11TextureAndArrayIndex GetD3D11Texture()const=0; |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | virtualAHardwareBuffer\*GetAHardwareBuffer()const=0; |
|  | #endif// BUILDFLAG(IS\_ANDROID) |
|  |  |
|  | virtualboolBeginWriteAccess()=0; |
|  | virtualvoidEndWriteAccess()=0; |
|  | virtualboolBeginReadAccess()=0; |
|  | virtualvoidEndReadAccess()=0; |
|  | }; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // VulkanImageRepresentation |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | class GPU\_GLES2\_EXPORT VulkanImageRepresentation |
|  | :publicSharedImageRepresentation{ |
|  | public: |
|  | VulkanImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker, |
|  | std::unique\_ptr<gpu::VulkanImage> vulkan\_image, |
|  | gpu::VulkanDeviceQueue\* vulkan\_device\_queue, |
|  | gpu::VulkanImplementation& vulkan\_impl); |
|  | ~VulkanImageRepresentation()override; |
|  |  |
|  | classScopedAccess:publicScopedAccessBase<VulkanImageRepresentation>{ |
|  | public: |
|  | ScopedAccess(VulkanImageRepresentation\* representation, |
|  | AccessMode access\_mode, |
|  | std::vector<VkSemaphore> begin\_semaphores, |
|  | VkSemaphore end\_semaphore); |
|  | ~ScopedAccess(); |
|  |  |
|  | gpu::VulkanImage&GetVulkanImage(); |
|  |  |
|  | private: |
|  | bool is\_read\_only\_; |
|  | std::vector<VkSemaphore> begin\_semaphores\_; |
|  | VkSemaphore end\_semaphore\_; |
|  | }; |
|  |  |
|  | std::unique\_ptr<ScopedAccess>BeginScopedAccess( |
|  | AccessMode access\_mode, |
|  | std::vector<VkSemaphore>& begin\_semaphores, |
|  | std::vector<VkSemaphore>& end\_semaphores); |
|  |  |
|  | virtualboolBeginAccess(AccessMode access\_mode, |
|  | std::vector<VkSemaphore>& begin\_semaphores, |
|  | std::vector<VkSemaphore>& end\_semaphores)=0; |
|  |  |
|  | virtualvoidEndAccess(bool is\_read\_only,VkSemaphore end\_semaphore)=0; |
|  |  |
|  | virtual gpu::VulkanImage&GetVulkanImage(); |
|  |  |
|  | protected: |
|  | friendclassWrappedVulkanCompoundImageRepresentation; |
|  |  |
|  | std::unique\_ptr<gpu::VulkanImage> vulkan\_image\_; |
|  | raw\_ptr<gpu::VulkanDeviceQueue> vulkan\_device\_queue\_; |
|  | raw\_ref<VulkanImplementation> vulkan\_impl\_; |
|  | }; |
|  | #endif |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_SERVICE\_SHARED\_IMAGE\_SHARED\_IMAGE\_REPRESENTATION\_H\_ |