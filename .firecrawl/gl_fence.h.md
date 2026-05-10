[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [ui](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/ui)/ [gl](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/ui/gl)/gl\_fence.h

blob: 641caf24377d0663fd1c9cfa90671ec7346a941a \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/ui/gl/gl_fence.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/ui/gl/gl_fence.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2012 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef UI\_GL\_GL\_FENCE\_H\_ |
|  | #define UI\_GL\_GL\_FENCE\_H\_ |
|  |  |
|  | #include<memory> |
|  |  |
|  | #include"ui/gfx/gpu\_fence.h" |
|  | #include"ui/gl/gl\_export.h" |
|  |  |
|  | namespace gl { |
|  |  |
|  | class GL\_EXPORT GLFence{ |
|  | public: |
|  | GLFence(); |
|  |  |
|  | GLFence(constGLFence&)=delete; |
|  | GLFence&operator=(constGLFence&)=delete; |
|  |  |
|  | virtual~GLFence(); |
|  |  |
|  | staticboolIsSupported(); |
|  | static std::unique\_ptr<GLFence>Create(); |
|  |  |
|  | // GpuFenceHandle integration. |
|  | staticboolIsGpuFenceSupported(); |
|  |  |
|  | // Consumes the GpuFenceHandle to create a paired local GL fence. |
|  | static std::unique\_ptr<GLFence>CreateFromGpuFence( |
|  | const gfx::GpuFence& gpu\_fence); |
|  |  |
|  | // Create a new GLFence that can be used with GetGpuFence. |
|  | static std::unique\_ptr<GLFence>CreateForGpuFence(); |
|  |  |
|  | virtualboolHasCompleted()=0; |
|  | virtualvoidClientWait()=0; |
|  |  |
|  | // Will block the server if supported, but might fall back to blocking the |
|  | // client. |
|  | virtualvoidServerWait()=0; |
|  |  |
|  | // Returns true if re-setting state is supported. |
|  | virtualboolResetSupported(); |
|  |  |
|  | // Resets the fence to the original state. |
|  | virtualvoidResetState(); |
|  |  |
|  | // Loses the reference to the fence. Useful if the context is lost. |
|  | virtualvoidInvalidate(); |
|  |  |
|  | // Returns a GpuFence. Only valid on a GLFence created by |
|  | // CreateForGpuFence. |
|  | virtual std::unique\_ptr<gfx::GpuFence>GetGpuFence(); |
|  | }; |
|  |  |
|  | }// namespace gl |
|  |  |
|  | #endif// UI\_GL\_GL\_FENCE\_H\_ |