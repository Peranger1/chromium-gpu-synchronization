[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [2a31372a612baaad9534cec8cc672dfab710b7b8](https://chromium.googlesource.com/chromium/src/+/2a31372a612baaad9534cec8cc672dfab710b7b8)/ [.](https://chromium.googlesource.com/chromium/src/+/2a31372a612baaad9534cec8cc672dfab710b7b8/)/ [components](https://chromium.googlesource.com/chromium/src/+/2a31372a612baaad9534cec8cc672dfab710b7b8/components)/ [viz](https://chromium.googlesource.com/chromium/src/+/2a31372a612baaad9534cec8cc672dfab710b7b8/components/viz)/ [service](https://chromium.googlesource.com/chromium/src/+/2a31372a612baaad9534cec8cc672dfab710b7b8/components/viz/service)/ [display\_embedder](https://chromium.googlesource.com/chromium/src/+/2a31372a612baaad9534cec8cc672dfab710b7b8/components/viz/service/display_embedder)/skia\_output\_surface\_impl.cc

blob: a3f5121727fb0cca0ab3eed6f912b4af5fcc6a99 \[ [file](https://chromium.googlesource.com/chromium/src/+/2a31372a612baaad9534cec8cc672dfab710b7b8/components/viz/service/display_embedder/skia_output_surface_impl.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors. All rights reserved. |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"components/viz/service/display\_embedder/skia\_output\_surface\_impl.h" |
|  |  |
|  | #include<memory> |
|  | #include<utility> |
|  | #include<vector> |
|  |  |
|  | #include"base/bind.h" |
|  | #include"base/callback\_helpers.h" |
|  | #include"base/no\_destructor.h" |
|  | #include"base/synchronization/waitable\_event.h" |
|  | #include"base/threading/thread\_task\_runner\_handle.h" |
|  | #include"base/time/time.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/frame\_sinks/begin\_frame\_source.h" |
|  | #include"components/viz/common/frame\_sinks/copy\_output\_request.h" |
|  | #include"components/viz/common/frame\_sinks/copy\_output\_util.h" |
|  | #include"components/viz/common/resources/resource\_format\_utils.h" |
|  | #include"components/viz/service/display/external\_use\_client.h" |
|  | #include"components/viz/service/display/output\_surface\_client.h" |
|  | #include"components/viz/service/display/output\_surface\_frame.h" |
|  | #include"components/viz/service/display/overlay\_candidate.h" |
|  | #include"components/viz/service/display\_embedder/image\_context\_impl.h" |
|  | #include"components/viz/service/display\_embedder/skia\_output\_surface\_dependency.h" |
|  | #include"components/viz/service/display\_embedder/skia\_output\_surface\_impl\_on\_gpu.h" |
|  | #include"gpu/command\_buffer/common/swap\_buffers\_complete\_params.h" |
|  | #include"gpu/command\_buffer/service/scheduler.h" |
|  | #include"gpu/command\_buffer/service/shared\_image\_factory.h" |
|  | #include"gpu/command\_buffer/service/shared\_image\_representation.h" |
|  | #include"gpu/command\_buffer/service/skia\_utils.h" |
|  | #include"gpu/config/gpu\_finch\_features.h" |
|  | #include"gpu/ipc/service/context\_url.h" |
|  | #include"gpu/ipc/single\_task\_sequence.h" |
|  | #include"gpu/vulkan/buildflags.h" |
|  | #include"skia/buildflags.h" |
|  | #include"skia/ext/legacy\_display\_globals.h" |
|  | #include"third\_party/skia/include/gpu/GrYUVABackendTextures.h" |
|  | #include"ui/gfx/skia\_util.h" |
|  | #include"ui/gl/gl\_context.h" |
|  | #include"ui/gl/gl\_gl\_api\_implementation.h" |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | #include"components/viz/common/gpu/vulkan\_context\_provider.h" |
|  | #include"gpu/vulkan/vulkan\_device\_queue.h" |
|  | #endif// BUILDFLAG(ENABLE\_VULKAN) |
|  |  |
|  | #if defined(OS\_WIN) |
|  | #include"components/viz/service/display/dc\_layer\_overlay.h" |
|  | #endif |
|  |  |
|  | namespace viz { |
|  |  |
|  | namespace{ |
|  |  |
|  | sk\_sp<SkPromiseImageTexture>Fulfill(void\* texture\_context){ |
|  | DCHECK(texture\_context); |
|  | auto\* image\_context =static\_cast<ImageContextImpl\*>(texture\_context); |
|  | return sk\_ref\_sp(image\_context->promise\_image\_texture()); |
|  | } |
|  |  |
|  | gpu::ContextUrl&GetActiveUrl(){ |
|  | static base::NoDestructor<gpu::ContextUrl> active\_url( |
|  | GURL("chrome://gpu/SkiaRenderer")); |
|  | return\*active\_url; |
|  | } |
|  |  |
|  | OutputSurface::TypeGetOutputSurfaceType(SkiaOutputSurfaceDependency\* deps){ |
|  | // TODO(penghuang): Support more types. |
|  | return deps->IsUsingVulkan()?OutputSurface::Type::kVulkan |
|  | :OutputSurface::Type::kOpenGL; |
|  | } |
|  |  |
|  | }// namespace |
|  |  |
|  | SkiaOutputSurfaceImpl::ScopedPaint::ScopedPaint( |
|  | SkDeferredDisplayListRecorder\* root\_recorder) |
|  | : recorder\_(root\_recorder), render\_pass\_id\_(0){} |
|  |  |
|  | SkiaOutputSurfaceImpl::ScopedPaint::ScopedPaint( |
|  | SkSurfaceCharacterization characterization) |
|  | :ScopedPaint(characterization,AggregatedRenderPassId(0), gpu::Mailbox()){ |
|  | } |
|  |  |
|  | SkiaOutputSurfaceImpl::ScopedPaint::ScopedPaint( |
|  | SkSurfaceCharacterization characterization, |
|  | AggregatedRenderPassId render\_pass\_id, |
|  | gpu::Mailbox mailbox) |
|  | : render\_pass\_id\_(render\_pass\_id), mailbox\_(mailbox){ |
|  | recorder\_storage\_.emplace(characterization); |
|  | recorder\_ =&recorder\_storage\_.value(); |
|  | } |
|  |  |
|  | SkiaOutputSurfaceImpl::ScopedPaint::~ScopedPaint()=default; |
|  |  |
|  | SkiaOutputSurfaceImpl::FrameBufferDamageTracker::FrameBufferDamageTracker( |
|  | size\_t number\_of\_buffers) |
|  | : number\_of\_buffers\_(number\_of\_buffers){} |
|  |  |
|  | SkiaOutputSurfaceImpl::FrameBufferDamageTracker::~FrameBufferDamageTracker()= |
|  | default; |
|  |  |
|  | voidSkiaOutputSurfaceImpl::FrameBufferDamageTracker::ReallocatedFrameBuffers( |
|  | const gfx::Size& frame\_buffer\_size){ |
|  | frame\_buffer\_size\_ = frame\_buffer\_size; |
|  | damage\_between\_frames\_.clear(); |
|  | cached\_current\_damage\_.reset(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::FrameBufferDamageTracker::SwappedWithDamage( |
|  | const gfx::Rect& damage){ |
|  | damage\_between\_frames\_.push\_back(damage); |
|  | // Keep at most \`number\_of\_buffers\_\` frames. |
|  | if(damage\_between\_frames\_.size()>= number\_of\_buffers\_){ |
|  | damage\_between\_frames\_.pop\_front(); |
|  | } |
|  | cached\_current\_damage\_.reset(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::FrameBufferDamageTracker::SkippedSwapWithDamage( |
|  | const gfx::Rect& damage){ |
|  | if(!damage\_between\_frames\_.empty()){ |
|  | damage\_between\_frames\_.back().Union(damage); |
|  | cached\_current\_damage\_.reset(); |
|  | }else{ |
|  | // First frame after \`ReallocatedFrameBuffers already has full damage. |
|  | // So no need to keep track of it with another entry, which would violate |
|  | // the condition the deque size is at most \`number\_of\_buffers\_ - 1\`. |
|  | } |
|  | } |
|  |  |
|  | gfx::Rect |
|  | SkiaOutputSurfaceImpl::FrameBufferDamageTracker::GetCurrentFrameBufferDamage() |
|  | const{ |
|  | if(!cached\_current\_damage\_) |
|  | cached\_current\_damage\_ =ComputeCurrentFrameBufferDamage(); |
|  | return\*cached\_current\_damage\_; |
|  | } |
|  |  |
|  | gfx::RectSkiaOutputSurfaceImpl::FrameBufferDamageTracker:: |
|  | ComputeCurrentFrameBufferDamage()const{ |
|  | // First few frames after \`ReallocatedFrameBuffers\`. |
|  | if(damage\_between\_frames\_.size()< number\_of\_buffers\_ -1){ |
|  | return gfx::Rect(frame\_buffer\_size\_); |
|  | } |
|  |  |
|  | gfx::Rect result; |
|  | for(auto& damage : damage\_between\_frames\_){ |
|  | result.Union(damage); |
|  | } |
|  | return result; |
|  | } |
|  |  |
|  | // static |
|  | std::unique\_ptr<SkiaOutputSurface>SkiaOutputSurfaceImpl::Create( |
|  | DisplayCompositorMemoryAndTaskController\* display\_controller, |
|  | constRendererSettings& renderer\_settings, |
|  | constDebugRendererSettings\* debug\_settings){ |
|  | DCHECK(display\_controller); |
|  | DCHECK(display\_controller->skia\_dependency()); |
|  | DCHECK(display\_controller->gpu\_task\_scheduler()); |
|  | auto output\_surface = std::make\_unique<SkiaOutputSurfaceImpl>( |
|  | base::PassKey<SkiaOutputSurfaceImpl>(), display\_controller, |
|  | renderer\_settings, debug\_settings); |
|  | if(!output\_surface->Initialize()) |
|  | output\_surface =nullptr; |
|  | return output\_surface; |
|  | } |
|  |  |
|  | SkiaOutputSurfaceImpl::SkiaOutputSurfaceImpl( |
|  | base::PassKey<SkiaOutputSurfaceImpl>/\\* pass\_key \*/, |
|  | DisplayCompositorMemoryAndTaskController\* display\_controller, |
|  | constRendererSettings& renderer\_settings, |
|  | constDebugRendererSettings\* debug\_settings) |
|  | :SkiaOutputSurface( |
|  | GetOutputSurfaceType(display\_controller->skia\_dependency())), |
|  | dependency\_(display\_controller->skia\_dependency()), |
|  | renderer\_settings\_(renderer\_settings), |
|  | debug\_settings\_(debug\_settings), |
|  | display\_compositor\_controller\_(display\_controller), |
|  | gpu\_task\_scheduler\_( |
|  | display\_compositor\_controller\_->gpu\_task\_scheduler()){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | if(features::IsUsingRawDraw()){ |
|  | auto\* manager = dependency\_->GetSharedImageManager(); |
|  | DCHECK(manager->is\_thread\_safe()); |
|  | representation\_factory\_ = |
|  | std::make\_unique<gpu::SharedImageRepresentationFactory>(manager, |
|  | nullptr); |
|  | } |
|  | } |
|  |  |
|  | SkiaOutputSurfaceImpl::~SkiaOutputSurfaceImpl(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | current\_paint\_.reset(); |
|  | root\_recorder\_.reset(); |
|  |  |
|  | if(!render\_pass\_image\_cache\_.empty()){ |
|  | std::vector<AggregatedRenderPassId> render\_pass\_ids; |
|  | render\_pass\_ids.reserve(render\_pass\_ids.size()); |
|  | for(auto& entry : render\_pass\_image\_cache\_) |
|  | render\_pass\_ids.push\_back(entry.first); |
|  | RemoveRenderPassResource(std::move(render\_pass\_ids)); |
|  | } |
|  | DCHECK(render\_pass\_image\_cache\_.empty()); |
|  |  |
|  | // Post a task to destroy \|impl\_on\_gpu\_\| on the GPU thread. |
|  | auto task = base::BindOnce( |
|  | \[\](std::unique\_ptr<SkiaOutputSurfaceImplOnGpu> impl\_on\_gpu){}, |
|  | std::move(impl\_on\_gpu\_)); |
|  | EnqueueGpuTask(std::move(task),{},/\*make\_current=\*/false, |
|  | /\*need\_framebuffer=\*/false); |
|  | // Flush GPU tasks and block until all tasks are finished. |
|  | FlushGpuTasks(/\*wait\_for\_finish=\*/true); |
|  | } |
|  |  |
|  | gpu::SurfaceHandleSkiaOutputSurfaceImpl::GetSurfaceHandle()const{ |
|  | return dependency\_->GetSurfaceHandle(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::BindToClient(OutputSurfaceClient\* client){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(client); |
|  | DCHECK(!client\_); |
|  | client\_ = client; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::BindFramebuffer(){ |
|  | // TODO(penghuang): remove this method when GLRenderer is removed. |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetDrawRectangle(const gfx::Rect& draw\_rectangle){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(capabilities().supports\_dc\_layers); |
|  |  |
|  | if(has\_set\_draw\_rectangle\_for\_frame\_) |
|  | return; |
|  |  |
|  | // TODO(kylechar): Add a check that \|draw\_rectangle\| is the full size of the |
|  | // framebuffer the next time this is called after Reshape(). |
|  |  |
|  | draw\_rectangle\_.emplace(draw\_rectangle); |
|  | has\_set\_draw\_rectangle\_for\_frame\_ =true; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetEnableDCLayers(bool enable){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(capabilities().supports\_dc\_layers); |
|  |  |
|  | auto task = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::SetEnableDCLayers, |
|  | base::Unretained(impl\_on\_gpu\_.get()), enable); |
|  | EnqueueGpuTask(std::move(task),{},/\*make\_current=\*/true, |
|  | /\*need\_framebuffer=\*/false); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::EnsureBackbuffer(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto callback = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::EnsureBackbuffer, |
|  | base::Unretained(impl\_on\_gpu\_.get())); |
|  | gpu\_task\_scheduler\_->ScheduleOrRetainGpuTask(std::move(callback),{}); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::DiscardBackbuffer(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto callback = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::DiscardBackbuffer, |
|  | base::Unretained(impl\_on\_gpu\_.get())); |
|  | gpu\_task\_scheduler\_->ScheduleOrRetainGpuTask(std::move(callback),{}); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::RecreateRootRecorder(){ |
|  | DCHECK(characterization\_.isValid()); |
|  | root\_recorder\_.emplace(characterization\_); |
|  |  |
|  | // This will trigger the lazy initialization of the recorder |
|  | ignore\_result(root\_recorder\_->getCanvas()); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::Reshape(const gfx::Size& size, |
|  | float device\_scale\_factor, |
|  | const gfx::ColorSpace& color\_space, |
|  | gfx::BufferFormat format, |
|  | bool use\_stencil){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(!size.IsEmpty()); |
|  |  |
|  | // SetDrawRectangle() will need to be called at the new size. |
|  | has\_set\_draw\_rectangle\_for\_frame\_ =false; |
|  |  |
|  | if(use\_damage\_area\_from\_skia\_output\_device\_){ |
|  | damage\_of\_current\_buffer\_ = gfx::Rect(size); |
|  | }elseif(frame\_buffer\_damage\_tracker\_){ |
|  | frame\_buffer\_damage\_tracker\_->ReallocatedFrameBuffers(size); |
|  | } |
|  |  |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto task = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::Reshape, |
|  | base::Unretained(impl\_on\_gpu\_.get()), size, |
|  | device\_scale\_factor, color\_space, format, |
|  | use\_stencil,GetDisplayTransform()); |
|  | EnqueueGpuTask(std::move(task),{},/\*make\_current=\*/true, |
|  | /\*need\_framebuffer=\*/!dependency\_->IsOffscreen()); |
|  | FlushGpuTasks(/\*wait\_for\_finish=\*/false); |
|  |  |
|  | color\_space\_ = color\_space; |
|  | is\_hdr\_ = color\_space\_.IsHDR(); |
|  | size\_ = size; |
|  | format\_ = format; |
|  | characterization\_ =CreateSkSurfaceCharacterization( |
|  | size, format,false/\\* mipmap \*/, color\_space\_.ToSkColorSpace(), |
|  | true/\\* is\_root\_render\_pass \*/); |
|  | RecreateRootRecorder(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetUpdateVSyncParametersCallback( |
|  | UpdateVSyncParametersCallback callback){ |
|  | update\_vsync\_parameters\_callback\_ = std::move(callback); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetGpuVSyncEnabled(bool enabled){ |
|  | auto task = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::SetGpuVSyncEnabled, |
|  | base::Unretained(impl\_on\_gpu\_.get()), enabled); |
|  | gpu\_task\_scheduler\_->ScheduleOrRetainGpuTask(std::move(task),{}); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetGpuVSyncCallback(GpuVSyncCallback callback){ |
|  | gpu\_vsync\_callback\_ = std::move(callback); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetDisplayTransformHint( |
|  | gfx::OverlayTransform transform){ |
|  | display\_transform\_ = transform; |
|  | } |
|  |  |
|  | gfx::OverlayTransformSkiaOutputSurfaceImpl::GetDisplayTransform(){ |
|  | switch(capabilities\_.orientation\_mode){ |
|  | caseOutputSurface::OrientationMode::kLogic: |
|  | return gfx::OverlayTransform::OVERLAY\_TRANSFORM\_NONE; |
|  | caseOutputSurface::OrientationMode::kHardware: |
|  | return display\_transform\_; |
|  | } |
|  | } |
|  |  |
|  | SkCanvas\*SkiaOutputSurfaceImpl::BeginPaintCurrentFrame(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | // Make sure there is no unsubmitted PaintFrame or PaintRenderPass. |
|  | DCHECK(!current\_paint\_); |
|  | DCHECK(root\_recorder\_); |
|  |  |
|  | current\_paint\_.emplace(&root\_recorder\_.value()); |
|  |  |
|  | if(!debug\_settings\_->show\_overdraw\_feedback) |
|  | return current\_paint\_->recorder()->getCanvas(); |
|  |  |
|  | DCHECK(!overdraw\_surface\_recorder\_); |
|  | DCHECK(debug\_settings\_->show\_overdraw\_feedback); |
|  |  |
|  | nway\_canvas\_.emplace(characterization\_.width(), characterization\_.height()); |
|  | nway\_canvas\_->addCanvas(current\_paint\_->recorder()->getCanvas()); |
|  |  |
|  | SkSurfaceCharacterization characterization =CreateSkSurfaceCharacterization( |
|  | gfx::Size(characterization\_.width(), characterization\_.height()), format\_, |
|  | false/\\* mipmap \*/, characterization\_.refColorSpace(), |
|  | false/\\* is\_root\_render\_pass \*/); |
|  | if(characterization.isValid()){ |
|  | overdraw\_surface\_recorder\_.emplace(characterization); |
|  | overdraw\_canvas\_.emplace((overdraw\_surface\_recorder\_->getCanvas())); |
|  | nway\_canvas\_->addCanvas(&overdraw\_canvas\_.value()); |
|  | } |
|  |  |
|  | return&nway\_canvas\_.value(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::MakePromiseSkImage(ImageContext\* image\_context){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(current\_paint\_); |
|  | DCHECK(!image\_context->mailbox\_holder().mailbox.IsZero()); |
|  |  |
|  | images\_in\_current\_paint\_.push\_back( |
|  | static\_cast<ImageContextImpl\*>(image\_context)); |
|  |  |
|  | constauto& mailbox\_holder = image\_context->mailbox\_holder(); |
|  |  |
|  | if(representation\_factory\_){ |
|  | auto\* sync\_point\_manager = dependency\_->GetSyncPointManager(); |
|  | autoconst& sync\_token = mailbox\_holder.sync\_token; |
|  | if(sync\_token.HasData()&& |
|  | !sync\_point\_manager->IsSyncTokenReleased(sync\_token)){ |
|  | gpu\_task\_sync\_tokens\_.push\_back(sync\_token); |
|  | FlushGpuTasks(/\*wait\_for\_finish=\*/true); |
|  | image\_context->mutable\_mailbox\_holder()->sync\_token.Clear(); |
|  | } |
|  |  |
|  | auto\* impl =static\_cast<ImageContextImpl\*>(image\_context); |
|  | if(impl->BeginRasterAccess(representation\_factory\_.get())) |
|  | return; |
|  | } |
|  |  |
|  | if(image\_context->has\_image()) |
|  | return; |
|  |  |
|  | SkColorType color\_type =ResourceFormatToClosestSkColorType( |
|  | true/\\* gpu\_compositing \*/, image\_context->resource\_format()); |
|  | GrBackendFormat backend\_format =GetGrBackendFormatForTexture( |
|  | image\_context->resource\_format(), |
|  | image\_context->mailbox\_holder().texture\_target, |
|  | image\_context->ycbcr\_info()); |
|  | image\_context->SetImage( |
|  | current\_paint\_->recorder()->makePromiseTexture( |
|  | backend\_format, image\_context->size().width(), |
|  | image\_context->size().height(),GrMipMapped::kNo, |
|  | image\_context->origin(), color\_type, image\_context->alpha\_type(), |
|  | image\_context->color\_space(),Fulfill/\\* fulfillProc \*/, |
|  | nullptr/\\* releaseProc \*/, image\_context /\\* context \*/), |
|  | backend\_format); |
|  |  |
|  | if(mailbox\_holder.sync\_token.HasData()){ |
|  | resource\_sync\_tokens\_.push\_back(mailbox\_holder.sync\_token); |
|  | image\_context->mutable\_mailbox\_holder()->sync\_token.Clear(); |
|  | } |
|  | } |
|  |  |
|  | sk\_sp<SkImage>SkiaOutputSurfaceImpl::MakePromiseSkImageFromYUV( |
|  | const std::vector<ImageContext\*>& contexts, |
|  | sk\_sp<SkColorSpace> image\_color\_space, |
|  | SkYUVAInfo::PlaneConfig plane\_config, |
|  | SkYUVAInfo::Subsampling subsampling){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(current\_paint\_); |
|  | DCHECK(static\_cast<size\_t>(SkYUVAInfo::NumPlanes(plane\_config))== |
|  | contexts.size()); |
|  |  |
|  | auto\* y\_context =static\_cast<ImageContextImpl\*>(contexts\[0\]); |
|  | // Note: YUV to RGB conversion is handled by a color filter in SkiaRenderer. |
|  | SkYUVAInfo yuva\_info({y\_context->size().width(), y\_context->size().height()}, |
|  | plane\_config, subsampling, kIdentity\_SkYUVColorSpace); |
|  |  |
|  | GrBackendFormat formats\[4\]={}; |
|  | SkDeferredDisplayListRecorder::PromiseImageTextureContext |
|  | texture\_contexts\[4\]={}; |
|  | for(size\_t i =0; i < contexts.size();++i){ |
|  | auto\* context =static\_cast<ImageContextImpl\*>(contexts\[i\]); |
|  | DCHECK(context->origin()== kTopLeft\_GrSurfaceOrigin); |
|  | formats\[i\]=GetGrBackendFormatForTexture( |
|  | context->resource\_format(), context->mailbox\_holder().texture\_target, |
|  | /\*ycbcr\_info=\*/absl::nullopt); |
|  |  |
|  | // NOTE: We don't have promises for individual planes, but still need format |
|  | // for fallback |
|  | context->SetImage(nullptr, formats\[i\]); |
|  |  |
|  | if(context->mailbox\_holder().sync\_token.HasData()){ |
|  | resource\_sync\_tokens\_.push\_back(context->mailbox\_holder().sync\_token); |
|  | context->mutable\_mailbox\_holder()->sync\_token.Clear(); |
|  | } |
|  | images\_in\_current\_paint\_.push\_back(context); |
|  | texture\_contexts\[i\]= context; |
|  | } |
|  |  |
|  | GrYUVABackendTextureInfo yuva\_backend\_info( |
|  | yuva\_info, formats,GrMipmapped::kNo, kTopLeft\_GrSurfaceOrigin); |
|  | auto image = current\_paint\_->recorder()->makeYUVAPromiseTexture( |
|  | yuva\_backend\_info, std::move(image\_color\_space),Fulfill, |
|  | /\*textureReleaseProc=\*/nullptr, texture\_contexts); |
|  | DCHECK(image); |
|  | return image; |
|  | } |
|  |  |
|  | gpu::SyncTokenSkiaOutputSurfaceImpl::ReleaseImageContexts( |
|  | std::vector<std::unique\_ptr<ImageContext>> image\_contexts){ |
|  | if(image\_contexts.empty()) |
|  | return gpu::SyncToken(); |
|  |  |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto callback = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::ReleaseImageContexts, |
|  | base::Unretained(impl\_on\_gpu\_.get()), std::move(image\_contexts)); |
|  | EnqueueGpuTask(std::move(callback),{},/\*make\_current=\*/true, |
|  | /\*need\_framebuffer=\*/false); |
|  | returnFlush(); |
|  | } |
|  |  |
|  | std::unique\_ptr<ExternalUseClient::ImageContext> |
|  | SkiaOutputSurfaceImpl::CreateImageContext( |
|  | const gpu::MailboxHolder& holder, |
|  | const gfx::Size& size, |
|  | ResourceFormat format, |
|  | bool maybe\_concurrent\_reads, |
|  | const absl::optional<gpu::VulkanYCbCrInfo>& ycbcr\_info, |
|  | sk\_sp<SkColorSpace> color\_space){ |
|  | return std::make\_unique<ImageContextImpl>(holder, size, format, |
|  | maybe\_concurrent\_reads, ycbcr\_info, |
|  | std::move(color\_space)); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SwapBuffers(OutputSurfaceFrame frame){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(!current\_paint\_); |
|  | DCHECK\_EQ(!frame.sub\_buffer\_rect \|\|!frame.sub\_buffer\_rect->IsEmpty(), |
|  | current\_buffer\_modified\_); |
|  |  |
|  | has\_set\_draw\_rectangle\_for\_frame\_ =false; |
|  |  |
|  | // If current\_buffer\_modified\_ is false, it means SkiaRenderer doesn't draw |
|  | // anything for current frame. So this SwapBuffer() must be a empty swap, so |
|  | // the previous buffer will be used for this frame. |
|  | idle\_drop\_frame\_buffer\_timer\_.Stop(); |
|  | if(frame\_buffer\_damage\_tracker\_ && current\_buffer\_modified\_){ |
|  | gfx::Rect damage\_rect = |
|  | frame.sub\_buffer\_rect ?\*frame.sub\_buffer\_rect : gfx::Rect(size\_); |
|  | frame\_buffer\_damage\_tracker\_->SwappedWithDamage(damage\_rect); |
|  | } |
|  | pending\_swaps\_.push\_back(current\_buffer\_modified\_); |
|  | current\_buffer\_modified\_ =false; |
|  |  |
|  | int available\_buffers\_lower\_bound =AvailableBuffersLowerBound(); |
|  | if(available\_buffers\_lower\_bound >0){ |
|  | consecutive\_frames\_with\_extra\_buffer\_++; |
|  | }else{ |
|  | consecutive\_frames\_with\_extra\_buffer\_ =0; |
|  | } |
|  |  |
|  | constexprint kFreeBufferThreshold =10; |
|  | bool release\_one\_buffer = |
|  | capabilities\_.use\_dynamic\_frame\_buffer\_allocation && |
|  | consecutive\_frames\_with\_extra\_buffer\_ > kFreeBufferThreshold && |
|  | available\_buffers\_lower\_bound >0; |
|  | if(release\_one\_buffer){ |
|  | consecutive\_frames\_with\_extra\_buffer\_ =0; |
|  | num\_allocated\_buffers\_--; |
|  | } |
|  |  |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto callback = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::SwapBuffers, |
|  | base::Unretained(impl\_on\_gpu\_.get()), |
|  | std::move(frame), release\_one\_buffer); |
|  | EnqueueGpuTask(std::move(callback), std::move(resource\_sync\_tokens\_), |
|  | /\*make\_current=\*/true, |
|  | /\*need\_framebuffer=\*/!dependency\_->IsOffscreen()); |
|  |  |
|  | // Recreate \|root\_recorder\_\| after SwapBuffers has been scheduled on GPU |
|  | // thread to save some time in BeginPaintCurrentFrame |
|  | // TODO(vasilyt): reuse root recorder |
|  | RecreateRootRecorder(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SwapBuffersSkipped( |
|  | const gfx::Rect root\_pass\_damage\_rect){ |
|  | if(current\_buffer\_modified\_ && frame\_buffer\_damage\_tracker\_){ |
|  | // If \|current\_buffer\_modified\_\| is true but we skipped swap there is still |
|  | // damage to the current framebuffer to account for. Unlike SwapBuffers() |
|  | // don't reset current buffers rect, since that damage still need to be |
|  | // taken into account when the buffer is swapped later. |
|  | frame\_buffer\_damage\_tracker\_->SkippedSwapWithDamage(root\_pass\_damage\_rect); |
|  | } |
|  | current\_buffer\_modified\_ =false; |
|  |  |
|  | // PostTask to the GPU thread to deal with freeing resources and running |
|  | // callbacks. |
|  | auto task = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::SwapBuffersSkipped, |
|  | base::Unretained(impl\_on\_gpu\_.get())); |
|  | // SwapBuffersSkipped currently does mostly the same as SwapBuffers and needs |
|  | // MakeCurrent. |
|  | EnqueueGpuTask(std::move(task), std::move(resource\_sync\_tokens\_), |
|  | /\*make\_current=\*/true,/\*need\_framebuffer=\*/false); |
|  |  |
|  | // TODO(vasilyt): reuse root recorder |
|  | RecreateRootRecorder(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::ScheduleOutputSurfaceAsOverlay( |
|  | OverlayProcessorInterface::OutputSurfaceOverlayPlane output\_surface\_plane){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto callback = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::ScheduleOutputSurfaceAsOverlay, |
|  | base::Unretained(impl\_on\_gpu\_.get()), std::move(output\_surface\_plane)); |
|  | EnqueueGpuTask(std::move(callback),{},/\*make\_current=\*/false, |
|  | /\*need\_framebuffer=\*/false); |
|  | } |
|  |  |
|  | SkCanvas\*SkiaOutputSurfaceImpl::BeginPaintRenderPass( |
|  | constAggregatedRenderPassId& id, |
|  | const gfx::Size& surface\_size, |
|  | ResourceFormat format, |
|  | bool mipmap, |
|  | sk\_sp<SkColorSpace> color\_space, |
|  | const gpu::Mailbox& mailbox){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | // Make sure there is no unsubmitted PaintFrame or PaintRenderPass. |
|  | DCHECK(!current\_paint\_); |
|  | DCHECK(resource\_sync\_tokens\_.empty()); |
|  |  |
|  | SkSurfaceCharacterization characterization =CreateSkSurfaceCharacterization( |
|  | surface\_size,BufferFormat(format), mipmap, std::move(color\_space), |
|  | false/\\* is\_root\_render\_pass \*/); |
|  | if(!characterization.isValid()) |
|  | returnnullptr; |
|  |  |
|  | current\_paint\_.emplace(characterization, id, mailbox); |
|  | return current\_paint\_->recorder()->getCanvas(); |
|  | } |
|  |  |
|  | #if defined(OS\_APPLE) \|\| defined(USE\_OZONE) |
|  | SkCanvas\*SkiaOutputSurfaceImpl::BeginPaintRenderPassOverlay( |
|  | const gfx::Size& size, |
|  | ResourceFormat format, |
|  | bool mipmap, |
|  | sk\_sp<SkColorSpace> color\_space){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | // Make sure there is no unsubmitted PaintFrame or PaintRenderPass. |
|  | DCHECK(!current\_paint\_); |
|  |  |
|  | SkSurfaceCharacterization characterization =CreateSkSurfaceCharacterization( |
|  | size,BufferFormat(format), mipmap, std::move(color\_space), |
|  | true/\\* is\_root\_render\_pass \*/); |
|  | if(!characterization.isValid()) |
|  | returnnullptr; |
|  |  |
|  | current\_paint\_.emplace(characterization); |
|  | return current\_paint\_->recorder()->getCanvas(); |
|  | } |
|  |  |
|  | sk\_sp<SkDeferredDisplayList> |
|  | SkiaOutputSurfaceImpl::EndPaintRenderPassOverlay(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(current\_paint\_); |
|  |  |
|  | auto ddl = current\_paint\_->recorder()->detach(); |
|  | current\_paint\_.reset(); |
|  | return ddl; |
|  | } |
|  | #endif// defined(OS\_APPLE) \|\| defined(USE\_OZONE) |
|  |  |
|  | voidSkiaOutputSurfaceImpl::EndPaint(base::OnceClosure on\_finished){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(current\_paint\_); |
|  | // If current\_render\_pass\_id\_ is not null, we are painting a render pass. |
|  | // Otherwise we are painting a frame. |
|  |  |
|  | bool painting\_render\_pass =!current\_paint\_->render\_pass\_id().is\_null(); |
|  |  |
|  | auto ddl = current\_paint\_->recorder()->detach(); |
|  |  |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | if(painting\_render\_pass){ |
|  | auto it = render\_pass\_image\_cache\_.find(current\_paint\_->render\_pass\_id()); |
|  | if(it != render\_pass\_image\_cache\_.end()){ |
|  | // We are going to overwrite the render pass, so we need reset the |
|  | // image\_context, so a new promise image will be created when the |
|  | // MakePromiseSkImageFromRenderPass() is called. |
|  | it->second->clear\_image(); |
|  | } |
|  |  |
|  | auto task = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::FinishPaintRenderPass, |
|  | base::Unretained(impl\_on\_gpu\_.get()), current\_paint\_->mailbox(), |
|  | std::move(ddl), std::move(images\_in\_current\_paint\_), |
|  | resource\_sync\_tokens\_, std::move(on\_finished)); |
|  | EnqueueGpuTask(std::move(task), std::move(resource\_sync\_tokens\_), |
|  | /\*make\_current=\*/true,/\*need\_framebuffer=\*/false); |
|  | }else{ |
|  | bool allocate\_new\_buffer =ShouldCreateNewBufferForNextSwap(); |
|  | if(allocate\_new\_buffer) |
|  | num\_allocated\_buffers\_++; |
|  |  |
|  | // Draw on the root render pass. |
|  | current\_buffer\_modified\_ =true; |
|  | sk\_sp<SkDeferredDisplayList> overdraw\_ddl; |
|  | if(overdraw\_surface\_recorder\_){ |
|  | overdraw\_ddl = overdraw\_surface\_recorder\_->detach(); |
|  | DCHECK(overdraw\_ddl); |
|  | overdraw\_canvas\_.reset(); |
|  | overdraw\_surface\_recorder\_.reset(); |
|  | } |
|  | nway\_canvas\_.reset(); |
|  |  |
|  | auto task = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::FinishPaintCurrentFrame, |
|  | base::Unretained(impl\_on\_gpu\_.get()), std::move(ddl), |
|  | std::move(overdraw\_ddl), std::move(images\_in\_current\_paint\_), |
|  | resource\_sync\_tokens\_, std::move(on\_finished), draw\_rectangle\_, |
|  | allocate\_new\_buffer); |
|  | EnqueueGpuTask(std::move(task), std::move(resource\_sync\_tokens\_), |
|  | /\*make\_current=\*/true,/\*need\_framebuffer=\*/true); |
|  | draw\_rectangle\_.reset(); |
|  | } |
|  | images\_in\_current\_paint\_.clear(); |
|  | current\_paint\_.reset(); |
|  | } |
|  |  |
|  | sk\_sp<SkImage>SkiaOutputSurfaceImpl::MakePromiseSkImageFromRenderPass( |
|  | constAggregatedRenderPassId& id, |
|  | const gfx::Size& size, |
|  | ResourceFormat format, |
|  | bool mipmap, |
|  | sk\_sp<SkColorSpace> color\_space, |
|  | const gpu::Mailbox& mailbox){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(current\_paint\_); |
|  |  |
|  | auto& image\_context = render\_pass\_image\_cache\_\[id\]; |
|  | if(!image\_context){ |
|  | gpu::MailboxHolder mailbox\_holder(mailbox, gpu::SyncToken(),0); |
|  | image\_context = std::make\_unique<ImageContextImpl>( |
|  | mailbox\_holder, size, format,/\*maybe\_concurrent\_reads=\*/false, |
|  | /\*ycbcr\_info=\*/absl::nullopt, std::move(color\_space), |
|  | /\*allow\_keeping\_read\_access=\*/false); |
|  | } |
|  | if(!image\_context->has\_image()){ |
|  | SkColorType color\_type = |
|  | ResourceFormatToClosestSkColorType(true/\\* gpu\_compositing \*/, format); |
|  | GrBackendFormat backend\_format =GetGrBackendFormatForTexture( |
|  | format, GL\_TEXTURE\_2D,/\*ycbcr\_info=\*/absl::nullopt); |
|  | image\_context->SetImage( |
|  | current\_paint\_->recorder()->makePromiseTexture( |
|  | backend\_format, image\_context->size().width(), |
|  | image\_context->size().height(), |
|  | mipmap ?GrMipMapped::kYes :GrMipMapped::kNo, |
|  | image\_context->origin(), color\_type, image\_context->alpha\_type(), |
|  | image\_context->color\_space(),Fulfill, |
|  | /\*releaseTextureProc=\*/nullptr, image\_context.get()), |
|  | backend\_format); |
|  | if(!image\_context->has\_image()){ |
|  | returnnullptr; |
|  | } |
|  | } |
|  | images\_in\_current\_paint\_.push\_back(image\_context.get()); |
|  | return image\_context->image(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::RemoveRenderPassResource( |
|  | std::vector<AggregatedRenderPassId> ids){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(!ids.empty()); |
|  |  |
|  | std::vector<std::unique\_ptr<ExternalUseClient::ImageContext>> image\_contexts; |
|  | image\_contexts.reserve(ids.size()); |
|  | for(constauto id : ids){ |
|  | auto it = render\_pass\_image\_cache\_.find(id); |
|  | // If the render pass was only used for a copy request, there won't be a |
|  | // matching entry in \|render\_pass\_image\_cache\_\|. |
|  | if(it != render\_pass\_image\_cache\_.end()){ |
|  | it->second->clear\_image(); |
|  | image\_contexts.push\_back(std::move(it->second)); |
|  | render\_pass\_image\_cache\_.erase(it); |
|  | } |
|  | } |
|  |  |
|  | if(!image\_contexts.empty()){ |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto callback = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::ReleaseImageContexts, |
|  | base::Unretained(impl\_on\_gpu\_.get()), std::move(image\_contexts)); |
|  | // ReleaseImageContexts will delete gpu resources and needs MakeCurrent. |
|  | EnqueueGpuTask(std::move(callback),{},/\*make\_current=\*/true, |
|  | /\*need\_framebuffer=\*/false); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::CopyOutput( |
|  | AggregatedRenderPassId id, |
|  | const copy\_output::RenderPassGeometry& geometry, |
|  | const gfx::ColorSpace& color\_space, |
|  | std::unique\_ptr<CopyOutputRequest> request, |
|  | const gpu::Mailbox& mailbox){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | auto callback = |
|  | base::BindOnce(&SkiaOutputSurfaceImplOnGpu::CopyOutput, |
|  | base::Unretained(impl\_on\_gpu\_.get()), id, geometry, |
|  | color\_space, std::move(request), mailbox); |
|  | EnqueueGpuTask(std::move(callback), std::move(resource\_sync\_tokens\_), |
|  | /\*make\_current=\*/true,/\*need\_framebuffer=\*/!id); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::ScheduleOverlays( |
|  | OverlayList overlays, |
|  | std::vector<gpu::SyncToken> sync\_tokens, |
|  | base::OnceClosure on\_finished){ |
|  | #if defined(OS\_APPLE) \|\| defined(USE\_OZONE) |
|  | DCHECK\_EQ(dependency\_->gr\_context\_type(), gpu::GrContextType::kGL); |
|  | // If there are render pass overlays, then a gl context is needed for drawing |
|  | // the overlay render passes to a backing for being scanned out. |
|  | bool make\_current = |
|  | std::find\_if(overlays.begin(), overlays.end(),\[\](constauto& overlay){ |
|  | return!!overlay.ddl; |
|  | })!= overlays.end(); |
|  | // Append \|resource\_sync\_tokens\_\| which are depended by drawing render passes |
|  | // to overlay backings. |
|  | std::move(resource\_sync\_tokens\_.begin(), resource\_sync\_tokens\_.end(), |
|  | std::back\_inserter(sync\_tokens)); |
|  | resource\_sync\_tokens\_.clear(); |
|  | #else |
|  | bool make\_current =false; |
|  | #endif |
|  | auto task = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::ScheduleOverlays, |
|  | base::Unretained(impl\_on\_gpu\_.get()), std::move(overlays), |
|  | std::move(images\_in\_current\_paint\_), std::move(on\_finished)); |
|  | EnqueueGpuTask(std::move(task), std::move(sync\_tokens), make\_current, |
|  | /\*need\_framebuffer=\*/false); |
|  | images\_in\_current\_paint\_.clear(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetFrameRate(float frame\_rate){ |
|  | auto task = base::BindOnce(&SkiaOutputSurfaceImplOnGpu::SetFrameRate, |
|  | base::Unretained(impl\_on\_gpu\_.get()), frame\_rate); |
|  | EnqueueGpuTask(std::move(task),{},/\*make\_current=\*/false, |
|  | /\*need\_framebuffer=\*/false); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetCapabilitiesForTesting( |
|  | gfx::SurfaceOrigin output\_surface\_origin){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(impl\_on\_gpu\_); |
|  | capabilities\_.output\_surface\_origin = output\_surface\_origin; |
|  | auto callback = |
|  | base::BindOnce(&SkiaOutputSurfaceImplOnGpu::SetCapabilitiesForTesting, |
|  | base::Unretained(impl\_on\_gpu\_.get()), capabilities\_); |
|  | EnqueueGpuTask(std::move(callback),{},/\*make\_current=\*/true, |
|  | /\*need\_framebuffer=\*/false); |
|  | } |
|  |  |
|  | boolSkiaOutputSurfaceImpl::Initialize(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  |  |
|  | weak\_ptr\_ = weak\_ptr\_factory\_.GetWeakPtr(); |
|  |  |
|  | // This runner could be called from vsync or GPU thread after \|this\| is |
|  | // destroyed. We post directly to display compositor thread to check |
|  | // \|weak\_ptr\_\| as \|dependency\_\| may have been destroyed. |
|  | #if defined(OS\_ANDROID) |
|  | // Callback is never used on Android. Doesn't work with WebView because |
|  | // calling it bypasses SkiaOutputSurfaceDependency. |
|  | GpuVSyncCallback vsync\_callback\_runner = base::DoNothing(); |
|  | #else |
|  | GpuVSyncCallback vsync\_callback\_runner = base::BindRepeating( |
|  | \[\](scoped\_refptr<base::SingleThreadTaskRunner> runner, |
|  | base::WeakPtr<SkiaOutputSurfaceImpl> weak\_ptr, |
|  | base::TimeTicks timebase, base::TimeDelta interval){ |
|  | runner->PostTask(FROM\_HERE, |
|  | base::BindOnce(&SkiaOutputSurfaceImpl::OnGpuVSync, |
|  | weak\_ptr, timebase, interval)); |
|  | }, |
|  | base::ThreadTaskRunnerHandle::Get(), weak\_ptr\_); |
|  | #endif |
|  |  |
|  | bool result =false; |
|  | auto callback = |
|  | base::BindOnce(&SkiaOutputSurfaceImpl::InitializeOnGpuThread, |
|  | base::Unretained(this), vsync\_callback\_runner,&result); |
|  | EnqueueGpuTask(std::move(callback),{},/\*make\_current=\*/false, |
|  | /\*need\_framebuffer=\*/false); |
|  | // \|capabilities\_\| will be initialized in InitializeOnGpuThread(), so have to |
|  | // wait. |
|  | FlushGpuTasks(/\*wait\_for\_finish=\*/true); |
|  |  |
|  | if(capabilities\_.preserve\_buffer\_content && |
|  | capabilities\_.supports\_post\_sub\_buffer){ |
|  | capabilities\_.only\_invalidates\_damage\_rect =false; |
|  | // If there is only one pending frame, then we can use damage area hint from |
|  | // SkiaOutputDevice, otherwise we have to track damage area with |
|  | // FrameBufferDamageTracker. |
|  | if(capabilities\_.max\_frames\_pending ==1&& |
|  | capabilities\_.damage\_area\_from\_skia\_output\_device){ |
|  | use\_damage\_area\_from\_skia\_output\_device\_ =true; |
|  | damage\_of\_current\_buffer\_ = gfx::Rect(); |
|  | }else{ |
|  | frame\_buffer\_damage\_tracker\_.emplace(capabilities\_.number\_of\_buffers); |
|  | } |
|  | } |
|  | return result; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::InitializeOnGpuThread( |
|  | GpuVSyncCallback vsync\_callback\_runner, |
|  | bool\* result){ |
|  | auto did\_swap\_buffer\_complete\_callback = base::BindRepeating( |
|  | &SkiaOutputSurfaceImpl::DidSwapBuffersComplete, weak\_ptr\_); |
|  | auto buffer\_presented\_callback = |
|  | base::BindRepeating(&SkiaOutputSurfaceImpl::BufferPresented, weak\_ptr\_); |
|  | auto context\_lost\_callback = |
|  | base::BindOnce(&SkiaOutputSurfaceImpl::ContextLost, weak\_ptr\_); |
|  |  |
|  | impl\_on\_gpu\_ =SkiaOutputSurfaceImplOnGpu::Create( |
|  | dependency\_, renderer\_settings\_, gpu\_task\_scheduler\_->GetSequenceId(), |
|  | display\_compositor\_controller\_->controller\_on\_gpu(), |
|  | std::move(did\_swap\_buffer\_complete\_callback), |
|  | std::move(buffer\_presented\_callback), std::move(context\_lost\_callback), |
|  | std::move(vsync\_callback\_runner)); |
|  | if(!impl\_on\_gpu\_){ |
|  | \*result =false; |
|  | }else{ |
|  | capabilities\_ = impl\_on\_gpu\_->capabilities(); |
|  | is\_displayed\_as\_overlay\_ = impl\_on\_gpu\_->IsDisplayedAsOverlay(); |
|  | gr\_context\_thread\_safe\_ = impl\_on\_gpu\_->GetGrContextThreadSafeProxy(); |
|  | \*result =true; |
|  | } |
|  | } |
|  |  |
|  | SkSurfaceCharacterization |
|  | SkiaOutputSurfaceImpl::CreateSkSurfaceCharacterization( |
|  | const gfx::Size& surface\_size, |
|  | gfx::BufferFormat format, |
|  | bool mipmap, |
|  | sk\_sp<SkColorSpace> color\_space, |
|  | bool is\_root\_render\_pass){ |
|  | if(!gr\_context\_thread\_safe\_){ |
|  | DLOG(ERROR)<<"gr\_context\_thread\_safe\_ is null."; |
|  | returnSkSurfaceCharacterization(); |
|  | } |
|  |  |
|  | auto cache\_max\_resource\_bytes = impl\_on\_gpu\_->max\_resource\_cache\_bytes(); |
|  | SkSurfaceProps surface\_props = |
|  | skia::LegacyDisplayGlobals::GetSkSurfaceProps(); |
|  | if(is\_root\_render\_pass){ |
|  | constauto format\_index =static\_cast<int>(format); |
|  | constauto& color\_type = capabilities\_.sk\_color\_types\[format\_index\]; |
|  | constauto backend\_format = gr\_context\_thread\_safe\_->defaultBackendFormat( |
|  | color\_type,GrRenderable::kYes); |
|  | DCHECK(color\_type != kUnknown\_SkColorType) |
|  | <<"SkColorType is invalid for buffer format\_index: "<< format\_index; |
|  | DCHECK(backend\_format.isValid()) |
|  | <<"GrBackendFormat is invalid for buffer format\_index: " |
|  | << format\_index; |
|  | auto surface\_origin = |
|  | capabilities\_.output\_surface\_origin == gfx::SurfaceOrigin::kBottomLeft |
|  | ? kBottomLeft\_GrSurfaceOrigin |
|  | : kTopLeft\_GrSurfaceOrigin; |
|  | auto image\_info =SkImageInfo::Make( |
|  | surface\_size.width(), surface\_size.height(), color\_type, |
|  | kPremul\_SkAlphaType, std::move(color\_space)); |
|  | DCHECK((capabilities\_.uses\_default\_gl\_framebuffer && |
|  | dependency\_->gr\_context\_type()== gpu::GrContextType::kGL)\|\| |
|  | !capabilities\_.uses\_default\_gl\_framebuffer); |
|  | auto characterization = gr\_context\_thread\_safe\_->createCharacterization( |
|  | cache\_max\_resource\_bytes, image\_info, backend\_format, |
|  | 0/\\* sampleCount \*/, surface\_origin, surface\_props, mipmap, |
|  | capabilities\_.uses\_default\_gl\_framebuffer,false/\\* isTextureable \*/, |
|  | GrProtected::kNo,false/\\* vkRTSupportsInputAttachment \*/, |
|  | capabilities\_.root\_is\_vulkan\_secondary\_command\_buffer); |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | VkFormat vk\_format = VK\_FORMAT\_UNDEFINED; |
|  | #endif |
|  | LOG\_IF(DFATAL,!characterization.isValid()) |
|  | <<"\\n surface\_size="<< surface\_size.ToString() |
|  | <<"\\n format="<<static\_cast<int>(format) |
|  | <<"\\n color\_type="<<static\_cast<int>(color\_type) |
|  | <<"\\n backend\_format.isValid()="<< backend\_format.isValid() |
|  | <<"\\n backend\_format.backend()=" |
|  | <<static\_cast<int>(backend\_format.backend()) |
|  | <<"\\n backend\_format.asGLFormat()=" |
|  | <<static\_cast<int>(backend\_format.asGLFormat()) |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | <<"\\n backend\_format.asVkFormat()=" |
|  | <<static\_cast<int>(backend\_format.asVkFormat(&vk\_format)) |
|  | <<"\\n backend\_format.asVkFormat() vk\_format=" |
|  | <<static\_cast<int>(vk\_format) |
|  | #endif |
|  | <<"\\n surface\_origin="<<static\_cast<int>(surface\_origin) |
|  | <<"\\n willGlFBO0="<< capabilities\_.uses\_default\_gl\_framebuffer; |
|  | return characterization; |
|  | } |
|  |  |
|  | auto resource\_format =GetResourceFormat(format); |
|  | auto color\_type =ResourceFormatToClosestSkColorType( |
|  | true/\\* gpu\_compositing \*/, resource\_format); |
|  | auto backend\_format = gr\_context\_thread\_safe\_->defaultBackendFormat( |
|  | color\_type,GrRenderable::kYes); |
|  | DCHECK(backend\_format.isValid()); |
|  | auto image\_info = |
|  | SkImageInfo::Make(surface\_size.width(), surface\_size.height(), color\_type, |
|  | kPremul\_SkAlphaType, std::move(color\_space)); |
|  |  |
|  | auto characterization = gr\_context\_thread\_safe\_->createCharacterization( |
|  | cache\_max\_resource\_bytes, image\_info, backend\_format,0/\\* sampleCount \*/, |
|  | kTopLeft\_GrSurfaceOrigin, surface\_props, mipmap, |
|  | false/\\* willUseGLFBO0 \*/,true/\\* isTextureable \*/,GrProtected::kNo); |
|  | DCHECK(characterization.isValid()); |
|  | return characterization; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::DidSwapBuffersComplete( |
|  | gpu::SwapBuffersCompleteParams params, |
|  | const gfx::Size& pixel\_size, |
|  | gfx::GpuFenceHandle release\_fence){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(client\_); |
|  | last\_swapped\_mailbox\_ = params.primary\_plane\_mailbox; |
|  |  |
|  | if(params.swap\_response.result == |
|  | gfx::SwapResult::SWAP\_NAK\_RECREATE\_BUFFERS){ |
|  | client\_->SetNeedsRedrawRect(gfx::Rect(size\_)); |
|  | if(frame\_buffer\_damage\_tracker\_) |
|  | frame\_buffer\_damage\_tracker\_->ReallocatedFrameBuffers(size\_); |
|  | } |
|  |  |
|  | pending\_swaps\_.pop\_front(); |
|  |  |
|  | if(use\_damage\_area\_from\_skia\_output\_device\_){ |
|  | damage\_of\_current\_buffer\_ = params.frame\_buffer\_damage\_area; |
|  | DCHECK(damage\_of\_current\_buffer\_); |
|  | } |
|  |  |
|  | // texture\_in\_use\_responses is used for GLRenderer only. |
|  | DCHECK(params.texture\_in\_use\_responses.empty()); |
|  |  |
|  | if(!params.ca\_layer\_params.is\_empty) |
|  | client\_->DidReceiveCALayerParams(params.ca\_layer\_params); |
|  | client\_->DidReceiveSwapBuffersAck(params.swap\_response.timings, |
|  | std::move(release\_fence)); |
|  | if(!params.released\_overlays.empty()) |
|  | client\_->DidReceiveReleasedOverlays(params.released\_overlays); |
|  | if(needs\_swap\_size\_notifications\_) |
|  | client\_->DidSwapWithSize(pixel\_size); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::BufferPresented( |
|  | const gfx::PresentationFeedback& feedback){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(client\_); |
|  | client\_->DidReceivePresentationFeedback(feedback); |
|  | if(update\_vsync\_parameters\_callback\_ && |
|  | feedback.flags & gfx::PresentationFeedback::kVSync){ |
|  | // TODO(brianderson): We should not be receiving 0 intervals. |
|  | update\_vsync\_parameters\_callback\_.Run( |
|  | feedback.timestamp, feedback.interval.is\_zero() |
|  | ?BeginFrameArgs::DefaultInterval() |
|  | : feedback.interval); |
|  | } |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::OnGpuVSync(base::TimeTicks timebase, |
|  | base::TimeDelta interval){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | if(gpu\_vsync\_callback\_) |
|  | gpu\_vsync\_callback\_.Run(timebase, interval); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::ScheduleGpuTaskForTesting( |
|  | base::OnceClosure callback, |
|  | std::vector<gpu::SyncToken> sync\_tokens){ |
|  | EnqueueGpuTask(std::move(callback), std::move(sync\_tokens), |
|  | /\*make\_current=\*/false,/\*need\_framebuffer=\*/false); |
|  | FlushGpuTasks(/\*wait\_for\_finish=\*/false); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::EnqueueGpuTask( |
|  | GpuTask task, |
|  | std::vector<gpu::SyncToken> sync\_tokens, |
|  | bool make\_current, |
|  | bool need\_framebuffer){ |
|  | gpu\_tasks\_.push\_back(std::move(task)); |
|  | std::move(sync\_tokens.begin(), sync\_tokens.end(), |
|  | std::back\_inserter(gpu\_task\_sync\_tokens\_)); |
|  |  |
|  | // Set \|make\_current\_\|, so MakeCurrent() will be called before executing all |
|  | // enqueued GPU tasks. |
|  | make\_current\_ \|= make\_current; |
|  | need\_framebuffer\_ \|= need\_framebuffer; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::FlushGpuTasks(bool wait\_for\_finish){ |
|  | // If \|wait\_for\_finish\| is true, a GPU task will be always scheduled to make |
|  | // sure all pending tasks are finished on the GPU thread. |
|  | if(gpu\_tasks\_.empty()&&!wait\_for\_finish) |
|  | return; |
|  |  |
|  | auto event = |
|  | wait\_for\_finish ? std::make\_unique<base::WaitableEvent>():nullptr; |
|  |  |
|  | base::TimeTicks post\_task\_timestamp; |
|  | if(should\_measure\_next\_post\_task\_){ |
|  | post\_task\_timestamp = base::TimeTicks::Now(); |
|  | } |
|  |  |
|  | auto callback = base::BindOnce( |
|  | \[\](std::vector<GpuTask> tasks, base::WaitableEvent\* event, |
|  | SkiaOutputSurfaceImplOnGpu\* impl\_on\_gpu,bool make\_current, |
|  | bool need\_framebuffer, base::TimeTicks post\_task\_timestamp){ |
|  | gpu::ContextUrl::SetActiveUrl(GetActiveUrl()); |
|  | // impl\_on\_gpu can be null during destruction. |
|  | if(impl\_on\_gpu){ |
|  | if(!post\_task\_timestamp.is\_null()) |
|  | impl\_on\_gpu->SetDrawTimings(post\_task\_timestamp); |
|  | // MakeCurrent() will mark context lost in SkiaOutputSurfaceImplOnGpu, |
|  | // if it fails. |
|  | if(make\_current) |
|  | impl\_on\_gpu->MakeCurrent(need\_framebuffer); |
|  | } |
|  | // Each task can check SkiaOutputSurfaceImplOnGpu::contest\_is\_lost\_ |
|  | // to detect errors. |
|  | for(auto& task : tasks){ |
|  | std::move(task).Run(); |
|  | } |
|  | if(event) |
|  | event->Signal(); |
|  | }, |
|  | std::move(gpu\_tasks\_), event.get(), impl\_on\_gpu\_.get(), make\_current\_, |
|  | need\_framebuffer\_, post\_task\_timestamp); |
|  |  |
|  | gpu::GpuTaskSchedulerHelper::ReportingCallback reporting\_callback; |
|  | if(should\_measure\_next\_post\_task\_){ |
|  | // Note that the usage of base::Unretained() with the impl\_on\_gpu\_ is |
|  | // considered safe as it is also owned by \|callback\| and share the same |
|  | // lifetime. |
|  | reporting\_callback = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::SetDependenciesResolvedTimings, |
|  | base::Unretained(impl\_on\_gpu\_.get())); |
|  | } |
|  |  |
|  | gpu\_task\_scheduler\_->ScheduleGpuTask(std::move(callback), |
|  | std::move(gpu\_task\_sync\_tokens\_), |
|  | std::move(reporting\_callback)); |
|  |  |
|  | make\_current\_ =false; |
|  | need\_framebuffer\_ =false; |
|  | should\_measure\_next\_post\_task\_ =false; |
|  | gpu\_task\_sync\_tokens\_.clear(); |
|  | gpu\_tasks\_.clear(); |
|  |  |
|  | if(event) |
|  | event->Wait(); |
|  | } |
|  |  |
|  | GrBackendFormatSkiaOutputSurfaceImpl::GetGrBackendFormatForTexture( |
|  | ResourceFormat resource\_format, |
|  | uint32\_t gl\_texture\_target, |
|  | const absl::optional<gpu::VulkanYCbCrInfo>& ycbcr\_info){ |
|  | if(dependency\_->IsUsingVulkan()){ |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | if(!ycbcr\_info){ |
|  | // YCbCr info is required for YUV images. |
|  | DCHECK(resource\_format != YVU\_420 && |
|  | resource\_format != YUV\_420\_BIPLANAR && resource\_format != P010); |
|  | returnGrBackendFormat::MakeVk(ToVkFormat(resource\_format)); |
|  | } |
|  |  |
|  | // Assume optimal tiling. |
|  | GrVkYcbcrConversionInfo gr\_ycbcr\_info = |
|  | CreateGrVkYcbcrConversionInfo(dependency\_->GetVulkanContextProvider() |
|  | ->GetDeviceQueue() |
|  | ->GetVulkanPhysicalDevice(), |
|  | VK\_IMAGE\_TILING\_OPTIMAL, ycbcr\_info); |
|  | returnGrBackendFormat::MakeVk(gr\_ycbcr\_info); |
|  | #endif |
|  | }elseif(dependency\_->IsUsingDawn()){ |
|  | #if BUILDFLAG(SKIA\_USE\_DAWN) |
|  | wgpu::TextureFormat format =ToDawnFormat(resource\_format); |
|  | returnGrBackendFormat::MakeDawn(format); |
|  | #endif |
|  | }elseif(dependency\_->IsUsingMetal()){ |
|  | #if defined(OS\_APPLE) |
|  | returnGrBackendFormat::MakeMtl(ToMTLPixelFormat(resource\_format)); |
|  | #endif |
|  | }else{ |
|  | DCHECK(!ycbcr\_info); |
|  | // Convert internal format from GLES2 to platform GL. |
|  | unsignedint texture\_storage\_format = gpu::GetGrGLBackendTextureFormat( |
|  | impl\_on\_gpu\_->GetFeatureInfo(), resource\_format, |
|  | gr\_context\_thread\_safe\_); |
|  |  |
|  | returnGrBackendFormat::MakeGL(texture\_storage\_format, gl\_texture\_target); |
|  | } |
|  | NOTREACHED(); |
|  | returnGrBackendFormat(); |
|  | } |
|  |  |
|  | uint32\_tSkiaOutputSurfaceImpl::GetFramebufferCopyTextureFormat(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  |  |
|  | return GL\_RGB; |
|  | } |
|  |  |
|  | boolSkiaOutputSurfaceImpl::IsDisplayedAsOverlayPlane()const{ |
|  | return is\_displayed\_as\_overlay\_; |
|  | } |
|  |  |
|  | unsignedSkiaOutputSurfaceImpl::GetOverlayTextureId()const{ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | return0; |
|  | } |
|  |  |
|  | gpu::MailboxSkiaOutputSurfaceImpl::GetOverlayMailbox()const{ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | return last\_swapped\_mailbox\_; |
|  | } |
|  |  |
|  | boolSkiaOutputSurfaceImpl::HasExternalStencilTest()const{ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  |  |
|  | returnfalse; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::ApplyExternalStencil(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | } |
|  |  |
|  | unsignedSkiaOutputSurfaceImpl::UpdateGpuFence(){ |
|  | return0; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetNeedsSwapSizeNotifications( |
|  | bool needs\_swap\_size\_notifications){ |
|  | needs\_swap\_size\_notifications\_ = needs\_swap\_size\_notifications; |
|  | } |
|  |  |
|  | base::ScopedClosureRunnerSkiaOutputSurfaceImpl::GetCacheBackBufferCb(){ |
|  | if(!impl\_on\_gpu\_->gl\_surface()) |
|  | return base::ScopedClosureRunner(); |
|  | return dependency\_->CacheGLSurface(impl\_on\_gpu\_->gl\_surface()); |
|  | } |
|  |  |
|  | gpu::SharedImageInterface\*SkiaOutputSurfaceImpl::GetSharedImageInterface(){ |
|  | return display\_compositor\_controller\_->shared\_image\_interface(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::OnObservingBeginFrameSourceChanged(bool observing){ |
|  | if(!capabilities\_.use\_dynamic\_frame\_buffer\_allocation) |
|  | return; |
|  | idle\_drop\_frame\_buffer\_timer\_.Stop(); |
|  | if(observing) |
|  | return; |
|  |  |
|  | if(num\_allocated\_buffers\_ <=1) |
|  | return; |
|  |  |
|  | constexpr base::TimeDelta kDropFrameBufferDelay = |
|  | base::TimeDelta::FromSeconds(5); |
|  | idle\_drop\_frame\_buffer\_timer\_.Start( |
|  | FROM\_HERE, kDropFrameBufferDelay, |
|  | base::BindOnce( |
|  | \[\](SkiaOutputSurfaceImpl\* self){ |
|  | int available\_buffers\_lower\_bound = |
|  | self->AvailableBuffersLowerBound(); |
|  | if(available\_buffers\_lower\_bound >0){ |
|  | self->num\_allocated\_buffers\_ -= available\_buffers\_lower\_bound; |
|  | self->gpu\_task\_scheduler\_->ScheduleOrRetainGpuTask( |
|  | base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::ReleaseFrameBuffers, |
|  | base::Unretained(self->impl\_on\_gpu\_.get()), |
|  | available\_buffers\_lower\_bound), |
|  | {}); |
|  | } |
|  | }, |
|  | base::Unretained(this))); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::AddContextLostObserver( |
|  | ContextLostObserver\* observer){ |
|  | observers\_.AddObserver(observer); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::RemoveContextLostObserver( |
|  | ContextLostObserver\* observer){ |
|  | observers\_.RemoveObserver(observer); |
|  | } |
|  |  |
|  | gpu::SyncTokenSkiaOutputSurfaceImpl::Flush(){ |
|  | gpu::SyncToken sync\_token( |
|  | gpu::CommandBufferNamespace::VIZ\_SKIA\_OUTPUT\_SURFACE, |
|  | impl\_on\_gpu\_->command\_buffer\_id(),++sync\_fence\_release\_); |
|  | sync\_token.SetVerifyFlush(); |
|  | auto callback = |
|  | base::BindOnce(&SkiaOutputSurfaceImplOnGpu::ReleaseFenceSync, |
|  | base::Unretained(impl\_on\_gpu\_.get()), sync\_fence\_release\_); |
|  | EnqueueGpuTask(std::move(callback),{},/\*make\_current=\*/false, |
|  | /\*need\_framebuffer=\*/false); |
|  | FlushGpuTasks(/\*wait\_for\_finish=\*/false); |
|  | return sync\_token; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::ContextLost(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DLOG(ERROR)<<"SkiaOutputSurfaceImpl::ContextLost()"; |
|  | gr\_context\_thread\_safe\_.reset(); |
|  | for(auto& observer : observers\_) |
|  | observer.OnContextLost(); |
|  | } |
|  |  |
|  | gfx::RectSkiaOutputSurfaceImpl::GetCurrentFramebufferDamage()const{ |
|  | if(use\_damage\_area\_from\_skia\_output\_device\_){ |
|  | DCHECK(damage\_of\_current\_buffer\_); |
|  | return\*damage\_of\_current\_buffer\_; |
|  | } |
|  |  |
|  | if(!frame\_buffer\_damage\_tracker\_){ |
|  | return gfx::Rect(); |
|  | } |
|  |  |
|  | // Allocating brand new buffer, so need to draw whole frame. |
|  | if(ShouldCreateNewBufferForNextSwap()){ |
|  | return gfx::Rect(size\_); |
|  | } |
|  |  |
|  | return frame\_buffer\_damage\_tracker\_->GetCurrentFrameBufferDamage(); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::SetNeedsMeasureNextDrawLatency(){ |
|  | should\_measure\_next\_post\_task\_ =true; |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::PreserveChildSurfaceControls(){ |
|  | // impl\_on\_gpu\_ is released on the GPU thread by a posted task from |
|  | // SkiaOutputSurfaceImpl::dtor. So it is safe to use base::Unretained. |
|  | auto task = |
|  | base::BindOnce(&SkiaOutputSurfaceImplOnGpu::PreserveChildSurfaceControls, |
|  | base::Unretained(impl\_on\_gpu\_.get())); |
|  | EnqueueGpuTask(std::move(task), std::vector<gpu::SyncToken>(), |
|  | /\*make\_current=\*/false, |
|  | /\*need\_framebuffer=\*/false); |
|  | } |
|  |  |
|  | voidSkiaOutputSurfaceImpl::InitDelegatedInkPointRendererReceiver( |
|  | mojo::PendingReceiver<gfx::mojom::DelegatedInkPointRenderer> |
|  | pending\_receiver){ |
|  | auto task = base::BindOnce( |
|  | &SkiaOutputSurfaceImplOnGpu::InitDelegatedInkPointRendererReceiver, |
|  | base::Unretained(impl\_on\_gpu\_.get()), std::move(pending\_receiver)); |
|  | EnqueueGpuTask(std::move(task),{},/\*make\_current=\*/false, |
|  | /\*need\_framebuffer=\*/false); |
|  | } |
|  |  |
|  | intSkiaOutputSurfaceImpl::AvailableBuffersLowerBound()const{ |
|  | // Up to 1 buffer may be held for display, and each pending swap with damage |
|  | // can use up to 1 buffer. Note the result can be negative. |
|  | int pending\_swaps\_with\_damage =0; |
|  | for(bool has\_damage : pending\_swaps\_){ |
|  | if(has\_damage) |
|  | pending\_swaps\_with\_damage++; |
|  | } |
|  | return num\_allocated\_buffers\_ -1- pending\_swaps\_with\_damage; |
|  | } |
|  |  |
|  | boolSkiaOutputSurfaceImpl::ShouldCreateNewBufferForNextSwap()const{ |
|  | return capabilities\_.use\_dynamic\_frame\_buffer\_allocation && |
|  | AvailableBuffersLowerBound()<=0&& |
|  | num\_allocated\_buffers\_ < capabilities\_.number\_of\_buffers; |
|  | } |
|  |  |
|  | }// namespace viz |