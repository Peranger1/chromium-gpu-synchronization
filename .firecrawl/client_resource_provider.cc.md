[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [components](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components)/ [viz](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz)/ [client](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/client)/client\_resource\_provider.cc

blob: b1136561da54d6f5768868d529b425e1080f0496 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/client/client_resource_provider.cc)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/components/viz/client/client_resource_provider.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2017 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"components/viz/client/client\_resource\_provider.h" |
|  |  |
|  | #include<algorithm> |
|  | #include<utility> |
|  |  |
|  | #include"base/debug/stack\_trace.h" |
|  | #include"base/feature\_list.h" |
|  | #include"base/functional/bind.h" |
|  | #include"base/metrics/histogram\_functions.h" |
|  | #include"base/task/bind\_post\_task.h" |
|  | #include"base/trace\_event/trace\_event.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/features.h" |
|  | #include"components/viz/common/gpu/raster\_context\_provider.h" |
|  | #include"components/viz/common/resources/returned\_resource.h" |
|  | #include"gpu/GLES2/gl2extchromium.h" |
|  | #include"gpu/command\_buffer/client/context\_support.h" |
|  | #include"gpu/command\_buffer/client/gles2\_interface.h" |
|  | #include"gpu/command\_buffer/client/raster\_interface.h" |
|  | #include"gpu/command\_buffer/client/shared\_image\_interface.h" |
|  | #include"gpu/command\_buffer/common/capabilities.h" |
|  | #include"gpu/command\_buffer/common/sync\_token.h" |
|  |  |
|  | namespace viz { |
|  |  |
|  | namespace{ |
|  |  |
|  | voidCustomUmaHistogramMemoryKB(constchar\* name,int sample){ |
|  | // Based on UmaHistogramMemoryKB, but with a starting bucket for under 1 MB. |
|  | // This gives granularity for smaller resources that are held around. Vs 0 KB |
|  | // representing an estimation error. |
|  | base::UmaHistogramCustomCounts(name, sample,0,500000,50); |
|  | } |
|  |  |
|  | voidReportResourceSourceUsage(TransferableResource::ResourceSource source, |
|  | size\_t usage){ |
|  | constsize\_t usage\_in\_kb = usage /1024u; |
|  | switch(source){ |
|  | caseTransferableResource::ResourceSource::kUnknown: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.Unknown", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kAR: |
|  | CustomUmaHistogramMemoryKB("Memory.Renderer.EvictedLockedResources.AR", |
|  | usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kCanvas: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.Canvas", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kDrawingBuffer: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.DrawingBuffer", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kExoBuffer: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.ExoBuffer", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kHeadsUpDisplay: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.HeadsUpDisplay", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kImageLayerBridge: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.ImageLayerBridge", |
|  | usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kPPBGraphics3D: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.PPBGraphics3D", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kPepperGraphics2D: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.PepperGraphics2D", |
|  | usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kViewTransition: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.ViewTransition", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kStaleContent: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.StaleContent", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kTest: |
|  | CustomUmaHistogramMemoryKB("Memory.Renderer.EvictedLockedResources.Test", |
|  | usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kTileRasterTask: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.TileRasterTask", usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kUI: |
|  | CustomUmaHistogramMemoryKB("Memory.Renderer.EvictedLockedResources.UI", |
|  | usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kVideo: |
|  | CustomUmaHistogramMemoryKB("Memory.Renderer.EvictedLockedResources.Video", |
|  | usage\_in\_kb); |
|  | break; |
|  | caseTransferableResource::ResourceSource::kWebGPUSwapBuffer: |
|  | CustomUmaHistogramMemoryKB( |
|  | "Memory.Renderer.EvictedLockedResources.WebGPUSwapBuffer", |
|  | usage\_in\_kb); |
|  | break; |
|  | } |
|  | } |
|  |  |
|  | classScopedBatchResourcesReleaseImpl |
|  | :publicClientResourceProvider::ScopedBatchResourcesRelease{ |
|  | public: |
|  | usingScopedBatchResourcesRelease::ScopedBatchResourcesRelease; |
|  | explicitScopedBatchResourcesReleaseImpl( |
|  | base::OnceClosure batch\_release\_callback); |
|  | }; |
|  |  |
|  | ScopedBatchResourcesReleaseImpl::ScopedBatchResourcesReleaseImpl( |
|  | base::OnceClosure batch\_release\_callback) |
|  | :ScopedBatchResourcesRelease(std::move(batch\_release\_callback)){} |
|  |  |
|  | }// namespace |
|  |  |
|  | structClientResourceProvider::ImportedResource{ |
|  | TransferableResource resource; |
|  | ReleaseCallback impl\_release\_callback; |
|  | ReleaseCallback main\_thread\_release\_callback; |
|  | int exported\_count =0; |
|  | bool marked\_for\_deletion =false; |
|  |  |
|  | gpu::SyncToken returned\_sync\_token; |
|  | bool returned\_lost =false; |
|  |  |
|  | ResourceEvictedCallback evicted\_callback; |
|  |  |
|  | #if DCHECK\_IS\_ON() |
|  | base::debug::StackTrace stack\_trace; |
|  | #endif |
|  |  |
|  | ImportedResource(ResourceId id, |
|  | constTransferableResource& resource, |
|  | ReleaseCallback impl\_release\_callback, |
|  | ReleaseCallback main\_thread\_release\_callback, |
|  | ResourceEvictedCallback evicted\_callback) |
|  | : resource(resource), |
|  | impl\_release\_callback(std::move(impl\_release\_callback)), |
|  | main\_thread\_release\_callback(std::move(main\_thread\_release\_callback)), |
|  | // If the resource is immediately deleted, it returns the same SyncToken |
|  | // it came with. The client may need to wait on that before deleting the |
|  | // backing or reusing it. |
|  | returned\_sync\_token(resource.sync\_token()), |
|  | evicted\_callback(std::move(evicted\_callback)){ |
|  | // We should never have no ReleaseCallback. |
|  | CHECK(this->impl\_release\_callback \|\|this->main\_thread\_release\_callback); |
|  | // Replace the \|resource\| id with the local id from this |
|  | // ClientResourceProvider. |
|  | this->resource.id = id; |
|  | } |
|  | ~ImportedResource()=default; |
|  |  |
|  | ImportedResource(ImportedResource&&)=default; |
|  | ImportedResource&operator=(ImportedResource&&)=default; |
|  |  |
|  | voidRunReleaseCallbacks(){ |
|  | if(impl\_release\_callback){ |
|  | std::move(impl\_release\_callback).Run(returned\_sync\_token, returned\_lost); |
|  | } |
|  | // We intend for \`main\_thread\_release\_callback\` to be run on |
|  | // \`main\_tast\_runner\_\`. This is done in |
|  | // \`ClientResourceProvider::BatchMainReleaseCallbacks\`, in response to |
|  | // resources being returned. However the client can also remove resources |
|  | // independently. Since we currently do not know when these removals would |
|  | // start/stop, we cannot batch them. Instead maintain previous behaviour |
|  | // of just calling these directly. |
|  | if(main\_thread\_release\_callback){ |
|  | std::move(main\_thread\_release\_callback) |
|  | .Run(returned\_sync\_token, returned\_lost); |
|  | } |
|  | } |
|  | }; |
|  |  |
|  | ClientResourceProvider::ScopedBatchResourcesRelease:: |
|  | ScopedBatchResourcesRelease( |
|  | ClientResourceProvider::ScopedBatchResourcesRelease&& other)=default; |
|  |  |
|  | ClientResourceProvider::ScopedBatchResourcesRelease:: |
|  | ~ScopedBatchResourcesRelease(){ |
|  | if(batch\_release\_callback\_){ |
|  | std::move(batch\_release\_callback\_).Run(); |
|  | } |
|  | } |
|  |  |
|  | ClientResourceProvider::ScopedBatchResourcesRelease:: |
|  | ScopedBatchResourcesRelease( |
|  | base::OnceCallback<void()> batch\_release\_callback) |
|  | : batch\_release\_callback\_(std::move(batch\_release\_callback)){} |
|  |  |
|  | ClientResourceProvider::ClientResourceProvider(){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | } |
|  |  |
|  | ClientResourceProvider::ClientResourceProvider( |
|  | scoped\_refptr<base::SequencedTaskRunner> main\_task\_runner, |
|  | scoped\_refptr<base::SequencedTaskRunner> impl\_task\_runner, |
|  | ResourceFlushCallback resource\_flush\_callback) |
|  | : main\_task\_runner\_(main\_task\_runner), |
|  | impl\_task\_runner\_(impl\_task\_runner), |
|  | resource\_flush\_callback\_(std::move(resource\_flush\_callback)), |
|  | threaded\_release\_callbacks\_supported\_( |
|  | main\_task\_runner\_ && impl\_task\_runner\_ && |
|  | main\_task\_runner\_ != impl\_task\_runner\_ && resource\_flush\_callback\_){} |
|  |  |
|  | ClientResourceProvider::~ClientResourceProvider(){ |
|  | // If this fails, there are outstanding resources exported that should be |
|  | // lost and returned by calling ShutdownAndReleaseAllResources(), or there |
|  | // are resources that were imported without being removed by |
|  | // RemoveImportedResource(). In either case, calling |
|  | // ShutdownAndReleaseAllResources() will help, as it will report which |
|  | // resources were imported without being removed as well. |
|  | DCHECK(imported\_resources\_.empty()); |
|  |  |
|  | // It is possible that we were deleted while a \`ScopedBatchResourcesRelease\` |
|  | // was still being held. This ensures the callbacks are ran. |
|  | BatchResourceRelease(); |
|  | } |
|  |  |
|  | voidClientResourceProvider::PrepareSendToParent( |
|  | const std::vector<ResourceId>& export\_ids, |
|  | std::vector<TransferableResource>\*list, |
|  | gpu::SharedImageInterface\* shared\_image\_interface){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  |  |
|  | // This function goes through the array multiple times, store the resources |
|  | // as pointers so we don't have to look up the resource id multiple times. |
|  | // Make sure the maps do not change while these vectors are alive or they |
|  | // will become invalid. |
|  | std::vector<ImportedResource\*> imports; |
|  | imports.reserve(export\_ids.size()); |
|  | for(constResourceId id : export\_ids){ |
|  | auto it = imported\_resources\_.find(id); |
|  | CHECK(it != imported\_resources\_.end()); |
|  | imports.push\_back(&it->second); |
|  | } |
|  |  |
|  | if(shared\_image\_interface){ |
|  | // Note for this lamdba -> gpu::SyncToken& is required as implicit auto |
|  | // decays removing the reference |
|  | staticauto get\_sync\_token = |
|  | \[\](ImportedResource\* imported\_resource)-> gpu::SyncToken&{ |
|  | CHECK(imported\_resource); |
|  | return imported\_resource->resource.mutable\_sync\_token(); |
|  | }; |
|  |  |
|  | shared\_image\_interface->VerifySyncTokens(imports, get\_sync\_token); |
|  | }else{ |
|  | staticauto check\_is\_verified = |
|  | \[\](constImportedResource\* imported\_resource){ |
|  | CHECK(imported\_resource); |
|  | return!imported\_resource->resource.sync\_token().verified\_flush(); |
|  | }; |
|  |  |
|  | DCHECK(std::none\_of(imports.begin(), imports.end(), check\_is\_verified)); |
|  | } |
|  |  |
|  | list->reserve(list->size()+ imports.size()); |
|  | for(ImportedResource\* imported : imports){ |
|  | list->push\_back(imported->resource); |
|  | imported->exported\_count++; |
|  | } |
|  | } |
|  |  |
|  | voidClientResourceProvider::ReceiveReturnsFromParent( |
|  | std::vector<ReturnedResource> resources){ |
|  | TRACE\_EVENT0("viz", \_\_PRETTY\_FUNCTION\_\_); |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  |  |
|  | std::vector<base::OnceClosure> impl\_release\_callbacks; |
|  | impl\_release\_callbacks.reserve(resources.size()); |
|  | std::vector<base::OnceClosure> main\_impl\_release\_callbacks; |
|  | main\_impl\_release\_callbacks.reserve(resources.size()); |
|  |  |
|  | for(auto& returned : resources){ |
|  | auto imported\_it = imported\_resources\_.find(returned.id); |
|  | if(imported\_it == imported\_resources\_.end()){ |
|  | // TODO(zmo): In theory, everything being returned should already be in |
|  | // the imported list. We should figure out why this happens. |
|  | continue; |
|  | } |
|  | auto& imported = imported\_it->second; |
|  |  |
|  | DCHECK\_GE(imported.exported\_count, returned.count); |
|  | imported.exported\_count -= returned.count; |
|  | imported.returned\_lost \|= returned.lost; |
|  |  |
|  | if(imported.exported\_count){ |
|  | // Can't remove the imported yet so go to the next, looking for the next |
|  | // returned resource. |
|  | continue; |
|  | } |
|  |  |
|  | // Save the sync token only when the exported count is going to 0. Or IOW |
|  | // drop all by the last returned sync token. |
|  | gpu::SyncToken returned\_sync\_token = |
|  | imported.resource.shared\_image()->EndExport( |
|  | std::move(returned.shared\_image\_export\_result)); |
|  | if(returned\_sync\_token.HasData()){ |
|  | imported.returned\_sync\_token = returned\_sync\_token; |
|  | } |
|  |  |
|  | if(!imported.marked\_for\_deletion){ |
|  | // Not going to remove the imported yet so go to the next, looking for the |
|  | // next returned resource. |
|  | continue; |
|  | } |
|  |  |
|  | if(imported.main\_thread\_release\_callback){ |
|  | main\_impl\_release\_callbacks.push\_back( |
|  | base::BindOnce(std::move(imported.main\_thread\_release\_callback), |
|  | imported.returned\_sync\_token, imported.returned\_lost)); |
|  | } |
|  |  |
|  | if(imported.impl\_release\_callback){ |
|  | impl\_release\_callbacks.push\_back( |
|  | base::BindOnce(std::move(imported.impl\_release\_callback), |
|  | imported.returned\_sync\_token, imported.returned\_lost)); |
|  | } |
|  |  |
|  | imported\_resources\_.erase(imported\_it); |
|  | } |
|  |  |
|  | for(auto& cb : impl\_release\_callbacks){ |
|  | std::move(cb).Run(); |
|  | } |
|  |  |
|  | if(!main\_impl\_release\_callbacks.empty()){ |
|  | BatchMainReleaseCallbacks(std::move(main\_impl\_release\_callbacks)); |
|  | } |
|  | } |
|  |  |
|  | ResourceIdClientResourceProvider::ImportResource( |
|  | constTransferableResource& resource, |
|  | ReleaseCallback impl\_release\_callback, |
|  | ReleaseCallback main\_thread\_release\_callback, |
|  | ResourceEvictedCallback evicted\_callback){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  |  |
|  | // Clients are not allowed to import any empty resource. |
|  | CHECK(!resource.is\_empty()); |
|  | ResourceId id = id\_generator\_.GenerateNextId(); |
|  | auto result = imported\_resources\_.emplace( |
|  | id,ImportedResource(id, resource, std::move(impl\_release\_callback), |
|  | std::move(main\_thread\_release\_callback), |
|  | std::move(evicted\_callback))); |
|  | CHECK(result.second);// If false, the id was already in the map. |
|  | return id; |
|  | } |
|  |  |
|  | voidClientResourceProvider::RemoveImportedResource(ResourceId id){ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | auto it = imported\_resources\_.find(id); |
|  | CHECK(it != imported\_resources\_.end()); |
|  | ImportedResource& imported = it->second; |
|  | imported.marked\_for\_deletion =true; |
|  | // We clear the callback here, as we will hold onto \`imported\` until it has |
|  | // been returned. Which could occur after the lifetime of the importer. |
|  | imported.evicted\_callback =ResourceEvictedCallback(); |
|  | if(imported.exported\_count ==0){ |
|  | TakeOrRunResourceReleases(batch\_release\_callbacks\_, imported); |
|  | imported\_resources\_.erase(it); |
|  | } |
|  | } |
|  |  |
|  | voidClientResourceProvider::ReleaseAllExportedResources(bool lose){ |
|  | constbool batch = |
|  | base::FeatureList::IsEnabled(features::kBatchResourceRelease); |
|  | if(batch){ |
|  | batch\_main\_release\_callbacks\_.reserve(imported\_resources\_.size()); |
|  | } |
|  |  |
|  | for(auto it = imported\_resources\_.begin(); |
|  | it != imported\_resources\_.end();){ |
|  | ImportedResource& imported = it->second; |
|  | if(!imported.exported\_count){ |
|  | // Not exported, not up for consideration to be returned here. |
|  | it++; |
|  | continue; |
|  | } |
|  | imported.exported\_count =0; |
|  | imported.returned\_lost \|= lose; |
|  | if(!imported.marked\_for\_deletion){ |
|  | // Was exported, but not removed by the client, so don't return it |
|  | // yet. |
|  | it++; |
|  | continue; |
|  | } |
|  |  |
|  | TakeOrRunResourceReleases(batch, imported); |
|  | // Was exported and removed by the client, so erase it. |
|  | it = imported\_resources\_.erase(it); |
|  | } |
|  |  |
|  | BatchResourceRelease(); |
|  | } |
|  |  |
|  | voidClientResourceProvider::ShutdownAndReleaseAllResources(){ |
|  | constbool batch = |
|  | base::FeatureList::IsEnabled(features::kBatchResourceRelease); |
|  | if(batch){ |
|  | batch\_main\_release\_callbacks\_.reserve(imported\_resources\_.size()); |
|  | } |
|  |  |
|  | for(auto& pair : imported\_resources\_){ |
|  | ImportedResource& imported = pair.second; |
|  |  |
|  | #if DCHECK\_IS\_ON() |
|  | // If this is false, then the resource has not been removed via |
|  | // RemoveImportedResource(), and all resources should be removed before |
|  | // we resort to marking resources as lost during shutdown. |
|  | DCHECK(imported.marked\_for\_deletion) |
|  | <<"id: "<< pair.first <<" from:\\n" |
|  | << imported.stack\_trace.ToString()<<"==="; |
|  | DCHECK(imported.exported\_count)<<"id: "<< pair.first <<" from:\\n" |
|  | << imported.stack\_trace.ToString()<<"==="; |
|  | #endif |
|  |  |
|  | imported.returned\_lost =true; |
|  | TakeOrRunResourceReleases(batch, imported); |
|  | } |
|  | imported\_resources\_.clear(); |
|  | BatchResourceRelease(); |
|  | } |
|  |  |
|  | voidClientResourceProvider::ValidateResource(ResourceId id)const{ |
|  | DCHECK\_CALLED\_ON\_VALID\_THREAD(thread\_checker\_); |
|  | DCHECK(id); |
|  | DCHECK(imported\_resources\_.find(id)!= imported\_resources\_.end()); |
|  | } |
|  |  |
|  | boolClientResourceProvider::InUseByConsumer(ResourceId id){ |
|  | auto it = imported\_resources\_.find(id); |
|  | CHECK(it != imported\_resources\_.end()); |
|  | ImportedResource& imported = it->second; |
|  | return imported.exported\_count >0\|\| imported.returned\_lost; |
|  | } |
|  |  |
|  | voidClientResourceProvider::SetEvicted(bool evicted){ |
|  | if(evicted\_ == evicted){ |
|  | return; |
|  | } |
|  | evicted\_ = evicted; |
|  | HandleEviction(); |
|  | } |
|  |  |
|  | voidClientResourceProvider::SetVisible(bool visible){ |
|  | if(visible\_ == visible){ |
|  | return; |
|  | } |
|  | visible\_ = visible; |
|  | HandleEviction(); |
|  | } |
|  |  |
|  | ClientResourceProvider::ScopedBatchResourcesRelease |
|  | ClientResourceProvider::CreateScopedBatchResourcesRelease(){ |
|  | // Typically \`batch\_release\_callbacks\_\` will remain \`true\` until the callback |
|  | // \`BatchResourceRelease\` is called. |
|  | // |
|  | // However other internal batching can lead to this being \`false\` as bot |
|  | // \`ReleaseAllExportedResources\` and \`ShutdownAndReleaseAllResources\`. |
|  | batch\_release\_callbacks\_ = |
|  | base::FeatureList::IsEnabled(features::kBatchResourceRelease); |
|  | returnScopedBatchResourcesReleaseImpl( |
|  | base::BindOnce(&ClientResourceProvider::BatchResourceRelease, |
|  | weak\_factory\_.GetWeakPtr())); |
|  | } |
|  |  |
|  | voidClientResourceProvider::HandleEviction(){ |
|  | // The eviction and visibility change messages are racy. The Renderer |
|  | // Main-thread can be slow enough that we are still considered visible when |
|  | // the eviction signal is received. We do not count the locked resources |
|  | // solely when evicted. Instead we await the visibility change, as the Main |
|  | // thread may be in the process of unlocking resources, and the visibility |
|  | // change itself will attempt to free more resources. |
|  | if(!evicted\_ \|\| visible\_){ |
|  | return; |
|  | } |
|  | int locked =0; |
|  | size\_t total\_mem =0u; |
|  | std::unordered\_map<TransferableResource::ResourceSource,size\_t> |
|  | mem\_per\_source; |
|  | std::vector<ResourceId> ids\_to\_unlock; |
|  | for(auto&\[id, imported\]: imported\_resources\_){ |
|  | if(!imported.marked\_for\_deletion){ |
|  | ++locked; |
|  | auto resource\_source = imported.resource.resource\_source; |
|  | size\_t resource\_mem = imported.resource.GetFormat().EstimatedSizeInBytes( |
|  | imported.resource.GetSize()); |
|  | total\_mem += resource\_mem; |
|  | mem\_per\_source\[resource\_source\]+= resource\_mem; |
|  |  |
|  | if(!base::FeatureList::IsEnabled(features::kEvictionUnlocksResources)\|\| |
|  | !imported.evicted\_callback){ |
|  | continue; |
|  | } |
|  | // We can't call imported.evicted\_callback here, nor can we save them and |
|  | // them in a for-loop after. This is because callbacks may trigger |
|  | // ClientResourceProvider::RemoveImportedResource(). |
|  | ids\_to\_unlock.push\_back(id); |
|  | } |
|  | } |
|  |  |
|  | for(constauto id : ids\_to\_unlock){ |
|  | auto imported = imported\_resources\_.find(id); |
|  | if(imported == imported\_resources\_.end()){ |
|  | continue; |
|  | } |
|  | std::move(imported->second.evicted\_callback).Run(); |
|  | } |
|  |  |
|  | // Only report when there are locked resources. Evictions where all resources |
|  | // can be released are not interesting |
|  | if(!locked){ |
|  | return; |
|  | } |
|  | size\_t total\_mem\_in\_kb = total\_mem /1024u; |
|  | CustomUmaHistogramMemoryKB("Memory.Renderer.EvictedLockedResources.Total", |
|  | total\_mem\_in\_kb); |
|  | for(auto&\[source, size\]: mem\_per\_source){ |
|  | if(size){ |
|  | ReportResourceSourceUsage(source, size); |
|  | } |
|  | } |
|  | } |
|  |  |
|  | voidClientResourceProvider::BatchMainReleaseCallbacks( |
|  | std::vector<base::OnceClosure> release\_callbacks){ |
|  | if(threaded\_release\_callbacks\_supported\_){ |
|  | main\_task\_runner\_->PostTask( |
|  | FROM\_HERE, |
|  | base::BindOnce( |
|  | \[\](std::vector<base::OnceClosure> release\_callbacks, |
|  | scoped\_refptr<base::SequencedTaskRunner> impl\_task\_runner, |
|  | base::OnceClosure completed\_callback){ |
|  | for(auto& cb : release\_callbacks){ |
|  | std::move(cb).Run(); |
|  | } |
|  | std::move(completed\_callback).Run(); |
|  | }, |
|  | std::move(release\_callbacks), impl\_task\_runner\_, |
|  | base::BindPostTask(impl\_task\_runner\_, resource\_flush\_callback\_))); |
|  | }else{ |
|  | for(auto& cb : release\_callbacks){ |
|  | std::move(cb).Run(); |
|  | } |
|  | } |
|  | } |
|  |  |
|  | voidClientResourceProvider::BatchResourceRelease(){ |
|  | batch\_release\_callbacks\_ =false; |
|  | if(!batch\_main\_release\_callbacks\_.empty()){ |
|  | BatchMainReleaseCallbacks(std::move(batch\_main\_release\_callbacks\_)); |
|  | } |
|  | batch\_main\_release\_callbacks\_.clear(); |
|  | } |
|  |  |
|  | voidClientResourceProvider::TakeOrRunResourceReleases( |
|  | bool batch, |
|  | ImportedResource& imported){ |
|  | if(batch){ |
|  | if(imported.impl\_release\_callback){ |
|  | std::move(imported.impl\_release\_callback) |
|  | .Run(imported.returned\_sync\_token, imported.returned\_lost); |
|  | } |
|  | if(imported.main\_thread\_release\_callback){ |
|  | batch\_main\_release\_callbacks\_.push\_back( |
|  | base::BindOnce(std::move(imported.main\_thread\_release\_callback), |
|  | imported.returned\_sync\_token, imported.returned\_lost)); |
|  | } |
|  | }else{ |
|  | imported.RunReleaseCallbacks(); |
|  | } |
|  | } |
|  |  |
|  | size\_tClientResourceProvider::num\_resources\_for\_testing()const{ |
|  | return imported\_resources\_.size(); |
|  | } |
|  |  |
|  | }// namespace viz |