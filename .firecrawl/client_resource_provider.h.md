[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [components](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components)/ [viz](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz)/ [client](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/client)/client\_resource\_provider.h

blob: 78adfdd9df12acd32dc5a78bbe2f05689d3df77a \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/client/client_resource_provider.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/components/viz/client/client_resource_provider.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2017 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef COMPONENTS\_VIZ\_CLIENT\_CLIENT\_RESOURCE\_PROVIDER\_H\_ |
|  | #define COMPONENTS\_VIZ\_CLIENT\_CLIENT\_RESOURCE\_PROVIDER\_H\_ |
|  |  |
|  | #include<memory> |
|  | #include<unordered\_map> |
|  | #include<vector> |
|  |  |
|  | #include"base/functional/callback.h" |
|  | #include"base/memory/weak\_ptr.h" |
|  | #include"base/task/sequenced\_task\_runner.h" |
|  | #include"base/threading/thread\_checker.h" |
|  | #include"components/viz/client/viz\_client\_export.h" |
|  | #include"components/viz/common/display/renderer\_settings.h" |
|  | #include"components/viz/common/resources/release\_callback.h" |
|  | #include"components/viz/common/resources/resource\_id.h" |
|  | #include"components/viz/common/resources/returned\_resource.h" |
|  | #include"components/viz/common/resources/transferable\_resource.h" |
|  | #include"third\_party/khronos/GLES2/gl2.h" |
|  |  |
|  | namespace gpu { |
|  | classSharedImageInterface; |
|  | }// namespace gpu |
|  |  |
|  | namespace viz { |
|  |  |
|  | // This class is used to give an integer name (ResourceId) to a gpu or software |
|  | // resource (shipped as a TransferableResource), in order to use that name in |
|  | // DrawQuads and give the resource to the viz display compositor. When the |
|  | // resource is removed from the ClientResourceProvider, the ReleaseCallback will |
|  | // be called once the resource is no longer in use by the display compositor. |
|  | // |
|  | // This class is not thread-safe and can only be called from the thread it was |
|  | // created on (in practice, the impl thread). |
|  | class VIZ\_CLIENT\_EXPORT ClientResourceProvider{ |
|  | public: |
|  | usingResourceFlushCallback=base::RepeatingCallback<void()>; |
|  |  |
|  | // Upon destruction this will call \`batch\_release\_callback\_\` in order to |
|  | // signal that all accumulated resource callbacks should be ran. |
|  | // |
|  | // See \`CreateScopedBatchResourcesRelease\` |
|  | class VIZ\_CLIENT\_EXPORT ScopedBatchResourcesRelease{ |
|  | public: |
|  | ScopedBatchResourcesRelease(constScopedBatchResourcesRelease& other)= |
|  | delete; |
|  | ScopedBatchResourcesRelease&operator=( |
|  | constScopedBatchResourcesRelease& other)=delete; |
|  | ScopedBatchResourcesRelease(ScopedBatchResourcesRelease&& other); |
|  | ScopedBatchResourcesRelease&operator=( |
|  | ScopedBatchResourcesRelease&& other)=default; |
|  | ~ScopedBatchResourcesRelease(); |
|  |  |
|  | protected: |
|  | explicitScopedBatchResourcesRelease( |
|  | base::OnceClosure batch\_release\_callback); |
|  |  |
|  | private: |
|  | base::OnceClosure batch\_release\_callback\_; |
|  | }; |
|  |  |
|  | ClientResourceProvider(); |
|  | ClientResourceProvider( |
|  | scoped\_refptr<base::SequencedTaskRunner> main\_task\_runner, |
|  | scoped\_refptr<base::SequencedTaskRunner> impl\_task\_runner, |
|  | ResourceFlushCallback resource\_flush\_callback); |
|  |  |
|  | ClientResourceProvider(constClientResourceProvider&)=delete; |
|  | ClientResourceProvider&operator=(constClientResourceProvider&)=delete; |
|  |  |
|  | ~ClientResourceProvider(); |
|  |  |
|  | // Prepares resources to be transfered to the parent, moving them to |
|  | // mailboxes and serializing meta-data into TransferableResources. |
|  | // Resources are not removed from the ResourceProvider, but are marked as |
|  | // "in use". |
|  | voidPrepareSendToParent( |
|  | const std::vector<ResourceId>& resource\_ids, |
|  | std::vector<TransferableResource>\* transferable\_resources, |
|  | gpu::SharedImageInterface\* shared\_image\_interface); |
|  |  |
|  | // Receives resources from the parent, moving them from mailboxes. ResourceIds |
|  | // passed are in the child namespace. |
|  | // NOTE: if the sync\_token is set on any TransferableResource, this will |
|  | // wait on it. |
|  | voidReceiveReturnsFromParent( |
|  | std::vector<ReturnedResource> transferable\_resources); |
|  |  |
|  | // Receives a resource from an external client that can be used in compositor |
|  | // frames, via the returned ResourceId. Can be provided with an optional |
|  | // \`evicted\_callback\`, which will be invoked once we are no longer visible and |
|  | // have been evicted. When \`evicted\_callback\` is called the client should |
|  | // invoke \`RemoveImportedResources\` to unlock the resource. Allowing the |
|  | // resource to be released when it is returned from the parent. When |
|  | // \`main\_thread\_release\_callback\` is provided, the callback will |
|  | // be invoked on \`main\_thread\_task\_runner\_\` when it has been returned. |
|  | ResourceIdImportResource(constTransferableResource& resource, |
|  | ReleaseCallback impl\_release\_callback, |
|  | ReleaseCallback main\_thread\_release\_callback ={}, |
|  | ResourceEvictedCallback evicted\_callback ={}); |
|  | // Removes an imported resource, which will call the ReleaseCallback given |
|  | // originally, once the resource is no longer in use by any compositor frame. |
|  | voidRemoveImportedResource(ResourceId resource\_id); |
|  |  |
|  | // Call this to indicate that the connection to the parent is lost and |
|  | // resources previously exported will not be able to be returned. If \|lose\| is |
|  | // true, the resources are also marked as lost, to indicate the state of each |
|  | // resource can not be known, and/or they can not be reused. |
|  | // |
|  | // When a resource is sent to the parent (via PrepareSendToParent) it is put |
|  | // into an exported state, preventing it from being released until the parent |
|  | // returns the resource. Calling this drops that exported state on all |
|  | // resources allowing immediate release of them if they are removed via |
|  | // RemoveImportedResource(). |
|  | voidReleaseAllExportedResources(bool lose); |
|  |  |
|  | // Immediately runs the ReleaseCallback for all resources that have been |
|  | // previously imported and removed, but not released yet. There should not be |
|  | // any imported resources yet when this is called, as they can be removed |
|  | // first via RemoveImportedResource(), and potentially avoid being lost. |
|  | voidShutdownAndReleaseAllResources(); |
|  |  |
|  | // Verify that the ResourceId is valid and is known to this class, for debug |
|  | // checks. |
|  | voidValidateResource(ResourceId id)const; |
|  |  |
|  | // Checks whether a resource is in use by a consumer. |
|  | boolInUseByConsumer(ResourceId id); |
|  |  |
|  | voidSetEvicted(bool evicted); |
|  | voidSetVisible(bool visible); |
|  |  |
|  | // Controls how \`RemoveImportedResource\` handled callbacks. While |
|  | // \`ScopedBatchResourcesRelease\` is alive, we will collect all callbacks of |
|  | // resources being removed. Upon leaving scope, we will perform a batch |
|  | // release of all releases. This includes a single thread-hop to the |
|  | // Main-thread for associated callbacks. |
|  | ScopedBatchResourcesReleaseCreateScopedBatchResourcesRelease(); |
|  |  |
|  | size\_t num\_resources\_for\_testing()const; |
|  |  |
|  | private: |
|  | structImportedResource; |
|  |  |
|  | // Validates the memory impact of resources that are locked once we are both |
|  | // evicted and no longer visible. This will also notify clients of eviction |
|  | // via any \`RemoveImportedResources\`. If resources have been already returned |
|  | // by the parent (the Display Compositor's FrameSink) this can lead to them |
|  | // being returned to the client (such as cc::LayerTreeHostImpl.) |
|  | voidHandleEviction(); |
|  |  |
|  | voidBatchMainReleaseCallbacks( |
|  | std::vector<base::OnceClosure> release\_callbacks); |
|  |  |
|  | // Runs all release callbacks accumulated in \`batch\_main\_release\_callbacks\_\`. |
|  | // Main thread callbacks will be posted to that thread in a single thread hop. |
|  | voidBatchResourceRelease(); |
|  | // If \`batch\` is true, then this will take the \`main\_thread\_release\_callback\` |
|  | // from \`imported\` to be batched later. Otherwise this runs them immediately. |
|  | // This will also run all \`impl\_thread\_release\_callback\` immediately. |
|  | voidTakeOrRunResourceReleases(bool batch,ImportedResource& imported); |
|  |  |
|  | THREAD\_CHECKER(thread\_checker\_); |
|  |  |
|  | std::unordered\_map<ResourceId,ImportedResource> imported\_resources\_; |
|  | // The ResourceIds in ClientResourceProvider start from 1 to avoid |
|  | // conflicts with id from DisplayResourceProvider. |
|  | ResourceIdGenerator id\_generator\_; |
|  |  |
|  | // Whether the Client has had its Surface Evicted. When \`true\` all |
|  | // \`imported\_resources\_\` are no longer required by the Parent. Though we need |
|  | // to wait until we are not \`visible\_\` as the Client may still use them. |
|  | bool evicted\_ =false; |
|  |  |
|  | // Whether the Client is visible. While ClientResourceProvider is not |
|  | // thread-safe, it is often used in a multi-threaded Renderer. While \`true\` |
|  | // all \`imported\_resources\_\` may still be used by the Client. So it is not |
|  | // safe to release them, even if we have been \`evicted\_\`. |
|  | bool visible\_ =false; |
|  |  |
|  | const scoped\_refptr<base::SequencedTaskRunner> main\_task\_runner\_; |
|  | const scoped\_refptr<base::SequencedTaskRunner> impl\_task\_runner\_; |
|  |  |
|  | ResourceFlushCallback resource\_flush\_callback\_; |
|  |  |
|  | // When true, we are able to use our TaskRunners to post all |
|  | // \`main\_thread\_release\_callback\` to the \`main\_task\_runner\_\`. Enabling us to |
|  | // have a single thread hop, rather than each callback performing it's own |
|  | // separate hop. |
|  | bool threaded\_release\_callbacks\_supported\_ =false; |
|  |  |
|  | // While \`true\` resources being released will have their callbacks stored in |
|  | // the vector below. To be released afterwards in \`BatchResourceRelease\`. |
|  | bool batch\_release\_callbacks\_ =false; |
|  | std::vector<base::OnceClosure> batch\_main\_release\_callbacks\_; |
|  |  |
|  | base::WeakPtrFactory<ClientResourceProvider> weak\_factory\_{this}; |
|  | }; |
|  |  |
|  | }// namespace viz |
|  |  |
|  | #endif// COMPONENTS\_VIZ\_CLIENT\_CLIENT\_RESOURCE\_PROVIDER\_H\_ |