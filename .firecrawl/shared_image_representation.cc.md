[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/ [shared\_image](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image)/shared\_image\_representation.cc

blob: ab63e14cbdf51c2eb579e8c94a38cf000dddbba8 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image/shared_image_representation.cc)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/shared_image/shared_image_representation.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_representation.h" |
|  |  |
|  | #include<tuple> |
|  |  |
|  | #include"base/notreached.h" |
|  | #include"base/strings/stringprintf.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/resources/shared\_image\_format\_utils.h" |
|  | #include"gpu/command\_buffer/service/shared\_context\_state.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_format\_service\_utils.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_manager.h" |
|  | #include"gpu/command\_buffer/service/texture\_manager.h" |
|  | #include"gpu/config/gpu\_finch\_features.h" |
|  | #include"third\_party/skia/include/core/SkColorSpace.h" |
|  | #include"third\_party/skia/include/core/SkImage.h" |
|  | #include"third\_party/skia/include/gpu/MutableTextureState.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/GrDirectContext.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/GrYUVABackendTextures.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/SkImageGanesh.h" |
|  | #include"third\_party/skia/include/gpu/graphite/Image.h" |
|  | #include"third\_party/skia/include/gpu/graphite/YUVABackendTextures.h" |
|  | #include"third\_party/skia/include/private/chromium/GrPromiseImageTexture.h" |
|  | #include"ui/gl/gl\_fence.h" |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | #include"gpu/vulkan/vulkan\_fence\_helper.h" |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | #include"ui/gfx/win/d3d\_shared\_fence.h" |
|  | #endif |
|  |  |
|  | namespace gpu { |
|  |  |
|  | namespace{ |
|  | usingGraphiteTextureHolder=SkiaImageRepresentation::GraphiteTextureHolder; |
|  |  |
|  | // Wrap the original release proc in a newer release proc that will release |
|  | // the given GraphiteTextureHolder refs. |
|  | std::tuple<SkImages::TextureReleaseProc,SkImages::ReleaseContext> |
|  | CreateGraphiteSkImageReleaseProc( |
|  | SkImages::TextureReleaseProc texture\_release\_proc, |
|  | SkImages::ReleaseContext release\_context, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> texture\_holders){ |
|  | SkImages::TextureReleaseProc wrapped\_release\_proc; |
|  | SkImages::ReleaseContext wrapped\_release\_context; |
|  |  |
|  | // Keep the GraphiteTextureHolder refs until the wrapped\_release\_proc is |
|  | // called. This will keep the GraphiteTextureHolder alive until Graphite is |
|  | // done with the SkImage. |
|  | structWrappedReleaseContext{ |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> texture\_holders; |
|  | SkImages::TextureReleaseProc original\_release\_proc; |
|  | SkImages::ReleaseContext original\_context; |
|  | }; |
|  |  |
|  | auto\* wrapped\_context\_ptr =newWrappedReleaseContext; |
|  | wrapped\_context\_ptr->texture\_holders = std::move(texture\_holders); |
|  | wrapped\_context\_ptr->original\_release\_proc = texture\_release\_proc; |
|  | wrapped\_context\_ptr->original\_context = release\_context; |
|  |  |
|  | wrapped\_release\_proc =\[\](SkImages::ReleaseContext context){ |
|  | auto\* wrapped\_context =static\_cast<WrappedReleaseContext\*>(context); |
|  | if(wrapped\_context->original\_release\_proc){ |
|  | wrapped\_context->original\_release\_proc(wrapped\_context->original\_context); |
|  | } |
|  |  |
|  | delete wrapped\_context; |
|  | }; |
|  |  |
|  | wrapped\_release\_context = wrapped\_context\_ptr; |
|  |  |
|  | return{wrapped\_release\_proc, wrapped\_release\_context}; |
|  | } |
|  | }// namespace |
|  |  |
|  | SkiaImageRepresentation::GraphiteTextureHolder::GraphiteTextureHolder( |
|  | skgpu::graphite::BackendTexture texture) |
|  | : texture\_(std::move(texture)){} |
|  |  |
|  | SkiaImageRepresentation::GraphiteTextureHolder::~GraphiteTextureHolder()= |
|  | default; |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SharedImageRepresentation |
|  |  |
|  | SharedImageRepresentation::SharedImageRepresentation( |
|  | SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* owning\_tracker) |
|  | : manager\_(manager), backing\_(backing), tracker\_(owning\_tracker){ |
|  | DCHECK(tracker\_); |
|  | // TODO(hitawala): Rewrite the reference counting so that |
|  | // SharedImageRepresentation does not need manager and manager attaches to |
|  | // backing in Register(). |
|  | if(manager\_ && backing\_->is\_ref\_counted()){ |
|  | backing\_->AddRef(this); |
|  | } |
|  | } |
|  |  |
|  | SharedImageRepresentation::~SharedImageRepresentation(){ |
|  | // CHECK here as we'll crash later anyway, and this makes it clearer what the |
|  | // error is. |
|  | CHECK\_EQ(access\_mode\_,AccessMode::kNone) |
|  | <<"Destroying a SharedImageRepresentation with " |
|  | "outstanding Scoped\*Access objects."; |
|  | if(manager\_ && backing\_->is\_ref\_counted()){ |
|  | manager\_->OnRepresentationDestroyed(backing\_->mailbox(),this); |
|  | } |
|  | } |
|  |  |
|  | size\_tSharedImageRepresentation::NumPlanesExpected()const{ |
|  | if(format().PrefersExternalSampler()){ |
|  | return1; |
|  | } |
|  |  |
|  | returnstatic\_cast<size\_t>(format().NumberOfPlanes()); |
|  | } |
|  |  |
|  | boolSharedImageRepresentation::IsCleared()const{ |
|  | returnClearedRect()== gfx::Rect(size()); |
|  | } |
|  |  |
|  | voidSharedImageRepresentation::SetCleared(){ |
|  | SetClearedRect(gfx::Rect(size())); |
|  | } |
|  |  |
|  | gfx::RectSharedImageRepresentation::ClearedRect()const{ |
|  | return backing\_->ClearedRect(); |
|  | } |
|  |  |
|  | voidSharedImageRepresentation::SetClearedRect(const gfx::Rect& cleared\_rect){ |
|  | backing\_->SetClearedRect(cleared\_rect); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // GLTextureImageRepresentationBase |
|  |  |
|  | std::unique\_ptr<GLTextureImageRepresentation::ScopedAccess> |
|  | GLTextureImageRepresentationBase::BeginScopedAccess( |
|  | GLenum mode, |
|  | AllowUnclearedAccess allow\_uncleared){ |
|  | if(allow\_uncleared !=AllowUnclearedAccess::kYes &&!IsCleared()){ |
|  | LOG(ERROR) |
|  | <<"Attempt to access an uninitialized SharedImage. debug\_label: " |
|  | << debug\_label(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | if(!BeginAccess(mode)){ |
|  | returnnullptr; |
|  | } |
|  |  |
|  | UpdateClearedStateOnBeginAccess(); |
|  |  |
|  | AccessMode access\_mode; |
|  | if(mode == kReadAccessMode){ |
|  | access\_mode =AccessMode::kRead; |
|  | }else{ |
|  | access\_mode =AccessMode::kWrite; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedAccess>( |
|  | base::PassKey<GLTextureImageRepresentationBase>(),this, access\_mode); |
|  | } |
|  |  |
|  | gpu::TextureBase\*GLTextureImageRepresentationBase::GetTextureBase(){ |
|  | CHECK\_EQ(NumPlanesExpected(),1u); |
|  | returnGetTextureBase(0); |
|  | } |
|  |  |
|  | boolGLTextureImageRepresentationBase::SupportsMultipleConcurrentReadAccess(){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // GLTextureImageRepresentation |
|  |  |
|  | gpu::TextureBase\*GLTextureImageRepresentation::GetTextureBase( |
|  | size\_t plane\_index){ |
|  | returnGetTexture(plane\_index); |
|  | } |
|  |  |
|  | gles2::Texture\*GLTextureImageRepresentation::GetTexture(){ |
|  | CHECK\_EQ(NumPlanesExpected(),1u); |
|  | returnGetTexture(0); |
|  | } |
|  |  |
|  | voidGLTextureImageRepresentation::UpdateClearedStateOnEndAccess(){ |
|  | auto\* texture =GetTexture(); |
|  | // Operations on the gles2::Texture may have cleared or uncleared it. Make |
|  | // sure this state is reflected back in the SharedImage. |
|  | gfx::Rect cleared\_rect = texture->GetLevelClearedRect(texture->target(),0); |
|  | if(cleared\_rect !=ClearedRect()){ |
|  | SetClearedRect(cleared\_rect); |
|  | } |
|  | } |
|  |  |
|  | voidGLTextureImageRepresentation::UpdateClearedStateOnBeginAccess(){ |
|  | auto\* texture =GetTexture(); |
|  | // Operations outside of the gles2::Texture may have cleared or uncleared it. |
|  | // Make sure this state is reflected back in gles2::Texture. |
|  | gfx::Rect cleared\_rect =ClearedRect(); |
|  | if(cleared\_rect != texture->GetLevelClearedRect(texture->target(),0)){ |
|  | texture->SetLevelClearedRect(texture->target(),0, cleared\_rect); |
|  | } |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // GLTexturePassthroughImageRepresentation |
|  |  |
|  | gpu::TextureBase\*GLTexturePassthroughImageRepresentation::GetTextureBase( |
|  | size\_t plane\_index){ |
|  | returnGetTexturePassthrough(plane\_index).get(); |
|  | } |
|  |  |
|  | const scoped\_refptr<gles2::TexturePassthrough>& |
|  | GLTexturePassthroughImageRepresentation::GetTexturePassthrough(){ |
|  | CHECK\_EQ(NumPlanesExpected(),1u); |
|  | returnGetTexturePassthrough(0); |
|  | } |
|  |  |
|  | boolGLTexturePassthroughImageRepresentation:: |
|  | NeedsSuspendAccessForDXGIKeyedMutex()const{ |
|  | returnfalse; |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SkiaImageRepresentation |
|  |  |
|  | SkiaImageRepresentation::SkiaImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | SkiaImageRepresentation::~SkiaImageRepresentation()=default; |
|  |  |
|  | boolSkiaImageRepresentation::SupportsMultipleConcurrentReadAccess(){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | boolSkiaImageRepresentation::SupportsDeferredGraphiteSubmit(){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | boolSkiaImageRepresentation::NeedGraphiteContextSubmitBeforeEndAccess(){ |
|  | if(!features::kSkiaGraphiteEnableDeferredSubmit.Get()){ |
|  | // If deferred submit is disabled, then a submit is always required. |
|  | returntrue; |
|  | } |
|  |  |
|  | // If the backing can support deferred submissions, then we don't need to |
|  | // submit before EndAccess(). |
|  | return!SupportsDeferredGraphiteSubmit(); |
|  | } |
|  |  |
|  | SkiaImageRepresentation::ScopedWriteAccess::ScopedWriteAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<SkSurface>> surfaces) |
|  | :ScopedAccessBase(representation,AccessMode::kWrite), |
|  | surfaces\_(std::move(surfaces)){ |
|  | CHECK(!surfaces\_.empty()); |
|  | } |
|  |  |
|  | SkiaImageRepresentation::ScopedWriteAccess::ScopedWriteAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures) |
|  | :ScopedAccessBase(representation,AccessMode::kWrite), |
|  | promise\_image\_textures\_(std::move(promise\_image\_textures)){ |
|  | CHECK(!promise\_image\_textures\_.empty()); |
|  | CHECK(graphite\_texture\_holders\_.empty()); |
|  | } |
|  |  |
|  | SkiaImageRepresentation::ScopedWriteAccess::ScopedWriteAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures) |
|  | :ScopedAccessBase(representation,AccessMode::kWrite), |
|  | graphite\_texture\_holders\_(std::move(graphite\_textures)){ |
|  | CHECK(!graphite\_texture\_holders\_.empty()); |
|  | CHECK(promise\_image\_textures\_.empty()); |
|  | } |
|  |  |
|  | SkiaImageRepresentation::ScopedWriteAccess::~ScopedWriteAccess(){ |
|  | // Ensure no one uses \`surfaces\_\` by dropping the reference before calling |
|  | // EndWriteAccess. |
|  | surfaces\_.clear(); |
|  | representation()->EndWriteAccess(); |
|  | } |
|  |  |
|  | boolSkiaImageRepresentation::ScopedWriteAccess::NeedGraphiteContextSubmit(){ |
|  | return representation()->NeedGraphiteContextSubmitBeforeEndAccess(); |
|  | } |
|  |  |
|  | SkiaImageRepresentation::ScopedReadAccess::ScopedReadAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures) |
|  | :ScopedAccessBase(representation,AccessMode::kRead), |
|  | promise\_image\_textures\_(std::move(promise\_image\_textures)){ |
|  | CHECK(!promise\_image\_textures\_.empty()); |
|  | CHECK(graphite\_texture\_holders\_.empty()); |
|  | } |
|  |  |
|  | SkiaImageRepresentation::ScopedReadAccess::ScopedReadAccess( |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures) |
|  | :ScopedAccessBase(representation,AccessMode::kRead), |
|  | graphite\_texture\_holders\_(std::move(graphite\_textures)){ |
|  | CHECK(!graphite\_texture\_holders\_.empty()); |
|  | CHECK(promise\_image\_textures\_.empty()); |
|  | } |
|  |  |
|  | SkiaImageRepresentation::ScopedReadAccess::~ScopedReadAccess(){ |
|  | representation()->EndReadAccess(); |
|  | } |
|  |  |
|  | boolSkiaImageRepresentation::ScopedReadAccess::NeedGraphiteContextSubmit(){ |
|  | return representation()->NeedGraphiteContextSubmitBeforeEndAccess(); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SkiaGaneshImageRepresentation |
|  |  |
|  | SkiaGaneshImageRepresentation::SkiaGaneshImageRepresentation( |
|  | GrDirectContext\* gr\_context, |
|  | SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SkiaImageRepresentation(manager, backing, tracker), |
|  | gr\_context\_(gr\_context){} |
|  |  |
|  | SkiaGaneshImageRepresentation::ScopedGaneshWriteAccess::ScopedGaneshWriteAccess( |
|  | base::PassKey<SkiaGaneshImageRepresentation>/\\* pass\_key \*/, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<SkSurface>> surfaces, |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state) |
|  | :ScopedWriteAccess(representation, std::move(surfaces)), |
|  | end\_state\_(std::move(end\_state)){ |
|  | DCHECK(!surfaces\_.empty()); |
|  | } |
|  |  |
|  | SkiaGaneshImageRepresentation::ScopedGaneshWriteAccess::ScopedGaneshWriteAccess( |
|  | base::PassKey<SkiaGaneshImageRepresentation>/\\* pass\_key \*/, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures, |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state) |
|  | :ScopedWriteAccess(representation, std::move(promise\_image\_textures)), |
|  | end\_state\_(std::move(end\_state)){ |
|  | DCHECK(!promise\_image\_textures\_.empty()); |
|  | } |
|  |  |
|  | SkiaGaneshImageRepresentation::ScopedGaneshWriteAccess:: |
|  | ~ScopedGaneshWriteAccess(){ |
|  | if(end\_state\_){ |
|  | NOTREACHED()<<"Before ending write access TakeEndState() must be called " |
|  | "and the result passed to skia to make sure all layout and " |
|  | "ownership transitions are done."; |
|  | } |
|  | } |
|  |  |
|  | boolSkiaGaneshImageRepresentation::ScopedGaneshWriteAccess:: |
|  | HasBackendSurfaceEndState(){ |
|  | return!!end\_state\_; |
|  | } |
|  |  |
|  | voidSkiaGaneshImageRepresentation::ScopedGaneshWriteAccess:: |
|  | ApplyBackendSurfaceEndState(){ |
|  | if(!end\_state\_){ |
|  | return; |
|  | } |
|  | DCHECK(promise\_image\_textures\_.empty()\|\| surfaces\_.empty()); |
|  |  |
|  | int num\_planes = representation()->format().NumberOfPlanes(); |
|  | GrDirectContext\* direct\_context = ganesh\_representation()->gr\_context(); |
|  | CHECK(direct\_context); |
|  | if(!surfaces\_.empty()){ |
|  | for(int plane =0; plane < num\_planes; plane++){ |
|  | direct\_context->flush(surface(plane),/\*info=\*/{}, end\_state\_.get()); |
|  | } |
|  | } |
|  | if(!promise\_image\_textures\_.empty()){ |
|  | for(int plane =0; plane < num\_planes; plane++){ |
|  | if(!direct\_context->setBackendTextureState( |
|  | promise\_image\_texture(plane)->backendTexture(),\*end\_state\_)){ |
|  | LOG(ERROR)<<"setBackendTextureState() failed for plane: "<< plane; |
|  | } |
|  | } |
|  | } |
|  | end\_state\_ =nullptr; |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedWriteAccess> |
|  | SkiaGaneshImageRepresentation::BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const gfx::Rect& update\_rect, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface){ |
|  | if(allow\_uncleared !=AllowUnclearedAccess::kYes &&!IsCleared()){ |
|  | LOG(ERROR) |
|  | <<"Attempt to write to an uninitialized SharedImage. debug\_label: " |
|  | << debug\_label(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | if(surface\_origin()!= kTopLeft\_GrSurfaceOrigin){ |
|  | LOG(ERROR)<<"Skia write access is only allowed for top left origin " |
|  | "surfaces. debug\_label: " |
|  | << debug\_label(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state; |
|  | if(use\_sk\_surface){ |
|  | std::vector<sk\_sp<SkSurface>> surfaces = |
|  | BeginWriteAccess(final\_msaa\_count, surface\_props, update\_rect, |
|  | begin\_semaphores, end\_semaphores,&end\_state); |
|  | if(surfaces.empty()){ |
|  | LOG(ERROR)<<"Unable to initialize SkSurface"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedGaneshWriteAccess>( |
|  | base::PassKey<SkiaGaneshImageRepresentation>(),this, |
|  | std::move(surfaces), std::move(end\_state)); |
|  | } |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures = |
|  | BeginWriteAccess(begin\_semaphores, end\_semaphores,&end\_state); |
|  | if(promise\_image\_textures.empty()){ |
|  | LOG(ERROR)<<"Unable to initialize GrPromiseImageTexture"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedGaneshWriteAccess>( |
|  | base::PassKey<SkiaGaneshImageRepresentation>(),this, |
|  | std::move(promise\_image\_textures), std::move(end\_state)); |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedWriteAccess> |
|  | SkiaGaneshImageRepresentation::BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface){ |
|  | returnBeginScopedWriteAccess( |
|  | final\_msaa\_count, surface\_props, gfx::Rect(size()), begin\_semaphores, |
|  | end\_semaphores, allow\_uncleared, use\_sk\_surface); |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedWriteAccess> |
|  | SkiaGaneshImageRepresentation::BeginScopedWriteAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface){ |
|  | returnBeginScopedWriteAccess( |
|  | /\*final\_msaa\_count=\*/1,SkSurfaceProps(), begin\_semaphores, |
|  | end\_semaphores, allow\_uncleared, use\_sk\_surface); |
|  | } |
|  |  |
|  | SkiaGaneshImageRepresentation::ScopedGaneshReadAccess::ScopedGaneshReadAccess( |
|  | base::PassKey<SkiaGaneshImageRepresentation>/\\* pass\_key \*/, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures, |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state) |
|  | :ScopedReadAccess(representation, std::move(promise\_image\_textures)), |
|  | end\_state\_(std::move(end\_state)){ |
|  | DCHECK(!promise\_image\_textures\_.empty()); |
|  | } |
|  |  |
|  | SkiaGaneshImageRepresentation::ScopedGaneshReadAccess:: |
|  | ~ScopedGaneshReadAccess(){ |
|  | if(end\_state\_){ |
|  | NOTREACHED()<<"Before ending read access TakeEndState() must be called " |
|  | "and the result passed to skia to make sure all layout and " |
|  | "ownership transitions are done."; |
|  | } |
|  | } |
|  |  |
|  | sk\_sp<SkImage> |
|  | SkiaGaneshImageRepresentation::ScopedGaneshReadAccess::CreateSkImage( |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc, |
|  | SkImages::ReleaseContext release\_context){ |
|  | auto format = representation()->format(); |
|  | auto surface\_origin = representation()->surface\_origin(); |
|  | auto sk\_color\_space = |
|  | representation()->color\_space().GetAsFullRangeRGB().ToSkColorSpace(); |
|  | if(format.is\_single\_plane()\|\| format.PrefersExternalSampler()){ |
|  | DCHECK\_EQ(static\_cast<int>(promise\_image\_textures\_.size()),1); |
|  | auto alpha\_type = representation()->alpha\_type(); |
|  | auto color\_type = format.PrefersExternalSampler() |
|  | ?ToClosestSkColorTypeExternalSampler(format) |
|  | : viz::ToClosestSkColorType(format); |
|  | returnSkImages::BorrowTextureFrom( |
|  | context\_state->gr\_context(), promise\_image\_texture()->backendTexture(), |
|  | surface\_origin, color\_type, alpha\_type, sk\_color\_space, |
|  | texture\_release\_proc, release\_context); |
|  | }else{ |
|  | DCHECK\_EQ(static\_cast<int>(promise\_image\_textures\_.size()), |
|  | format.NumberOfPlanes()); |
|  | std::array<GrBackendTexture,SkYUVAInfo::kMaxPlanes> yuva\_textures; |
|  | // Get the texture per plane. |
|  | for(int plane\_index =0; plane\_index < format.NumberOfPlanes(); |
|  | plane\_index++){ |
|  | yuva\_textures\[plane\_index\]= |
|  | promise\_image\_texture(plane\_index)->backendTexture(); |
|  | } |
|  |  |
|  | SkISize sk\_size = gfx::SizeToSkISize(representation()->size()); |
|  | // TODO(crbug.com/41380578): This should really default to rec709. |
|  | SkYUVColorSpace yuv\_color\_space = kRec601\_SkYUVColorSpace; |
|  | representation()->color\_space().ToSkYUVColorSpace( |
|  | format.MultiplanarBitDepth(),&yuv\_color\_space); |
|  | SkYUVAInfo yuva\_info(sk\_size,ToSkYUVAPlaneConfig(format), |
|  | ToSkYUVASubsampling(format), yuv\_color\_space); |
|  | GrYUVABackendTextures yuva\_backend\_textures(yuva\_info, yuva\_textures.data(), |
|  | surface\_origin); |
|  | returnSkImages::TextureFromYUVATextures( |
|  | context\_state->gr\_context(), yuva\_backend\_textures, sk\_color\_space, |
|  | texture\_release\_proc, release\_context); |
|  | } |
|  | } |
|  |  |
|  | sk\_sp<SkImage> |
|  | SkiaGaneshImageRepresentation::ScopedGaneshReadAccess::CreateSkImageForPlane( |
|  | size\_t plane\_index, |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc, |
|  | SkImages::ReleaseContext release\_context){ |
|  | auto format = representation()->format(); |
|  | DCHECK(format.is\_multi\_plane()); |
|  | DCHECK\_EQ(static\_cast<int>(promise\_image\_textures\_.size()), |
|  | format.NumberOfPlanes()); |
|  |  |
|  | auto surface\_origin = representation()->surface\_origin(); |
|  | auto alpha\_type =SkAlphaType::kOpaque\_SkAlphaType; |
|  | auto color\_type = viz::ToClosestSkColorType(format, plane\_index); |
|  | returnSkImages::BorrowTextureFrom( |
|  | context\_state->gr\_context(), |
|  | promise\_image\_texture(plane\_index)->backendTexture(), surface\_origin, |
|  | color\_type, alpha\_type,/\*sk\_color\_space=\*/nullptr, texture\_release\_proc, |
|  | release\_context); |
|  | } |
|  |  |
|  | boolSkiaGaneshImageRepresentation::ScopedGaneshReadAccess:: |
|  | HasBackendSurfaceEndState(){ |
|  | return!!end\_state\_; |
|  | } |
|  |  |
|  | voidSkiaGaneshImageRepresentation::ScopedGaneshReadAccess:: |
|  | ApplyBackendSurfaceEndState(){ |
|  | if(!end\_state\_){ |
|  | return; |
|  | } |
|  | for(size\_t plane =0; plane < representation()->NumPlanesExpected(); |
|  | plane++){ |
|  | if(!ganesh\_representation()->gr\_context()->setBackendTextureState( |
|  | promise\_image\_texture(plane)->backendTexture(),\*end\_state\_)){ |
|  | LOG(ERROR)<<"setBackendTextureState() failed for plane: "<< plane; |
|  | } |
|  | } |
|  | end\_state\_ =nullptr; |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedReadAccess> |
|  | SkiaGaneshImageRepresentation::BeginScopedReadAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores){ |
|  | if(!IsCleared()){ |
|  | auto cr =ClearedRect(); |
|  | LOG(ERROR)<< base::StringPrintf( |
|  | "Attempt to read from an uninitialized SharedImage. " |
|  | "Initialized region: (%d, %d, %d, %d) Size: (%d, %d)", |
|  | cr.x(), cr.y(), cr.width(), cr.height(), size().width(), |
|  | size().height()); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | std::unique\_ptr<skgpu::MutableTextureState> end\_state; |
|  | std::vector<sk\_sp<GrPromiseImageTexture>> promise\_image\_textures = |
|  | BeginReadAccess(begin\_semaphores, end\_semaphores,&end\_state); |
|  | if(promise\_image\_textures.empty()){ |
|  | LOG(ERROR)<<"Unable to initialize GrPromiseImageTexture"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedGaneshReadAccess>( |
|  | base::PassKey<SkiaGaneshImageRepresentation>(),this, |
|  | std::move(promise\_image\_textures), std::move(end\_state)); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SkiaGraphiteImageRepresentation |
|  |  |
|  | SkiaGraphiteImageRepresentation::SkiaGraphiteImageRepresentation( |
|  | SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SkiaImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | SkiaGraphiteImageRepresentation::ScopedGraphiteWriteAccess:: |
|  | ScopedGraphiteWriteAccess( |
|  | base::PassKey<SkiaGraphiteImageRepresentation>/\\* pass\_key \*/, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<sk\_sp<SkSurface>> surfaces) |
|  | :ScopedWriteAccess(representation, std::move(surfaces)){ |
|  | CHECK(!surfaces\_.empty()); |
|  | } |
|  |  |
|  | SkiaGraphiteImageRepresentation::ScopedGraphiteWriteAccess:: |
|  | ScopedGraphiteWriteAccess( |
|  | base::PassKey<SkiaGraphiteImageRepresentation>/\\* pass\_key \*/, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> backend\_textures) |
|  | :ScopedWriteAccess(representation, std::move(backend\_textures)){ |
|  | CHECK(!graphite\_texture\_holders\_.empty()); |
|  | } |
|  |  |
|  | SkiaGraphiteImageRepresentation::ScopedGraphiteWriteAccess:: |
|  | ~ScopedGraphiteWriteAccess()=default; |
|  |  |
|  | boolSkiaGraphiteImageRepresentation::ScopedGraphiteWriteAccess:: |
|  | HasBackendSurfaceEndState(){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | // Graphite-Dawn backend handles Vulkan transitions by itself, so nothing to do |
|  | // here. |
|  | voidSkiaGraphiteImageRepresentation::ScopedGraphiteWriteAccess:: |
|  | ApplyBackendSurfaceEndState(){} |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedWriteAccess> |
|  | SkiaGraphiteImageRepresentation::BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const gfx::Rect& update\_rect, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface){ |
|  | if(allow\_uncleared !=AllowUnclearedAccess::kYes &&!IsCleared()){ |
|  | LOG(ERROR) |
|  | <<"Attempt to write to an uninitialized SharedImage. debug\_label: " |
|  | << debug\_label(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | if(surface\_origin()!= kTopLeft\_GrSurfaceOrigin){ |
|  | LOG(ERROR)<<"Skia write access is only allowed for top left origin " |
|  | "surfaces. debug\_label: " |
|  | << debug\_label(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | if(use\_sk\_surface){ |
|  | std::vector<sk\_sp<SkSurface>> surfaces = |
|  | BeginWriteAccess(surface\_props, update\_rect); |
|  | if(surfaces.empty()){ |
|  | LOG(ERROR)<<"Unable to initialize SkSurface"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedGraphiteWriteAccess>( |
|  | base::PassKey<SkiaGraphiteImageRepresentation>(),this, |
|  | std::move(surfaces)); |
|  | } |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures = |
|  | BeginWriteAccess(); |
|  | if(graphite\_textures.empty()){ |
|  | LOG(ERROR)<<"Unable to initialize graphite::BackendTextures"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedGraphiteWriteAccess>( |
|  | base::PassKey<SkiaGraphiteImageRepresentation>(),this, |
|  | graphite\_textures); |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedWriteAccess> |
|  | SkiaGraphiteImageRepresentation::BeginScopedWriteAccess( |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface){ |
|  | returnBeginScopedWriteAccess( |
|  | final\_msaa\_count, surface\_props, gfx::Rect(size()), begin\_semaphores, |
|  | end\_semaphores, allow\_uncleared, use\_sk\_surface); |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedWriteAccess> |
|  | SkiaGraphiteImageRepresentation::BeginScopedWriteAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | bool use\_sk\_surface){ |
|  | returnBeginScopedWriteAccess( |
|  | /\*final\_msaa\_count=\*/1,SkSurfaceProps(), begin\_semaphores, |
|  | end\_semaphores, allow\_uncleared, use\_sk\_surface); |
|  | } |
|  |  |
|  | SkiaGraphiteImageRepresentation::ScopedGraphiteReadAccess:: |
|  | ScopedGraphiteReadAccess( |
|  | base::PassKey<SkiaGraphiteImageRepresentation>/\\* pass\_key \*/, |
|  | SkiaImageRepresentation\* representation, |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures) |
|  | :ScopedReadAccess(representation, graphite\_textures){ |
|  | CHECK(!graphite\_texture\_holders\_.empty()); |
|  | } |
|  |  |
|  | SkiaGraphiteImageRepresentation::ScopedGraphiteReadAccess:: |
|  | ~ScopedGraphiteReadAccess()=default; |
|  |  |
|  | sk\_sp<SkImage> |
|  | SkiaGraphiteImageRepresentation::ScopedGraphiteReadAccess::CreateSkImage( |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc, |
|  | SkImages::ReleaseContext release\_context){ |
|  | auto format = representation()->format(); |
|  | auto sk\_color\_space = |
|  | representation()->color\_space().GetAsFullRangeRGB().ToSkColorSpace(); |
|  | auto\* recorder = context\_state->gpu\_main\_graphite\_recorder(); |
|  |  |
|  | auto\[wrapped\_release\_proc, wrapped\_release\_context\]= |
|  | CreateGraphiteSkImageReleaseProc(texture\_release\_proc, release\_context, |
|  | graphite\_texture\_holders\_); |
|  |  |
|  | if(format.is\_single\_plane()\|\| format.PrefersExternalSampler()){ |
|  | CHECK\_EQ(static\_cast<int>(graphite\_texture\_holders\_.size()),1); |
|  | auto alpha\_type = representation()->alpha\_type(); |
|  | auto color\_type = format.PrefersExternalSampler() |
|  | ?ToClosestSkColorTypeExternalSampler(format) |
|  | : viz::ToClosestSkColorType(format); |
|  | auto origin = representation()->surface\_origin()== kTopLeft\_GrSurfaceOrigin |
|  | ? skgpu::Origin::kTopLeft |
|  | : skgpu::Origin::kBottomLeft; |
|  | returnSkImages::WrapTexture(recorder, graphite\_texture(), color\_type, |
|  | alpha\_type, sk\_color\_space, origin, |
|  | wrapped\_release\_proc, wrapped\_release\_context); |
|  | }else{ |
|  | CHECK\_EQ(static\_cast<int>(graphite\_texture\_holders\_.size()), |
|  | format.NumberOfPlanes()); |
|  | SkISize sk\_size = gfx::SizeToSkISize(representation()->size()); |
|  | // TODO(crbug.com/41380578): This should really default to rec709. |
|  | SkYUVColorSpace yuv\_color\_space = kRec601\_SkYUVColorSpace; |
|  | representation()->color\_space().ToSkYUVColorSpace( |
|  | format.MultiplanarBitDepth(),&yuv\_color\_space); |
|  | SkYUVAInfo yuva\_info(sk\_size,ToSkYUVAPlaneConfig(format), |
|  | ToSkYUVASubsampling(format), yuv\_color\_space); |
|  | std::vector<skgpu::graphite::BackendTexture> backend\_textures( |
|  | graphite\_texture\_holders\_.size()); |
|  | for(int i =0; i < format.NumberOfPlanes();++i){ |
|  | backend\_textures\[i\]= graphite\_texture\_holders\_\[i\]->texture(); |
|  | } |
|  | skgpu::graphite::YUVABackendTextures yuva\_backend\_textures( |
|  | yuva\_info, backend\_textures); |
|  | returnSkImages::TextureFromYUVATextures( |
|  | recorder, yuva\_backend\_textures, sk\_color\_space, wrapped\_release\_proc, |
|  | wrapped\_release\_context); |
|  | } |
|  | } |
|  |  |
|  | sk\_sp<SkImage>SkiaGraphiteImageRepresentation::ScopedGraphiteReadAccess:: |
|  | CreateSkImageForPlane(size\_t plane\_index, |
|  | SharedContextState\* context\_state, |
|  | SkImages::TextureReleaseProc texture\_release\_proc, |
|  | SkImages::ReleaseContext release\_context){ |
|  | auto\[wrapped\_release\_proc, wrapped\_release\_context\]= |
|  | CreateGraphiteSkImageReleaseProc(texture\_release\_proc, release\_context, |
|  | {graphite\_texture\_holder(plane\_index)}); |
|  | auto format = representation()->format(); |
|  | CHECK(format.is\_multi\_plane()); |
|  | CHECK\_EQ(static\_cast<int>(graphite\_texture\_holders\_.size()), |
|  | format.NumberOfPlanes()); |
|  | auto alpha\_type =SkAlphaType::kOpaque\_SkAlphaType; |
|  | auto color\_type = viz::ToClosestSkColorType(format, plane\_index); |
|  | returnSkImages::WrapTexture(context\_state->gpu\_main\_graphite\_recorder(), |
|  | graphite\_texture(plane\_index), color\_type, |
|  | alpha\_type,/\*colorSpace=\*/nullptr, |
|  | wrapped\_release\_proc, wrapped\_release\_context); |
|  | } |
|  |  |
|  | boolSkiaGraphiteImageRepresentation::ScopedGraphiteReadAccess:: |
|  | HasBackendSurfaceEndState(){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | // Graphite-Dawn backend handles Vulkan transitions by itself, so nothing to do |
|  | // here. |
|  | voidSkiaGraphiteImageRepresentation::ScopedGraphiteReadAccess:: |
|  | ApplyBackendSurfaceEndState(){} |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation::ScopedReadAccess> |
|  | SkiaGraphiteImageRepresentation::BeginScopedReadAccess( |
|  | std::vector<GrBackendSemaphore>\* begin\_semaphores, |
|  | std::vector<GrBackendSemaphore>\* end\_semaphores){ |
|  | if(!IsCleared()){ |
|  | auto cr =ClearedRect(); |
|  | LOG(ERROR)<< base::StringPrintf( |
|  | "Attempt to read from an uninitialized SharedImage. " |
|  | "Initialized region: (%d, %d, %d, %d) Size: (%d, %d) Debug Label: %s", |
|  | cr.x(), cr.y(), cr.width(), cr.height(), size().width(), |
|  | size().height(), debug\_label()); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | std::vector<scoped\_refptr<GraphiteTextureHolder>> graphite\_textures = |
|  | BeginReadAccess(); |
|  | if(graphite\_textures.empty()){ |
|  | LOG(ERROR)<<"Unable to initialize graphite::BackendTextures"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedGraphiteReadAccess>( |
|  | base::PassKey<SkiaGraphiteImageRepresentation>(),this, |
|  | graphite\_textures); |
|  | } |
|  |  |
|  | std::string SkiaGraphiteImageRepresentation::WrappedTextureDebugLabel( |
|  | int plane)const{ |
|  | std::string debug\_label; |
|  | if(format().is\_single\_plane()){ |
|  | debug\_label = base::StringPrintf("%s\_%s", backing()->GetName(), |
|  | backing()->debug\_label().c\_str()); |
|  | }else{ |
|  | debug\_label = base::StringPrintf("%s\_%s\_Plane%d", backing()->GetName(), |
|  | backing()->debug\_label().c\_str(), plane); |
|  | } |
|  | return debug\_label; |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // WebNNTensorRepresentation |
|  |  |
|  | WebNNTensorRepresentation::ScopedAccess::ScopedAccess( |
|  | base::PassKey<WebNNTensorRepresentation>/\\* pass\_key \*/, |
|  | WebNNTensorRepresentation\* representation, |
|  | AccessMode access\_mode) |
|  | :ScopedAccessBase(representation, access\_mode){} |
|  |  |
|  | WebNNTensorRepresentation::ScopedAccess::~ScopedAccess(){ |
|  | representation()->EndAccess(); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | scoped\_refptr<gfx::D3DSharedFence> |
|  | WebNNTensorRepresentation::ScopedAccess::GetAcquireFence()const{ |
|  | return representation()->GetAcquireFence(); |
|  | } |
|  | voidWebNNTensorRepresentation::ScopedAccess::SetReleaseFence( |
|  | scoped\_refptr<gfx::D3DSharedFence> release\_fence){ |
|  | representation()->SetReleaseFence(std::move(release\_fence)); |
|  | } |
|  | #endif |
|  |  |
|  | std::unique\_ptr<WebNNTensorRepresentation::ScopedAccess> |
|  | WebNNTensorRepresentation::BeginScopedAccess(){ |
|  | if(!BeginAccess()){ |
|  | returnnullptr; |
|  | } |
|  | return std::make\_unique<ScopedAccess>( |
|  | base::PassKey<WebNNTensorRepresentation>(),this,AccessMode::kWrite); |
|  | } |
|  |  |
|  | boolWebNNTensorRepresentation::is\_thread\_safe()const{ |
|  | return backing()->is\_thread\_safe(); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | Microsoft::WRL::ComPtr<ID3D12Resource> |
|  | WebNNTensorRepresentation::GetD3D12Buffer()const{ |
|  | NOTREACHED(); |
|  | } |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | IOSurfaceRefWebNNTensorRepresentation::GetIOSurface()const{ |
|  | NOTREACHED(); |
|  | } |
|  | #endif// BUILDFLAG(IS\_APPLE) |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // OverlayImageRepresentation |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | AHardwareBuffer\*OverlayImageRepresentation::GetAHardwareBuffer(){ |
|  | NOTREACHED(); |
|  | } |
|  | std::unique\_ptr<base::android::ScopedHardwareBufferFenceSync> |
|  | OverlayImageRepresentation::GetAHardwareBufferFenceSync(){ |
|  | NOTREACHED(); |
|  | } |
|  | #elif BUILDFLAG(IS\_OZONE) |
|  | scoped\_refptr<gfx::NativePixmap>OverlayImageRepresentation::GetNativePixmap(){ |
|  | return backing()->GetNativePixmap(); |
|  | } |
|  | #elif BUILDFLAG(IS\_WIN) |
|  | std::optional<gl::DCLayerOverlayImage> |
|  | OverlayImageRepresentation::GetDCLayerOverlayImage(){ |
|  | NOTREACHED(); |
|  | } |
|  | #elif BUILDFLAG(IS\_APPLE) |
|  | gfx::ScopedIOSurfaceOverlayImageRepresentation::GetIOSurface()const{ |
|  | return gfx::ScopedIOSurface(); |
|  | } |
|  | std::vector<gfx::MTLSharedEventFence> |
|  | OverlayImageRepresentation::GetBackpressureFences()const{ |
|  | return{}; |
|  | } |
|  | boolOverlayImageRepresentation::IsInUseByWindowServer()const{ |
|  | returnfalse; |
|  | } |
|  | #endif |
|  |  |
|  | OverlayImageRepresentation::ScopedReadAccess::ScopedReadAccess( |
|  | base::PassKey<OverlayImageRepresentation> pass\_key, |
|  | OverlayImageRepresentation\* representation, |
|  | gfx::GpuFenceHandle acquire\_fence) |
|  | :ScopedAccessBase(representation,AccessMode::kRead), |
|  | acquire\_fence\_(std::move(acquire\_fence)){} |
|  |  |
|  | OverlayImageRepresentation::ScopedReadAccess::~ScopedReadAccess(){ |
|  | representation()->EndReadAccess(std::move(release\_fence\_)); |
|  | } |
|  |  |
|  | std::unique\_ptr<OverlayImageRepresentation::ScopedReadAccess> |
|  | OverlayImageRepresentation::BeginScopedReadAccess(){ |
|  | if(!IsCleared()){ |
|  | LOG(ERROR) |
|  | <<"Attempt to read from an uninitialized SharedImage. debug\_label: " |
|  | << debug\_label(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | gfx::GpuFenceHandle acquire\_fence; |
|  | if(!BeginReadAccess(acquire\_fence)){ |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedReadAccess>( |
|  | base::PassKey<OverlayImageRepresentation>(),this, |
|  | std::move(acquire\_fence)); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // DawnImageRepresentation |
|  |  |
|  | DawnImageRepresentation::ScopedAccess::ScopedAccess( |
|  | base::PassKey<DawnImageRepresentation>/\\* pass\_key \*/, |
|  | DawnImageRepresentation\* representation, |
|  | wgpu::Texture texture, |
|  | AccessMode access\_mode) |
|  | :ScopedAccessBase(representation, access\_mode), |
|  | texture\_(std::move(texture)){} |
|  |  |
|  | DawnImageRepresentation::ScopedAccess::~ScopedAccess(){ |
|  | representation()->EndAccess(); |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnImageRepresentation::ScopedAccess> |
|  | DawnImageRepresentation::BeginScopedAccess( |
|  | wgpu::TextureUsage usage, |
|  | AllowUnclearedAccess allow\_uncleared){ |
|  | returnBeginScopedAccess(usage, wgpu::TextureUsage::None, allow\_uncleared, |
|  | gfx::Rect(size())); |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnImageRepresentation::ScopedAccess> |
|  | DawnImageRepresentation::BeginScopedAccess( |
|  | wgpu::TextureUsage usage, |
|  | wgpu::TextureUsage internal\_usage, |
|  | AllowUnclearedAccess allow\_uncleared){ |
|  | returnBeginScopedAccess(usage, internal\_usage, allow\_uncleared, |
|  | gfx::Rect(size())); |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnImageRepresentation::ScopedAccess> |
|  | DawnImageRepresentation::BeginScopedAccess(wgpu::TextureUsage usage, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | const gfx::Rect& update\_rect){ |
|  | returnBeginScopedAccess(usage, wgpu::TextureUsage::None, allow\_uncleared, |
|  | update\_rect); |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnImageRepresentation::ScopedAccess> |
|  | DawnImageRepresentation::BeginScopedAccess(wgpu::TextureUsage usage, |
|  | wgpu::TextureUsage internal\_usage, |
|  | AllowUnclearedAccess allow\_uncleared, |
|  | const gfx::Rect& update\_rect){ |
|  | if(allow\_uncleared !=AllowUnclearedAccess::kYes &&!IsCleared()){ |
|  | LOG(ERROR) |
|  | <<"Attempt to access an uninitialized SharedImage. debug\_label: " |
|  | << debug\_label(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | wgpu::Texture texture =BeginAccess(usage, internal\_usage, update\_rect); |
|  | if(!texture){ |
|  | LOG(ERROR)<<"Error creating wgpu::Texture"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | AccessMode access\_mode; |
|  | if(usage & kWriteUsage){ |
|  | access\_mode =AccessMode::kWrite; |
|  | }else{ |
|  | access\_mode =AccessMode::kRead; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedAccess>( |
|  | base::PassKey<DawnImageRepresentation>(),this, std::move(texture), |
|  | access\_mode); |
|  | } |
|  |  |
|  | wgpu::TextureDawnImageRepresentation::BeginAccess( |
|  | wgpu::TextureUsage usage, |
|  | wgpu::TextureUsage internal\_usage, |
|  | const gfx::Rect& update\_rect){ |
|  | returnthis->BeginAccess(usage, internal\_usage); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // DawnBufferRepresentation |
|  |  |
|  | DawnBufferRepresentation::ScopedAccess::ScopedAccess( |
|  | base::PassKey<DawnBufferRepresentation>/\\* pass\_key \*/, |
|  | DawnBufferRepresentation\* representation, |
|  | wgpu::Buffer buffer, |
|  | AccessMode access\_mode) |
|  | :ScopedAccessBase(representation, access\_mode), |
|  | buffer\_(std::move(buffer)){} |
|  |  |
|  | DawnBufferRepresentation::ScopedAccess::~ScopedAccess(){ |
|  | representation()->EndAccess(); |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnBufferRepresentation::ScopedAccess> |
|  | DawnBufferRepresentation::BeginScopedAccess(wgpu::BufferUsage usage){ |
|  | wgpu::Buffer buffer =BeginAccess(usage); |
|  | if(!buffer){ |
|  | LOG(ERROR)<<"Error creating wgpu::Buffer"; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedAccess>( |
|  | base::PassKey<DawnBufferRepresentation>(),this, std::move(buffer), |
|  | AccessMode::kWrite); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // SharedImageRepresentationFactoryRef |
|  |  |
|  | SharedImageRepresentationFactoryRef::SharedImageRepresentationFactoryRef( |
|  | SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker, |
|  | bool is\_primary) |
|  | :SharedImageRepresentation(manager, backing, tracker), |
|  | is\_primary\_(is\_primary){ |
|  | // If this is secondary reference, we need to notify SharedImageBacking that |
|  | // it can significantly outlive its owning SharedImageFactory and can't rely |
|  | // on it for operation. |
|  | if(!is\_primary){ |
|  | backing->OnAddSecondaryReference(); |
|  | } |
|  | } |
|  |  |
|  | SharedImageRepresentationFactoryRef::~SharedImageRepresentationFactoryRef(){ |
|  | // Only primary refs provide link to the owning SharedImageFactory. |
|  | if(is\_primary\_){ |
|  | backing()->MarkForDestruction(); |
|  | } |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // MemoryImageRepresentation |
|  |  |
|  | MemoryImageRepresentation::ScopedReadAccess::ScopedReadAccess( |
|  | base::PassKey<MemoryImageRepresentation> pass\_key, |
|  | MemoryImageRepresentation\* representation, |
|  | SkPixmap pixmap) |
|  | :ScopedAccessBase(representation,AccessMode::kRead), pixmap\_(pixmap){} |
|  |  |
|  | MemoryImageRepresentation::ScopedReadAccess::~ScopedReadAccess()=default; |
|  |  |
|  | std::unique\_ptr<MemoryImageRepresentation::ScopedReadAccess> |
|  | MemoryImageRepresentation::BeginScopedReadAccess(){ |
|  | return std::make\_unique<ScopedReadAccess>( |
|  | base::PassKey<MemoryImageRepresentation>(),this,BeginReadAccess()); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // RasterImageRepresentation |
|  |  |
|  | RasterImageRepresentation::ScopedReadAccess::ScopedReadAccess( |
|  | base::PassKey<RasterImageRepresentation> pass\_key, |
|  | RasterImageRepresentation\* representation, |
|  | const cc::PaintOpBuffer\* paint\_op\_buffer, |
|  | const std::optional<SkColor4f>& clear\_color) |
|  | :ScopedAccessBase(representation,AccessMode::kRead), |
|  | paint\_op\_buffer\_(paint\_op\_buffer), |
|  | clear\_color\_(clear\_color){} |
|  |  |
|  | RasterImageRepresentation::ScopedReadAccess::~ScopedReadAccess(){ |
|  | representation()->EndReadAccess(); |
|  | } |
|  |  |
|  | RasterImageRepresentation::ScopedWriteAccess::ScopedWriteAccess( |
|  | base::PassKey<RasterImageRepresentation> pass\_key, |
|  | RasterImageRepresentation\* representation, |
|  | cc::PaintOpBuffer\* paint\_op\_buffer) |
|  | :ScopedAccessBase(representation,AccessMode::kWrite), |
|  | paint\_op\_buffer\_(paint\_op\_buffer){} |
|  |  |
|  | RasterImageRepresentation::ScopedWriteAccess::~ScopedWriteAccess(){ |
|  | representation()->EndWriteAccess(std::move(callback\_)); |
|  | } |
|  |  |
|  | std::unique\_ptr<RasterImageRepresentation::ScopedReadAccess> |
|  | RasterImageRepresentation::BeginScopedReadAccess(){ |
|  | std::optional<SkColor4f> clear\_color; |
|  | auto\* paint\_op\_buffer =BeginReadAccess(clear\_color); |
|  | if(!paint\_op\_buffer){ |
|  | returnnullptr; |
|  | } |
|  | return std::make\_unique<ScopedReadAccess>( |
|  | base::PassKey<RasterImageRepresentation>(),this, paint\_op\_buffer, |
|  | clear\_color); |
|  | } |
|  |  |
|  | std::unique\_ptr<RasterImageRepresentation::ScopedWriteAccess> |
|  | RasterImageRepresentation::BeginScopedWriteAccess( |
|  | scoped\_refptr<SharedContextState> context\_state, |
|  | int final\_msaa\_count, |
|  | constSkSurfaceProps& surface\_props, |
|  | const std::optional<SkColor4f>& clear\_color, |
|  | bool visible){ |
|  | return std::make\_unique<ScopedWriteAccess>( |
|  | base::PassKey<RasterImageRepresentation>(),this, |
|  | BeginWriteAccess(std::move(context\_state), final\_msaa\_count, |
|  | surface\_props, clear\_color, visible)); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // VideoImageRepresentation |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | D3D11TextureAndArrayIndex::D3D11TextureAndArrayIndex( |
|  | Microsoft::WRL::ComPtr<ID3D11Texture2D> texture, |
|  | size\_t array\_index) |
|  | : texture(std::move(texture)), array\_index(array\_index){} |
|  |  |
|  | D3D11TextureAndArrayIndex::D3D11TextureAndArrayIndex( |
|  | const D3D11TextureAndArrayIndex& other)=default; |
|  |  |
|  | D3D11TextureAndArrayIndex::D3D11TextureAndArrayIndex( |
|  | D3D11TextureAndArrayIndex&& other)=default; |
|  |  |
|  | D3D11TextureAndArrayIndex::~D3D11TextureAndArrayIndex()=default; |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | VideoImageRepresentation::VideoImageRepresentation(SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker) |
|  | :SharedImageRepresentation(manager, backing, tracker){} |
|  |  |
|  | VideoImageRepresentation::~VideoImageRepresentation()=default; |
|  |  |
|  | VideoImageRepresentation::ScopedWriteAccess::ScopedWriteAccess( |
|  | base::PassKey<VideoImageRepresentation>/\\* pass\_key \*/, |
|  | VideoImageRepresentation\* representation) |
|  | :ScopedAccessBase(representation,AccessMode::kWrite){} |
|  |  |
|  | VideoImageRepresentation::ScopedWriteAccess::~ScopedWriteAccess(){ |
|  | representation()->EndWriteAccess(); |
|  | } |
|  |  |
|  | std::unique\_ptr<VideoImageRepresentation::ScopedWriteAccess> |
|  | VideoImageRepresentation::BeginScopedWriteAccess(){ |
|  | if(!BeginWriteAccess()){ |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedWriteAccess>( |
|  | base::PassKey<VideoImageRepresentation>(),this); |
|  | } |
|  | VideoImageRepresentation::ScopedReadAccess::ScopedReadAccess( |
|  | base::PassKey<VideoImageRepresentation>/\\* pass\_key \*/, |
|  | VideoImageRepresentation\* representation) |
|  | :ScopedAccessBase(representation,AccessMode::kWrite){} |
|  |  |
|  | VideoImageRepresentation::ScopedReadAccess::~ScopedReadAccess(){ |
|  | representation()->EndReadAccess(); |
|  | } |
|  |  |
|  | std::unique\_ptr<VideoImageRepresentation::ScopedReadAccess> |
|  | VideoImageRepresentation::BeginScopedReadAccess(){ |
|  | if(!BeginReadAccess()){ |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedReadAccess>( |
|  | base::PassKey<VideoImageRepresentation>(),this); |
|  | } |
|  |  |
|  | /////////////////////////////////////////////////////////////////////////////// |
|  | // VulkanImageRepresentation |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | VulkanImageRepresentation::VulkanImageRepresentation( |
|  | SharedImageManager\* manager, |
|  | SharedImageBacking\* backing, |
|  | MemoryTypeTracker\* tracker, |
|  | std::unique\_ptr<gpu::VulkanImage> vulkan\_image, |
|  | gpu::VulkanDeviceQueue\* vulkan\_device\_queue, |
|  | gpu::VulkanImplementation& vulkan\_impl) |
|  | :SharedImageRepresentation(manager, backing, tracker), |
|  | vulkan\_image\_(std::move(vulkan\_image)), |
|  | vulkan\_device\_queue\_(vulkan\_device\_queue), |
|  | vulkan\_impl\_(vulkan\_impl){} |
|  |  |
|  | VulkanImageRepresentation::~VulkanImageRepresentation(){ |
|  | vulkan\_device\_queue\_->GetFenceHelper() |
|  | ->EnqueueVulkanObjectCleanupForSubmittedWork<gpu::VulkanImage>( |
|  | std::move(vulkan\_image\_)); |
|  | } |
|  |  |
|  | VulkanImageRepresentation::ScopedAccess::ScopedAccess( |
|  | VulkanImageRepresentation\* representation, |
|  | AccessMode access\_mode, |
|  | std::vector<VkSemaphore> begin\_semaphores, |
|  | VkSemaphore end\_semaphore) |
|  | :ScopedAccessBase(representation, access\_mode), |
|  | is\_read\_only\_(access\_mode ==AccessMode::kRead), |
|  | begin\_semaphores\_(begin\_semaphores), |
|  | end\_semaphore\_(end\_semaphore){} |
|  |  |
|  | VulkanImageRepresentation::ScopedAccess::~ScopedAccess(){ |
|  | representation()->EndAccess(is\_read\_only\_, end\_semaphore\_); |
|  |  |
|  | auto\* fence\_helper = representation()->vulkan\_device\_queue\_->GetFenceHelper(); |
|  | fence\_helper->EnqueueSemaphoresCleanupForSubmittedWork( |
|  | std::move(begin\_semaphores\_)); |
|  | fence\_helper->EnqueueSemaphoreCleanupForSubmittedWork(end\_semaphore\_); |
|  | } |
|  |  |
|  | gpu::VulkanImage&VulkanImageRepresentation::GetVulkanImage(){ |
|  | return\*vulkan\_image\_; |
|  | } |
|  |  |
|  | gpu::VulkanImage&VulkanImageRepresentation::ScopedAccess::GetVulkanImage(){ |
|  | return representation()->GetVulkanImage(); |
|  | } |
|  |  |
|  | std::unique\_ptr<VulkanImageRepresentation::ScopedAccess> |
|  | VulkanImageRepresentation::BeginScopedAccess( |
|  | AccessMode access\_mode, |
|  | std::vector<VkSemaphore>& begin\_semaphores, |
|  | std::vector<VkSemaphore>& end\_semaphores){ |
|  | if(!BeginAccess(access\_mode, begin\_semaphores, end\_semaphores)){ |
|  | returnnullptr; |
|  | } |
|  |  |
|  | VkSemaphore end\_semaphore = VK\_NULL\_HANDLE; |
|  | if(!end\_semaphores.empty()){ |
|  | end\_semaphore = end\_semaphores.back(); |
|  | } |
|  |  |
|  | return std::make\_unique<ScopedAccess>(this, access\_mode, begin\_semaphores, |
|  | end\_semaphore); |
|  | } |
|  | #endif |
|  |  |
|  | }// namespace gpu |