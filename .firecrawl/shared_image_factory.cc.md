[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/ [shared\_image](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image)/shared\_image\_factory.cc

blob: 850ad965309762b24c656c5a14d71083ee1a2f3a \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image/shared_image_factory.cc)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/shared_image/shared_image_factory.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_factory.h" |
|  |  |
|  | #include<inttypes.h> |
|  |  |
|  | #include<memory> |
|  |  |
|  | #include"base/debug/crash\_logging.h" |
|  | #include"base/debug/dump\_without\_crashing.h" |
|  | #include"base/metrics/histogram\_functions.h" |
|  | #include"base/strings/string\_split.h" |
|  | #include"base/trace\_event/memory\_dump\_manager.h" |
|  | #include"build/build\_config.h" |
|  | #include"build/chromecast\_buildflags.h" |
|  | #include"components/viz/common/resources/shared\_image\_format\_utils.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_info.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_trace\_utils.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_usage.h" |
|  | #include"gpu/command\_buffer/service/gles2\_cmd\_decoder.h" |
|  | #include"gpu/command\_buffer/service/service\_utils.h" |
|  | #include"gpu/command\_buffer/service/shared\_context\_state.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/compound\_image\_backing.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/cpu\_readback\_upload\_copy\_strategy.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/egl\_image\_backing\_factory.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/gl\_texture\_image\_backing\_factory.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/raw\_draw\_image\_backing\_factory.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_backing.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_copy\_manager.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_format\_service\_utils.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_manager.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_representation.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_memory\_copy\_strategy.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_memory\_image\_backing\_factory.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/wrapped\_sk\_image\_backing\_factory.h" |
|  | #include"gpu/config/gpu\_finch\_features.h" |
|  |  |
|  | #if BUILDFLAG(USE\_DAWN) |
|  | #include"gpu/command\_buffer/service/shared\_image/dawn\_copy\_strategy.h" |
|  | #endif |
|  | #include"gpu/config/gpu\_preferences.h" |
|  | #include"ui/base/ozone\_buildflags.h" |
|  | #include"ui/base/ui\_base\_features.h" |
|  | #include"ui/gfx/gpu\_memory\_buffer\_handle.h" |
|  | #include"ui/gl/gl\_display.h" |
|  | #include"ui/gl/gl\_implementation.h" |
|  | #include"ui/gl/gl\_switches.h" |
|  | #include"ui/gl/gl\_utils.h" |
|  | #include"ui/gl/gl\_version\_info.h" |
|  | #include"ui/gl/trace\_util.h" |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | #include"components/viz/common/gpu/vulkan\_context\_provider.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/angle\_vulkan\_image\_backing\_factory.h" |
|  | #include"gpu/vulkan/vulkan\_device\_queue.h" |
|  |  |
|  | #if BUILDFLAG(IS\_LINUX) \|\| BUILDFLAG(IS\_FUCHSIA) \|\| BUILDFLAG(IS\_WIN) |
|  | #include"gpu/command\_buffer/service/shared\_image/external\_vk\_image\_backing\_factory.h" |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | #include<vulkan/vulkan\_android.h> |
|  | #endif |
|  |  |
|  | #endif// BUILDFLAG(ENABLE\_VULKAN) |
|  |  |
|  | #if BUILDFLAG(IS\_OZONE) |
|  | #include"gpu/command\_buffer/service/shared\_image/ozone\_image\_backing\_factory.h" |
|  | #include"ui/ozone/public/gl\_ozone.h" |
|  | #include"ui/ozone/public/ozone\_platform.h" |
|  | #include"ui/ozone/public/surface\_factory\_ozone.h" |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | #include"gpu/command\_buffer/service/shared\_image/iosurface\_image\_backing\_factory.h" |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | #include"gpu/command\_buffer/service/dxgi\_shared\_handle\_manager.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/d3d\_image\_backing\_factory.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/dcomp\_image\_backing\_factory.h" |
|  | #include"ui/gl/direct\_composition\_support.h" |
|  | #include"ui/gl/gl\_angle\_util\_win.h" |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | #if BUILDFLAG(IS\_FUCHSIA) |
|  | #include<lib/zx/channel.h> |
|  | #include"gpu/vulkan/vulkan\_device\_queue.h" |
|  | #include"gpu/vulkan/vulkan\_implementation.h" |
|  | #endif// BUILDFLAG(IS\_FUCHSIA) |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | #include"gpu/command\_buffer/service/shared\_image/ahardwarebuffer\_image\_backing\_factory.h" |
|  | #endif// BUILDFLAG(IS\_ANDROID) |
|  |  |
|  | #if BUILDFLAG(USE\_DAWN) |
|  | #include"gpu/command\_buffer/service/shared\_image/dawn\_image\_backing\_factory.h" |
|  | #endif// BUILDFLAG(USE\_DAWN) |
|  |  |
|  | #if BUILDFLAG(IS\_CHROMEOS) |
|  | #include"ash/constants/ash\_switches.h" |
|  | #endif// BUILDFLAG(IS\_CHROMEOS) |
|  |  |
|  | #include"base/feature\_list.h" |
|  |  |
|  | namespace gpu { |
|  |  |
|  | SharedImageFactoryRef::SharedImageFactoryRef(SharedImageFactory\* factory) |
|  | : factory\_(factory){} |
|  |  |
|  | SharedImageFactoryRef::~SharedImageFactoryRef()=default; |
|  |  |
|  | namespace{ |
|  |  |
|  | constchar\*GmbTypeToString(gfx::GpuMemoryBufferType type){ |
|  | switch(type){ |
|  | case gfx::EMPTY\_BUFFER: |
|  | return"empty"; |
|  | case gfx::SHARED\_MEMORY\_BUFFER: |
|  | return"shared\_memory"; |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | case gfx::IO\_SURFACE\_BUFFER: |
|  | return"platform"; |
|  | #endif |
|  | #if BUILDFLAG(IS\_LINUX) \|\| BUILDFLAG(IS\_CHROMEOS) \|\| BUILDFLAG(IS\_FUCHSIA) |
|  | case gfx::NATIVE\_PIXMAP: |
|  | return"platform"; |
|  | #endif |
|  | #if BUILDFLAG(IS\_WIN) |
|  | case gfx::DXGI\_SHARED\_HANDLE: |
|  | return"platform"; |
|  | #endif |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | case gfx::ANDROID\_HARDWARE\_BUFFER: |
|  | return"platform"; |
|  | #endif |
|  | } |
|  | NOTREACHED(); |
|  | } |
|  |  |
|  | gfx::GpuMemoryBufferTypeGetNativeBufferType(){ |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | return gfx::GpuMemoryBufferType::IO\_SURFACE\_BUFFER; |
|  | #elif BUILDFLAG(IS\_ANDROID) |
|  | return gfx::GpuMemoryBufferType::ANDROID\_HARDWARE\_BUFFER; |
|  | #elif BUILDFLAG(IS\_LINUX)\|\| BUILDFLAG(IS\_CHROMEOS)\|\| BUILDFLAG(IS\_FUCHSIA) |
|  | return gfx::GpuMemoryBufferType::NATIVE\_PIXMAP; |
|  | #elif BUILDFLAG(IS\_WIN) |
|  | return gfx::GpuMemoryBufferType::DXGI\_SHARED\_HANDLE; |
|  | #else |
|  | return gfx::GpuMemoryBufferType::EMPTY\_BUFFER; |
|  | #endif |
|  | } |
|  |  |
|  | }// namespace |
|  |  |
|  | SharedImageFactory::SharedImageFactory( |
|  | constGpuPreferences& gpu\_preferences, |
|  | constGpuDriverBugWorkarounds& workarounds, |
|  | constGpuFeatureInfo& gpu\_feature\_info, |
|  | SharedContextState\* context\_state, |
|  | SharedImageManager\* shared\_image\_manager, |
|  | scoped\_refptr<gpu::MemoryTracker> memory\_tracker, |
|  | bool is\_for\_display\_compositor) |
|  | : shared\_image\_manager\_(shared\_image\_manager), |
|  | context\_state\_(context\_state), |
|  | memory\_type\_tracker\_( |
|  | std::make\_unique<MemoryTypeTracker>(std::move(memory\_tracker))), |
|  | is\_for\_display\_compositor\_(is\_for\_display\_compositor), |
|  | gr\_context\_type\_(context\_state\_ ? context\_state\_->gr\_context\_type() |
|  | :GrContextType::kNone), |
|  | gpu\_preferences\_(gpu\_preferences), |
|  | #if BUILDFLAG(IS\_MAC) |
|  | texture\_target\_for\_io\_surfaces\_(GetTextureTargetForIOSurfaces()), |
|  | #endif |
|  | workarounds\_(workarounds){ |
|  | factory\_ref\_ = base::MakeRefCounted<SharedImageFactoryRef>(this); |
|  | copy\_manager\_ = base::MakeRefCounted<SharedImageCopyManager>(); |
|  | copy\_manager\_->AddStrategy(std::make\_unique<SharedMemoryCopyStrategy>()); |
|  | copy\_manager\_->AddStrategy(std::make\_unique<CPUReadbackUploadCopyStrategy>()); |
|  | #if BUILDFLAG(USE\_DAWN) |
|  | copy\_manager\_->AddStrategy(std::make\_unique<DawnCopyStrategy>()); |
|  | #endif |
|  |  |
|  | auto shared\_memory\_backing\_factory = |
|  | std::make\_unique<SharedMemoryImageBackingFactory>(); |
|  | factories\_.push\_back(std::move(shared\_memory\_backing\_factory)); |
|  |  |
|  | // if GL is disabled, it only needs SharedMemoryImageBackingFactory. |
|  | if(gl::GetGLImplementation()== gl::kGLImplementationDisabled){ |
|  | return; |
|  | } |
|  |  |
|  | CHECK(context\_state\_); |
|  | scoped\_refptr<gles2::FeatureInfo> feature\_info = |
|  | context\_state\_->feature\_info(); |
|  |  |
|  | if(!feature\_info){ |
|  | // For some unit tests like SharedImageFactoryTest, \|shared\_context\_state\_\| |
|  | // could be nullptr. |
|  | bool use\_passthrough = gpu\_preferences.use\_passthrough\_cmd\_decoder; |
|  | feature\_info =new gles2::FeatureInfo(workarounds\_, gpu\_feature\_info); |
|  | feature\_info->Initialize(ContextType::CONTEXT\_TYPE\_OPENGLES2, |
|  | use\_passthrough, gles2::DisallowedFeatures()); |
|  | } |
|  |  |
|  | // Skia specific factories can't be used without a Skia context. |
|  | if(gr\_context\_type\_ !=GrContextType::kNone){ |
|  | auto wrapped\_sk\_image\_factory = |
|  | std::make\_unique<WrappedSkImageBackingFactory>(context\_state\_); |
|  | factories\_.push\_back(std::move(wrapped\_sk\_image\_factory)); |
|  |  |
|  | if(features::IsUsingRawDraw()){ |
|  | auto factory = std::make\_unique<RawDrawImageBackingFactory>(); |
|  | factories\_.push\_back(std::move(factory)); |
|  | } |
|  | } |
|  |  |
|  | bool use\_gl = |
|  | !is\_for\_display\_compositor\_ \|\| gr\_context\_type\_ ==GrContextType::kGL; |
|  | if(use\_gl){ |
|  | // On Windows readback is slower with GLTextureImageBacking than |
|  | // D3DImageBacking so prefer D3DImageBacking for software GMBs. |
|  | bool supports\_cpu\_upload =!BUILDFLAG(IS\_WIN); |
|  | auto gl\_texture\_backing\_factory = |
|  | std::make\_unique<GLTextureImageBackingFactory>( |
|  | gpu\_preferences\_, workarounds\_, feature\_info.get(), |
|  | context\_state\_->progress\_reporter(), supports\_cpu\_upload); |
|  | factories\_.push\_back(std::move(gl\_texture\_backing\_factory)); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | if(gl::DirectCompositionSupported()){ |
|  | factories\_.push\_back( |
|  | std::make\_unique<DCompImageBackingFactory>(context\_state\_)); |
|  | } |
|  | // WebNN requires use of shared images for WebGPUInterop. |
|  | constbool is\_webnn\_feature\_enabled = |
|  | (gpu\_feature\_info.status\_values\[GPU\_FEATURE\_TYPE\_WEBNN\]== |
|  | kGpuFeatureStatusEnabled); |
|  |  |
|  | constbool enable\_webnn\_only\_d3d\_factory = |
|  | is\_webnn\_feature\_enabled &&!IsD3DSharedImageSupported(); |
|  |  |
|  | if(IsD3DSharedImageSupported()\|\| enable\_webnn\_only\_d3d\_factory){ |
|  | auto d3d\_factory = std::make\_unique<D3DImageBackingFactory>( |
|  | context\_state\_->GetD3D11Device(), |
|  | shared\_image\_manager\_->dxgi\_shared\_handle\_manager(), |
|  | context\_state\_->GetGLFormatCaps(), workarounds\_, |
|  | enable\_webnn\_only\_d3d\_factory); |
|  | factories\_.push\_back(std::move(d3d\_factory)); |
|  | } |
|  | { |
|  | auto gl\_texture\_backing\_factory = |
|  | std::make\_unique<GLTextureImageBackingFactory>( |
|  | gpu\_preferences\_, workarounds\_, feature\_info.get(), |
|  | context\_state\_->progress\_reporter(), |
|  | /\*supports\_cpu\_upload=\*/true); |
|  | factories\_.push\_back(std::move(gl\_texture\_backing\_factory)); |
|  | } |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | // If Chrome and ANGLE are sharing the same vulkan device queue, AngleVulkan |
|  | // backing will be used for interop. |
|  | if((gr\_context\_type\_ ==GrContextType::kVulkan)&& |
|  | (base::FeatureList::IsEnabled(features::kVulkanFromANGLE))){ |
|  | auto factory = std::make\_unique<AngleVulkanImageBackingFactory>( |
|  | gpu\_preferences\_, workarounds\_, context\_state\_); |
|  | factories\_.push\_back(std::move(factory)); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | if(gr\_context\_type\_ ==GrContextType::kVulkan){ |
|  | auto external\_vk\_image\_factory = |
|  | std::make\_unique<ExternalVkImageBackingFactory>( |
|  | context\_state\_, |
|  | gpu\_preferences\_.enable\_webgpu\_on\_vk\_via\_gl\_interop); |
|  | factories\_.push\_back(std::move(external\_vk\_image\_factory)); |
|  | } |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  | #endif// BUILDFLAG(ENABLE\_VULKAN) |
|  |  |
|  | // Create EGLImageBackingFactory if egl images are supported. Note that the |
|  | // factory creation is kept here to preserve the current preference of factory |
|  | // to be used. |
|  | auto\* egl\_display = gl::GetDefaultDisplayEGL(); |
|  | if(use\_gl && egl\_display && egl\_display->ext->b\_EGL\_KHR\_image\_base && |
|  | egl\_display->ext->b\_EGL\_KHR\_gl\_texture\_2D\_image && |
|  | egl\_display->ext->b\_EGL\_KHR\_fence\_sync && |
|  | gl::g\_current\_gl\_driver->ext.b\_GL\_OES\_EGL\_image){ |
|  | auto egl\_backing\_factory = std::make\_unique<EGLImageBackingFactory>( |
|  | gpu\_preferences\_, workarounds\_, feature\_info.get()); |
|  | factories\_.push\_back(std::move(egl\_backing\_factory)); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | bool is\_ahb\_supported =true; |
|  | if(gr\_context\_type\_ ==GrContextType::kVulkan){ |
|  | constauto& enabled\_extensions = context\_state\_->vk\_context\_provider() |
|  | ->GetDeviceQueue() |
|  | ->enabled\_extensions(); |
|  | is\_ahb\_supported = gfx::HasExtension( |
|  | enabled\_extensions, |
|  | VK\_ANDROID\_EXTERNAL\_MEMORY\_ANDROID\_HARDWARE\_BUFFER\_EXTENSION\_NAME); |
|  | } |
|  | if(is\_ahb\_supported){ |
|  | auto ahb\_factory = std::make\_unique<AHardwareBufferImageBackingFactory>( |
|  | feature\_info.get(), gpu\_preferences\_, |
|  | context\_state\_->vk\_context\_provider()); |
|  | ahb\_factory\_ = ahb\_factory.get(); |
|  | factories\_.push\_back(std::move(ahb\_factory)); |
|  | } |
|  | #elif BUILDFLAG(IS\_OZONE) |
|  | // For all Ozone platforms - Desktop Linux, ChromeOS, Fuchsia, CastOS. |
|  | if(ui::OzonePlatform::GetInstance() |
|  | ->GetPlatformRuntimeProperties() |
|  | .supports\_native\_pixmaps){ |
|  | auto ozone\_factory = std::make\_unique<OzoneImageBackingFactory>( |
|  | context\_state\_, workarounds\_); |
|  | factories\_.push\_back(std::move(ozone\_factory)); |
|  | } |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) && (BUILDFLAG(IS\_LINUX) \|\| BUILDFLAG(IS\_FUCHSIA)) |
|  | if(gr\_context\_type\_ ==GrContextType::kVulkan |
|  | #if BUILDFLAG(USE\_WEBGPU\_ON\_VULKAN\_VIA\_GL\_INTEROP) |
|  | /\\* We support GL context for WebGPU gl-vulkan interop (on linux).\*/ |
|  | \|\| gpu\_preferences\_.enable\_webgpu\_on\_vk\_via\_gl\_interop |
|  | #endif |
|  | ){ |
|  | auto external\_vk\_image\_factory = |
|  | std::make\_unique<ExternalVkImageBackingFactory>( |
|  | context\_state\_, |
|  | gpu\_preferences\_.enable\_webgpu\_on\_vk\_via\_gl\_interop); |
|  | factories\_.push\_back(std::move(external\_vk\_image\_factory)); |
|  | } |
|  | #endif// BUILDFLAG(ENABLE\_VULKAN) && (BUILDFLAG(IS\_LINUX) \|\| |
|  | // BUILDFLAG(IS\_FUCHSIA)) |
|  | #endif// BUILDFLAG(IS\_OZONE) |
|  |  |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | { |
|  | auto iosurface\_backing\_factory = |
|  | std::make\_unique<IOSurfaceImageBackingFactory>( |
|  | gr\_context\_type\_, context\_state\_->GetMaxTextureSize(), |
|  | feature\_info.get(), context\_state\_->progress\_reporter(), |
|  | #if BUILDFLAG(IS\_MAC) |
|  | texture\_target\_for\_io\_surfaces\_ |
|  | #else |
|  | GL\_TEXTURE\_2D |
|  | #endif |
|  | ); |
|  | factories\_.push\_back(std::move(iosurface\_backing\_factory)); |
|  | } |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(USE\_DAWN) |
|  | // This factory will only be used with skia graphite dawn as of now. It is |
|  | // currently not in use at all and will be soon enabled to be used with |
|  | // CompoundSharedImage. It will be used when there is no other backing |
|  | // which can support dawn representation. Hence it is added here at the end |
|  | // in the list. |
|  | if(gr\_context\_type\_ ==GrContextType::kGraphiteDawn){ |
|  | factories\_.push\_back(std::make\_unique<DawnImageBackingFactory>()); |
|  | } |
|  | #endif// BUILDFLAG(USE\_DAWN) |
|  | } |
|  |  |
|  | SharedImageFactory::~SharedImageFactory(){ |
|  | DCHECK(shared\_images\_.empty()); |
|  | factory\_ref\_->Invalidate(); |
|  | } |
|  |  |
|  | boolSharedImageFactory::CreateSharedImage( |
|  | constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | gpu::SurfaceHandle surface\_handle, |
|  | std::optional<SharedImagePoolId> pool\_id){ |
|  | auto& format = si\_info.format; |
|  | auto& size = si\_info.size; |
|  | auto& usage = si\_info.usage; |
|  | auto\* factory = |
|  | GetFactoryByUsage(usage, format, size, |
|  | /\*pixel\_data=\*/{}, gfx::EMPTY\_BUFFER, |
|  | /\*stream=\*/std::nullopt,/\*params=\*/nullptr); |
|  | if(!factory){ |
|  | LogGetFactoryFailed(usage, format, gfx::EMPTY\_BUFFER, size, |
|  | si\_info.debug\_label); |
|  | returnfalse; |
|  | } |
|  |  |
|  | auto temp\_backing = factory->CreateSharedImage( |
|  | mailbox, si\_info, surface\_handle,IsSharedBetweenThreads(usage)); |
|  |  |
|  | std::unique\_ptr<SharedImageBacking> backing = |
|  | CompoundImageBacking::WrapExternalBacking(this, copy\_manager(), |
|  | std::move(temp\_backing)); |
|  |  |
|  | DVLOG\_IF(1,!!backing)<<"CreateSharedImage\["<< backing->GetName() |\
|  | <<"\] size="<< size.ToString() |
|  | <<" usage="<<CreateLabelForSharedImageUsage(usage) |
|  | <<" format="<< format.ToString(); |
|  | returnRegisterBacking(std::move(backing), std::move(pool\_id)); |
|  | } |
|  |  |
|  | // static |
|  | boolSharedImageFactory::IsNativeBufferSupported( |
|  | viz::SharedImageFormat format, |
|  | gfx::BufferUsage usage, |
|  | const gfx::GpuExtraInfo& gpu\_extra\_info){ |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | switch(usage){ |
|  | case gfx::BufferUsage::GPU\_READ: |
|  | case gfx::BufferUsage::SCANOUT: |
|  | case gfx::BufferUsage::SCANOUT\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::GPU\_READ\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_FRONT\_RENDERING: |
|  | case gfx::BufferUsage::SCANOUT\_VEA\_CPU\_READ: |
|  | return format == viz::SinglePlaneFormat::kBGRA\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kRGBA\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kBGRX\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kRGBX\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kR\_8 \|\| |
|  | format == viz::SinglePlaneFormat::kRG\_88 \|\| |
|  | format == viz::SinglePlaneFormat::kR\_16 \|\| |
|  | format == viz::SinglePlaneFormat::kRG\_1616 \|\| |
|  | format == viz::SinglePlaneFormat::kRGBA\_F16 \|\| |
|  | format == viz::SinglePlaneFormat::kBGRA\_1010102 \|\| |
|  | format == viz::MultiPlaneFormat::kNV12 \|\| |
|  | format == viz::MultiPlaneFormat::kNV12A \|\| |
|  | format == viz::MultiPlaneFormat::kP010; |
|  | case gfx::BufferUsage::SCANOUT\_VDA\_WRITE: |
|  | case gfx::BufferUsage::PROTECTED\_SCANOUT: |
|  | case gfx::BufferUsage::PROTECTED\_SCANOUT\_VDA\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_CAMERA\_READ\_WRITE: |
|  | case gfx::BufferUsage::CAMERA\_AND\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::VEA\_READ\_CAMERA\_AND\_CPU\_READ\_WRITE: |
|  | returnfalse; |
|  | } |
|  | NOTREACHED(); |
|  | #elif BUILDFLAG(IS\_ANDROID) |
|  | switch(usage){ |
|  | case gfx::BufferUsage::GPU\_READ: |
|  | case gfx::BufferUsage::SCANOUT: |
|  | return format == viz::SinglePlaneFormat::kRGBA\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kRGBX\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kBGR\_565; |
|  | case gfx::BufferUsage::SCANOUT\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::GPU\_READ\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_VDA\_WRITE: |
|  | case gfx::BufferUsage::PROTECTED\_SCANOUT: |
|  | case gfx::BufferUsage::PROTECTED\_SCANOUT\_VDA\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_CAMERA\_READ\_WRITE: |
|  | case gfx::BufferUsage::CAMERA\_AND\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_VEA\_CPU\_READ: |
|  | case gfx::BufferUsage::VEA\_READ\_CAMERA\_AND\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_FRONT\_RENDERING: |
|  | returnfalse; |
|  | } |
|  | NOTREACHED(); |
|  | #elif BUILDFLAG(IS\_OZONE) |
|  | return ui::OzonePlatform::GetInstance()->IsNativePixmapConfigSupported(format, |
|  | usage); |
|  | #elif BUILDFLAG(IS\_WIN) |
|  | switch(usage){ |
|  | case gfx::BufferUsage::GPU\_READ: |
|  | case gfx::BufferUsage::SCANOUT: |
|  | return format == viz::SinglePlaneFormat::kRGBA\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kRGBX\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kBGRA\_8888 \|\| |
|  | format == viz::SinglePlaneFormat::kBGRX\_8888; |
|  | case gfx::BufferUsage::SCANOUT\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::GPU\_READ\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_VDA\_WRITE: |
|  | case gfx::BufferUsage::PROTECTED\_SCANOUT: |
|  | case gfx::BufferUsage::PROTECTED\_SCANOUT\_VDA\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_CAMERA\_READ\_WRITE: |
|  | case gfx::BufferUsage::CAMERA\_AND\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_VEA\_CPU\_READ: |
|  | case gfx::BufferUsage::VEA\_READ\_CAMERA\_AND\_CPU\_READ\_WRITE: |
|  | case gfx::BufferUsage::SCANOUT\_FRONT\_RENDERING: |
|  | returnfalse; |
|  | } |
|  | NOTREACHED(); |
|  | #else |
|  | returnfalse; |
|  | #endif |
|  | } |
|  |  |
|  | boolSharedImageFactory::CreateSharedImage(constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | SurfaceHandle surface\_handle, |
|  | gfx::BufferUsage buffer\_usage){ |
|  | auto& format = si\_info.format; |
|  | auto& size = si\_info.size; |
|  | auto& usage = si\_info.usage; |
|  | auto& debug\_label = si\_info.debug\_label; |
|  | auto native\_buffer\_supported = |
|  | IsNativeBufferSupported(format, buffer\_usage, gpu\_extra\_info\_); |
|  | std::unique\_ptr<SharedImageBacking> backing; |
|  |  |
|  | if(native\_buffer\_supported){ |
|  | auto\* factory =GetFactoryByUsage(usage, format, size, |
|  | /\*pixel\_data=\*/{},GetNativeBufferType(), |
|  | /\*stream=\*/std::nullopt, |
|  | /\*params=\*/nullptr); |
|  | if(!factory){ |
|  | LogGetFactoryFailed(usage, format,GetNativeBufferType(), size, |
|  | debug\_label); |
|  | returnfalse; |
|  | } |
|  |  |
|  | auto temp\_backing = |
|  | factory->CreateSharedImage(mailbox, si\_info, surface\_handle, |
|  | IsSharedBetweenThreads(usage), buffer\_usage); |
|  |  |
|  | backing =CompoundImageBacking::WrapExternalBacking( |
|  | this, copy\_manager(), std::move(temp\_backing)); |
|  |  |
|  | DVLOG\_IF(1,!!backing)<<"CreateSharedImageBackedByBuffer\[" |\
|  | << backing->GetName()<<"\] size="<< size.ToString() |
|  | <<" usage="<<CreateLabelForSharedImageUsage(usage) |
|  | <<" format="<< format.ToString(); |
|  | }else{ |
|  | // If native buffers are not supported, try to create shared memory based |
|  | // backings. |
|  | if(SharedMemoryImageBackingFactory::IsBufferUsageSupported(buffer\_usage)&& |
|  | SharedMemoryImageBackingFactory::IsSizeValidForFormat(size, format)){ |
|  | // Clear the external sampler prefs for shared memory case if it is set. |
|  | // https://issues.chromium.org/339546249. |
|  | viz::SharedImageFormat format\_copy = format; |
|  | if(format\_copy.PrefersExternalSampler()){ |
|  | format\_copy.ClearPrefersExternalSampler(); |
|  | } |
|  | auto\* factory = |
|  | GetFactoryByUsage(usage, format\_copy, size, |
|  | /\*pixel\_data=\*/{}, gfx::SHARED\_MEMORY\_BUFFER, |
|  | /\*stream=\*/std::nullopt,/\*params=\*/nullptr); |
|  |  |
|  | bool use\_compound =false; |
|  | if(!factory &&!IsSharedBetweenThreads(usage)){ |
|  | // Check if CompoundImageBacking can be created. CompoundImageBacking |
|  | // holds a shared memory buffer plus another GPU backing type to satisfy |
|  | // the requirements. |
|  | SharedImageInfo si\_info\_copy(format\_copy, size, si\_info.color\_space, |
|  | si\_info.surface\_origin, si\_info.alpha\_type, |
|  | usage, debug\_label); |
|  | backing =CompoundImageBacking::Create(this, copy\_manager(), mailbox, |
|  | si\_info\_copy, buffer\_usage); |
|  | use\_compound = backing !=nullptr; |
|  | } |
|  |  |
|  | if(!use\_compound){ |
|  | if(factory){ |
|  | SharedImageInfo si\_info\_copy(format\_copy, size, si\_info.color\_space, |
|  | si\_info.surface\_origin, |
|  | si\_info.alpha\_type, usage, debug\_label); |
|  | auto temp\_backing = factory->CreateSharedImage( |
|  | mailbox, si\_info\_copy, surface\_handle, |
|  | IsSharedBetweenThreads(usage), buffer\_usage); |
|  | backing =CompoundImageBacking::WrapExternalBacking( |
|  | this, copy\_manager(), std::move(temp\_backing)); |
|  | DVLOG\_IF(1,!!backing) |
|  | <<"CreateSharedImageBackedByBuffer\["<< backing->GetName() |\
|  | <<"\] size="<< size.ToString() |
|  | <<" usage="<<CreateLabelForSharedImageUsage(usage) |
|  | <<" format="<< format\_copy.ToString(); |
|  | }else{ |
|  | LogGetFactoryFailed(usage, format\_copy, gfx::SHARED\_MEMORY\_BUFFER, |
|  | size, debug\_label); |
|  | returnfalse; |
|  | } |
|  | } |
|  | } |
|  | } |
|  | returnRegisterBacking(std::move(backing)); |
|  | } |
|  |  |
|  | boolSharedImageFactory::CreateSharedImage(constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | base::span<constuint8\_t> data){ |
|  | auto& format = si\_info.format; |
|  | auto& size = si\_info.size; |
|  | auto& usage = si\_info.usage; |
|  | if(!format.is\_single\_plane()){ |
|  | // Pixel upload path only supports single-planar formats. |
|  | LOG(ERROR)<<"Invalid format "<< format.ToString(); |
|  | returnfalse; |
|  | } |
|  |  |
|  | SharedImageBackingFactory\*const factory = |
|  | GetFactoryByUsage(usage, format, size, data, gfx::EMPTY\_BUFFER, |
|  | /\*stream=\*/std::nullopt,/\*params=\*/nullptr); |
|  | if(!factory){ |
|  | LogGetFactoryFailed(usage, format, gfx::EMPTY\_BUFFER, size, |
|  | si\_info.debug\_label); |
|  | returnfalse; |
|  | } |
|  |  |
|  | auto temp\_backing = factory->CreateSharedImage( |
|  | mailbox, si\_info,IsSharedBetweenThreads(usage), data); |
|  |  |
|  | std::unique\_ptr<SharedImageBacking> backing = |
|  | CompoundImageBacking::WrapExternalBacking(this, copy\_manager(), |
|  | std::move(temp\_backing)); |
|  |  |
|  | DVLOG\_IF(1,!!backing)<<"CreateSharedImagePixels\["<< backing->GetName() |\
|  | <<"\] with pixels size="<< size.ToString() |
|  | <<" usage="<<CreateLabelForSharedImageUsage(usage) |
|  | <<" format="<< format.ToString(); |
|  |  |
|  | returnRegisterBacking(std::move(backing)); |
|  | } |
|  |  |
|  | boolSharedImageFactory::CreateSharedImage( |
|  | constMailbox& mailbox, |
|  | constSharedImageInfo& si\_info, |
|  | gfx::GpuMemoryBufferHandle buffer\_handle, |
|  | std::optional<SharedImagePoolId> pool\_id){ |
|  | auto& format = si\_info.format; |
|  | auto& size = si\_info.size; |
|  | auto& usage = si\_info.usage; |
|  | auto& debug\_label = si\_info.debug\_label; |
|  | gfx::GpuMemoryBufferType gmb\_type = buffer\_handle.type; |
|  |  |
|  | bool use\_compound =false; |
|  | std::unique\_ptr<SharedImageBacking> backing; |
|  | SharedImageBackingFactory\* factory =nullptr; |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | if(ahb\_factory\_ && |
|  | ahb\_factory\_->IsSupportedForMappableBuffer(usage, format, gmb\_type)){ |
|  | factory = ahb\_factory\_; |
|  | } |
|  | #endif// BUILDFLAG(IS\_ANDROID) |
|  | if(!factory){ |
|  | factory =GetFactoryByUsage(usage, format, size,/\*pixel\_data=\*/{}, |
|  | gmb\_type,/\*stream=\*/std::nullopt, |
|  | /\*params=\*/nullptr); |
|  | } |
|  | if(!factory && gmb\_type == gfx::SHARED\_MEMORY\_BUFFER && |
|  | !IsSharedBetweenThreads(usage)){ |
|  | // Check if CompoundImageBacking can be created. CompoundImageBacking holds |
|  | // a shared memory buffer plus another GPU backing type to satisfy the |
|  | // requirements. |
|  | backing =CompoundImageBacking::Create(this, copy\_manager(), mailbox, |
|  | buffer\_handle.Clone(), si\_info); |
|  | use\_compound = backing !=nullptr; |
|  | } |
|  |  |
|  | if(!use\_compound &&!factory){ |
|  | LogGetFactoryFailed(usage, format, gmb\_type, size, debug\_label); |
|  | returnfalse; |
|  | } |
|  |  |
|  | if(!use\_compound){ |
|  | auto temp\_backing = factory->CreateSharedImage( |
|  | mailbox, si\_info,IsSharedBetweenThreads(usage), |
|  | std::move(buffer\_handle)); |
|  |  |
|  | backing =CompoundImageBacking::WrapExternalBacking( |
|  | this, copy\_manager(), std::move(temp\_backing)); |
|  | } |
|  |  |
|  | DVLOG\_IF(1,!!backing)<<"CreateSharedImageWithBuffer\["<< backing->GetName() |\
|  | <<"\] size="<< size.ToString() |
|  | <<" usage="<<CreateLabelForSharedImageUsage(usage) |
|  | <<" format="<< format.ToString() |
|  | <<" gmb\_type="<<GmbTypeToString(gmb\_type); |
|  |  |
|  | returnRegisterBacking(std::move(backing), std::move(pool\_id)); |
|  | } |
|  |  |
|  | boolSharedImageFactory::UpdateSharedImage( |
|  | constMailbox& mailbox, |
|  | std::unique\_ptr<gfx::GpuFence> in\_fence){ |
|  | return shared\_image\_manager\_->UpdateSharedImage(mailbox, std::move(in\_fence)); |
|  | } |
|  |  |
|  | boolSharedImageFactory::DestroySharedImage(constMailbox& mailbox){ |
|  | auto it = shared\_images\_.find(mailbox); |
|  | if(it == shared\_images\_.end()){ |
|  | LOG(ERROR)<<"DestroySharedImage: Could not find shared image mailbox"; |
|  | returnfalse; |
|  | } |
|  | shared\_images\_.erase(it); |
|  | returntrue; |
|  | } |
|  |  |
|  | voidSharedImageFactory::SetSharedImagePurgeable(constMailbox& mailbox, |
|  | bool purgeable){ |
|  | return shared\_image\_manager\_->SetPurgeable(mailbox, purgeable); |
|  | } |
|  |  |
|  | voidSharedImageFactory::DestroyAllSharedImages(bool have\_context){ |
|  | if(!have\_context){ |
|  | for(auto&\[\_, shared\_image\]: shared\_images\_){ |
|  | shared\_image->OnContextLost(); |
|  | } |
|  | } |
|  | shared\_images\_.clear(); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | boolSharedImageFactory::IsD3DSharedImageSupported()const{ |
|  | if(!context\_state\_){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | return D3DImageBackingFactory::IsD3DSharedImageSupported( |
|  | context\_state\_->GetD3D11Device().Get(), gpu\_preferences\_); |
|  | } |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | #if BUILDFLAG(IS\_FUCHSIA) |
|  | voidSharedImageFactory::RegisterSysmemBufferCollection( |
|  | zx::eventpair service\_handle, |
|  | zx::channel sysmem\_token, |
|  | const viz::SharedImageFormat& format, |
|  | gfx::BufferUsage usage, |
|  | bool register\_with\_image\_pipe){ |
|  | auto\* vulkan\_context\_provider = context\_state\_->vk\_context\_provider(); |
|  | VkDevice device = |
|  | vulkan\_context\_provider->GetDeviceQueue()->GetVulkanDevice(); |
|  | DCHECK(device != VK\_NULL\_HANDLE); |
|  | vulkan\_context\_provider->GetVulkanImplementation() |
|  | ->RegisterSysmemBufferCollection( |
|  | device, std::move(service\_handle), std::move(sysmem\_token), format, |
|  | usage, gfx::Size(),0, register\_with\_image\_pipe); |
|  | } |
|  | #endif// BUILDFLAG(IS\_FUCHSIA) |
|  |  |
|  | boolSharedImageFactory::CopyToGpuMemoryBuffer(constMailbox& mailbox){ |
|  | auto\* shared\_image =GetFactoryRef(mailbox); |
|  | if(!shared\_image){ |
|  | DLOG(ERROR)<<"CopyToGpuMemoryBuffer: Could not find shared image mailbox"; |
|  | returnfalse; |
|  | } |
|  | return shared\_image->CopyToGpuMemoryBuffer(); |
|  | } |
|  |  |
|  | #if !BUILDFLAG(IS\_ANDROID) |
|  | gfx::GpuMemoryBufferHandle |
|  | SharedImageFactory::CreateNativeGpuMemoryBufferHandle( |
|  | const gfx::Size& size, |
|  | viz::SharedImageFormat format, |
|  | gfx::BufferUsage usage){ |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | returnIOSurfaceImageBackingFactory::CreateGpuMemoryBufferHandle(size, |
|  | format); |
|  | #elif BUILDFLAG(IS\_OZONE) |
|  | returnOzoneImageBackingFactory::CreateGpuMemoryBufferHandle( |
|  | shared\_image\_manager\_->vulkan\_context\_provider(), size, format, usage); |
|  | #else |
|  | return D3DImageBackingFactory::CreateGpuMemoryBufferHandle( |
|  | shared\_image\_manager\_->io\_runner(), size, format, usage); |
|  | #endif |
|  | } |
|  | #endif |
|  |  |
|  | boolSharedImageFactory::CopyNativeBufferToSharedMemoryAsync( |
|  | gfx::GpuMemoryBufferHandle buffer\_handle, |
|  | base::UnsafeSharedMemoryRegion shared\_memory){ |
|  | #if BUILDFLAG(IS\_WIN) |
|  | return D3DImageBackingFactory::CopyNativeBufferToSharedMemoryAsync( |
|  | std::move(buffer\_handle), std::move(shared\_memory)); |
|  | #elif BUILDFLAG(IS\_ANDROID) |
|  | returnAHardwareBufferImageBackingFactory:: |
|  | CopyNativeBufferToSharedMemoryAsync(std::move(buffer\_handle), |
|  | std::move(shared\_memory)); |
|  | #else |
|  | returnfalse; |
|  | #endif |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | boolSharedImageFactory::CopyToGpuMemoryBufferAsync( |
|  | constMailbox& mailbox, |
|  | base::OnceCallback<void(bool)> callback){ |
|  | auto\* shared\_image =GetFactoryRef(mailbox); |
|  | if(!shared\_image){ |
|  | DLOG(ERROR) |
|  | <<"CopyToGpuMemoryBufferAsync: Could not find shared image mailbox"; |
|  | returnfalse; |
|  | } |
|  | shared\_image->CopyToGpuMemoryBufferAsync(std::move(callback)); |
|  | returntrue; |
|  | } |
|  | #endif |
|  |  |
|  | boolSharedImageFactory::GetGpuMemoryBufferHandleInfo( |
|  | constMailbox& mailbox, |
|  | gfx::GpuMemoryBufferHandle& handle, |
|  | gfx::BufferUsage& buffer\_usage){ |
|  | auto\* shared\_image =GetFactoryRef(mailbox); |
|  | if(!shared\_image){ |
|  | LOG(ERROR) |
|  | <<"GetGpuMemoryBufferHandleInfo: Could not find shared image mailbox"; |
|  | returnfalse; |
|  | } |
|  | shared\_image->GetGpuMemoryBufferHandleInfo(handle, buffer\_usage); |
|  | returntrue; |
|  | } |
|  |  |
|  | boolSharedImageFactory::CreateSharedImagePool( |
|  | constSharedImagePoolId& pool\_id, |
|  | mojo::PendingRemote<mojom::SharedImagePoolClientInterface> client\_remote){ |
|  | auto it = shared\_image\_pool\_map\_.find(pool\_id); |
|  | // Ensure that there is no pool already corresponding to the \|pool\_id\|. |
|  | if(it != shared\_image\_pool\_map\_.end()){ |
|  | returnfalse; |
|  | } |
|  | auto pool = std::make\_unique<SharedImagePoolService>( |
|  | pool\_id, std::move(client\_remote),this); |
|  | shared\_image\_pool\_map\_.emplace(pool\_id, std::move(pool)); |
|  | returntrue; |
|  | } |
|  |  |
|  | boolSharedImageFactory::DestroySharedImagePool( |
|  | constSharedImagePoolId& pool\_id){ |
|  | // Ensure that there is a pool corresponding to the \|pool\_id\|. |
|  | return shared\_image\_pool\_map\_.erase(pool\_id); |
|  | } |
|  |  |
|  | voidSharedImageFactory::RegisterSharedImageBackingFactoryForTesting( |
|  | SharedImageBackingFactory\* factory){ |
|  | backing\_factory\_for\_testing\_ = factory; |
|  | } |
|  |  |
|  | gpu::SharedImageCapabilitiesSharedImageFactory::MakeCapabilities(){ |
|  | gpu::SharedImageCapabilities shared\_image\_caps; |
|  | shared\_image\_caps.supports\_scanout\_shared\_images = |
|  | shared\_image\_manager\_->SupportsScanoutImages(); |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | // Scanout for software video frames is supported on Windows except on D3D9. |
|  | shared\_image\_caps.supports\_scanout\_shared\_images\_for\_software\_video\_frames = |
|  | gl::QueryD3D11DeviceObjectFromANGLE(); |
|  | #endif |
|  |  |
|  | constbool is\_angle\_metal = |
|  | gl::GetGLImplementation()== gl::kGLImplementationEGLANGLE && |
|  | gl::GetANGLEImplementation()== gl::ANGLEImplementation::kMetal; |
|  | constbool is\_skia\_graphite = |
|  | gr\_context\_type\_ ==GrContextType::kGraphiteDawn; |
|  | shared\_image\_caps.supports\_luminance\_shared\_images = |
|  | !is\_angle\_metal &&!is\_skia\_graphite; |
|  | shared\_image\_caps.supports\_r16\_shared\_images = |
|  | is\_angle\_metal \|\| is\_skia\_graphite; |
|  | shared\_image\_caps.disable\_r8\_shared\_images = |
|  | workarounds\_.r8\_egl\_images\_broken; |
|  | shared\_image\_caps.disable\_webgpu\_shared\_images = |
|  | workarounds\_.disable\_webgpu\_shared\_images; |
|  | if(context\_state\_){ |
|  | shared\_image\_caps.supports\_ycbcr\_nv12\_sampling = |
|  | shared\_image\_manager\_->SupportsNV12TextureSampling(); |
|  | shared\_image\_caps.supports\_ycbcr\_p010\_sampling = |
|  | shared\_image\_manager\_->SupportsP010TextureSampling(); |
|  | } |
|  | if(!context\_state\_){ |
|  | shared\_image\_caps.is\_r16f\_supported =false; |
|  | }elseif(is\_skia\_graphite \|\| gr\_context\_type\_ ==GrContextType::kVulkan){ |
|  | // R16F is always supported with Dawn and Vulkan contexts. |
|  | shared\_image\_caps.is\_r16f\_supported =true; |
|  | }elseif(gr\_context\_type\_ ==GrContextType::kGL){ |
|  | CHECK(context\_state\_->gr\_context()); |
|  | // With Skia GL, R16F is supported only with GLES 3.0 and above. |
|  | shared\_image\_caps.is\_r16f\_supported = |
|  | context\_state\_->feature\_info()->gl\_version\_info().IsAtLeastGLES(3,0)&& |
|  | context\_state\_->gr\_context()->colorTypeSupportedAsImage( |
|  | kA16\_float\_SkColorType); |
|  | } |
|  |  |
|  | constbool display\_compositor\_on\_another\_thread = |
|  | shared\_image\_manager\_->display\_context\_on\_another\_thread(); |
|  | if(!context\_state\_){ |
|  | shared\_image\_caps.disable\_one\_component\_textures =false; |
|  | }elseif(context\_state\_->GrContextIsGL()){ |
|  | shared\_image\_caps.disable\_one\_component\_textures = |
|  | display\_compositor\_on\_another\_thread && |
|  | workarounds\_.avoid\_one\_component\_egl\_images; |
|  | }elseif(context\_state\_->GrContextIsVulkan()\|\| |
|  | context\_state\_->IsGraphiteDawnVulkan()){ |
|  | // Vulkan currently doesn't support single-component cross-thread shared |
|  | // images for WebView. |
|  | shared\_image\_caps.disable\_one\_component\_textures = |
|  | display\_compositor\_on\_another\_thread && |
|  | !context\_state\_->is\_drdc\_enabled(); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_MAC) |
|  | shared\_image\_caps.texture\_target\_for\_io\_surfaces = |
|  | texture\_target\_for\_io\_surfaces\_; |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | shared\_image\_caps.shared\_image\_d3d =IsD3DSharedImageSupported(); |
|  | shared\_image\_caps.shared\_image\_swap\_chain = |
|  | shared\_image\_caps.shared\_image\_d3d && |
|  | D3DImageBackingFactory::IsSwapChainSupported( |
|  | gpu\_preferences\_, context\_state\_->dawn\_context\_provider()); |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | return shared\_image\_caps; |
|  | } |
|  |  |
|  | boolSharedImageFactory::HasSharedImage(constMailbox& mailbox)const{ |
|  | return shared\_images\_.contains(mailbox); |
|  | } |
|  |  |
|  | base::WeakPtr<SharedImageFactory>SharedImageFactory::GetWeakPtr(){ |
|  | return weak\_ptr\_factory\_.GetWeakPtr(); |
|  | } |
|  |  |
|  | scoped\_refptr<SharedImageFactoryRef>SharedImageFactory::GetFactoryRef(){ |
|  | return factory\_ref\_; |
|  | } |
|  |  |
|  | voidSharedImageFactory::SetGpuExtraInfo( |
|  | const gfx::GpuExtraInfo& gpu\_extra\_info){ |
|  | gpu\_extra\_info\_ = gpu\_extra\_info; |
|  | } |
|  |  |
|  | boolSharedImageFactory::IsSharedBetweenThreads( |
|  | gpu::SharedImageUsageSet usage){ |
|  | // Ignore for mipmap usage. |
|  | usage.RemoveAll(SHARED\_IMAGE\_USAGE\_MIPMAP); |
|  |  |
|  | // Raw Draw backings will be write accessed on the GPU main thread, and |
|  | // be read accessed on the compositor thread. |
|  | if(usage.Has(SHARED\_IMAGE\_USAGE\_RAW\_DRAW)){ |
|  | returntrue; |
|  | } |
|  |  |
|  | // WebNN shared tensors will be accessed on both the GPU main thread and the |
|  | // sequence owning the WebNN tensor. Synchronization is done via SyncTokens. |
|  | if(usage.Has(SHARED\_IMAGE\_USAGE\_WEBNN\_SHARED\_TENSOR)){ |
|  | returntrue; |
|  | } |
|  |  |
|  | // DISPLAY is for gpu composition and SCANOUT for overlays. |
|  | constexpr gpu::SharedImageUsageSet kDisplayCompositorUsage = |
|  | SHARED\_IMAGE\_USAGE\_DISPLAY\_READ \| SHARED\_IMAGE\_USAGE\_DISPLAY\_WRITE \| |
|  | SHARED\_IMAGE\_USAGE\_SCANOUT; |
|  |  |
|  | // Image is used on display compositor gpu thread if it's used by display |
|  | // compositor and if display compositor runs on a separate thread. Image is |
|  | // used by display compositor if it has kDisplayCompositorUsage or is being |
|  | // created by display compositor. |
|  | constbool used\_by\_display\_compositor\_gpu\_thread = |
|  | (usage.HasAny(kDisplayCompositorUsage)\|\| is\_for\_display\_compositor\_)&& |
|  | shared\_image\_manager\_->display\_context\_on\_another\_thread(); |
|  |  |
|  | // If it has usage other than kDisplayCompositorUsage OR if it is not created |
|  | // by display compositor, it means that it is used by the gpu main thread. |
|  | constbool used\_by\_main\_gpu\_thread = |
|  | !kDisplayCompositorUsage.HasAll(usage)\|\|!is\_for\_display\_compositor\_; |
|  | return used\_by\_display\_compositor\_gpu\_thread && used\_by\_main\_gpu\_thread; |
|  | } |
|  |  |
|  | SharedImageBackingFactory\*SharedImageFactory::GetFactoryByUsage( |
|  | gpu::SharedImageUsageSet usage, |
|  | viz::SharedImageFormat format, |
|  | const gfx::Size& size, |
|  | base::span<constuint8\_t> pixel\_data, |
|  | gfx::GpuMemoryBufferType gmb\_type, |
|  | std::optional<SharedImageAccessStream> stream, |
|  | constAccessParams\* params){ |
|  | if(backing\_factory\_for\_testing\_) |
|  | return backing\_factory\_for\_testing\_; |
|  |  |
|  | bool share\_between\_threads =IsSharedBetweenThreads(usage); |
|  | for(auto& factory : factories\_){ |
|  | // If a specific stream is being requested (for dynamic allocation), |
|  | // perform an additional check using the factory's |
|  | // \`IsSupportedForAccessStream\`. This check is performed before |
|  | // \`CanCreateSharedImage\` (which calls the virtual \`IsSupported\`) because |
|  | // \`IsSupported\` may access thread-bound state that is unsafe to touch |
|  | // if the factory belongs to a different context/thread. |
|  | // \`IsSupportedForAccessStream\` acts as a guard by comparing the provided |
|  | // \`SharedContextState\` in \`params\` with the factory's internal state. |
|  | // Note that because of this, thread-affine factories (like those using GL |
|  | // or Skia) can currently only be selected and used on the GPU main thread. |
|  | // If a factory is refactored in the future to remove its dependency on |
|  | // thread-bound state, this restriction can be relaxed for that factory. |
|  | if(stream.has\_value()&& |
|  | !factory->IsSupportedForAccessStream(\*stream, format, params)){ |
|  | continue; |
|  | } |
|  |  |
|  | if(factory->CanCreateSharedImage(SharedImageUsageSet(usage), format, size, |
|  | share\_between\_threads, gmb\_type, |
|  | gr\_context\_type\_, pixel\_data)){ |
|  | return factory.get(); |
|  | } |
|  | } |
|  |  |
|  | returnnullptr; |
|  | } |
|  |  |
|  | voidSharedImageFactory::LogGetFactoryFailed(gpu::SharedImageUsageSet usage, |
|  | viz::SharedImageFormat format, |
|  | gfx::GpuMemoryBufferType gmb\_type, |
|  | const gfx::Size& size, |
|  | const std::string& debug\_label){ |
|  | LOG(ERROR)<<"Could not find SharedImageBackingFactory with params: usage: " |
|  | <<CreateLabelForSharedImageUsage(usage) |
|  | <<", format: "<< format.ToString() |
|  | <<", share\_between\_threads: "<<IsSharedBetweenThreads(usage) |
|  | <<", gmb\_type: "<<GmbTypeToString(gmb\_type) |
|  | <<", size: "<< size.ToString() |
|  | <<", debug\_label: "<< debug\_label; |
|  |  |
|  | #if BUILDFLAG(IS\_CHROMEOS) |
|  | // Do not dump crash reports for Reven ChromeOS boards. |
|  | auto\* command\_line = base::CommandLine::ForCurrentProcess(); |
|  | if(command\_line->HasSwitch(ash::switches::kRevenBranding)){ |
|  | return; |
|  | } |
|  | #endif// BUILDFLAG(IS\_CHROMEOS) |
|  |  |
|  | std::string new\_debug\_label = debug\_label; |
|  | // Get the debug label with Process Id for filtering crash reports by label as |
|  | // key. |
|  | if(debug\_label.find("\_Pid")!= std::string::npos){ |
|  | auto parts = base::RSplitStringOnce(debug\_label,'\_'); |
|  | new\_debug\_label = parts->first; |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | // TODO(crbug.com/423037052): Handle offscreen canvas case for WebView where |
|  | // we fail to find a shared image factory. |
|  | // Suppress crashes due to this client for now. |
|  | if(new\_debug\_label.find("CanvasResourceRasterGmb")!= std::string::npos){ |
|  | return; |
|  | } |
|  | #endif// BUILDFLAG(IS\_ANDROID) |
|  |  |
|  | #if BUILDFLAG(IS\_LINUX) |
|  | // VizBufferQueue with Vulkan enabled over command-line for Linux does not |
|  | // work. Suppress dumps for these cases. |
|  | if(context\_state\_->GrContextIsVulkan()&& |
|  | new\_debug\_label.find("VizBufferQueue")!= std::string::npos){ |
|  | return; |
|  | } |
|  | #endif// BUILDFLAG(IS\_LINUX) |
|  |  |
|  | SCOPED\_CRASH\_KEY\_STRING64("SIFactory","DebugLabel", new\_debug\_label); |
|  | SCOPED\_CRASH\_KEY\_STRING64("SIFactory","Format", format.ToString()); |
|  | SCOPED\_CRASH\_KEY\_NUMBER("SIFactory","Usage",static\_cast<uint32\_t>(usage)); |
|  | SCOPED\_CRASH\_KEY\_STRING64("SIFactory","GMBType",GmbTypeToString(gmb\_type)); |
|  | SCOPED\_CRASH\_KEY\_STRING64("SIFactory","Size", size.ToString()); |
|  | SCOPED\_CRASH\_KEY\_BOOL("SIFactory","SharedBwThreads", |
|  | IsSharedBetweenThreads(usage)); |
|  | // DumpWithoutCrashing to get crash reports for failure to find a shared image |
|  | // backing factory. |
|  | base::debug::DumpWithoutCrashing(); |
|  | } |
|  |  |
|  | boolSharedImageFactory::RegisterBacking( |
|  | std::unique\_ptr<SharedImageBacking> backing, |
|  | std::optional<SharedImagePoolId> pool\_id){ |
|  | if(!backing){ |
|  | LOG(ERROR)<<"CreateSharedImage: could not create backing."; |
|  | returnfalse; |
|  | } |
|  |  |
|  | std::unique\_ptr<SharedImageRepresentationFactoryRef> shared\_image = |
|  | shared\_image\_manager\_->Register(std::move(backing), |
|  | memory\_type\_tracker\_.get()); |
|  |  |
|  | if(!shared\_image){ |
|  | LOG(ERROR)<<"CreateSharedImage: could not register backing."; |
|  | returnfalse; |
|  | } |
|  |  |
|  | if(pool\_id){ |
|  | shared\_image->SetSharedImagePoolId(pool\_id.value()); |
|  | } |
|  |  |
|  | gpu::Mailbox mailbox = shared\_image->mailbox(); |
|  | shared\_images\_.emplace(std::move(mailbox), std::move(shared\_image)); |
|  | returntrue; |
|  | } |
|  |  |
|  | boolSharedImageFactory::AddSecondaryReference(const gpu::Mailbox& mailbox){ |
|  | if(shared\_images\_.contains(mailbox)){ |
|  | LOG(ERROR)<<"AddSecondaryReference: Can't have more than one reference."; |
|  | returnfalse; |
|  | } |
|  |  |
|  | std::unique\_ptr<SharedImageRepresentationFactoryRef> shared\_image = |
|  | shared\_image\_manager\_->AddSecondaryReference(mailbox, |
|  | memory\_type\_tracker\_.get()); |
|  |  |
|  | if(!shared\_image){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | shared\_images\_.emplace(mailbox, std::move(shared\_image)); |
|  | returntrue; |
|  | } |
|  |  |
|  | SharedImageUsageSetSharedImageFactory::GetUsageForMailbox( |
|  | constMailbox& mailbox){ |
|  | auto\* shared\_image =GetFactoryRef(mailbox); |
|  | return shared\_image ? shared\_image->usage():SharedImageUsageSet(); |
|  | } |
|  |  |
|  | SharedImageRepresentationFactoryRef\*SharedImageFactory::GetFactoryRef( |
|  | const gpu::Mailbox& mailbox)const{ |
|  | auto it = shared\_images\_.find(mailbox); |
|  | return it != shared\_images\_.end()? it->second.get():nullptr; |
|  | } |
|  |  |
|  | const scoped\_refptr<SharedImageCopyManager>& |
|  | SharedImageFactory::copy\_manager(){ |
|  | return copy\_manager\_; |
|  | } |
|  |  |
|  | SharedImageRepresentationFactory::SharedImageRepresentationFactory( |
|  | SharedImageManager\* manager, |
|  | scoped\_refptr<gpu::MemoryTracker> memory\_tracker) |
|  | : manager\_(manager), |
|  | memory\_type\_tracker\_( |
|  | std::make\_unique<MemoryTypeTracker>(std::move(memory\_tracker))){} |
|  |  |
|  | SharedImageRepresentationFactory::~SharedImageRepresentationFactory(){ |
|  | DCHECK\_EQ(0u, memory\_type\_tracker\_->GetMemRepresented()); |
|  | } |
|  |  |
|  | std::unique\_ptr<GLTextureImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceGLTexture(constMailbox& mailbox){ |
|  | return manager\_->ProduceGLTexture(mailbox, memory\_type\_tracker\_.get()); |
|  | } |
|  |  |
|  | std::unique\_ptr<GLTexturePassthroughImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceGLTexturePassthrough( |
|  | constMailbox& mailbox){ |
|  | return manager\_->ProduceGLTexturePassthrough(mailbox, |
|  | memory\_type\_tracker\_.get()); |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceSkia( |
|  | constMailbox& mailbox, |
|  | scoped\_refptr<SharedContextState> context\_state){ |
|  | return manager\_->ProduceSkia(mailbox, memory\_type\_tracker\_.get(), |
|  | context\_state); |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceDawn( |
|  | constMailbox& mailbox, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | std::vector<wgpu::TextureFormat> view\_formats, |
|  | scoped\_refptr<SharedContextState> context\_state){ |
|  | return manager\_->ProduceDawn(mailbox, memory\_type\_tracker\_.get(), device, |
|  | backend\_type, std::move(view\_formats), |
|  | context\_state); |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnBufferRepresentation> |
|  | SharedImageRepresentationFactory::ProduceDawnBuffer( |
|  | constMailbox& mailbox, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | scoped\_refptr<SharedContextState> context\_state){ |
|  | return manager\_->ProduceDawnBuffer(mailbox, memory\_type\_tracker\_.get(), |
|  | device, backend\_type, context\_state); |
|  | } |
|  |  |
|  | std::unique\_ptr<OverlayImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceOverlay(const gpu::Mailbox& mailbox){ |
|  | return manager\_->ProduceOverlay(mailbox, memory\_type\_tracker\_.get()); |
|  | } |
|  |  |
|  | std::unique\_ptr<MemoryImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceMemory(const gpu::Mailbox& mailbox){ |
|  | return manager\_->ProduceMemory(mailbox, memory\_type\_tracker\_.get()); |
|  | } |
|  |  |
|  | std::unique\_ptr<RasterImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceRaster(constMailbox& mailbox){ |
|  | return manager\_->ProduceRaster(mailbox, memory\_type\_tracker\_.get()); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | std::unique\_ptr<LegacyOverlayImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceLegacyOverlay( |
|  | const gpu::Mailbox& mailbox){ |
|  | return manager\_->ProduceLegacyOverlay(mailbox, memory\_type\_tracker\_.get()); |
|  | } |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) && BUILDFLAG(IS\_OZONE) |
|  | std::unique\_ptr<VulkanImageRepresentation> |
|  | SharedImageRepresentationFactory::ProduceVulkan( |
|  | const gpu::Mailbox& mailbox, |
|  | gpu::VulkanDeviceQueue\* vulkan\_device\_queue, |
|  | gpu::VulkanImplementation& vulkan\_impl, |
|  | bool needs\_detiling){ |
|  | return manager\_->ProduceVulkan(mailbox, memory\_type\_tracker\_.get(), |
|  | vulkan\_device\_queue, vulkan\_impl, |
|  | needs\_detiling); |
|  | } |
|  | #endif |
|  |  |
|  | }// namespace gpu |