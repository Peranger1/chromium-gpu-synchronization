[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [gpu](https://chromium.googlesource.com/chromium/src/gpu/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer)/ [common](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer/common)/mailbox.h

blob: 33d3b332bf06e74308603fd09e6a10dc4eb21af0 \[ [file](https://chromium.googlesource.com/chromium/src/gpu/+/refs/heads/main/command_buffer/common/mailbox.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/gpu/branch/refs/heads/main/file/command_buffer/common/mailbox.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2013 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_COMMON\_MAILBOX\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_COMMON\_MAILBOX\_H\_ |
|  |  |
|  | #include<stdint.h> |
|  | #include<string.h> |
|  |  |
|  | #include<string> |
|  |  |
|  | #include"base/component\_export.h" |
|  |  |
|  | // From gl2/gl2ext.h. |
|  | #ifndef GL\_MAILBOX\_SIZE\_CHROMIUM |
|  | #define GL\_MAILBOX\_SIZE\_CHROMIUM 16 |
|  | #endif |
|  |  |
|  | namespace gpu { |
|  |  |
|  | // Importance to use in tracing. Higher values get the memory cost attributed, |
|  | // and equal values share the cost. We want the client to "win" over the |
|  | // service, since the service is acting on its behalf. |
|  | enumclassTracingImportance:int{ |
|  | kNotOwner =0, |
|  | kServiceOwner =1, |
|  | kClientOwner =2, |
|  | }; |
|  |  |
|  | // A mailbox is an unguessable name that references a SharedImage. |
|  | // This name can be passed across processes permitting one process to share |
|  | // a SharedImage with another. The mailbox name consists of a random |
|  | // set of bytes, optionally with a checksum (in debug mode) to verify the |
|  | // name is valid. |
|  | struct COMPONENT\_EXPORT(GPU\_MAILBOX)Mailbox{ |
|  | usingName=int8\_t\[GL\_MAILBOX\_SIZE\_CHROMIUM\]; |
|  |  |
|  | Mailbox(); |
|  |  |
|  | staticMailboxFromVolatile(constvolatileMailbox& other){ |
|  | // Because the copy constructor is trivial, const\_cast is safe. |
|  | returnconst\_cast<constMailbox&>(other); |
|  | } |
|  |  |
|  | boolIsZero()const; |
|  | voidSetZero(); |
|  | voidSetName(constint8\_t\* name); |
|  |  |
|  | // Generate a unique unguessable mailbox name. |
|  | staticMailboxGenerate(); |
|  |  |
|  | // Verify that the mailbox was created through Mailbox::Generate. This only |
|  | // works in Debug (always returns true in Release). This is not a secure |
|  | // check, only to catch bugs where clients forgot to call Mailbox::Generate. |
|  | boolVerify()const; |
|  |  |
|  | // Returns the first four bytes of the mailbox name as an unsigned integer. |
|  | uint32\_tToU32()const; |
|  |  |
|  | std::stringToDebugString()const; |
|  |  |
|  | booloperator==(constMailbox& other)const; |
|  | std::strong\_ordering operator<=>(constMailbox& other)const; |
|  |  |
|  | template<typename H> |
|  | friend H AbslHashValue(H h,constMailbox& m){ |
|  | // As the name is cryptographically random bytes, the first few bytes should |
|  | // be more than sufficient as a hash. |
|  | return H::combine(std::move(h), m.ToU32()); |
|  | } |
|  |  |
|  | Name name; |
|  | }; |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | template<> |
|  | struct std::hash<gpu::Mailbox>{ |
|  | std::size\_toperator()(const gpu::Mailbox& m)const noexcept { |
|  | // As the name is cryptographically random bytes, the first few bytes should |
|  | // be more than sufficient as a hash. |
|  | return m.ToU32(); |
|  | } |
|  | }; |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_COMMON\_MAILBOX\_H\_ |