[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [gpu](https://chromium.googlesource.com/chromium/src/gpu/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer)/ [common](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer/common)/shared\_image\_usage.h

blob: 44fa38a9dea873d1e7c80726f0bc9a5df96958f0 \[ [file](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer/common/shared_image_usage.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/gpu/branch/refs/heads/main/file/command_buffer/common/shared_image_usage.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2018 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_COMMON\_SHARED\_IMAGE\_USAGE\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_COMMON\_SHARED\_IMAGE\_USAGE\_H\_ |
|  |  |
|  | #include<stdint.h> |
|  |  |
|  | #include<initializer\_list> |
|  | #include<string> |
|  |  |
|  | #include"gpu/command\_buffer/common/gpu\_command\_buffer\_common\_export.h" |
|  |  |
|  | namespace gpu { |
|  |  |
|  | // Please update the function, CreateLabelForSharedImageUsage, when adding a new |
|  | // enum value. |
|  | enumSharedImageUsage:uint32\_t{ |
|  | // Image will be read via GLES2Interface |
|  | SHARED\_IMAGE\_USAGE\_GLES2\_READ =1<<0, |
|  | // Image will be read via RasterInterface |
|  | SHARED\_IMAGE\_USAGE\_RASTER\_READ =1<<1, |
|  | // Image will be read from inside Display Compositor |
|  | SHARED\_IMAGE\_USAGE\_DISPLAY\_READ =1<<2, |
|  | // Image will be written to inside Display Compositor |
|  | SHARED\_IMAGE\_USAGE\_DISPLAY\_WRITE =1<<3, |
|  | // Image will be used as a scanout buffer (overlay) |
|  | SHARED\_IMAGE\_USAGE\_SCANOUT =1<<4, |
|  | // Image will be read by Dawn (for WebGPU) |
|  | SHARED\_IMAGE\_USAGE\_WEBGPU\_READ =1<<5, |
|  | // Image may use concurrent read/write access. Used by single buffered canvas. |
|  | // TODO(crbug.com/41462072): This usage is currently not supported in |
|  | // GL/Vulkan |
|  | // interop cases. |
|  | SHARED\_IMAGE\_USAGE\_CONCURRENT\_READ\_WRITE =1<<6, |
|  | // Image will be used for video decode acceleration on Chrome OS. |
|  | SHARED\_IMAGE\_USAGE\_VIDEO\_DECODE =1<<7, |
|  | // Image will be used as a WebGPU swapbuffer |
|  | SHARED\_IMAGE\_USAGE\_WEBGPU\_SWAP\_CHAIN\_TEXTURE =1<<8, |
|  | // The image was created by VideoToolbox on macOS, and is backed by a |
|  | // CVPixelBuffer's IOSurface. Because of this backing, IOSurfaceIsInUse will |
|  | // always return true. |
|  | SHARED\_IMAGE\_USAGE\_MACOS\_VIDEO\_TOOLBOX =1<<9, |
|  | // Image will be used with mipmap enabled. |
|  | SHARED\_IMAGE\_USAGE\_MIPMAP =1<<10, |
|  | // Image will be used for CPU Writes by client. Normally write usage also |
|  | // implies read. Hence adding ONLY tag to clarify that its write only in this |
|  | // case. |
|  | SHARED\_IMAGE\_USAGE\_CPU\_WRITE\_ONLY =1<<11, |
|  | // Image will be used in RasterInterface with RawDraw. |
|  | SHARED\_IMAGE\_USAGE\_RAW\_DRAW =1<<12, |
|  | // Image will be created on the high performance GPU if supported. |
|  | SHARED\_IMAGE\_USAGE\_HIGH\_PERFORMANCE\_GPU =1<<13, |
|  | // Windows only: image will be backed by a DComp surface. A swap chain is |
|  | // preferred when an image is opaque and expected to update frequently and |
|  | // independently of other overlays. This flag is incompatible with |
|  | // DISPLAY\_READ and SCANOUT\_DXGI\_SWAP\_CHAIN. |
|  | SHARED\_IMAGE\_USAGE\_SCANOUT\_DCOMP\_SURFACE =1<<14, |
|  | // Windows only: image will be backed by a DXGI swap chain. This flag is |
|  | // incompatible with SCANOUT\_DCOMP\_SURFACE. |
|  | SHARED\_IMAGE\_USAGE\_SCANOUT\_DXGI\_SWAP\_CHAIN =1<<15, |
|  |  |
|  | // Image will be used as a WebGPU storage texture. |
|  | SHARED\_IMAGE\_USAGE\_WEBGPU\_STORAGE\_TEXTURE =1<<16, |
|  |  |
|  | // Image will be written via GLES2Interface |
|  | SHARED\_IMAGE\_USAGE\_GLES2\_WRITE =1<<17, |
|  |  |
|  | // Image will be written via RasterInterface |
|  | SHARED\_IMAGE\_USAGE\_RASTER\_WRITE =1<<18, |
|  |  |
|  | // Image will be written by Dawn (for WebGPU) |
|  | SHARED\_IMAGE\_USAGE\_WEBGPU\_WRITE =1<<19, |
|  |  |
|  | // Image will contain protected content to be scanned out. Note that this type |
|  | // of image |
|  | // won't necessarily be written to by a hardware video decoder, but will |
|  | // instead be written |
|  | // to by a preprocessing step that converts the image's pixel format into |
|  | // something the |
|  | // display controller understands. |
|  | SHARED\_IMAGE\_USAGE\_PROTECTED\_VIDEO =1<<20, |
|  |  |
|  | // Image will be used as a WebGPU shared buffer |
|  | SHARED\_IMAGE\_USAGE\_WEBGPU\_SHARED\_BUFFER =1<<21, |
|  |  |
|  | // Image will be used only by the CPU for Read and Writes by the client. |
|  | // Note that this flag is a special case and will be used in cases where |
|  | // clients wants a MappableSharedImage which needs to be mapped in the |
|  | // CPU for read/write but is not importable/texturable in the GPU. Once such |
|  | // use case is CrOs where client CameraBufferFactory uses |
|  | // SharedImageFormat::kR\_8 |
|  | // to create a MappableSI but that format is non-texturable. |
|  | SHARED\_IMAGE\_USAGE\_CPU\_ONLY\_READ\_WRITE =1<<22, |
|  |  |
|  | // Image will be used as a WebNN shared tensor |
|  | SHARED\_IMAGE\_USAGE\_WEBNN\_SHARED\_TENSOR =1<<23, |
|  |  |
|  | // Image will be used by one copy raster for raster source access. |
|  | SHARED\_IMAGE\_USAGE\_RASTER\_COPY\_SOURCE =1<<24, |
|  |  |
|  | // Image will be used for CPU Reads by client. |
|  | SHARED\_IMAGE\_USAGE\_CPU\_READ =1<<25, |
|  |  |
|  | // Image will be read by WebNN. |
|  | SHARED\_IMAGE\_USAGE\_WEBNN\_SHARED\_TENSOR\_READ =1<<26, |
|  |  |
|  | // Image will be written by WebNN. |
|  | SHARED\_IMAGE\_USAGE\_WEBNN\_SHARED\_TENSOR\_WRITE =1<<27, |
|  |  |
|  | // Image will be read by a hardware video encoder. |
|  | SHARED\_IMAGE\_USAGE\_VIDEO\_ENCODE\_ACCELERATOR =1u<<28, |
|  |  |
|  | // Start service side only usage flags after this entry. They must be larger |
|  | // than \`LAST\_CLIENT\_USAGE\`. |
|  | LAST\_CLIENT\_USAGE = SHARED\_IMAGE\_USAGE\_VIDEO\_ENCODE\_ACCELERATOR, |
|  |  |
|  | // Image will have pixels uploaded from CPU. The backing must implement |
|  | // \`UploadFromMemory()\` if it supports this usage. Clients should specify |
|  | // SHARED\_IMAGE\_USAGE\_CPU\_WRITE\_ONLY if they need to write pixels to the |
|  | // image. |
|  | SHARED\_IMAGE\_USAGE\_CPU\_UPLOAD =1u<<29, |
|  |  |
|  | LAST\_SHARED\_IMAGE\_USAGE = SHARED\_IMAGE\_USAGE\_CPU\_UPLOAD |
|  | }; |
|  |  |
|  | class GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT SharedImageUsageSet{ |
|  | public: |
|  | constexprSharedImageUsageSet()=default; |
|  | // Permanent nolint to allow for natural conversion from mask to set. |
|  | // NOLINTBEGIN(google-explicit-constructor) |
|  | constexprSharedImageUsageSet(SharedImageUsage mask): set\_storage\_(mask){} |
|  | // NOLINTEND(google-explicit-constructor) |
|  |  |
|  | // TODO(crbug.com/343347288): Eventually we should deprecate this constructor |
|  | // and replace its usage with a function named something like |
|  | // 'UntypedMaskCast'. This will allow easly track any remaining non typed |
|  | // usage. |
|  | explicitconstexprSharedImageUsageSet(uint32\_t mask): set\_storage\_(mask){} |
|  |  |
|  | constexprSharedImageUsageSet( |
|  | std::initializer\_list<SharedImageUsage> usages){ |
|  | for(auto usage : usages){ |
|  | set\_storage\_ \|= usage; |
|  | } |
|  | } |
|  |  |
|  | // Unions with 'set\_b' and stores result in self. |
|  | inlineconstexprvoidPutAll(gpu::SharedImageUsageSet set\_b){ |
|  | set\_storage\_ = set\_storage\_ \|static\_cast<uint32\_t>(set\_b); |
|  | } |
|  |  |
|  | // Removes all elements of input set from this set. |
|  | inlineconstexprvoidRemoveAll(gpu::SharedImageUsageSet set\_b){ |
|  | uint32\_t negation\_mask =~set\_b.set\_storage\_; |
|  | set\_storage\_ &= negation\_mask; |
|  | } |
|  |  |
|  | // Returns true iff our set is empty. |
|  | constexprbool empty()const{return set\_storage\_ ==0;} |
|  |  |
|  | // The semantic expectation here is that 'Has' is for set testing of single |
|  | // elements. |
|  | inlineconstexprboolHas(gpu::SharedImageUsage set\_b)const{ |
|  | return(set\_storage\_ & set\_b)== set\_b; |
|  | } |
|  |  |
|  | // These function are intentionally deleted. Use the 'Has' function as |
|  | // 'SharedImageUsage' is conceptually not a set. |
|  | inlineconstexprboolHasAll(gpu::SharedImageUsage set\_b)const=delete; |
|  | inlineconstexprboolHasAny(gpu::SharedImageUsage set\_b)const=delete; |
|  |  |
|  | // Test set membership via intersection. Returns true if 'set\_b' is a subset. |
|  | inlineconstexprboolHasAll(gpu::SharedImageUsageSet set\_b)const{ |
|  | return(set\_storage\_ & set\_b.set\_storage\_)== set\_b.set\_storage\_; |
|  | } |
|  |  |
|  | // Test set membership via intersection. |
|  | inlineconstexprboolHasAny(gpu::SharedImageUsageSet set\_b)const{ |
|  | return(set\_storage\_ & set\_b.set\_storage\_)!=0; |
|  | } |
|  |  |
|  | inlineconstexprvoidoperator\|=(gpu::SharedImageUsageSet mask\_b){ |
|  | PutAll(mask\_b); |
|  | } |
|  |  |
|  | inlineexplicitconstexproperatoruint32\_t()const{return set\_storage\_;} |
|  |  |
|  | std::stringToString()const; |
|  |  |
|  | private: |
|  | friendinlineconstexprbooloperator==(gpu::SharedImageUsageSet set\_a, |
|  | gpu::SharedImageUsageSet set\_b); |
|  |  |
|  | friendinlineconstexpr gpu::SharedImageUsageSetoperator\|( |
|  | gpu::SharedImageUsageSet set\_a, |
|  | gpu::SharedImageUsage mask\_b); |
|  | friendinlineconstexpr gpu::SharedImageUsageSetoperator\|( |
|  | gpu::SharedImageUsage mask\_a, |
|  | gpu::SharedImageUsageSet set\_b); |
|  | friendinlineconstexpr gpu::SharedImageUsageSetoperator\|( |
|  | gpu::SharedImageUsage mask\_a, |
|  | gpu::SharedImageUsage mask\_b); |
|  |  |
|  | friendinlineconstexprconstSharedImageUsageSetIntersection( |
|  | gpu::SharedImageUsageSet set\_a, |
|  | gpu::SharedImageUsageSet set\_b); |
|  | uint32\_t set\_storage\_ =0; |
|  | }; |
|  |  |
|  | inlineconstexprconstSharedImageUsageSetIntersection( |
|  | gpu::SharedImageUsageSet set\_a, |
|  | gpu::SharedImageUsageSet set\_b){ |
|  | returnSharedImageUsageSet(set\_a.set\_storage\_ & set\_b.set\_storage\_); |
|  | } |
|  | // The global operators below cause 'SharedImageUsage' operations to result in |
|  | // 'SharedImageUsageSet' and avoid the ambiguity with uint32\_t. |
|  | inlineconstexpr gpu::SharedImageUsageSetoperator\|( |
|  | gpu::SharedImageUsageSet set\_a, |
|  | gpu::SharedImageUsageSet set\_b){ |
|  | set\_a.PutAll(set\_b); |
|  | return set\_a; |
|  | } |
|  |  |
|  | inlineconstexpr gpu::SharedImageUsageSetoperator\|( |
|  | gpu::SharedImageUsageSet set\_a, |
|  | gpu::SharedImageUsage mask\_b){ |
|  | set\_a.PutAll(mask\_b); |
|  | return set\_a; |
|  | } |
|  |  |
|  | inlineconstexpr gpu::SharedImageUsageSetoperator\|( |
|  | gpu::SharedImageUsage mask\_a, |
|  | gpu::SharedImageUsageSet set\_b){ |
|  | // Set union is order independent. |
|  | return set\_b \| mask\_a; |
|  | } |
|  |  |
|  | inlineconstexpr gpu::SharedImageUsageSetoperator\|( |
|  | gpu::SharedImageUsage mask\_a, |
|  | gpu::SharedImageUsage mask\_b){ |
|  | return gpu::SharedImageUsageSet(mask\_a)\| mask\_b; |
|  | } |
|  |  |
|  | inlineconstexprbooloperator==(gpu::SharedImageUsageSet set\_a, |
|  | gpu::SharedImageUsageSet set\_b){ |
|  | return set\_a.set\_storage\_ == set\_b.set\_storage\_; |
|  | } |
|  |  |
|  | // This is used as the debug\_label prefix for all shared images created by |
|  | // importing buffers in Exo. This prefix is checked in the GPU process when |
|  | // reporting if memory for shared images is attributed to exo imports or not. |
|  | GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT externconstchar kExoTextureLabelPrefix\[\]; |
|  |  |
|  | // Returns true if usage is a valid client usage. |
|  | GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT boolIsValidClientUsage( |
|  | SharedImageUsageSet usage); |
|  |  |
|  | // Returns true iff usage includes SHARED\_IMAGE\_USAGE\_GLES2\_READ or |
|  | // SHARED\_IMAGE\_USAGE\_GLES2\_WRITE. |
|  | GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT boolHasGLES2ReadOrWriteUsage( |
|  | SharedImageUsageSet usage); |
|  |  |
|  | // Create a string to label SharedImageUsage. |
|  | GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT std::stringCreateLabelForSharedImageUsage( |
|  | SharedImageUsageSet usage); |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_COMMON\_SHARED\_IMAGE\_USAGE\_H\_ |