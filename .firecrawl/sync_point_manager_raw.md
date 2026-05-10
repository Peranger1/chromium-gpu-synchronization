[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/sync\_point\_manager.h

blob: 2dec1d697b6fd132f49a85fd828b9579fa42b991 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/sync_point_manager.h)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/sync_point_manager.h)\]

|     |     |
| --- | --- |
|  | // Copyright 2012 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #ifndef GPU\_COMMAND\_BUFFER\_SERVICE\_SYNC\_POINT\_MANAGER\_H\_ |
|  | #define GPU\_COMMAND\_BUFFER\_SERVICE\_SYNC\_POINT\_MANAGER\_H\_ |
|  |  |
|  | #include<stdint.h> |
|  |  |
|  | #include<array> |
|  | #include<functional> |
|  | #include<memory> |
|  | #include<queue> |
|  | #include<vector> |
|  |  |
|  | #include"base/atomic\_sequence\_num.h" |
|  | #include"base/check.h" |
|  | #include"base/containers/flat\_map.h" |
|  | #include"base/containers/queue.h" |
|  | #include"base/functional/callback.h" |
|  | #include"base/memory/raw\_ptr.h" |
|  | #include"base/memory/ref\_counted.h" |
|  | #include"base/memory/scoped\_refptr.h" |
|  | #include"base/rand\_util.h" |
|  | #include"base/synchronization/atomic\_flag.h" |
|  | #include"base/synchronization/lock.h" |
|  | #include"base/thread\_annotations.h" |
|  | #include"base/threading/thread\_checker.h" |
|  | #include"gpu/command\_buffer/common/command\_buffer\_id.h" |
|  | #include"gpu/command\_buffer/common/constants.h" |
|  | #include"gpu/command\_buffer/common/sync\_token.h" |
|  | #include"gpu/command\_buffer/service/gpu\_command\_buffer\_service\_export.h" |
|  | #include"gpu/command\_buffer/service/sequence\_id.h" |
|  |  |
|  | namespace gpu { |
|  |  |
|  | classSyncPointClient; |
|  | classSyncPointClientState; |
|  | classSyncPointManager; |
|  |  |
|  | // The cause of fence sync releases. |
|  | // |
|  | // These values are logged to UMA. Entries should not be renumbered and |
|  | // numeric values should never be reused. Please keep in sync with ReleaseCause |
|  | // in tools/metrics/histograms/metadata/gpu/enums.xml |
|  | enumclassReleaseCause{ |
|  | // Releases done by clients explicitly during task execution. |
|  | kExplicitClientRelease =0, |
|  | // Releases done automatically at task completion, according to task info |
|  | // specified by clients. |
|  | kTaskCompletionRelease =1, |
|  | // Releases done forcefully to resolve invalid waits. |
|  | kForceRelease =2, |
|  |  |
|  | kMaxValue = kForceRelease |
|  | }; |
|  |  |
|  | class GPU\_COMMAND\_BUFFER\_SERVICE\_EXPORT SyncPointOrderData |
|  | :publicbase::RefCountedThreadSafe<SyncPointOrderData>{ |
|  | public: |
|  | SyncPointOrderData(constSyncPointOrderData&)=delete; |
|  | SyncPointOrderData&operator=(constSyncPointOrderData&)=delete; |
|  |  |
|  | // Helper function that calls SyncPointManager::DestroySyncPointOrderData. |
|  | voidDestroy() LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | SequenceId sequence\_id(){return sequence\_id\_;} |
|  |  |
|  | uint32\_t processed\_order\_num()const{ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | return processed\_order\_num\_; |
|  | } |
|  |  |
|  | uint32\_t unprocessed\_order\_num()const{ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | return last\_unprocessed\_order\_num\_; |
|  | } |
|  |  |
|  | uint32\_t current\_order\_num()const{ |
|  | DCHECK(processing\_thread\_checker\_.CalledOnValidThread()); |
|  | return current\_order\_num\_; |
|  | } |
|  |  |
|  | boolIsProcessingOrderNumber(){ |
|  | DCHECK(processing\_thread\_checker\_.CalledOnValidThread()); |
|  | return!paused\_ && current\_order\_num\_ > processed\_order\_num(); |
|  | } |
|  |  |
|  | uint32\_tGenerateUnprocessedOrderNumber(); |
|  | voidBeginProcessingOrderNumber(uint32\_t order\_num); |
|  | voidPauseProcessingOrderNumber(uint32\_t order\_num); |
|  | voidFinishProcessingOrderNumber(uint32\_t order\_num); |
|  |  |
|  | private: |
|  | friendclassbase::RefCountedThreadSafe<SyncPointOrderData>; |
|  | friendclassSyncPointManager; |
|  | friendclassSyncPointClientState; |
|  |  |
|  | structOrderFence{ |
|  | uint32\_t order\_num; |
|  | uint64\_t fence\_release; |
|  | scoped\_refptr<SyncPointClientState> client\_state; |
|  |  |
|  | // ID that is unique to the particular SyncPointOrderData. |
|  | uint64\_t callback\_id; |
|  |  |
|  | OrderFence(uint32\_t order, |
|  | uint64\_t release, |
|  | scoped\_refptr<SyncPointClientState> state, |
|  | uint64\_t callback\_id); |
|  | OrderFence(constOrderFence& other); |
|  | ~OrderFence(); |
|  |  |
|  | booloperator>(constOrderFence& rhs)const{ |
|  | return std::tie(order\_num, fence\_release)> |
|  | std::tie(rhs.order\_num, rhs.fence\_release); |
|  | } |
|  | }; |
|  | typedef std:: |
|  | priority\_queue<OrderFence, std::vector<OrderFence>, std::greater<>> |
|  | OrderFenceQueue; |
|  |  |
|  | SyncPointOrderData(SyncPointManager\* sync\_point\_manager, |
|  | SequenceId seqeunce\_id); |
|  |  |
|  | ~SyncPointOrderData(); |
|  |  |
|  | // Called by SyncPointManager after it has removed this SyncPointerOrderData |
|  | // from its order\_data\_map\_. |
|  | voidDestroyInternal() LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // Returns callback\_id for created OrderFence on success, 0 on failure. |
|  | uint64\_tValidateReleaseOrderNumber( |
|  | scoped\_refptr<SyncPointClientState> client\_state, |
|  | uint32\_t wait\_order\_num, |
|  | uint64\_t fence\_release) LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | const raw\_ptr<SyncPointManager> sync\_point\_manager\_; |
|  |  |
|  | constSequenceId sequence\_id\_; |
|  |  |
|  | // Non thread-safe functions need to be called from a single thread. |
|  | base::ThreadChecker processing\_thread\_checker\_; |
|  |  |
|  | // Current IPC order number being processed (only used on processing thread). |
|  | uint32\_t current\_order\_num\_ =0; |
|  |  |
|  | // Whether or not the current order number is being processed or paused. |
|  | bool paused\_ =false; |
|  |  |
|  | mutablebase::Lock lock\_; |
|  |  |
|  | bool destroyed\_ GUARDED\_BY(lock\_)=false; |
|  |  |
|  | // Last finished IPC order number. |
|  | uint32\_t processed\_order\_num\_ GUARDED\_BY(lock\_)=0; |
|  |  |
|  | // Last unprocessed order number. Updated in GenerateUnprocessedOrderNumber. |
|  | uint32\_t last\_unprocessed\_order\_num\_ GUARDED\_BY(lock\_)=0; |
|  |  |
|  | // Queue of unprocessed order numbers. Order numbers are enqueued in |
|  | // GenerateUnprocessedOrderNumber, and dequeued in |
|  | // FinishProcessingOrderNumber. |
|  | base::queue<uint32\_t> unprocessed\_order\_nums\_ GUARDED\_BY(lock\_); |
|  |  |
|  | // This variable is only used when graph-based validation is disabled. |
|  | // |
|  | // In situations where we are waiting on fence syncs that do not exist, we |
|  | // validate by making sure the order number does not pass the order number |
|  | // which the wait command was issued. If the order number reaches the |
|  | // wait command's, we should automatically release up to the expected |
|  | // release count. Note that this also releases other lower release counts, |
|  | // so a single misbehaved fence sync is enough to invalidate/signal all |
|  | // previous fence syncs. All order numbers (n) in order\_fence\_queue\_ must |
|  | // follow the invariant: |
|  | // unprocessed\_order\_nums\_.front() < n <= unprocessed\_order\_nums\_.back(). |
|  | OrderFenceQueue order\_fence\_queue\_ GUARDED\_BY(lock\_); |
|  | }; |
|  |  |
|  | class GPU\_COMMAND\_BUFFER\_SERVICE\_EXPORT SyncPointClientState |
|  | :publicbase::RefCountedThreadSafe<SyncPointClientState>{ |
|  | public: |
|  | SyncPointClientState(constSyncPointClientState&)=delete; |
|  | SyncPointClientState&operator=(constSyncPointClientState&)=delete; |
|  |  |
|  | // Calls SyncPointManager::DestroySyncPointClientState. |
|  | voidDestroy() LOCKS\_EXCLUDED(fence\_sync\_lock\_); |
|  |  |
|  | CommandBufferNamespace namespace\_id()const{return namespace\_id\_;} |
|  | CommandBufferId command\_buffer\_id()const{return command\_buffer\_id\_;} |
|  | SequenceId sequence\_id()const{return order\_data\_->sequence\_id();} |
|  |  |
|  | private: |
|  | friendclassbase::RefCountedThreadSafe<SyncPointClientState>; |
|  | friendclassSyncPointManager; |
|  | friendclassSyncPointOrderData; |
|  |  |
|  | structReleaseCallback{ |
|  | uint64\_t release\_count; |
|  | base::OnceClosure callback\_closure; |
|  | uint64\_t callback\_id; |
|  |  |
|  | ReleaseCallback(uint64\_t release, |
|  | base::OnceClosure callback, |
|  | uint64\_t callback\_id); |
|  | ReleaseCallback(ReleaseCallback&& other); |
|  | ~ReleaseCallback(); |
|  |  |
|  | ReleaseCallback&operator=(ReleaseCallback&& other)=default; |
|  |  |
|  | booloperator>(constReleaseCallback& rhs)const{ |
|  | return release\_count > rhs.release\_count; |
|  | } |
|  | }; |
|  | typedef std::priority\_queue<ReleaseCallback, |
|  | std::vector<ReleaseCallback>, |
|  | std::greater<>> |
|  | ReleaseCallbackQueue; |
|  |  |
|  | SyncPointClientState(SyncPointManager\* sync\_point\_manager, |
|  | scoped\_refptr<SyncPointOrderData> order\_data, |
|  | CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id); |
|  |  |
|  | ~SyncPointClientState(); |
|  |  |
|  | std::vector<base::OnceClosure>DestroyAndReturnCallbacks() |
|  | LOCKS\_EXCLUDED(fence\_sync\_lock\_); |
|  |  |
|  | // Returns true if fence sync has been released. |
|  | boolIsFenceSyncReleased(uint64\_t release) LOCKS\_EXCLUDED(fence\_sync\_lock\_); |
|  |  |
|  | // Queues the callback to be called if the release is valid. If the release |
|  | // is invalid this function will return False and the callback will never |
|  | // be called. |
|  | boolWaitForRelease(uint64\_t release, |
|  | uint32\_t wait\_order\_num, |
|  | base::OnceClosure callback) |
|  | LOCKS\_EXCLUDED(fence\_sync\_lock\_); |
|  |  |
|  | // Does not release the fence sync, but releases callbacks waiting on that |
|  | // fence sync. |
|  | voidEnsureWaitReleased(uint64\_t release,uint64\_t callback\_id) |
|  | LOCKS\_EXCLUDED(fence\_sync\_lock\_); |
|  |  |
|  | voidEnsureFenceSyncReleased(uint64\_t release,ReleaseCause cause) |
|  | LOCKS\_EXCLUDED(fence\_sync\_lock\_); |
|  |  |
|  | // Sync point manager is guaranteed to exist in the lifetime of the client. |
|  | const raw\_ptr<SyncPointManager> sync\_point\_manager\_; |
|  |  |
|  | // Global order data where releases will originate from. |
|  | const scoped\_refptr<SyncPointOrderData> order\_data\_; |
|  |  |
|  | // Unique namespace/client id pair for this sync point client. |
|  | constCommandBufferNamespace namespace\_id\_; |
|  | constCommandBufferId command\_buffer\_id\_; |
|  |  |
|  | // Protects fence\_sync\_release\_, fence\_callback\_queue\_. |
|  | base::Lock fence\_sync\_lock\_; |
|  |  |
|  | base::AtomicFlag destroyed\_; |
|  |  |
|  | // Current fence sync release that has been signaled. |
|  | uint64\_t fence\_sync\_release\_ GUARDED\_BY(fence\_sync\_lock\_)=0; |
|  |  |
|  | // The fence sync release that has been signaled by clients, including both |
|  | // ReleaseCause::kExplicitClientRelease and |
|  | // ReleaseCause::kTaskCompletionRelease. |
|  | // It is always true that |
|  | // \`client\_fence\_sync\_release\_\` <= \`fence\_sync\_release\_\`. |
|  | // This variable is used to check that clients don't submit out of order |
|  | // releases. |
|  | uint64\_t client\_fence\_sync\_release\_ GUARDED\_BY(fence\_sync\_lock\_)=0; |
|  |  |
|  | // In well defined fence sync operations, fence syncs are released in order |
|  | // so simply having a priority queue for callbacks is enough. |
|  | ReleaseCallbackQueue release\_callback\_queue\_ GUARDED\_BY(fence\_sync\_lock\_); |
|  | }; |
|  |  |
|  | // This class manages the sync points, which allow cross-channel |
|  | // synchronization. |
|  | class GPU\_COMMAND\_BUFFER\_SERVICE\_EXPORT SyncPointManager{ |
|  | public: |
|  | SyncPointManager(); |
|  |  |
|  | SyncPointManager(constSyncPointManager&)=delete; |
|  | SyncPointManager&operator=(constSyncPointManager&)=delete; |
|  |  |
|  | ~SyncPointManager(); |
|  |  |
|  | scoped\_refptr<SyncPointOrderData>CreateSyncPointOrderData(); |
|  |  |
|  | scoped\_refptr<SyncPointClientState>CreateSyncPointClientState( |
|  | CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id, |
|  | SequenceId sequence\_id); |
|  |  |
|  | // Returns true if the sync token has been released or if the command |
|  | // buffer does not exist. |
|  | boolIsSyncTokenReleased(constSyncToken& sync\_token) LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // Returns the sequence ID that will release this sync token. |
|  | SequenceIdGetSyncTokenReleaseSequenceId(constSyncToken& sync\_token) |
|  | LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // Returns the global last processed order number. |
|  | uint32\_tGetProcessedOrderNum()const LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // // Returns the global last unprocessed order number. |
|  | uint32\_tGetUnprocessedOrderNum()const LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // If the wait is valid (sync token hasn't been processed or command buffer |
|  | // does not exist), the callback is queued to run when the sync point is |
|  | // released. If the wait is invalid, the callback is NOT run. The callback |
|  | // runs on the thread the sync point is released. Clients should use |
|  | // SyncPointClient::Wait because that uses order data to prevent deadlocks. |
|  | // |
|  | // Note: Should only be used to implement gpu::TaskGraph and its executors |
|  | // (e.g., gpu::Scheduler, gpu::BlockingSequenceRunner). |
|  | boolWait(constSyncToken& sync\_token, |
|  | SequenceId sequence\_id, |
|  | uint32\_t wait\_order\_num, |
|  | base::OnceClosure callback) LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // Used by SyncPointOrderData. |
|  | uint32\_tGenerateOrderNumber(); |
|  |  |
|  | // Is called by SyncPointOrderData::Destroy to remove \`order\_data\` from |
|  | // client\_state\_map\_. |
|  | voidRemoveSyncPointOrderData(scoped\_refptr<SyncPointOrderData> order\_data) |
|  | LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // Grabs any remaining callbacks in \|client\_state\|'s release queue, destroys |
|  | // \|client\_state\|, then runs those remaining callbacks. |
|  | voidDestroySyncPointClientState( |
|  | scoped\_refptr<SyncPointClientState> client\_state) |
|  | LOCKS\_EXCLUDED(lock\_, client\_state->fence\_sync\_lock\_); |
|  |  |
|  | // Ensures release count reaches \`release\`. |
|  | // |
|  | // Note: Should only be used to implement gpu::TaskGraph and its executors |
|  | // (e.g., gpu::Scheduler, gpu::BlockingSequenceRunner). |
|  | voidEnsureFenceSyncReleased(constSyncToken& release,ReleaseCause cause) |
|  | LOCKS\_EXCLUDED(lock\_); |
|  |  |
|  | // Whether to rely on gpu::TaskGraph (instead of SyncPointOrderData) to |
|  | // perform sync point validation. |
|  | bool graph\_validation\_enabled()const{return graph\_validation\_enabled\_;} |
|  |  |
|  | // There are debugging fatal logs to ensure that clients don't submit |
|  | // out-of-order releases. Tests that would like to explicitly test such |
|  | // invalid release sequences should use this flag to suppress those fatal |
|  | // logs. |
|  | // |
|  | // This method doesn't handle multi-thread access. Caller should set the flag |
|  | // early when no one is accessing this class from multiple threads. |
|  | void set\_suppress\_fatal\_log\_for\_testing(){ |
|  | suppress\_fatal\_log\_for\_testing\_ =true; |
|  | } |
|  |  |
|  | bool suppress\_fatal\_log\_for\_testing()const{ |
|  | return suppress\_fatal\_log\_for\_testing\_; |
|  | } |
|  |  |
|  | private: |
|  | usingClientStateMap= |
|  | base::flat\_map<CommandBufferId, scoped\_refptr<SyncPointClientState>>; |
|  |  |
|  | usingOrderDataMap= |
|  | base::flat\_map<SequenceId, scoped\_refptr<SyncPointOrderData>>; |
|  |  |
|  | scoped\_refptr<SyncPointOrderData>GetSyncPointOrderData( |
|  | SequenceId sequence\_id) EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  |  |
|  | scoped\_refptr<SyncPointClientState>GetSyncPointClientState( |
|  | CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id) EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  |  |
|  | // Internal version of GetSyncTokenReleaseSequenceId that requires lock to be |
|  | // acquired. |
|  | SequenceIdGetSyncTokenReleaseSequenceIdInternal(constSyncToken& sync\_token) |
|  | EXCLUSIVE\_LOCKS\_REQUIRED(lock\_); |
|  |  |
|  | // Order number is global for all clients. |
|  | base::AtomicSequenceNumber order\_num\_generator\_; |
|  |  |
|  | // The following are protected by \|lock\_\|. |
|  | // Map of command buffer id to client state for each namespace. |
|  | std::array<ClientStateMap, NUM\_COMMAND\_BUFFER\_NAMESPACES> client\_state\_maps\_ |
|  | GUARDED\_BY(lock\_); |
|  |  |
|  | // Map of sequence id to order data. |
|  | OrderDataMap order\_data\_map\_ GUARDED\_BY(lock\_); |
|  |  |
|  | SequenceId::Generator sequence\_id\_generator\_ GUARDED\_BY(lock\_); |
|  |  |
|  | base::MetricsSubSampler metrics\_subsampler\_ GUARDED\_BY(lock\_); |
|  |  |
|  | mutablebase::Lock lock\_; |
|  |  |
|  | constbool graph\_validation\_enabled\_ =false; |
|  |  |
|  | bool suppress\_fatal\_log\_for\_testing\_ =false; |
|  | }; |
|  |  |
|  | }// namespace gpu |
|  |  |
|  | #endif// GPU\_COMMAND\_BUFFER\_SERVICE\_SYNC\_POINT\_MANAGER\_H\_ |