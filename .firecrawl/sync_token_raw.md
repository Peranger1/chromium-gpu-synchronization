[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [common](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/common)/sync\_token.h

blob: 76346882b525e790dab0f325863eff96478b1c4a \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/common/sync_token.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/common/sync_token.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2015 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_COMMON\_SYNC\_TOKEN\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_COMMON\_SYNC\_TOKEN\_H\_ |
|  |  |
|  | #include<stdint.h> |
|  |  |
|  | #include<compare> |
|  | #include<string> |
|  | #include<vector> |
|  |  |
|  | #include"base/containers/span.h" |
|  | #include"gpu/command\_buffer/common/command\_buffer\_id.h" |
|  | #include"gpu/command\_buffer/common/constants.h" |
|  | #include"gpu/command\_buffer/common/gpu\_command\_buffer\_common\_export.h" |
|  |  |
|  | // From glextchromium.h. |
|  | #ifndef GL\_SYNC\_TOKEN\_SIZE\_CHROMIUM |
|  | #define GL\_SYNC\_TOKEN\_SIZE\_CHROMIUM 24 |
|  | #endif |
|  |  |
|  | namespace gpu { |
|  |  |
|  | struct GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT SyncPointClientId{ |
|  | SyncPointClientId()=default; |
|  | SyncPointClientId(CommandBufferNamespace in\_namespace\_id, |
|  | CommandBufferId in\_command\_buffer\_id); |
|  |  |
|  | booloperator<(constSyncPointClientId& other)const{ |
|  | return std::tie(namespace\_id, command\_buffer\_id)< |
|  | std::tie(other.namespace\_id, other.command\_buffer\_id); |
|  | } |
|  |  |
|  | CommandBufferNamespace namespace\_id =CommandBufferNamespace::INVALID; |
|  | CommandBufferId command\_buffer\_id; |
|  | }; |
|  |  |
|  | // A Sync Token is a binary blob which represents a waitable fence sync |
|  | // on a particular command buffer namespace and id. |
|  | // See src/gpu/GLES2/extensions/CHROMIUM/CHROMIUM\_sync\_point.txt for more |
|  | // details. |
|  | struct GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT SyncToken{ |
|  | SyncToken(); |
|  |  |
|  | SyncToken(CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id, |
|  | uint64\_t release\_count); |
|  |  |
|  | SyncToken(constSyncToken& other); |
|  | SyncToken&operator=(constSyncToken& other); |
|  |  |
|  | voidSet(CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id, |
|  | uint64\_t release\_count){ |
|  | namespace\_id\_ = namespace\_id; |
|  | command\_buffer\_id\_ = command\_buffer\_id; |
|  | release\_count\_ = release\_count; |
|  | } |
|  |  |
|  | voidClear(){ |
|  | verified\_flush\_ =false; |
|  | namespace\_id\_ =CommandBufferNamespace::INVALID; |
|  | command\_buffer\_id\_ =CommandBufferId(); |
|  | release\_count\_ =0; |
|  | } |
|  |  |
|  | voidSetVerifyFlush(){ |
|  | verified\_flush\_ =true; |
|  | } |
|  |  |
|  | boolHasData()const{ |
|  | return namespace\_id\_ !=CommandBufferNamespace::INVALID; |
|  | } |
|  |  |
|  | int8\_t\*GetData(){returnreinterpret\_cast<int8\_t\*>(this);} |
|  |  |
|  | constint8\_t\*GetConstData()const{ |
|  | returnreinterpret\_cast<constint8\_t\*>(this); |
|  | } |
|  |  |
|  | bool verified\_flush()const{return verified\_flush\_;} |
|  | CommandBufferNamespace namespace\_id()const{return namespace\_id\_;} |
|  | CommandBufferId command\_buffer\_id()const{return command\_buffer\_id\_;} |
|  | uint64\_t release\_count()const{return release\_count\_;} |
|  |  |
|  | friendbooloperator==(constSyncToken&,constSyncToken&)=default; |
|  | friend std::strong\_ordering operator<=>(constSyncToken&, |
|  | constSyncToken&)=default; |
|  |  |
|  | std::stringToDebugString()const; |
|  |  |
|  | SyncPointClientIdGetClientId()const{ |
|  | returnSyncPointClientId(namespace\_id\_, command\_buffer\_id\_); |
|  | } |
|  |  |
|  | private: |
|  | bool verified\_flush\_; |
|  | CommandBufferNamespace namespace\_id\_; |
|  | CommandBufferId command\_buffer\_id\_; |
|  | uint64\_t release\_count\_; |
|  | }; |
|  |  |
|  | static\_assert(sizeof(SyncToken)<= GL\_SYNC\_TOKEN\_SIZE\_CHROMIUM, |
|  | "SyncToken size must not exceed GL\_SYNC\_TOKEN\_SIZE\_CHROMIUM"); |
|  |  |
|  | // Remove redundant tokens such that it should be equivalent to wait on all |
|  | // tokens in the output instead of waiting on all input \`tokens\`. |
|  | GPU\_COMMAND\_BUFFER\_COMMON\_EXPORT std::vector<SyncToken>ReduceSyncTokens( |
|  | base::span<constSyncToken> tokens); |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_COMMON\_SYNC\_TOKEN\_H\_ |