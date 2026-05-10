[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [components](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components)/ [viz](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz)/ [common](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/common)/ [resources](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/common/resources)/transferable\_resource.h

blob: 3d96b174c38d301579ea91c46650244e8f8adcdf \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/components/viz/common/resources/transferable_resource.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/components/viz/common/resources/transferable_resource.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2012 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef COMPONENTS\_VIZ\_COMMON\_RESOURCES\_TRANSFERABLE\_RESOURCE\_H\_ |
|  | #define COMPONENTS\_VIZ\_COMMON\_RESOURCES\_TRANSFERABLE\_RESOURCE\_H\_ |
|  |  |
|  | #include<stdint.h> |
|  |  |
|  | #include<optional> |
|  | #include<utility> |
|  | #include<vector> |
|  |  |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/resources/resource\_id.h" |
|  | #include"components/viz/common/resources/shared\_image\_format.h" |
|  | #include"components/viz/common/viz\_common\_export.h" |
|  | #include"gpu/command\_buffer/client/client\_shared\_image.h" |
|  | #include"third\_party/skia/include/core/SkAlphaType.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/GrTypes.h" |
|  | #include"ui/gfx/buffer\_types.h" |
|  | #include"ui/gfx/color\_space.h" |
|  | #include"ui/gfx/geometry/size.h" |
|  | #include"ui/gfx/hdr\_metadata.h" |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | #include"gpu/vulkan/vulkan\_ycbcr\_info.h" |
|  | #endif |
|  |  |
|  | namespacebase::trace\_event { |
|  | classTracedValue; |
|  | }// namespace base::trace\_event |
|  |  |
|  | namespace gpu { |
|  | classClientSharedImage; |
|  | } |
|  |  |
|  | namespace viz { |
|  |  |
|  | structReturnedResource; |
|  | structReturnedResourceViz; |
|  |  |
|  | struct VIZ\_COMMON\_EXPORT TransferableResource{ |
|  | struct VIZ\_COMMON\_EXPORT MetadataOverride{ |
|  | std::optional<bool> is\_overlay\_candidate; |
|  | std::optional<gfx::ColorSpace> color\_space; |
|  | std::optional<GrSurfaceOrigin> origin; |
|  | std::optional<SkAlphaType> alpha\_type; |
|  | }; |
|  |  |
|  | enumclassSynchronizationType:uint8\_t{ |
|  | // Commands issued (SyncToken) - a resource can be reused as soon as display |
|  | // compositor issues the latest command on it and SyncToken will be signaled |
|  | // when this happens. |
|  | kSyncToken =0, |
|  | // Commands completed (aka read lock fence) - If a gpu resource is backed by |
|  | // a GpuMemoryBuffer, then it will be accessed out-of-band, and a gpu fence |
|  | // needs to be waited on before the resource is returned and reused. In |
|  | // other words, the resource will be returned only when gpu commands are |
|  | // completed. |
|  | kGpuCommandsCompleted, |
|  | // Commands submitted (release fence) - a resource will be returned after |
|  | // gpu service submitted commands to the gpu and provide the fence. |
|  | kReleaseFence, |
|  | }; |
|  |  |
|  | // Differentiates between the various sources that create a resource. They |
|  | // have different lifetime expectations, and we want to be able to determine |
|  | // which remain after we Evict a Surface. |
|  | // |
|  | // These values are persistent to logs. Entries should not be renumbered and |
|  | // numeric values should never be reused. |
|  | enumclassResourceSource:uint8\_t{ |
|  | kUnknown =0, |
|  | kAR =1, |
|  | kCanvas =2, |
|  | kDrawingBuffer =3, |
|  | kExoBuffer =4, |
|  | kHeadsUpDisplay =5, |
|  | kImageLayerBridge =6, |
|  | kPPBGraphics3D =7, |
|  | kPepperGraphics2D =8, |
|  | kViewTransition =9, |
|  | kStaleContent =10, |
|  | kTest =11, |
|  | kTileRasterTask =12, |
|  | kUI =13, |
|  | kVideo =14, |
|  | kWebGPUSwapBuffer =15, |
|  | }; |
|  |  |
|  | // Creates transferable resource from the ClientSharedImage. \`override\` allows |
|  | // to temporary override SharedImage metadata to facilitate current |
|  | // discrepancies until they are fixed. Do not pass it in the new code. |
|  | staticTransferableResourceMake( |
|  | const scoped\_refptr<gpu::ClientSharedImage>& shared\_image, |
|  | ResourceSource source, |
|  | const gpu::SyncToken& sync\_token, |
|  | constMetadataOverride&override={}); |
|  |  |
|  | static std::vector<ReturnedResource>ReturnResources( |
|  | const std::vector<TransferableResource>& input); |
|  |  |
|  | static std::vector<ReturnedResourceViz>ReturnResourcesViz( |
|  | const std::vector<TransferableResource>& input); |
|  |  |
|  | TransferableResource(); |
|  | ~TransferableResource(); |
|  |  |
|  | TransferableResource(constTransferableResource& other); |
|  | TransferableResource&operator=(constTransferableResource& other); |
|  |  |
|  | ReturnedResourceToReturnedResource()const; |
|  | ReturnedResourceVizToReturnedResourceViz()const; |
|  |  |
|  | bool is\_empty()const{return shared\_image\_ ==nullptr;} |
|  |  |
|  | void set\_sync\_token(const gpu::SyncToken& sync\_token){ |
|  | sync\_token\_ = sync\_token; |
|  | } |
|  |  |
|  | // For usage only in Mojo serialization/deserialization. |
|  | void set\_shared\_image(scoped\_refptr<gpu::ClientSharedImage> shared\_image){ |
|  | shared\_image\_ = std::move(shared\_image); |
|  | } |
|  | void set\_metadata\_override(constMetadataOverride& metadata\_override){ |
|  | metadata\_override\_ = metadata\_override; |
|  | } |
|  |  |
|  | // Returns the Mailbox that this instance is storing. Valid to call only if |
|  | // this instance has been created via MakeSoftwareSharedImage() or MakeGpu(). |
|  | const gpu::Mailbox& mailbox()const{return shared\_image\_->mailbox();} |
|  | const gpu::SyncToken& sync\_token()const{return sync\_token\_;} |
|  | gpu::SyncToken& mutable\_sync\_token(){return sync\_token\_;} |
|  |  |
|  | // When the shared memory buffer is backed by a GPU texture, texture\_target() |
|  | // returns that texture's type. |
|  | // See here for OpenGL texture types: |
|  | // https://www.opengl.org/wiki/Texture#Texture\_Objects |
|  | uint32\_t texture\_target()const{return shared\_image\_->GetTextureTarget();} |
|  |  |
|  | // For usage only in Mojo serialization/deserialization. |
|  | scoped\_refptr<gpu::ClientSharedImage> shared\_image()const{ |
|  | return shared\_image\_; |
|  | } |
|  | constMetadataOverride& metadata\_override()const{ |
|  | return metadata\_override\_; |
|  | } |
|  |  |
|  | // Indicates if the resource is gpu or software backed. |
|  | boolGetIsSoftware()const{ |
|  | return shared\_image\_ ? shared\_image\_->is\_software():false; |
|  | } |
|  |  |
|  | // The format of the pixels in the gpu mailbox/software bitmap. This should |
|  | // almost always be RGBA\_8888 for resources generated by compositor clients, |
|  | // and must be RGBA\_8888 always for software resources. |
|  | SharedImageFormatGetFormat()const{ |
|  | return shared\_image\_ ? shared\_image\_->format() |
|  | :SinglePlaneFormat::kRGBA\_8888; |
|  | } |
|  |  |
|  | // The number of pixels in the gpu mailbox/software bitmap. |
|  | const gfx::SizeGetSize()const{ |
|  | return shared\_image\_ ? shared\_image\_->size(): gfx::Size(); |
|  | } |
|  |  |
|  | // A gpu resource may be possible to use directly in an overlay if this is |
|  | // true. |
|  | boolGetIsOverlayCandidate()const{ |
|  | return metadata\_override\_.is\_overlay\_candidate.value\_or( |
|  | shared\_image\_ |
|  | ? shared\_image\_->usage().Has(gpu::SHARED\_IMAGE\_USAGE\_SCANOUT) |
|  | :false); |
|  | } |
|  |  |
|  | // The color space that is used for pixel path operations (e.g, TexImage, |
|  | // CopyTexImage, DrawPixels) and when displaying as an overlay. |
|  | // |
|  | // TODO(b/220336463): On ChromeOS, the color space for hardware decoded video |
|  | // frames is currently specified at the time of creating the SharedImage. |
|  | // Therefore, for the purposes of that use case and compositing, the |
|  | // color space here is ignored. We should consider using it. |
|  | // |
|  | // TODO(b/233667677): For ChromeOS NV12 hardware overlays, this color space is |
|  | // only used for deciding if an NV12 resource should be promoted to a hardware |
|  | // overlay. Instead, we should plumb this information to DRM/KMS so that if |
|  | // the resource does get promoted to overlay, the display controller knows how |
|  | // to perform the YUV-to-RGB conversion. |
|  | gfx::ColorSpaceGetColorSpace()const{ |
|  | return metadata\_override\_.color\_space.value\_or( |
|  | shared\_image\_ ? shared\_image\_->color\_space(): gfx::ColorSpace()); |
|  | } |
|  |  |
|  | // Origin of the underlying resource. |
|  | GrSurfaceOriginGetOrigin()const{ |
|  | return metadata\_override\_.origin.value\_or( |
|  | shared\_image\_ ? shared\_image\_->surface\_origin() |
|  | : kTopLeft\_GrSurfaceOrigin); |
|  | } |
|  |  |
|  | SkAlphaTypeGetAlphaType()const{ |
|  | return metadata\_override\_.alpha\_type.value\_or( |
|  | shared\_image\_ ? shared\_image\_->alpha\_type(): kPremul\_SkAlphaType); |
|  | } |
|  |  |
|  | booloperator==(constTransferableResource& o)const{ |
|  | return id == o.id &&GetIsSoftware()== o.GetIsSoftware()&& |
|  | GetSize()== o.GetSize()&&GetFormat()== o.GetFormat()&& |
|  | mailbox()== o.mailbox()&& sync\_token\_ == o.sync\_token\_ && |
|  | texture\_target()== o.texture\_target()&& |
|  | GetColorSpace()== o.GetColorSpace()&& |
|  | hdr\_metadata == o.hdr\_metadata && |
|  | GetIsOverlayCandidate()== o.GetIsOverlayCandidate()&& |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | is\_backed\_by\_surface\_view == o.is\_backed\_by\_surface\_view && |
|  | wants\_promotion\_hint == o.wants\_promotion\_hint && |
|  | #elif BUILDFLAG(IS\_WIN) |
|  | wants\_promotion\_hint == o.wants\_promotion\_hint && |
|  | #endif |
|  | synchronization\_type == o.synchronization\_type && |
|  | resource\_source == o.resource\_source; |
|  | } |
|  |  |
|  | voidAsValueInto(base::trace\_event::TracedValue\* value)const; |
|  |  |
|  | // TODO(danakj): Some of these fields are only GL, some are only Software, |
|  | // some are both but used for different purposes (like the mailbox name). |
|  | // It would be nice to group things together and make it more clear when |
|  | // they will be used or not, and provide easier access to fields such as the |
|  | // mailbox that also show the intent for software for GL. |
|  | // An \|id\| field that can be unique to this resource. For resources |
|  | // generated by compositor clients, this \|id\| may be used for their |
|  | // own book-keeping but need not be set at all. |
|  | ResourceId id = kInvalidResourceId; |
|  |  |
|  | gfx::HDRMetadata hdr\_metadata; |
|  |  |
|  | // Indicates if the resource uses low latency rendering. |
|  | bool is\_low\_latency\_rendering =false; |
|  |  |
|  | // This defines when the display compositor returns resources. Clients may use |
|  | // different synchronization types based on their needs. |
|  | SynchronizationType synchronization\_type =SynchronizationType::kSyncToken; |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) |
|  | // YCbCr info for resources backed by YCbCr Vulkan images. |
|  | std::optional<gpu::VulkanYCbCrInfo> ycbcr\_info; |
|  |  |
|  | // Indicates whether this resource may be overlaid on Android via legacy |
|  | // overlay flow, since it's backed by a SurfaceView. It's good to find this |
|  | // out in advance, since one has no fallback path for displaying a |
|  | // SurfaceView except via promoting it to an overlay. |
|  | bool is\_backed\_by\_surface\_view =false; |
|  | #endif |
|  |  |
|  | #if BUILDFLAG(IS\_ANDROID) \|\| BUILDFLAG(IS\_WIN) |
|  | // Indicates that this resource would like a promotion hint. |
|  | bool wants\_promotion\_hint =false; |
|  | #endif |
|  |  |
|  | // If true, we need to run a detiling image processor on the quad before we |
|  | // can scan it out. |
|  | bool needs\_detiling =false; |
|  |  |
|  | // The source that originally allocated this resource. For determining which |
|  | // sources are maintaining lifetime after surface eviction. |
|  | ResourceSource resource\_source =ResourceSource::kUnknown; |
|  |  |
|  | private: |
|  | scoped\_refptr<gpu::ClientSharedImage> shared\_image\_; |
|  |  |
|  | // The SyncToken associated with the above buffer. Allows the receiver to wait |
|  | // until the producer has finished using the texture before it begins using |
|  | // the texture. |
|  | gpu::SyncToken sync\_token\_; |
|  |  |
|  | MetadataOverride metadata\_override\_; |
|  | }; |
|  |  |
|  | }// namespace viz |
|  |  |
|  | #endif// COMPONENTS\_VIZ\_COMMON\_RESOURCES\_TRANSFERABLE\_RESOURCE\_H\_ |