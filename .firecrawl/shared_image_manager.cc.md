[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/ [shared\_image](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image)/shared\_image\_manager.cc

blob: e3cb202082a68ab544aa03d18017fdbede06651b \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/shared_image/shared_image_manager.cc)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/shared_image/shared_image_manager.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_manager.h" |
|  |  |
|  | #include<inttypes.h> |
|  |  |
|  | #include<cstdint> |
|  | #include<memory> |
|  | #include<utility> |
|  |  |
|  | #include"base/debug/crash\_logging.h" |
|  | #include"base/debug/dump\_without\_crashing.h" |
|  | #include"base/logging.h" |
|  | #include"base/memory/stack\_allocated.h" |
|  | #include"base/metrics/histogram\_macros.h" |
|  | #include"base/strings/stringprintf.h" |
|  | #include"base/task/single\_thread\_task\_runner.h" |
|  | #include"base/trace\_event/memory\_dump\_manager.h" |
|  | #include"base/trace\_event/process\_memory\_dump.h" |
|  | #include"base/trace\_event/trace\_event.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/resources/shared\_image\_format\_utils.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_trace\_utils.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_usage.h" |
|  | #include"gpu/command\_buffer/service/shared\_context\_state.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_representation.h" |
|  | #include"ui/gl/trace\_util.h" |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | #include"gpu/command\_buffer/service/dxgi\_shared\_handle\_manager.h" |
|  | #include"ui/gfx/win/d3d\_shared\_fence.h" |
|  | #include"ui/gl/direct\_composition\_support.h" |
|  | #include"ui/gl/gl\_angle\_util\_win.h" |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_OZONE) |
|  | #include"components/viz/common/gpu/vulkan\_context\_provider.h" |
|  | #include"gpu/config/gpu\_finch\_features.h" |
|  | #include"ui/ozone/public/ozone\_platform.h" |
|  | #include"ui/ozone/public/surface\_factory\_ozone.h" |
|  | #endif |
|  |  |
|  | #if DCHECK\_IS\_ON() |
|  | #define CALLED\_ON\_VALID\_THREAD() \ |
|  | do{ \ |
|  | if(!this->is\_thread\_safe()) \ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); \ |
|  | }while(false) |
|  | #else |
|  | #define CALLED\_ON\_VALID\_THREAD() |
|  | #endif |
|  |  |
|  | namespace gpu { |
|  |  |
|  | namespace{ |
|  |  |
|  | // \`DCHECKS\` and dumps without crashing that \`backing\`'s usage overlaps with |
|  | // \`usage\`. |
|  | voidEnforceSharedImageUsage(constSharedImageBacking\* backing, |
|  | SharedImageUsageSet usage){ |
|  | if(!backing->usage().HasAny(usage)){ |
|  | SCOPED\_CRASH\_KEY\_STRING32("SharedImageUsage","debug\_label", |
|  | backing->debug\_label()); |
|  | SCOPED\_CRASH\_KEY\_STRING32("SharedImageUsage","name", backing->GetName()); |
|  | SCOPED\_CRASH\_KEY\_NUMBER("SharedImageUsage","required\_usage", |
|  | static\_cast<uint32\_t>(usage)); |
|  | SCOPED\_CRASH\_KEY\_NUMBER("SharedImageUsage","actual\_usage", |
|  | static\_cast<uint32\_t>(backing->usage())); |
|  | base::debug::DumpWithoutCrashing(); |
|  | } |
|  | } |
|  |  |
|  | }// namespace |
|  |  |
|  | class SCOPED\_LOCKABLE SharedImageManager::AutoLock{ |
|  | STACK\_ALLOCATED(); |
|  |  |
|  | public: |
|  | explicitAutoLock(SharedImageManager\* manager) |
|  | EXCLUSIVE\_LOCK\_FUNCTION(manager->lock\_) |
|  | : auto\_lock\_(manager->is\_thread\_safe()?&manager->lock\_.value() |
|  | :nullptr){} |
|  |  |
|  | AutoLock(constAutoLock&)=delete; |
|  | AutoLock&operator=(constAutoLock&)=delete; |
|  |  |
|  | ~AutoLock() UNLOCK\_FUNCTION()=default; |
|  |  |
|  | private: |
|  | base::AutoLockMaybe auto\_lock\_; |
|  | }; |
|  |  |
|  | SharedImageManager::SharedImageManager( |
|  | bool thread\_safe, |
|  | bool display\_context\_on\_another\_thread, |
|  | viz::VulkanContextProvider\* vulkan\_context\_provider, |
|  | scoped\_refptr<base::SingleThreadTaskRunner> io\_runner) |
|  | : display\_context\_on\_another\_thread\_(display\_context\_on\_another\_thread) |
|  | #if BUILDFLAG(IS\_WIN) |
|  | , |
|  | dxgi\_shared\_handle\_manager\_( |
|  | base::MakeRefCounted<DXGISharedHandleManager>()) |
|  | #endif |
|  | #if BUILDFLAG(IS\_OZONE) |
|  | , |
|  | vulkan\_context\_provider\_(vulkan\_context\_provider) |
|  | #endif |
|  | #if BUILDFLAG(IS\_WIN) |
|  | , |
|  | io\_runner\_(std::move(io\_runner)) |
|  | #endif |
|  | { |
|  | DCHECK(!display\_context\_on\_another\_thread \|\| thread\_safe); |
|  | if(thread\_safe){ |
|  | lock\_.emplace(); |
|  | } |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | // In tests there might not be a SingleThreadTaskRunner for this thread. |
|  | if(base::SingleThreadTaskRunner::HasCurrentDefault()){ |
|  | is\_registered\_as\_memory\_dump\_provider\_ =true; |
|  | base::trace\_event::MemoryDumpManager::GetInstance()->RegisterDumpProvider( |
|  | this,"SharedImageManager", |
|  | base::SingleThreadTaskRunner::GetCurrentDefault()); |
|  | } |
|  | } |
|  |  |
|  | SharedImageManager::~SharedImageManager(){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  | #if DCHECK\_IS\_ON() |
|  | AutoLock auto\_lock(this); |
|  | #endif |
|  | DCHECK(images\_.empty()); |
|  |  |
|  | if(is\_registered\_as\_memory\_dump\_provider\_){ |
|  | base::trace\_event::MemoryDumpManager::GetInstance()->UnregisterDumpProvider( |
|  | this); |
|  | } |
|  | } |
|  |  |
|  | std::unique\_ptr<SharedImageRepresentationFactoryRef> |
|  | SharedImageManager::Register(std::unique\_ptr<SharedImageBacking> backing, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | if(images\_.contains(backing->mailbox())){ |
|  | LOG(ERROR)<<"SharedImageManager::Register: Trying to register an " |
|  | "already registered mailbox."; |
|  | backing->MarkForDestruction(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | UMA\_HISTOGRAM\_ENUMERATION("GPU.SharedImage.BackingType", backing->GetType()); |
|  | UMA\_HISTOGRAM\_ENUMERATION("GPU.SharedImage.SharedImageFormat", |
|  | viz::GetSharedImageFormatUMA(backing->format())); |
|  |  |
|  | // TODO(jonross): Determine how the direct destruction of a |
|  | // SharedImageRepresentationFactoryRef leads to ref-counting issues as |
|  | // well as thread-checking failures in tests. |
|  | auto factory\_ref = std::make\_unique<SharedImageRepresentationFactoryRef>( |
|  | this, backing.get(), tracker,/\*is\_primary=\*/true); |
|  | gpu::Mailbox mailbox = backing->mailbox(); |
|  | images\_.emplace(std::move(mailbox), std::move(backing)); |
|  |  |
|  | return factory\_ref; |
|  | } |
|  |  |
|  | SharedImageBacking\*SharedImageManager::GetBacking( |
|  | constMailbox& mailbox)const{ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  | auto it = images\_.find(mailbox); |
|  | return it != images\_.end()? it->second.get():nullptr; |
|  | } |
|  |  |
|  | std::unique\_ptr<SharedImageRepresentationFactoryRef> |
|  | SharedImageManager::AddSecondaryReference(constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::AddSecondaryReference: Trying to add " |
|  | "reference to non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return std::make\_unique<SharedImageRepresentationFactoryRef>( |
|  | this, backing, tracker,/\*is\_primary=\*/false); |
|  | } |
|  |  |
|  | std::unique\_ptr<GLTextureImageRepresentation> |
|  | SharedImageManager::ProduceGLTexture(constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceGLTexture: Trying to produce a " |
|  | "representation from a non-existent mailbox. " |
|  | << mailbox.ToDebugString(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | auto representation = backing->ProduceGLTexture(this, tracker); |
|  | if(!representation){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceGLTexture: Trying to produce a " |
|  | "representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return representation; |
|  | } |
|  |  |
|  | std::unique\_ptr<GLTexturePassthroughImageRepresentation> |
|  | SharedImageManager::ProduceGLTexturePassthrough(constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceGLTexturePassthrough: Trying to " |
|  | "produce a representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | auto representation = backing->ProduceGLTexturePassthrough(this, tracker); |
|  | if(!representation){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceGLTexturePassthrough: Trying to " |
|  | "produce a representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return representation; |
|  | } |
|  |  |
|  | std::unique\_ptr<SkiaImageRepresentation>SharedImageManager::ProduceSkia( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker, |
|  | scoped\_refptr<SharedContextState> context\_state){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceSkia: Trying to Produce a " |
|  | "Skia representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | auto representation = backing->ProduceSkia(this, tracker, context\_state); |
|  | if(!representation){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceSkia: Trying to produce a " |
|  | "Skia representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return representation; |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnImageRepresentation>SharedImageManager::ProduceDawn( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | std::vector<wgpu::TextureFormat> view\_formats, |
|  | scoped\_refptr<SharedContextState> context\_state){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceDawn: Trying to Produce a " |
|  | "Dawn representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | EnforceSharedImageUsage(backing,{SHARED\_IMAGE\_USAGE\_WEBGPU\_READ, |
|  | SHARED\_IMAGE\_USAGE\_WEBGPU\_WRITE}); |
|  | auto representation = |
|  | backing->ProduceDawn(this, tracker, device, backend\_type, |
|  | std::move(view\_formats), context\_state); |
|  | if(!representation){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceDawn: Trying to produce a " |
|  | "Dawn representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return representation; |
|  | } |
|  |  |
|  | std::unique\_ptr<DawnBufferRepresentation>SharedImageManager::ProduceDawnBuffer( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker, |
|  | const wgpu::Device& device, |
|  | wgpu::BackendType backend\_type, |
|  | scoped\_refptr<SharedContextState> context\_state){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceDawnBuffer: Trying to produce a " |
|  | "Dawn buffer representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | auto representation = backing->ProduceDawnBuffer(this, tracker, device, |
|  | backend\_type, context\_state); |
|  | if(!representation){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceDawnBuffer: Trying to produce a " |
|  | "Dawn buffer representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return representation; |
|  | } |
|  |  |
|  | std::unique\_ptr<WebNNTensorRepresentation> |
|  | SharedImageManager::ProduceWebNNTensor(constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | SharedImageBacking\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceWebNNTensor: Trying to produce a " |
|  | "WebNN tensor representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | std::unique\_ptr<WebNNTensorRepresentation> representation = |
|  | backing->ProduceWebNNTensor(this, tracker); |
|  | if(!representation){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceWebNNTensor: Trying to produce a " |
|  | "WebNN tensor representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  | return representation; |
|  | } |
|  |  |
|  | std::unique\_ptr<OverlayImageRepresentation>SharedImageManager::ProduceOverlay( |
|  | const gpu::Mailbox& mailbox, |
|  | gpu::MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceOverlay: Trying to Produce a " |
|  | "Overlay representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | EnforceSharedImageUsage(backing,{SHARED\_IMAGE\_USAGE\_SCANOUT}); |
|  | auto representation = backing->ProduceOverlay(this, tracker); |
|  | if(!representation){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceOverlay: Trying to produce a " |
|  | "Overlay representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return representation; |
|  | } |
|  |  |
|  | std::unique\_ptr<MemoryImageRepresentation>SharedImageManager::ProduceMemory( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceMemory: Trying to Produce a " |
|  | "Memory representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | // This is expected to fail based on the SharedImageBacking type, so don't log |
|  | // error here. Caller is expected to handle nullptr. |
|  | return backing->ProduceMemory(this, tracker); |
|  | } |
|  |  |
|  | std::unique\_ptr<RasterImageRepresentation>SharedImageManager::ProduceRaster( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::ProduceRaster: Trying to Produce a " |
|  | "Raster representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | // TODO(b/349290188): Add back this enforcement when we plan on shipping |
|  | // RawDraw. |
|  | // EnforceSharedImageUsage(backing, {SHARED\_IMAGE\_USAGE\_RAW\_DRAW}); |
|  | // This is expected to fail based on the SharedImageBacking type, so don't log |
|  | // error here. Caller is expected to handle nullptr. |
|  | return backing->ProduceRaster(this, tracker); |
|  | } |
|  |  |
|  | std::unique\_ptr<VideoImageRepresentation>SharedImageManager::ProduceVideo( |
|  | VideoDevice device, |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR) |
|  | <<"SharedImageManager::ProduceVideoDecode: Trying to Produce a D3D" |
|  | "representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | // This is expected to fail based on the SharedImageBacking type, so don't log |
|  | // error here. Caller is expected to handle nullptr. |
|  | return backing->ProduceVideo(this, tracker, device); |
|  | } |
|  |  |
|  | #if BUILDFLAG(ENABLE\_VULKAN) |
|  | std::unique\_ptr<VulkanImageRepresentation>SharedImageManager::ProduceVulkan( |
|  | constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker, |
|  | gpu::VulkanDeviceQueue\* vulkan\_device\_queue, |
|  | gpu::VulkanImplementation& vulkan\_impl, |
|  | bool needs\_detiling){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR) |
|  | <<"SharedImageManager::ProduceVulkanImage: Trying to produce vulkan" |
|  | "representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return backing->ProduceVulkan(this, tracker, vulkan\_device\_queue, vulkan\_impl, |
|  | needs\_detiling); |
|  | } |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | std::unique\_ptr<LegacyOverlayImageRepresentation> |
|  | SharedImageManager::ProduceLegacyOverlay(constMailbox& mailbox, |
|  | MemoryTypeTracker\* tracker){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR) |
|  | <<"SharedImageManager::ProduceLegacyOverlay: Trying to Produce a " |
|  | "Legacy Overlay representation from a non-existent mailbox."; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | EnforceSharedImageUsage(backing,{SHARED\_IMAGE\_USAGE\_SCANOUT}); |
|  | auto representation = backing->ProduceLegacyOverlay(this, tracker); |
|  | if(!representation){ |
|  | LOG(ERROR) |
|  | <<"SharedImageManager::ProduceLegacyOverlay: Trying to produce a " |
|  | "Legacy Overlay representation from an incompatible backing: " |
|  | << backing->GetName(); |
|  | returnnullptr; |
|  | } |
|  |  |
|  | return representation; |
|  | } |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | voidSharedImageManager::UpdateExternalFence( |
|  | constMailbox& mailbox, |
|  | scoped\_refptr<gfx::D3DSharedFence> external\_fence){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR) |
|  | <<"SharedImageManager::ProduceVideoDecode: Trying to Produce a D3D" |
|  | "representation from a non-existent mailbox."; |
|  | return; |
|  | } |
|  |  |
|  | backing->UpdateExternalFence(std::move(external\_fence)); |
|  | } |
|  | #endif |
|  |  |
|  | std::optional<SharedImageUsageSet>SharedImageManager::GetUsageForMailbox( |
|  | constMailbox& mailbox){ |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | return backing ? std::make\_optional(backing->usage()): std::nullopt; |
|  | } |
|  |  |
|  | voidSharedImageManager::OnRepresentationDestroyed( |
|  | constMailbox& mailbox, |
|  | SharedImageRepresentation\* representation){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  |  |
|  | AutoLock autolock(this); |
|  | { |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::OnRepresentationDestroyed: Trying to " |
|  | "destroy a non existent mailbox."; |
|  | return; |
|  | } |
|  |  |
|  | // TODO(piman): When the original (factory) representation is destroyed, we |
|  | // should treat the backing as pending destruction and prevent additional |
|  | // representations from being created. This will help avoid races due to a |
|  | // consumer getting lucky with timing due to a representation inadvertently |
|  | // extending a backing's lifetime. |
|  | backing->ReleaseRef(representation); |
|  | } |
|  |  |
|  | { |
|  | // TODO(jonross): Once the pending destruction TODO above is addressed then |
|  | // this block can be removed, and the deletion can occur directly. Currently |
|  | // SharedImageManager::OnRepresentationDestroyed can be nested, so we need |
|  | // to get the iterator again. |
|  | auto it = images\_.find(mailbox); |
|  | if(it != images\_.end()&&!it->second->HasAnyRefs()){ |
|  | images\_.erase(it); |
|  | } |
|  | } |
|  | } |
|  |  |
|  | boolSharedImageManager::UpdateSharedImage( |
|  | constMailbox& mailbox, |
|  | std::unique\_ptr<gfx::GpuFence> in\_fence){ |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR) |
|  | <<"SharedImageManager::UpdateSharedImage: Non-existent mailbox."; |
|  | returnfalse; |
|  | } |
|  | backing->Update(std::move(in\_fence)); |
|  | returntrue; |
|  | } |
|  |  |
|  | voidSharedImageManager::SetPurgeable(constMailbox& mailbox,bool purgeable){ |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | if(!backing){ |
|  | LOG(ERROR)<<"SharedImageManager::SetPurgeable: Non-existent mailbox."; |
|  | return; |
|  | } |
|  | backing->SetPurgeable(purgeable); |
|  | } |
|  |  |
|  | boolSharedImageManager::OnMemoryDump( |
|  | const base::trace\_event::MemoryDumpArgs& args, |
|  | base::trace\_event::ProcessMemoryDump\* pmd){ |
|  | CALLED\_ON\_VALID\_THREAD(); |
|  | AutoLock autolock(this); |
|  |  |
|  | constchar\* base\_dump\_name ="gpu/shared\_images"; |
|  |  |
|  | if(args.level\_of\_detail == |
|  | base::trace\_event::MemoryDumpLevelOfDetail::kBackground){ |
|  | size\_t total\_size =0; |
|  | size\_t total\_purgeable\_size =0; |
|  | size\_t total\_non\_exo\_size =0; |
|  | for(auto&\[\_, backing\]: images\_){ |
|  | size\_t size = backing->GetEstimatedSizeForMemoryDump(); |
|  | total\_size += size; |
|  | total\_purgeable\_size += backing->IsPurgeable()? size :0; |
|  | total\_non\_exo\_size += backing->IsImportedFromExo()?0: size; |
|  | } |
|  |  |
|  | base::trace\_event::MemoryAllocatorDump\* dump = |
|  | pmd->CreateAllocatorDump(base\_dump\_name); |
|  | dump->AddScalar(base::trace\_event::MemoryAllocatorDump::kNameSize, |
|  | base::trace\_event::MemoryAllocatorDump::kUnitsBytes, |
|  | total\_size); |
|  | dump->AddScalar("purgeable\_size", |
|  | base::trace\_event::MemoryAllocatorDump::kUnitsBytes, |
|  | total\_purgeable\_size); |
|  | dump->AddScalar("non\_exo\_size", |
|  | base::trace\_event::MemoryAllocatorDump::kUnitsBytes, |
|  | total\_non\_exo\_size); |
|  |  |
|  | // Early out, no need for more detail in a BACKGROUND dump. |
|  | returntrue; |
|  | } |
|  |  |
|  | for(auto&\[mailbox, backing\]: images\_){ |
|  | auto\* memory\_tracker = backing->GetMemoryTracker(); |
|  |  |
|  | // All the backings registered here should have a memory tracker. |
|  | DCHECK(memory\_tracker); |
|  |  |
|  | // Unique name in the process. |
|  | std::string dump\_name = base::StringPrintf( |
|  | "%s/client\_0x%" PRIX32 "/mailbox\_%s", base\_dump\_name, |
|  | memory\_tracker->ClientId(), mailbox.ToDebugString().c\_str()); |
|  |  |
|  | // GUID which expresses shared ownership with the client process. This must |
|  | // match the client-side GUID for mailbox. |
|  | auto client\_guid =GetSharedImageGUIDForTracing(mailbox); |
|  |  |
|  | // Backing will produce dump with relevant information along with ownership |
|  | // edge to \`client\_guid\`. |
|  | backing->OnMemoryDump(dump\_name, client\_guid, pmd, |
|  | memory\_tracker->ClientTracingId()); |
|  | } |
|  |  |
|  | returntrue; |
|  | } |
|  |  |
|  | scoped\_refptr<gfx::NativePixmap>SharedImageManager::GetNativePixmap( |
|  | const gpu::Mailbox& mailbox){ |
|  | AutoLock autolock(this); |
|  | auto\* backing =GetBacking(mailbox); |
|  | return backing ? backing->GetNativePixmap():nullptr; |
|  | } |
|  |  |
|  | boolSharedImageManager::SupportsScanoutImages(){ |
|  | #if BUILDFLAG(IS\_APPLE) |
|  | returntrue; |
|  | #elif BUILDFLAG(IS\_ANDROID) |
|  | returntrue; |
|  | #elif BUILDFLAG(IS\_LINUX)\|\| BUILDFLAG(IS\_CHROMEOS)\|\| BUILDFLAG(IS\_FUCHSIA) |
|  | return supports\_overlays\_on\_ozone\_; |
|  | #elif BUILDFLAG(IS\_WIN) |
|  | return gl::DirectCompositionTextureSupported(); |
|  | #else |
|  | returnfalse; |
|  | #endif |
|  | } |
|  |  |
|  | voidSharedImageManager::QueryMultiplanarTextureSamplingSupport(){ |
|  | #if BUILDFLAG(IS\_CHROMEOS) \|\| BUILDFLAG(IS\_FUCHSIA) |
|  | auto\* ozone\_platform = ui::OzonePlatform::GetInstance(); |
|  | auto\* surface\_factory = ozone\_platform->GetSurfaceFactoryOzone(); |
|  | supports\_ycbcr\_nv12\_sampling\_ = |
|  | surface\_factory->IsFormatSupportedForTexturing( |
|  | viz::MultiPlaneFormat::kNV12)&& |
|  | ozone\_platform->IsNativePixmapConfigSupported( |
|  | viz::MultiPlaneFormat::kNV12, |
|  | gfx::BufferUsage::GPU\_READ\_CPU\_READ\_WRITE); |
|  | supports\_ycbcr\_p010\_sampling\_ = |
|  | surface\_factory->IsFormatSupportedForTexturing( |
|  | viz::MultiPlaneFormat::kP010); |
|  | is\_texture\_sampling\_queried\_ =true; |
|  | #endif// BUILDFLAG(IS\_CHROMEOS) \|\| BUILDFLAG(IS\_FUCHSIA) |
|  | } |
|  |  |
|  | boolSharedImageManager::SupportsNV12TextureSampling(){ |
|  | #if BUILDFLAG(IS\_CHROMEOS) \|\| BUILDFLAG(IS\_FUCHSIA) |
|  | AutoLock autolock(this); |
|  | if(!is\_texture\_sampling\_queried\_){ |
|  | QueryMultiplanarTextureSamplingSupport(); |
|  | } |
|  | return supports\_ycbcr\_nv12\_sampling\_; |
|  | #elif BUILDFLAG(IS\_APPLE) |
|  | returntrue; |
|  | #else |
|  | returnfalse; |
|  | #endif |
|  | } |
|  |  |
|  | boolSharedImageManager::SupportsP010TextureSampling(){ |
|  | #if BUILDFLAG(IS\_CHROMEOS) \|\| BUILDFLAG(IS\_FUCHSIA) |
|  | AutoLock autolock(this); |
|  | if(!is\_texture\_sampling\_queried\_){ |
|  | QueryMultiplanarTextureSamplingSupport(); |
|  | } |
|  | return supports\_ycbcr\_p010\_sampling\_; |
|  | #elif BUILDFLAG(IS\_APPLE) |
|  | returntrue; |
|  | #else |
|  | returnfalse; |
|  | #endif |
|  | } |
|  |  |
|  | }// namespace gpu |