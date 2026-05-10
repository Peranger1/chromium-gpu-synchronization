[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [components](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components)/ [viz](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/service)/ [display](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/service/display)/display\_resource\_provider.cc

blob: b0e550537e5affa31c4024cf415922503f38bdc9 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/service/display/display_resource_provider.cc)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/components/viz/service/display/display_resource_provider.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2017 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"components/viz/service/display/display\_resource\_provider.h" |
|  |  |
|  | #include<algorithm> |
|  | #include<string> |
|  |  |
|  | #include"base/atomic\_sequence\_num.h" |
|  | #include"base/notreached.h" |
|  | #include"base/numerics/safe\_math.h" |
|  | #include"base/strings/stringprintf.h" |
|  | #include"base/task/single\_thread\_task\_runner.h" |
|  | #include"base/trace\_event/memory\_dump\_manager.h" |
|  | #include"base/trace\_event/trace\_event.h" |
|  | #include"build/build\_config.h" |
|  | #include"gpu/command\_buffer/common/mailbox.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_trace\_utils.h" |
|  | #include"gpu/command\_buffer/service/shared\_image/shared\_image\_format\_service\_utils.h" |
|  | #include"ui/gfx/geometry/size.h" |
|  | #include"ui/gl/trace\_util.h" |
|  |  |
|  | namespace viz { |
|  |  |
|  | namespace{ |
|  |  |
|  | // Generates process-unique IDs to use for tracing resources. |
|  | base::AtomicSequenceNumber g\_next\_display\_resource\_provider\_tracing\_id; |
|  |  |
|  | }// namespace |
|  |  |
|  | DisplayResourceProvider::DisplayResourceProvider(Mode mode) |
|  | : mode\_(mode), |
|  | tracing\_id\_(g\_next\_display\_resource\_provider\_tracing\_id.GetNext()){ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  | // In certain cases, SingleThreadTaskRunner::CurrentDefaultHandle isn't set |
|  | // (Android Webview). Don't register a dump provider in these cases. |
|  | // TODO(crbug.com/40430067): Get this working in Android Webview. |
|  | if(base::SingleThreadTaskRunner::HasCurrentDefault()){ |
|  | base::trace\_event::MemoryDumpManager::GetInstance()->RegisterDumpProvider( |
|  | this,"cc::ResourceProvider", |
|  | base::SingleThreadTaskRunner::GetCurrentDefault()); |
|  | } |
|  | } |
|  |  |
|  | DisplayResourceProvider::~DisplayResourceProvider(){ |
|  | DCHECK(children\_.empty())<<"Destroy() must be called before dtor"; |
|  |  |
|  | base::trace\_event::MemoryDumpManager::GetInstance()->UnregisterDumpProvider( |
|  | this); |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::Destroy(){ |
|  | while(!children\_.empty()) |
|  | DestroyChildInternal(children\_.begin(), FOR\_SHUTDOWN); |
|  | } |
|  |  |
|  | boolDisplayResourceProvider::OnMemoryDump( |
|  | const base::trace\_event::MemoryDumpArgs& args, |
|  | base::trace\_event::ProcessMemoryDump\* pmd){ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  |  |
|  | for(constauto& resource\_entry : resources\_){ |
|  | constauto& resource = resource\_entry.second; |
|  |  |
|  | bool backing\_memory\_allocated =false; |
|  | if(resource.transferable.GetIsSoftware()){ |
|  | backing\_memory\_allocated = |
|  | resource.shared\_image\_representation\_created\_and\_set; |
|  | }else{ |
|  | backing\_memory\_allocated =!!resource.image\_context; |
|  | } |
|  |  |
|  | if(!backing\_memory\_allocated){ |
|  | // Don't log unallocated resources - they have no backing memory. |
|  | continue; |
|  | } |
|  |  |
|  | // ResourceIds are not process-unique, so log with the ResourceProvider's |
|  | // unique id. |
|  | std::string dump\_name = |
|  | base::StringPrintf("cc/resource\_memory/provider\_%d/resource\_%u", |
|  | tracing\_id\_, resource\_entry.first.GetUnsafeValue()); |
|  | base::trace\_event::MemoryAllocatorDump\* dump = |
|  | pmd->CreateAllocatorDump(dump\_name); |
|  |  |
|  | // Texture resources may not come with a size, in which case don't report |
|  | // one. |
|  | if(!resource.transferable.GetSize().IsEmpty()){ |
|  | uint64\_t total\_bytes = |
|  | resource.transferable.GetFormat().EstimatedSizeInBytes( |
|  | resource.transferable.GetSize()); |
|  | dump->AddScalar(base::trace\_event::MemoryAllocatorDump::kNameSize, |
|  | base::trace\_event::MemoryAllocatorDump::kUnitsBytes, |
|  | static\_cast<uint64\_t>(total\_bytes)); |
|  | } |
|  |  |
|  | // Resources may be shared across processes and require a shared GUID to |
|  | // prevent double counting the memory. |
|  | // |
|  | // The client that owns the resource will use a higher importance, and the |
|  | // GPU service will use a lower one. |
|  | constexprint kImportance = |
|  | static\_cast<int>(gpu::TracingImportance::kServiceOwner); |
|  | auto guid =GetSharedImageGUIDForTracing(resource.transferable.mailbox()); |
|  | pmd->CreateSharedGlobalAllocatorDump(guid); |
|  | pmd->AddOwnershipEdge(dump->guid(), guid, kImportance); |
|  | } |
|  |  |
|  | returntrue; |
|  | } |
|  |  |
|  | base::WeakPtr<DisplayResourceProvider>DisplayResourceProvider::GetWeakPtr(){ |
|  | return weak\_factory\_.GetWeakPtr(); |
|  | } |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | boolDisplayResourceProvider::IsBackedBySurfaceView(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->transferable.is\_backed\_by\_surface\_view; |
|  | } |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | boolDisplayResourceProvider::DoesResourceWantPromotionHint( |
|  | ResourceId id)const{ |
|  | constChildResource\* resource =TryGetResource(id); |
|  | // TODO(ericrk): We should never fail TryGetResource, but we appear to |
|  | // be doing so on Android in rare cases. Handle this gracefully until a |
|  | // better solution can be found. https://crbug.com/811858 |
|  | return resource && resource->transferable.wants\_promotion\_hint; |
|  | } |
|  | #endif |
|  |  |
|  | boolDisplayResourceProvider::IsOverlayCandidate(ResourceId id)const{ |
|  | constChildResource\* resource =TryGetResource(id); |
|  | // TODO(ericrk): We should never fail TryGetResource, but we appear to |
|  | // be doing so on Android in rare cases. Handle this gracefully until a |
|  | // better solution can be found. https://crbug.com/811858 |
|  | if(!resource){ |
|  | returnfalse; |
|  | } |
|  | // Agtm rendering is currently only implemented in shaders. Use the |
|  | // mechanism of claiming that resources which have Agtm metadata were |
|  | // not marked as overlays to ensure that rendering falls back to shaders |
|  | // on all platforms. |
|  | // https://crbug.com/395659818 |
|  | if(gfx::HdrMetadataAgtm::IsEnabled()){ |
|  | if(resource->transferable.hdr\_metadata.HasAgtm()){ |
|  | returnfalse; |
|  | } |
|  | } |
|  | return resource->transferable.GetIsOverlayCandidate(); |
|  | } |
|  |  |
|  | boolDisplayResourceProvider::IsLowLatencyRendering(ResourceId id)const{ |
|  | constChildResource\* resource =TryGetResource(id); |
|  | return resource && resource->transferable.is\_low\_latency\_rendering; |
|  | } |
|  |  |
|  | SurfaceIdDisplayResourceProvider::GetSurfaceId(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | if(auto it = children\_.find(resource->child\_id); it != children\_.end()){ |
|  | return it->second.surface\_id; |
|  | } |
|  | returnSurfaceId(); |
|  | } |
|  |  |
|  | intDisplayResourceProvider::GetChildId(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->child\_id; |
|  | } |
|  |  |
|  | boolDisplayResourceProvider::IsResourceSoftwareBacked(ResourceId id)const{ |
|  | returnGetResource(id)->transferable.GetIsSoftware(); |
|  | } |
|  |  |
|  | const gfx::SizeDisplayResourceProvider::GetResourceBackedSize( |
|  | ResourceId id)const{ |
|  | returnGetResource(id)->transferable.GetSize(); |
|  | } |
|  |  |
|  | SharedImageFormatDisplayResourceProvider::GetSharedImageFormat( |
|  | ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->transferable.GetFormat(); |
|  | } |
|  |  |
|  | gfx::ColorSpaceDisplayResourceProvider::GetColorSpace(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->transferable.GetColorSpace(); |
|  | } |
|  |  |
|  | boolDisplayResourceProvider::GetNeedsDetiling(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->transferable.needs\_detiling; |
|  | } |
|  |  |
|  | const gfx::HDRMetadata&DisplayResourceProvider::GetHDRMetadata( |
|  | ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->transferable.hdr\_metadata; |
|  | } |
|  |  |
|  | GrSurfaceOriginDisplayResourceProvider::GetOrigin(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->transferable.GetOrigin(); |
|  | } |
|  |  |
|  | SkAlphaTypeDisplayResourceProvider::GetAlphaType(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->transferable.GetAlphaType(); |
|  | } |
|  |  |
|  | intDisplayResourceProvider::CreateChild(ReturnCallback return\_callback, |
|  | constSurfaceId& surface\_id){ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  |  |
|  | int child\_id = next\_child\_++; |
|  | Child& child = children\_\[child\_id\]; |
|  | child.id = child\_id; |
|  | child.return\_callback = std::move(return\_callback); |
|  | child.surface\_id = surface\_id; |
|  |  |
|  | return child\_id; |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::DestroyChild(int child\_id){ |
|  | auto it = children\_.find(child\_id); |
|  | CHECK(it != children\_.end()); |
|  | DestroyChildInternal(it, NORMAL); |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::ReceiveFromChild( |
|  | int child\_id, |
|  | const std::vector<TransferableResource>& resources){ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  |  |
|  | auto child\_it = children\_.find(child\_id); |
|  | DCHECK(child\_it != children\_.end()); |
|  |  |
|  | Child& child\_info = child\_it->second; |
|  | DCHECK(!child\_info.marked\_for\_deletion); |
|  | for(constTransferableResource& transferable\_resource : resources){ |
|  | auto resource\_in\_map\_it = |
|  | child\_info.child\_to\_parent\_map.find(transferable\_resource.id); |
|  | if(resource\_in\_map\_it != child\_info.child\_to\_parent\_map.end()){ |
|  | ChildResource\* resource =GetResource(resource\_in\_map\_it->second); |
|  | resource->marked\_for\_deletion =false; |
|  | resource->imported\_count++; |
|  | continue; |
|  | } |
|  |  |
|  | if(transferable\_resource.GetIsSoftware()!=IsSoftware()\|\| |
|  | transferable\_resource.is\_empty()){ |
|  | TRACE\_EVENT0( |
|  | "viz","DisplayResourceProvider::ReceiveFromChild dropping invalid"); |
|  | std::vector<ReturnedResourceViz> returned; |
|  | returned.push\_back(transferable\_resource.ToReturnedResourceViz()); |
|  | child\_info.return\_callback.Run(std::move(returned)); |
|  | continue; |
|  | } |
|  |  |
|  | ResourceId local\_id = resource\_id\_generator\_.GenerateNextId(); |
|  | bool inserted = |
|  | resources\_ |
|  | .emplace(local\_id,ChildResource(child\_id, transferable\_resource)) |
|  | .second; |
|  | // Verify there wasn't a ResourceId collision. A collision is only possible |
|  | // after \`resource\_id\_generator\_\` hit the max ID and wrapped around. |
|  | CHECK(inserted); |
|  | child\_info.child\_to\_parent\_map\[transferable\_resource.id\]= local\_id; |
|  | } |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::DeclareUsedResourcesFromChild( |
|  | int child, |
|  | constResourceIdSet& resources\_from\_child){ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  |  |
|  | auto child\_it = children\_.find(child); |
|  | DCHECK(child\_it != children\_.end()); |
|  |  |
|  | Child& child\_info = child\_it->second; |
|  | DCHECK(!child\_info.marked\_for\_deletion); |
|  |  |
|  | std::vector<ResourceId> unused; |
|  | for(auto& entry : child\_info.child\_to\_parent\_map){ |
|  | ResourceId local\_id = entry.second; |
|  | bool resource\_is\_in\_use = resources\_from\_child.count(entry.first)>0; |
|  | if(!resource\_is\_in\_use) |
|  | unused.push\_back(local\_id); |
|  | } |
|  | DeleteAndReturnUnusedResourcesToChild(child\_it, NORMAL, unused); |
|  | } |
|  |  |
|  | gpu::MailboxDisplayResourceProvider::GetMailbox(ResourceId resource\_id)const{ |
|  | constChildResource\* resource =TryGetResource(resource\_id); |
|  | if(!resource) |
|  | return gpu::Mailbox(); |
|  | return resource->transferable.mailbox(); |
|  | } |
|  |  |
|  | const std::unordered\_map<ResourceId,ResourceId,ResourceIdHasher>& |
|  | DisplayResourceProvider::GetChildToParentMap(int child)const{ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  | auto it = children\_.find(child); |
|  | CHECK(it != children\_.end()); |
|  | DCHECK(!it->second.marked\_for\_deletion); |
|  | return it->second.child\_to\_parent\_map; |
|  | } |
|  |  |
|  | boolDisplayResourceProvider::InUse(ResourceId id)const{ |
|  | constChildResource\* resource =GetResource(id); |
|  | return resource->InUse(); |
|  | } |
|  |  |
|  | constDisplayResourceProvider::ChildResource\* |
|  | DisplayResourceProvider::GetResource(ResourceId id)const{ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  | DCHECK(id); |
|  | auto it = resources\_.find(id); |
|  | CHECK(it != resources\_.end()); |
|  | return&it->second; |
|  | } |
|  |  |
|  | DisplayResourceProvider::ChildResource\*DisplayResourceProvider::GetResource( |
|  | ResourceId id){ |
|  | returnconst\_cast<DisplayResourceProvider::ChildResource\*>( |
|  | const\_cast<constDisplayResourceProvider\*>(this)->GetResource(id)); |
|  | } |
|  |  |
|  | constDisplayResourceProvider::ChildResource\* |
|  | DisplayResourceProvider::TryGetResource(ResourceId id)const{ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  | if(!id) |
|  | returnnullptr; |
|  | auto it = resources\_.find(id); |
|  | if(it == resources\_.end()) |
|  | returnnullptr; |
|  | return&it->second; |
|  | } |
|  |  |
|  | DisplayResourceProvider::ChildResource\*DisplayResourceProvider::TryGetResource( |
|  | ResourceId id){ |
|  | returnconst\_cast<DisplayResourceProvider::ChildResource\*>( |
|  | const\_cast<constDisplayResourceProvider\*>(this)->TryGetResource(id)); |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::OnResourceFencePassed( |
|  | ResourceFence\* resource\_fence, |
|  | base::flat\_set<ResourceId> resources){ |
|  | for(auto local\_id : resources){ |
|  | auto it = resources\_.find(local\_id); |
|  | if(it == resources\_.end()\|\| |
|  | resource\_fence != it->second.resource\_fence.get()){ |
|  | continue; |
|  | } |
|  | TryReleaseResource(local\_id,&it->second); |
|  | } |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::TryReleaseResource(ResourceId id, |
|  | ChildResource\* resource){ |
|  | if(resource->marked\_for\_deletion &&!resource->InUse()){ |
|  | auto child\_it = children\_.find(resource->child\_id); |
|  | DeleteAndReturnUnusedResourcesToChild(child\_it, NORMAL,{id}); |
|  | } |
|  | } |
|  |  |
|  | boolDisplayResourceProvider::ResourceFenceHasPassed( |
|  | constChildResource\* resource)const{ |
|  | return!resource->resource\_fence \|\| resource->resource\_fence->HasPassed(); |
|  | } |
|  |  |
|  | DisplayResourceProvider::CanDeleteNowResult |
|  | DisplayResourceProvider::CanDeleteNow(constChild& child\_info, |
|  | constChildResource& resource, |
|  | DeleteStyle style)const{ |
|  | if(resource.InUse()){ |
|  | // We can't postpone the deletion, so we'll have to lose it. |
|  | if(style == FOR\_SHUTDOWN) |
|  | returnCanDeleteNowResult::kYesButLoseResource; |
|  |  |
|  | // Defer this resource deletion. |
|  | returnCanDeleteNowResult::kNo; |
|  | }elseif(!ResourceFenceHasPassed(&resource)){ |
|  | // TODO(dcastagna): see if it's possible to use this logic for |
|  | // the branch above too, where the resource is locked or still exported. |
|  | // We can't postpone the deletion, so we'll have to lose it. |
|  | if(style == FOR\_SHUTDOWN \|\| child\_info.marked\_for\_deletion) |
|  | returnCanDeleteNowResult::kYesButLoseResource; |
|  |  |
|  | // Defer this resource deletion. |
|  | returnCanDeleteNowResult::kNo; |
|  | } |
|  | returnCanDeleteNowResult::kYes; |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::DeleteAndReturnUnusedResourcesToChild( |
|  | ChildMap::iterator child\_it, |
|  | DeleteStyle style, |
|  | const std::vector<ResourceId>& unused){ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  | DCHECK(child\_it != children\_.end()); |
|  | Child& child\_info = child\_it->second; |
|  |  |
|  | // No work is done in this case. |
|  | if(unused.empty()&&!child\_info.marked\_for\_deletion) |
|  | return; |
|  |  |
|  | // Store unused resources while batching is enabled. |
|  | if(batch\_return\_resources\_lock\_count\_ >0){ |
|  | int child\_id = child\_it->first; |
|  | auto& child\_resources = batched\_returning\_resources\_\[child\_id\]; |
|  | child\_resources.reserve(child\_resources.size()+ unused.size()); |
|  | child\_resources.insert(child\_resources.end(), unused.begin(), unused.end()); |
|  | return; |
|  | } |
|  |  |
|  | std::vector<ReturnedResourceViz> to\_return = |
|  | DeleteAndReturnUnusedResourcesToChildImpl(child\_info, style, unused); |
|  |  |
|  | if(!to\_return.empty()) |
|  | child\_info.return\_callback.Run(std::move(to\_return)); |
|  |  |
|  | if(child\_info.marked\_for\_deletion && |
|  | child\_info.child\_to\_parent\_map.empty()){ |
|  | children\_.erase(child\_it); |
|  | } |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::DestroyChildInternal(ChildMap::iterator it, |
|  | DeleteStyle style){ |
|  | DCHECK\_CALLED\_ON\_VALID\_SEQUENCE(sequence\_checker\_); |
|  |  |
|  | Child& child = it->second; |
|  | DCHECK(style == FOR\_SHUTDOWN \|\|!child.marked\_for\_deletion); |
|  |  |
|  | std::vector<ResourceId> resources\_for\_child; |
|  | for(auto& entry : child.child\_to\_parent\_map){ |
|  | resources\_for\_child.push\_back(entry.second); |
|  | } |
|  |  |
|  | child.marked\_for\_deletion =true; |
|  |  |
|  | DeleteAndReturnUnusedResourcesToChild(it, style, resources\_for\_child); |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::TryFlushBatchedResources(){ |
|  | if(batch\_return\_resources\_lock\_count\_ ==0&& can\_access\_gpu\_thread\_){ |
|  | for(auto& child\_resources\_kv : batched\_returning\_resources\_){ |
|  | auto child\_it = children\_.find(child\_resources\_kv.first); |
|  |  |
|  | // Remove duplicates from child's unused resources. Duplicates are |
|  | // possible when batching is enabled because resources are saved in |
|  | // \|batched\_returning\_resources\_\| for removal, and not removed from the |
|  | // child's \|child\_to\_parent\_map\|, so the same set of resources can be |
|  | // saved again using DeclareUsedResourcesForChild() or DestroyChild(). |
|  | auto& unused\_resources = child\_resources\_kv.second; |
|  | std::sort(unused\_resources.begin(), unused\_resources.end()); |
|  | auto last = std::unique(unused\_resources.begin(), unused\_resources.end()); |
|  | unused\_resources.erase(last, unused\_resources.end()); |
|  |  |
|  | DeleteAndReturnUnusedResourcesToChild(child\_it, NORMAL, unused\_resources); |
|  | } |
|  | batched\_returning\_resources\_.clear(); |
|  | } |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::SetBatchReturnResources(bool batch){ |
|  | if(batch){ |
|  | DCHECK\_GE(batch\_return\_resources\_lock\_count\_,0); |
|  | batch\_return\_resources\_lock\_count\_++; |
|  | }else{ |
|  | DCHECK\_GT(batch\_return\_resources\_lock\_count\_,0); |
|  | batch\_return\_resources\_lock\_count\_--; |
|  | if(batch\_return\_resources\_lock\_count\_ ==0){ |
|  | TryFlushBatchedResources(); |
|  | } |
|  | } |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::SetAllowAccessToGPUThread(bool allow){ |
|  | can\_access\_gpu\_thread\_ = allow; |
|  | if(allow){ |
|  | TryFlushBatchedResources(); |
|  | } |
|  | } |
|  |  |
|  | DisplayResourceProvider::ScopedReadLockSharedImage::ScopedReadLockSharedImage( |
|  | DisplayResourceProvider\* resource\_provider, |
|  | ResourceId resource\_id) |
|  | : resource\_provider\_(resource\_provider), |
|  | resource\_id\_(resource\_id), |
|  | resource\_(resource\_provider\_->GetResource(resource\_id\_)){ |
|  | DCHECK(resource\_); |
|  | DCHECK(resource\_->is\_gpu\_resource\_type()); |
|  | resource\_->lock\_for\_overlay\_count++; |
|  | } |
|  |  |
|  | DisplayResourceProvider::ScopedReadLockSharedImage::ScopedReadLockSharedImage( |
|  | ScopedReadLockSharedImage&& other){ |
|  | \*this= std::move(other); |
|  | } |
|  |  |
|  | DisplayResourceProvider::ScopedReadLockSharedImage:: |
|  | ~ScopedReadLockSharedImage(){ |
|  | Reset(); |
|  | } |
|  |  |
|  | DisplayResourceProvider::ScopedReadLockSharedImage& |
|  | DisplayResourceProvider::ScopedReadLockSharedImage::operator=( |
|  | ScopedReadLockSharedImage&& other){ |
|  | Reset(); |
|  | resource\_provider\_ = other.resource\_provider\_; |
|  | resource\_id\_ = other.resource\_id\_; |
|  | resource\_ = other.resource\_; |
|  | other.resource\_provider\_ =nullptr; |
|  | other.resource\_id\_ = kInvalidResourceId; |
|  | other.resource\_ =nullptr; |
|  | return\*this; |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::ScopedReadLockSharedImage::SetReleaseFence( |
|  | gfx::GpuFenceHandle release\_fence){ |
|  | DCHECK(resource\_); |
|  | DCHECK\_EQ(SynchronizationType(), |
|  | TransferableResource::SynchronizationType::kReleaseFence); |
|  | resource\_->release\_fence = std::move(release\_fence); |
|  | } |
|  |  |
|  | TransferableResource::SynchronizationType |
|  | DisplayResourceProvider::ScopedReadLockSharedImage::SynchronizationType() |
|  | const{ |
|  | DCHECK(resource\_); |
|  | return resource\_->transferable.synchronization\_type; |
|  | } |
|  |  |
|  | voidDisplayResourceProvider::ScopedReadLockSharedImage::Reset(){ |
|  | if(!resource\_provider\_) |
|  | return; |
|  | DCHECK(resource\_->lock\_for\_overlay\_count); |
|  | resource\_->lock\_for\_overlay\_count--; |
|  | resource\_provider\_->TryReleaseResource(resource\_id\_, resource\_); |
|  | resource\_provider\_ =nullptr; |
|  | resource\_id\_ = kInvalidResourceId; |
|  | } |
|  |  |
|  | DisplayResourceProvider::ScopedBatchReturnResources::ScopedBatchReturnResources( |
|  | DisplayResourceProvider\* resource\_provider, |
|  | bool allow\_access\_to\_gpu\_thread) |
|  | : resource\_provider\_(resource\_provider), |
|  | was\_access\_to\_gpu\_thread\_allowed\_( |
|  | resource\_provider\_->can\_access\_gpu\_thread\_){ |
|  | resource\_provider\_->SetBatchReturnResources(true); |
|  | if(allow\_access\_to\_gpu\_thread) |
|  | resource\_provider\_->SetAllowAccessToGPUThread(true); |
|  | } |
|  |  |
|  | DisplayResourceProvider::ScopedBatchReturnResources:: |
|  | ~ScopedBatchReturnResources(){ |
|  | resource\_provider\_->SetBatchReturnResources(false); |
|  | resource\_provider\_->SetAllowAccessToGPUThread( |
|  | was\_access\_to\_gpu\_thread\_allowed\_); |
|  | } |
|  |  |
|  | DisplayResourceProvider::Child::Child()=default; |
|  | DisplayResourceProvider::Child::Child(Child&& other)=default; |
|  | DisplayResourceProvider::Child&DisplayResourceProvider::Child::operator=( |
|  | Child&& other)=default; |
|  | DisplayResourceProvider::Child::~Child()=default; |
|  |  |
|  | DisplayResourceProvider::ChildResource::ChildResource( |
|  | int child\_id, |
|  | constTransferableResource& transferable) |
|  | : child\_id(child\_id), transferable(transferable){ |
|  | if(is\_gpu\_resource\_type()) |
|  | UpdateSyncToken(transferable.sync\_token()); |
|  | } |
|  |  |
|  | DisplayResourceProvider::ChildResource::ChildResource(ChildResource&& other)= |
|  | default; |
|  | DisplayResourceProvider::ChildResource::~ChildResource()=default; |
|  |  |
|  | voidDisplayResourceProvider::ChildResource::UpdateSyncToken( |
|  | const gpu::SyncToken& sync\_token){ |
|  | DCHECK(is\_gpu\_resource\_type()); |
|  | sync\_token\_ = sync\_token; |
|  | } |
|  |  |
|  | }// namespace viz |