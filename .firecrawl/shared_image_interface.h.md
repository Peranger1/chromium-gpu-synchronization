[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [gpu](https://chromium.googlesource.com/chromium/src/gpu/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer)/ [client](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer/client)/shared\_image\_interface.h

blob: 049bcc1fa529d0e89b7ed8dbaea3a5c08f068766 \[ [file](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer/client/shared_image_interface.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/gpu/branch/refs/heads/main/file/command_buffer/client/shared_image_interface.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_CLIENT\_SHARED\_IMAGE\_INTERFACE\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_CLIENT\_SHARED\_IMAGE\_INTERFACE\_H\_ |
|  |  |
|  | #include<cstdint> |
|  | #include<optional> |
|  |  |
|  | #include"base/compiler\_specific.h" |
|  | #include"base/containers/span.h" |
|  | #include"base/memory/raw\_ptr.h" |
|  | #include"base/memory/ref\_counted.h" |
|  | #include"base/memory/scoped\_refptr.h" |
|  | #include"build/build\_config.h" |
|  | #include"components/viz/common/resources/shared\_image\_format.h" |
|  | #include"gpu/command\_buffer/client/client\_shared\_image.h" |
|  | #include"gpu/command\_buffer/client/gpu\_command\_buffer\_client\_export.h" |
|  | #include"gpu/command\_buffer/common/mailbox.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_info.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_pool\_id.h" |
|  | #include"gpu/command\_buffer/common/shared\_image\_usage.h" |
|  | #include"gpu/command\_buffer/common/sync\_token.h" |
|  | #include"gpu/ipc/common/shared\_image\_pool\_client\_interface.mojom.h" |
|  | #include"gpu/ipc/common/surface\_handle.h" |
|  | #include"mojo/public/cpp/bindings/pending\_remote.h" |
|  | #include"third\_party/skia/include/core/SkImageInfo.h" |
|  | #include"third\_party/skia/include/gpu/ganesh/GrTypes.h" |
|  | #include"ui/gfx/buffer\_types.h" |
|  | #include"ui/gfx/color\_space.h" |
|  | #include"ui/gfx/gpu\_memory\_buffer\_handle.h" |
|  | #include"ui/gfx/native\_pixmap.h" |
|  | #include"ui/gfx/native\_pixmap\_handle.h" |
|  |  |
|  | #if BUILDFLAG(IS\_FUCHSIA) |
|  | #include<lib/zx/channel.h> |
|  | #include<lib/zx/eventpair.h> |
|  | #endif// BUILDFLAG(IS\_FUCHSIA) |
|  |  |
|  | namespace gfx { |
|  | classGpuFence; |
|  | classSize; |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | class D3DSharedFence; |
|  | #endif |
|  | }// namespace gfx |
|  |  |
|  | namespace media { |
|  | classMockSharedImageInterface; |
|  | } |
|  |  |
|  | namespace gpu { |
|  | classArcSharedImageInterface; |
|  | classClientSharedImageInterface; |
|  | structExportedSharedImage; |
|  | classGpuChannelLostObserver; |
|  | structSharedImageCapabilities; |
|  | classSharedImageInterfaceHolder; |
|  | classSharedImageInterfaceInProcessBase; |
|  | classTestSharedImageInterface; |
|  |  |
|  | // An interface to create shared images and swap chains that can be imported |
|  | // into other APIs. This interface is thread-safe and (essentially) stateless. |
|  | // It is asynchronous in the same sense as GLES2Interface or RasterInterface in |
|  | // that commands are executed asynchronously on the service side, but can be |
|  | // synchronized using SyncTokens. See //docs/design/gpu\_synchronization.md. |
|  | class GPU\_COMMAND\_BUFFER\_CLIENT\_EXPORT SharedImageInterface |
|  | :publicbase::RefCountedThreadSafe<SharedImageInterface>{ |
|  | public: |
|  | // Creates a shared image of requested \|format\|, \|size\| and \|color\_space\|. |
|  | // \|usage\| is a combination of \|SharedImageUsage\| bits that describes which |
|  | // API(s) the image will be used with. |
|  | // Returns a non-null scoped\_refptr to ClientSharedImage. The |
|  | // ClientSharedImage struct contains a mailbox that can be imported into said |
|  | // APIs using their corresponding shared image functions (e.g. |
|  | // GLES2Interface::CreateAndTexStorage2DSharedImageCHROMIUM or |
|  | // RasterInterface::CopySharedImage). |
|  | // The \|SharedImageInterface\| keeps ownership of the image until |
|  | // \|DestroySharedImage\| is called or the interface itself is destroyed (e.g. |
|  | // the GPU channel is lost). |
|  | // \|debug\_label\| is retained for heap dumps and passed to graphics APIs for |
|  | // tracing tools. Pick a name that is unique to the allocation site. |
|  | virtual scoped\_refptr<ClientSharedImage>CreateSharedImage( |
|  | constSharedImageInfo& si\_info, |
|  | gpu::SurfaceHandle surface\_handle, |
|  | std::optional<SharedImagePoolId> pool\_id /\*=std::nullopt\*/)=0; |
|  |  |
|  | scoped\_refptr<ClientSharedImage>CreateSharedImage( |
|  | constSharedImageInfo& si\_info, |
|  | gpu::SurfaceHandle surface\_handle){ |
|  | returnCreateSharedImage(si\_info, surface\_handle, std::nullopt); |
|  | } |
|  |  |
|  | // Same behavior as the above, except that this version takes \|pixel\_data\| |
|  | // which is used to populate the SharedImage. \|pixel\_data\| should have the |
|  | // same format which would be passed to glTexImage2D to populate a similarly |
|  | // specified texture. |
|  | // May return null if \|pixel\_data\| is too big for IPC. |
|  | // TODO(crbug.com/40268891): Have the caller specify a row span for |
|  | // \|pixel\_data\| explicitly. Some backings have different row alignment |
|  | // requirements which the caller has to match exactly or it won't work. |
|  | virtual scoped\_refptr<ClientSharedImage>CreateSharedImage( |
|  | constSharedImageInfo& si\_info, |
|  | base::span<constuint8\_t> pixel\_data)=0; |
|  |  |
|  | // Same behavior as above methods, except that this version is specifically |
|  | // used by clients which intend to create a shared image back by either a |
|  | // native buffer (if supported) or shared memory which are CPU mappable. |
|  | // We are currently passing BufferUsage to this method for simplicity since |
|  | // as of now we dont have a clear way to map BufferUsage to SharedImageUsage. |
|  | // May return null if GPU memory buffer creation fails. |
|  | // TODO(crbug.com/40276844): Merge this method to above existing methods once |
|  | // we figure out mapping between BufferUsage and SharedImageUsage and |
|  | // eliminate all usages of BufferUsage. |
|  | virtual scoped\_refptr<ClientSharedImage>CreateSharedImage( |
|  | constSharedImageInfo& si\_info, |
|  | gpu::SurfaceHandle surface\_handle, |
|  | gfx::BufferUsage buffer\_usage, |
|  | std::optional<SharedImagePoolId> pool\_id /\*=std::nullopt\*/); |
|  |  |
|  | scoped\_refptr<ClientSharedImage>CreateSharedImage( |
|  | constSharedImageInfo& si\_info, |
|  | gpu::SurfaceHandle surface\_handle, |
|  | gfx::BufferUsage buffer\_usage){ |
|  | returnCreateSharedImage(si\_info, surface\_handle, buffer\_usage, |
|  | std::nullopt); |
|  | } |
|  |  |
|  | // Creates a shared image out an existing buffer. The buffer described by |
|  | // \`buffer\_handle\` must hold all planes based on \`format\` and \`size\`. This |
|  | // version is specifically used by clients that need access to the buffer on |
|  | // the client side. It ensures that |
|  | // ClientSharedImage::CloneGpuMemoryBufferHandle() can be invoked on the |
|  | // returned ClientSharedImage. |
|  | // NOTE: We are currently passing BufferUsage to this method for simplicity |
|  | // since as of now we dont have a clear way to map BufferUsage to |
|  | // SharedImageUsage. |
|  | // TODO(crbug.com/40276844): Merge this method to above existing methods once |
|  | // we figure out mapping between BufferUsage and SharedImageUsage and |
|  | // eliminate all usages of BufferUsage. |
|  | virtual scoped\_refptr<ClientSharedImage>CreateSharedImage( |
|  | constSharedImageInfo& si\_info, |
|  | gpu::SurfaceHandle surface\_handle, |
|  | gfx::BufferUsage buffer\_usage, |
|  | gfx::GpuMemoryBufferHandle buffer\_handle)=0; |
|  |  |
|  | // Creates a shared image out an existing buffer. The buffer described by |
|  | // \`buffer\_handle\` must hold all planes based \`format\` and \`size. \`usage\` is a |
|  | // combination of \|SharedImageUsage\| bits that describes which API(s) the |
|  | // image will be used with. |
|  | // |
|  | // SharedImageInterface keeps ownership of the image until |
|  | // \`DestroySharedImage()\` is called or the interface itself is destroyed (e.g. |
|  | // the GPU channel is lost). |
|  | virtual scoped\_refptr<ClientSharedImage>CreateSharedImage( |
|  | constSharedImageInfo& si\_info, |
|  | gfx::GpuMemoryBufferHandle buffer\_handle)=0; |
|  |  |
|  | // Creates a shared image for an existing MLTensor. |
|  | // Tensors store numeric values in multiple dimensions. |
|  | // \|size\| is calculated from the tensor's shape: the product of all dimensions |
|  | // except the last determines the height, and the last dimension becomes the |
|  | // width. \|usage\| must include gpu::SHARED\_IMAGE\_USAGE\_WEBNN\_SHARED\_TENSOR. |
|  | // \|format\| should be valid and correspond to the equivalent dataType. |
|  | virtual scoped\_refptr<ClientSharedImage>CreateSharedImageForMLTensor( |
|  | std::string debug\_label, |
|  | viz::SharedImageFormat format, |
|  | const gfx::Size& size, |
|  | gpu::SharedImageUsageSet usage)=0; |
|  |  |
|  | // Creates a shared image with the usage of |
|  | // gpu::SHARED\_IMAGE\_USAGE\_CPU\_WRITE\_ONLY only. A shared memory buffer is |
|  | // created internally and a shared image is created out of this buffer. This |
|  | // method is used by the software compositor only. |
|  | virtual scoped\_refptr<ClientSharedImage> |
|  | CreateSharedImageForSoftwareCompositor(constSharedImageInfo& si\_info)=0; |
|  |  |
|  | // Updates a shared image after its GpuMemoryBuffer (if any) was modified on |
|  | // the CPU or through external devices, after \|sync\_token\| has been released. |
|  | virtualvoidUpdateSharedImage(constSyncToken& sync\_token, |
|  | constMailbox& mailbox)=0; |
|  |  |
|  | // Updates a shared image after its GpuMemoryBuffer (if any) was modified on |
|  | // the CPU or through external devices, after \|sync\_token\| has been released. |
|  | // If \|acquire\_fence\| is not null, the fence is inserted in the GPU command |
|  | // stream and a server side wait is issued before any GPU command referring |
|  | // to this shared imaged is executed on the GPU. |
|  | virtualvoidUpdateSharedImage(constSyncToken& sync\_token, |
|  | std::unique\_ptr<gfx::GpuFence> acquire\_fence, |
|  | constMailbox& mailbox)=0; |
|  |  |
|  | // Update the GpuMemoryBuffer associated with the shared image \|mailbox\| after |
|  | // \|sync\_token\| is released. This needed when the GpuMemoryBuffer is backed by |
|  | // shared memory on platforms like Windows where the renderer cannot create |
|  | // native GMBs. |
|  | virtualvoidCopyToGpuMemoryBuffer(constSyncToken& sync\_token, |
|  | constMailbox& mailbox); |
|  |  |
|  | // Update the GpuMemoryBuffer associated with the shared image \|mailbox\| after |
|  | // \|sync\_token\| is released. The \|callback\| is run denoting if the copy was |
|  | // successful and the GpuMemoryBuffer is ready to be mapped by the client. |
|  | // This is needed when the GpuMemoryBuffer is backed by shared memory on |
|  | // platforms like Windows where the renderer cannot create native GMBs. |
|  | virtualvoidCopyToGpuMemoryBufferAsync( |
|  | constSyncToken& sync\_token, |
|  | constMailbox& mailbox, |
|  | base::OnceCallback<void(bool)> callback); |
|  |  |
|  | // On windows, native GMB can not be mapped in any process other than the GPU |
|  | // process. So during GpuMemoryBuffer::Map() operation, an IPC to GPU process |
|  | // is done to copy the content of \|buffer\_handle\| into a shared memory |
|  | // \|memory\_region\| via below methods. This shared memory is mappable in any |
|  | // process and is used internally during GpuMemoryBuffer::Map(). |
|  | // The \|callback\| will be run when the copy is done. |
|  | virtualvoidCopyNativeGmbToSharedMemoryAsync( |
|  | gfx::GpuMemoryBufferHandle buffer\_handle, |
|  | base::UnsafeSharedMemoryRegion memory\_region, |
|  | base::OnceCallback<void(bool)> callback); |
|  |  |
|  | // Destroys the shared image, unregistering its mailbox, after \|sync\_token\| |
|  | // has been released. After this call, the mailbox can't be used to reference |
|  | // the image any more, however if the image was imported into other APIs, |
|  | // those may keep a reference to the underlying data. |
|  | virtualvoidDestroySharedImage(constSyncToken& sync\_token, |
|  | constMailbox& mailbox)=0; |
|  |  |
|  | // Same behavior as the above, except that this version takes |
|  | // a \|client\_shared\_image\| parameter (which holds a mailbox). |
|  | virtualvoidDestroySharedImage( |
|  | constSyncToken& sync\_token, |
|  | scoped\_refptr<ClientSharedImage> client\_shared\_image)=0; |
|  |  |
|  | // Imports SharedImage to this interface and returns an owning reference. It |
|  | // must be released via DestroySharedImage in the same way as for SharedImages |
|  | // created via CreateSharedImage(). |
|  | virtual scoped\_refptr<ClientSharedImage>ImportSharedImage( |
|  | ExportedSharedImage exported\_shared\_image)=0; |
|  |  |
|  | #if BUILDFLAG(IS\_FUCHSIA) |
|  | // Registers a sysmem buffer collection. \`service\_handle\` contains a handle |
|  | // for the eventpair that controls the lifetime of the collection. The |
|  | // collection will be destroyed when all peer handles for that eventpair are |
|  | // destroyed (i.e. when \`ZX\_EVENTPAIR\_PEER\_CLOSED\` is signaled on that |
|  | // handle). The caller can use CreateSharedImage() to create shared images |
|  | // from the buffer in the collection by setting \`buffer\_collection\_handle\` and |
|  | // \`buffer\_index\` fields in NativePixmapHandle, wrapping it in |
|  | // GpuMemoryBufferHandle and then creating a GpuMemoryBuffer from that handle. |
|  | // If \`register\_with\_image\_pipe\` field is set, the collection is shared with a |
|  | // new ImagePipe, which allows it to display these images as overlays. |
|  | virtualvoidRegisterSysmemBufferCollection( |
|  | zx::eventpair service\_handle, |
|  | zx::channel sysmem\_token, |
|  | const viz::SharedImageFormat& format, |
|  | gfx::BufferUsage usage, |
|  | bool register\_with\_image\_pipe)=0; |
|  | #endif// BUILDFLAG(IS\_FUCHSIA) |
|  |  |
|  | #if BUILDFLAG(IS\_WIN) |
|  | // Update fence between processes. Register D3DSharedFence in GPU process |
|  | // first and then use DXGIHandleToken to identify the fence between processes |
|  | // and pass signaled fence value from current process to GPU process. |
|  | virtualvoidUpdateSharedImage( |
|  | constSyncToken& sync\_token, |
|  | scoped\_refptr<gfx::D3DSharedFence> d3d\_shared\_fence, |
|  | constMailbox& mailbox); |
|  | #endif// BUILDFLAG(IS\_WIN) |
|  |  |
|  | // Generates an unverified SyncToken that is released after all previous |
|  | // commands on this interface have executed on the service side. |
|  | virtualSyncTokenGenUnverifiedSyncToken()=0; |
|  |  |
|  | // Generates a verified SyncToken that is released after all previous |
|  | // commands on this interface have executed on the service side. |
|  | virtualSyncTokenGenVerifiedSyncToken()=0; |
|  |  |
|  | // Verifies the SyncToken. |
|  | virtualvoidVerifySyncToken(gpu::SyncToken& sync\_token)=0; |
|  |  |
|  | // Check if a token is able to be verified by this client |
|  | virtualboolCanVerifySyncToken(const gpu::SyncToken& sync\_token)=0; |
|  |  |
|  | // Runs a synchronous round trip mojo IPC to ensure everything up this point |
|  | // is visible to the service |
|  | virtualvoidVerifyFlush()=0; |
|  |  |
|  | // Verifies a range of SyncTokens. Will trigger a synchronous round trip IPC |
|  | // if there is anything to sync. |
|  | // |
|  | // The \`proj\` parameter allows using this function with ranges containing |
|  | // elements other than gpu::SyncToken references. For example to handle a |
|  | // vector of unique\_ptrs, use: |
|  | // \`\[\](const auto& p) { return \*p.get(); }\` |
|  | template<std::ranges::input\_range Range,typenameProj= std::identity> |
|  | requires std::convertible\_to< |
|  | std::invoke\_result\_t<Proj&, std::ranges::range\_reference\_t<Range>>, |
|  | gpu::SyncToken&> |
|  | voidVerifySyncTokens(Range&& sync\_token\_range,Proj proj ={}){ |
|  | bool flush\_required =false; |
|  | for(autoconst& element : sync\_token\_range){ |
|  | gpu::SyncToken& sync\_token = proj(element); |
|  | if(sync\_token.verified\_flush()){ |
|  | continue; |
|  | } |
|  |  |
|  | if(!sync\_token.HasData()){ |
|  | sync\_token.SetVerifyFlush(); |
|  | continue; |
|  | } |
|  |  |
|  | if(CanVerifySyncToken(sync\_token)){ |
|  | flush\_required =true; |
|  |  |
|  | sync\_token.SetVerifyFlush(); |
|  | } |
|  | } |
|  |  |
|  | if(flush\_required){ |
|  | VerifyFlush(); |
|  | } |
|  | } |
|  |  |
|  | // Wait on this SyncToken to be released before executing new commands on |
|  | // this interface on the service side. This is an async wait for all the |
|  | // previous commands which will be sent to server on the next flush(). |
|  | virtualvoidWaitSyncToken(const gpu::SyncToken& sync\_token)=0; |
|  |  |
|  | // Informs that existing \|mailbox\| with the specified metadata can be passed |
|  | // to DestroySharedImage(). |
|  | virtual scoped\_refptr<ClientSharedImage>NotifyMailboxAdded( |
|  | constMailbox& mailbox, |
|  | viz::SharedImageFormat format, |
|  | const gfx::Size& size, |
|  | const gfx::ColorSpace& color\_space, |
|  | GrSurfaceOrigin surface\_origin, |
|  | SkAlphaType alpha\_type, |
|  | SharedImageUsageSet usage, |
|  | uint32\_t texture\_target, |
|  | std::string\_view debug\_label); |
|  |  |
|  | // Returns true if the backing context has been lost. |
|  | virtualboolIsLost()const; |
|  |  |
|  | // Adds an observer that will be notified when the backing GPU channel is |
|  | // lost. Returns true if the observer was added successfully. |
|  | virtualboolAddGpuChannelLostObserver(GpuChannelLostObserver\* observer); |
|  |  |
|  | // Removes a GPU channel lost observer. |
|  | virtualvoidRemoveGpuChannelLostObserver(GpuChannelLostObserver\* observer); |
|  |  |
|  | virtualconstSharedImageCapabilities&GetCapabilities()=0; |
|  |  |
|  | voidRelease()const; |
|  |  |
|  | // Used by client side shared image pool aka SharedImagePool to |
|  | // create a service side pool. It also creates a new mojo IPC connection |
|  | // between the client and the service side pool so that service side pool |
|  | // can communicate with client side pool when needed. |
|  | virtualvoidCreateSharedImagePool( |
|  | constSharedImagePoolId& pool\_id, |
|  | mojo::PendingRemote<mojom::SharedImagePoolClientInterface> client\_remote); |
|  |  |
|  | // Called when client side SharedImagePool is destroyed. It will |
|  | // in turn destroy the corresponding GPU service side SharedImagePool. |
|  | virtualvoidDestroySharedImagePool(constSharedImagePoolId& pool\_id); |
|  |  |
|  | protected: |
|  | friendclassbase::RefCountedThreadSafe<SharedImageInterface>; |
|  | virtual~SharedImageInterface(); |
|  |  |
|  | // Creates a WritableSharedMemoryRegion corresponding to the format/size |
|  | // passed in \`si\_info\` and populates \`mapping\` and \`handle\` from the created |
|  | // shmem region. Fails if the shmem region cannot be created or mapped. For |
|  | // usage in implementing APIs that create mappable SharedImages without |
|  | // holding on to a handle on the client side for usage with the software |
|  | // compositor. As such, verifies that \`si\_info\`'s usage is |
|  | // \`SHARED\_IMAGE\_USAGE\_CPU\_WRITE\_ONLY\`. |
|  | staticvoidCreateSharedMemoryRegionFromSIInfo( |
|  | constSharedImageInfo& si\_info, |
|  | base::WritableSharedMemoryMapping& mapping, |
|  | gfx::GpuMemoryBufferHandle& handle); |
|  |  |
|  | // Returns CPU read \| write shared image usages based on BufferUsage passed |
|  | // in. |
|  | gpu::SharedImageUsageSetGetCpuSIUsage(gfx::BufferUsage buffer\_usage); |
|  |  |
|  | scoped\_refptr<SharedImageInterfaceHolder> holder\_; |
|  |  |
|  | private: |
|  | friendclassArcSharedImageInterface; |
|  | friendclassClientSharedImageInterface; |
|  | friendclassSharedImageInterfaceInProcessBase; |
|  | friendclassTestSharedImageInterface; |
|  | friendclass media::MockSharedImageInterface; |
|  |  |
|  | // Make the constructor private to ensure that any new subclassing of this |
|  | // interface gets explicit approval from //gpu OWNERS (by adding to the list |
|  | // of friends above). In particular, do not subclass this interface for |
|  | // testing purposes - use (and extend if necessary) TestSharedImageInterface |
|  | // instead. |
|  | SharedImageInterface(); |
|  | }; |
|  |  |
|  | // \|SharedImageInterfaceHolder\| provides thread-safe access to |
|  | // \|SharedImageInterface\| via a weak reference. |
|  | class GPU\_COMMAND\_BUFFER\_CLIENT\_EXPORT SharedImageInterfaceHolder |
|  | :publicbase::RefCountedThreadSafe<SharedImageInterfaceHolder>{ |
|  | public: |
|  | SharedImageInterfaceHolder(SharedImageInterface\* sii); |
|  |  |
|  | scoped\_refptr<SharedImageInterface>Get(); |
|  |  |
|  | private: |
|  | friendbase::RefCountedThreadSafe<SharedImageInterfaceHolder>; |
|  | friendSharedImageInterface; |
|  | ~SharedImageInterfaceHolder(); |
|  |  |
|  | voidOnDestroy(); |
|  |  |
|  | mutablebase::Lock lock\_; |
|  | raw\_ptr<SharedImageInterface> sii\_ GUARDED\_BY(lock\_); |
|  | }; |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_CLIENT\_SHARED\_IMAGE\_INTERFACE\_H\_ |