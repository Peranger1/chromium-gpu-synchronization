[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [components](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components)/ [viz](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/service)/ [display](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/service/display)/display\_resource\_provider.h

blob: c08ba5ef61161638fe8ffb9a55a4df198b9df990 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/service/display/display_resource_provider.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/components/viz/service/display/display_resource_provider.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2017 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef COMPONENTS\_VIZ\_SERVICE\_DISPLAY\_DISPLAY\_RESOURCE\_PROVIDER\_H\_ |
|  | #define COMPONENTS\_VIZ\_SERVICE\_DISPLAY\_DISPLAY\_RESOURCE\_PROVIDER\_H\_ |
|  |  |
|  | #include<stddef.h> |
|  |  |
|  | #include<memory> |
|  | #include<unordered\_map> |
|  | #include<utility> |
|  | #include<vector> |
|  |  |
|  | #include"base/containers/flat\_map.h" |
|  | #include"base/memory/raw\_ptr\_exclusion.h" |
|  | #include"base/memory/stack\_allocated.h" |
|  | #include"base/memory/weak\_ptr.h" |
|  | #include"base/sequence\_checker.h" |
|  | #include"base/trace\_event/memory\_dump\_provider.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/resources/resource\_id.h" |
|  | #include"components/viz/common/resources/return\_callback.h" |
|  | #include"components/viz/common/resources/transferable\_resource.h" |
|  | #include"components/viz/common/surfaces/surface\_id.h" |
|  | #include"components/viz/service/display/external\_use\_client.h" |
|  | #include"components/viz/service/display/resource\_fence.h" |
|  | #include"components/viz/service/viz\_service\_export.h" |
|  | #include"gpu/command\_buffer/common/sync\_token.h" |
|  | #include"ui/gfx/geometry/rect\_f.h" |
|  | #include"ui/gfx/geometry/size.h" |
|  |  |
|  | namespace gfx { |
|  | classColorSpace; |
|  | }// namespace gfx |
|  |  |
|  | namespace viz { |
|  |  |
|  | classScopedAllowGpuAccessForDisplayResourceProvider; |
|  |  |
|  | // This class provides abstractions for receiving and using resources from other |
|  | // modules/threads/processes. It abstracts away GL textures vs GpuMemoryBuffers |
|  | // vs software bitmaps behind a single ResourceId so that code in common can |
|  | // hold onto ResourceIds, as long as the code using them knows the correct type. |
|  | // It accepts as input TransferableResources which it holds internally, tracks |
|  | // state on, and exposes as a ResourceId. |
|  | // |
|  | // The resource's underlying type is accessed through locks that help to |
|  | // scope and safeguard correct usage with DCHECKs. |
|  | // |
|  | // This class is not thread-safe and can only be called from the thread it was |
|  | // created on. |
|  | class VIZ\_SERVICE\_EXPORT DisplayResourceProvider |
|  | :publicbase::trace\_event::MemoryDumpProvider{ |
|  | public: |
|  | enumMode{ |
|  | kGpu, |
|  | kSoftware, |
|  | }; |
|  | ~DisplayResourceProvider()override; |
|  |  |
|  | DisplayResourceProvider(constDisplayResourceProvider&)=delete; |
|  | DisplayResourceProvider&operator=(constDisplayResourceProvider&)=delete; |
|  |  |
|  | boolIsSoftware()const{return mode\_ == kSoftware;} |
|  | size\_t num\_resources()const{return resources\_.size();} |
|  |  |
|  | // base::trace\_event::MemoryDumpProvider implementation. |
|  | boolOnMemoryDump(constbase::trace\_event::MemoryDumpArgs& args, |
|  | base::trace\_event::ProcessMemoryDump\* pmd)override; |
|  |  |
|  | base::WeakPtr<DisplayResourceProvider>GetWeakPtr(); |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | // Indicates if this resource is backed by an Android SurfaceView, and thus |
|  | // can be promoted to an overlay via legacy (SurfaceView/Dialog) overlay |
|  | // system. |
|  | boolIsBackedBySurfaceView(ResourceId id)const; |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | // Indicates if this resource wants to receive promotion hints. |
|  | boolDoesResourceWantPromotionHint(ResourceId id)const; |
|  | #endif |
|  |  |
|  | // Returns the size in pixels of the underlying gpu mailbox/software bitmap. |
|  | const gfx::SizeGetResourceBackedSize(ResourceId id)const; |
|  |  |
|  | boolIsResourceSoftwareBacked(ResourceId id)const; |
|  | // Return the SharedImageFormat of the underlying buffer that can be used for |
|  | // scanout. |
|  | SharedImageFormatGetSharedImageFormat(ResourceId id)const; |
|  | // Returns the color space of the resource. |
|  | gfx::ColorSpaceGetColorSpace(ResourceId id)const; |
|  | // Returns true if the resource needs a detiling pass before scanout. |
|  | boolGetNeedsDetiling(ResourceId id)const; |
|  |  |
|  | const gfx::HDRMetadata&GetHDRMetadata(ResourceId id)const; |
|  |  |
|  | GrSurfaceOriginGetOrigin(ResourceId id)const; |
|  | SkAlphaTypeGetAlphaType(ResourceId id)const; |
|  |  |
|  | // Indicates if this resource may be used for a hardware overlay plane. |
|  | boolIsOverlayCandidate(ResourceId id)const; |
|  | // Indicates if this resource uses low latency rendering. |
|  | boolIsLowLatencyRendering(ResourceId id)const; |
|  |  |
|  | SurfaceIdGetSurfaceId(ResourceId id)const; |
|  | intGetChildId(ResourceId id)const; |
|  |  |
|  | // Checks whether a resource is in use. |
|  | boolInUse(ResourceId id)const; |
|  |  |
|  | // Try removing the resources that are pending the \|resource\_fence\|. |
|  | voidOnResourceFencePassed(ResourceFence\* resource\_fence, |
|  | base::flat\_set<ResourceId> resources); |
|  |  |
|  | // The following lock classes are part of the DisplayResourceProvider API and |
|  | // are needed to read the resource contents. The user must ensure that they |
|  | // only use GL locks on GL resources, etc, and this is enforced by assertions. |
|  |  |
|  | protected: |
|  | // Forward declared for ScopedReadLockSharedImage below. |
|  | structChildResource; |
|  |  |
|  | public: |
|  | // Lock the resource to make sure the shared image is alive when accessing |
|  | // SharedImage Mailbox. |
|  | class VIZ\_SERVICE\_EXPORT ScopedReadLockSharedImage{ |
|  | public: |
|  | ScopedReadLockSharedImage(DisplayResourceProvider\* resource\_provider, |
|  | ResourceId resource\_id); |
|  | ~ScopedReadLockSharedImage(); |
|  |  |
|  | ScopedReadLockSharedImage(ScopedReadLockSharedImage&& other); |
|  | ScopedReadLockSharedImage&operator=(ScopedReadLockSharedImage&& other); |
|  |  |
|  | const gpu::Mailbox& mailbox()const{ |
|  | DCHECK(resource\_); |
|  | return resource\_->transferable.mailbox(); |
|  | } |
|  | const gpu::SyncToken& sync\_token()const{ |
|  | DCHECK(resource\_); |
|  | return resource\_->sync\_token(); |
|  | } |
|  |  |
|  | // Sets the given \|release\_fence\| onto this resource. |
|  | // This is propagated to ReturnedResource when the resource is freed. |
|  | voidSetReleaseFence(gfx::GpuFenceHandle release\_fence); |
|  |  |
|  | // Returns the synchronization type for the underlying resource. |
|  | TransferableResource::SynchronizationTypeSynchronizationType()const; |
|  |  |
|  | protected: |
|  | ChildResource\* resource(){return resource\_;} |
|  |  |
|  | private: |
|  | voidReset(); |
|  |  |
|  | // RAW\_PTR\_EXCLUSION: Performance reasons (based on analysis of MotionMark). |
|  | RAW\_PTR\_EXCLUSION DisplayResourceProvider\* resource\_provider\_ =nullptr; |
|  | ResourceId resource\_id\_ = kInvalidResourceId; |
|  | // RAW\_PTR\_EXCLUSION: Performance reasons (based on analysis of MotionMark). |
|  | RAW\_PTR\_EXCLUSION ChildResource\* resource\_ =nullptr; |
|  | }; |
|  |  |
|  | // All resources that are returned to children while an instance of this |
|  | // class exists will be stored and returned when the instance is destroyed. |
|  | class VIZ\_SERVICE\_EXPORT ScopedBatchReturnResources{ |
|  | STACK\_ALLOCATED(); |
|  |  |
|  | public: |
|  | explicitScopedBatchReturnResources( |
|  | DisplayResourceProvider\* resource\_provider, |
|  | bool allow\_access\_to\_gpu\_thread =false); |
|  | ~ScopedBatchReturnResources(); |
|  |  |
|  | private: |
|  | DisplayResourceProvider\*const resource\_provider\_ =nullptr; |
|  | constbool was\_access\_to\_gpu\_thread\_allowed\_; |
|  | }; |
|  |  |
|  | // Creates accounting for a child. Returns a child ID. surface\_id is used to |
|  | // associate resources to the surface they belong to. This is used for |
|  | // overlays on webview where overlays are updated outside of normal draw (i.e |
|  | // DrawAndSwap isn't called). |
|  | intCreateChild(ReturnCallback return\_callback,constSurfaceId& surface\_id); |
|  |  |
|  | // Destroys accounting for the child, deleting all accounted resources. |
|  | voidDestroyChild(int child); |
|  |  |
|  | // Gets the child->parent resource ID map. |
|  | const std::unordered\_map<ResourceId,ResourceId,ResourceIdHasher>& |
|  | GetChildToParentMap(int child)const; |
|  |  |
|  | // Receives resources from a child, moving them from mailboxes. ResourceIds |
|  | // passed are in the child namespace, and will be translated to the parent |
|  | // namespace, added to the child->parent map. |
|  | // This adds the resources to the working set in the ResourceProvider without |
|  | // declaring which resources are in use. Use DeclareUsedResourcesFromChild |
|  | // after calling this method to do that. All calls to ReceiveFromChild should |
|  | // be followed by a DeclareUsedResourcesFromChild. |
|  | // NOTE: if the sync\_token is set on any TransferableResource, this will |
|  | // wait on it. |
|  | voidReceiveFromChild( |
|  | int child, |
|  | const std::vector<TransferableResource>& transferable\_resources); |
|  |  |
|  | // Once a set of resources have been received, they may or may not be used. |
|  | // This declares what set of resources are currently in use from the child, |
|  | // releasing any other resources back to the child. |
|  | voidDeclareUsedResourcesFromChild(int child, |
|  | constResourceIdSet& resources\_from\_child); |
|  |  |
|  | // Returns the mailbox corresponding to a resource id. |
|  | gpu::MailboxGetMailbox(ResourceId resource\_id)const; |
|  |  |
|  | // Sets if the GPU thread is available (it always is for Chrome, but for |
|  | // WebView it happens only when Android calls us on RenderThread. |
|  | voidSetAllowAccessToGPUThread(bool allow); |
|  |  |
|  | protected: |
|  | friendclassScopedAllowGpuAccessForDisplayResourceProvider; |
|  |  |
|  | enumclassCanDeleteNowResult{ kYes, kYesButLoseResource, kNo }; |
|  |  |
|  | enumDeleteStyle{ |
|  | NORMAL, |
|  | FOR\_SHUTDOWN, |
|  | }; |
|  |  |
|  | structChild{ |
|  | Child(); |
|  | Child(Child&& other); |
|  | Child&operator=(Child&& other); |
|  | ~Child(); |
|  |  |
|  | int id; |
|  | std::unordered\_map<ResourceId,ResourceId,ResourceIdHasher> |
|  | child\_to\_parent\_map; |
|  | ReturnCallback return\_callback; |
|  | SurfaceId surface\_id; |
|  | bool marked\_for\_deletion =false; |
|  | }; |
|  |  |
|  | // The data structure used to track state of Gpu and Software-based |
|  | // resources and the service, for resources transferred |
|  | // between the two. This is an implementation detail of the resource tracking |
|  | // for client and service libraries and should not be used directly from |
|  | // external client code. |
|  | structChildResource{ |
|  | ChildResource(int child\_id,constTransferableResource& transferable); |
|  | ChildResource(ChildResource&& other); |
|  | ~ChildResource(); |
|  |  |
|  | bool is\_gpu\_resource\_type()const{return!transferable.GetIsSoftware();} |
|  | const gpu::SyncToken& sync\_token()const{return sync\_token\_;} |
|  |  |
|  | boolInUse()const{ |
|  | return lock\_for\_read\_count >0\|\| locked\_for\_external\_use \|\| |
|  | lock\_for\_overlay\_count >0; |
|  | } |
|  |  |
|  | voidUpdateSyncToken(const gpu::SyncToken& sync\_token); |
|  |  |
|  | // This is the id of the client the resource comes from. |
|  | constint child\_id; |
|  | // Data received from the client that describes the resource fully. |
|  | constTransferableResource transferable; |
|  |  |
|  | // The number of times the resource has been received from a client. It must |
|  | // have this many number of references returned back to the client in order |
|  | // for it to know it is no longer in use in the service. This is used to |
|  | // avoid races where a resource is in flight to the service while also being |
|  | // returned to the client. It starts with an initial count of 1, for the |
|  | // first time the resource is received. |
|  | int imported\_count =1; |
|  |  |
|  | // The number of active users of a resource in the display compositor. While |
|  | // a resource is in use, it will not be returned back to the client even if |
|  | // the ResourceId is deleted. |
|  | int lock\_for\_read\_count =0; |
|  | // When true, the resource is currently being used externally. This is a |
|  | // parallel counter to \|lock\_for\_read\_count\| which can only go to 1. |
|  | bool locked\_for\_external\_use =false; |
|  | // The number of active users using this resource as overlay content. |
|  | int lock\_for\_overlay\_count =0; |
|  |  |
|  | // When the resource should be deleted until it is actually reaped. |
|  | bool marked\_for\_deletion =false; |
|  |  |
|  | // Indicate whether the shared\_image has been locked at lease once. |
|  | bool shared\_image\_representation\_created\_and\_set =false; |
|  |  |
|  | // A fence used for returning resources after the display compositor has |
|  | // completed accessing the resources it received from a client. This can |
|  | // either be a read lock or a release fence. If the \|transferable\| has |
|  | // synchronization type set as kGpuCommandsCompleted, the resource can be |
|  | // returned after ResourceFence::HasPassed is true. If the \|transferable\| |
|  | // has the synchronization type set as kReleaseFence, the resource can be |
|  | // returned after the fence has a release fence set. |
|  | scoped\_refptr<ResourceFence> resource\_fence; |
|  |  |
|  | // SkiaRenderer specific details about this resource. Added to ChildResource |
|  | // to avoid map lookups further down the pipeline. |
|  | std::unique\_ptr<ExternalUseClient::ImageContext> image\_context; |
|  |  |
|  | // A release fence to propagate to ReturnedResource so clients may |
|  | // use it. |
|  | gfx::GpuFenceHandle release\_fence; |
|  |  |
|  | private: |
|  | // A SyncToken associated with a texture-backed or GpuMemoryBuffer-backed |
|  | // resource. It is given from a child to the service, and waited on in order |
|  | // to use the resource. |
|  | gpu::SyncToken sync\_token\_; |
|  | }; |
|  |  |
|  | usingChildMap= std::unordered\_map<int,Child>; |
|  | usingResourceMap= |
|  | std::unordered\_map<ResourceId,ChildResource,ResourceIdHasher>; |
|  |  |
|  | explicitDisplayResourceProvider(Mode mode); |
|  |  |
|  | constChildResource\*GetResource(ResourceId id)const; |
|  | ChildResource\*GetResource(ResourceId id); |
|  |  |
|  | // TODO(ericrk): TryGetResource is part of a temporary workaround for cases |
|  | // where resources which should be available are missing. This version may |
|  | // return nullptr if a resource is not found. https://crbug.com/811858 |
|  | constChildResource\*TryGetResource(ResourceId id)const; |
|  | ChildResource\*TryGetResource(ResourceId id); |
|  |  |
|  | voidTryReleaseResource(ResourceId id,ChildResource\* resource); |
|  | boolResourceFenceHasPassed(constChildResource\* resource)const; |
|  |  |
|  | voidDeleteAndReturnUnusedResourcesToChild( |
|  | ChildMap::iterator child\_it, |
|  | DeleteStyle style, |
|  | const std::vector<ResourceId>& unused); |
|  | virtual std::vector<ReturnedResourceViz> |
|  | DeleteAndReturnUnusedResourcesToChildImpl( |
|  | Child& child\_info, |
|  | DeleteStyle style, |
|  | const std::vector<ResourceId>& unused)=0; |
|  | CanDeleteNowResultCanDeleteNow(constChild& child\_info, |
|  | constChildResource& resource, |
|  | DeleteStyle style)const; |
|  |  |
|  | // Destroys DisplayResourceProvider, must be called before destructor because |
|  | // it might call virtual functions from inside. |
|  | voidDestroy(); |
|  | voidDestroyChildInternal(ChildMap::iterator it,DeleteStyle style); |
|  |  |
|  | voidSetBatchReturnResources(bool aggregate); |
|  | voidTryFlushBatchedResources(); |
|  |  |
|  | SEQUENCE\_CHECKER(sequence\_checker\_); |
|  | constMode mode\_; |
|  |  |
|  | ResourceMap resources\_; |
|  | ChildMap children\_; |
|  |  |
|  | base::flat\_map<int, std::vector<ResourceId>> batched\_returning\_resources\_; |
|  | // Keep track of whether deleted resources should be batched up or returned |
|  | // immediately. |
|  | int batch\_return\_resources\_lock\_count\_ =0; |
|  | // The ResourceIds in DisplayResourceProvider start from 2 to avoid |
|  | // conflicts with id from ClientResourceProvider. |
|  | ResourceIdGenerator resource\_id\_generator\_{2u}; |
|  | // Used as child id when creating a child. |
|  | int next\_child\_ =1; |
|  | // A process-unique ID used for disambiguating memory dumps from different |
|  | // resource providers. |
|  | int tracing\_id\_; |
|  |  |
|  | // Indicates that gpu thread is available and calls like |
|  | // ReleaseImageContexts() are expected to finish in finite time. It's always |
|  | // true for Chrome, but on WebView we need to have access to RenderThread. |
|  | bool can\_access\_gpu\_thread\_ =true; |
|  |  |
|  | // OnResourceFencePassed() may be called by resource\_fence that lives past |
|  | // destruction of this class. |
|  | base::WeakPtrFactory<DisplayResourceProvider> weak\_factory\_{this}; |
|  | }; |
|  |  |
|  | }// namespace viz |
|  |  |
|  | #endif// COMPONENTS\_VIZ\_SERVICE\_DISPLAY\_DISPLAY\_RESOURCE\_PROVIDER\_H\_ |