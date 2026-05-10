[chromium](https://chromium.googlesource.com/?format=HTML)/ [chromium](https://chromium.googlesource.com/chromium/)/ [src](https://chromium.googlesource.com/chromium/src/)/ [refs/heads/main](https://chromium.googlesource.com/chromium/src/+/refs/heads/main)/ [.](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/)/ [gpu](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu)/ [command\_buffer](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer)/ [service](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service)/sync\_point\_manager.cc

blob: 5b4f25622e37e9cb141a5c1e56723063331d7b58 \[ [file](https://chromium.googlesource.com/chromium/src/+/refs/heads/main/gpu/command_buffer/service/sync_point_manager.cc)\] \[ [edit](https://chromium-review.googlesource.com/admin/repos/edit/repo/chromium/src/branch/refs/heads/main/file/gpu/command_buffer/service/sync_point_manager.cc)\]

|     |     |
| --- | --- |
|  | // Copyright 2012 The Chromium Authors |
|  | // Use of this source code is governed by a BSD-style license that can be |
|  | // found in the LICENSE file. |
|  |  |
|  | #include"gpu/command\_buffer/service/sync\_point\_manager.h" |
|  |  |
|  | #include<limits.h> |
|  | #include<stddef.h> |
|  | #include<stdint.h> |
|  |  |
|  | #include"base/functional/bind.h" |
|  | #include"base/location.h" |
|  | #include"base/logging.h" |
|  | #include"base/memory/scoped\_refptr.h" |
|  | #include"base/metrics/histogram\_macros.h" |
|  | #include"base/synchronization/lock.h" |
|  | #include"base/trace\_event/trace\_event.h" |
|  | #include"gpu/config/gpu\_finch\_features.h" |
|  | #include"third\_party/perfetto/include/perfetto/tracing/track\_event\_args.h" |
|  |  |
|  | namespace gpu { |
|  | namespace{ |
|  | uint64\_tGenerateCallbackId(){ |
|  | static std::atomic\_uint64\_t next\_callback\_id{1u}; |
|  | return next\_callback\_id.fetch\_add(1, std::memory\_order\_relaxed); |
|  | } |
|  | }// namespace |
|  |  |
|  | SyncPointOrderData::OrderFence::OrderFence( |
|  | uint32\_t order, |
|  | uint64\_t release, |
|  | scoped\_refptr<SyncPointClientState> state, |
|  | uint64\_t callback\_id) |
|  | : order\_num(order), |
|  | fence\_release(release), |
|  | client\_state(std::move(state)), |
|  | callback\_id(callback\_id){} |
|  |  |
|  | SyncPointOrderData::OrderFence::OrderFence(constOrderFence& other)=default; |
|  |  |
|  | SyncPointOrderData::OrderFence::~OrderFence()=default; |
|  |  |
|  | SyncPointOrderData::SyncPointOrderData(SyncPointManager\* sync\_point\_manager, |
|  | SequenceId sequence\_id) |
|  | : sync\_point\_manager\_(sync\_point\_manager), sequence\_id\_(sequence\_id){ |
|  | // Creation could happen outside of GPU thread. |
|  | DETACH\_FROM\_THREAD(processing\_thread\_checker\_); |
|  | } |
|  |  |
|  | SyncPointOrderData::~SyncPointOrderData(){ |
|  | DCHECK(destroyed\_); |
|  | } |
|  |  |
|  | voidSyncPointOrderData::Destroy(){ |
|  | // Because of circular references between the SyncPointOrderData and |
|  | // SyncPointClientState, we must remove the references on destroy. Releasing |
|  | // the fence syncs in the order fence queue would be redundant at this point |
|  | // because they are assumed to be released on the destruction of the |
|  | // SyncPointClientState. |
|  | { |
|  | base::AutoLock lock(lock\_); |
|  | DCHECK(!destroyed\_); |
|  | destroyed\_ =true; |
|  | while(!order\_fence\_queue\_.empty()){ |
|  | order\_fence\_queue\_.pop(); |
|  | } |
|  | } |
|  | // Now what we've marked ourselves as destroyed\_, we can finally remove |
|  | // ourselves from the manager's map. |
|  | sync\_point\_manager\_->RemoveSyncPointOrderData(base::WrapRefCounted(this)); |
|  | } |
|  |  |
|  | uint32\_tSyncPointOrderData::GenerateUnprocessedOrderNumber(){ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | DCHECK(!destroyed\_); |
|  | last\_unprocessed\_order\_num\_ = sync\_point\_manager\_->GenerateOrderNumber(); |
|  | unprocessed\_order\_nums\_.push(last\_unprocessed\_order\_num\_); |
|  | return last\_unprocessed\_order\_num\_; |
|  | } |
|  |  |
|  | voidSyncPointOrderData::BeginProcessingOrderNumber(uint32\_t order\_num){ |
|  | DCHECK(processing\_thread\_checker\_.CalledOnValidThread()); |
|  | DCHECK\_GE(order\_num, current\_order\_num\_); |
|  | // Use thread-safe accessors here because \|processed\_order\_num\_\| and |
|  | // \|unprocessed\_order\_num\_\| are protected by a lock. |
|  | DCHECK\_GT(order\_num, processed\_order\_num()); |
|  | DCHECK\_LE(order\_num, unprocessed\_order\_num()); |
|  | current\_order\_num\_ = order\_num; |
|  | paused\_ =false; |
|  | } |
|  |  |
|  | voidSyncPointOrderData::PauseProcessingOrderNumber(uint32\_t order\_num){ |
|  | DCHECK(processing\_thread\_checker\_.CalledOnValidThread()); |
|  | DCHECK\_EQ(current\_order\_num\_, order\_num); |
|  | DCHECK(!paused\_); |
|  | paused\_ =true; |
|  | } |
|  |  |
|  | voidSyncPointOrderData::FinishProcessingOrderNumber(uint32\_t order\_num){ |
|  | DCHECK(processing\_thread\_checker\_.CalledOnValidThread()); |
|  | DCHECK\_EQ(current\_order\_num\_, order\_num); |
|  | DCHECK(!paused\_); |
|  |  |
|  | // Catch invalid waits which were waiting on fence syncs that do not exist. |
|  | // When we end processing an order number, we should release any fence syncs |
|  | // which were suppose to be released during this order number. |
|  | // Release without the lock to avoid possible deadlocks. |
|  | std::vector<OrderFence> ensure\_releases; |
|  | { |
|  | base::AutoLock auto\_lock(lock\_); |
|  | DCHECK\_GT(order\_num, processed\_order\_num\_); |
|  | processed\_order\_num\_ = order\_num; |
|  |  |
|  | DCHECK(!unprocessed\_order\_nums\_.empty()); |
|  | DCHECK\_EQ(order\_num, unprocessed\_order\_nums\_.front()); |
|  | unprocessed\_order\_nums\_.pop(); |
|  |  |
|  | if(!sync\_point\_manager\_->graph\_validation\_enabled()){ |
|  | uint32\_t next\_order\_num =0; |
|  | if(!unprocessed\_order\_nums\_.empty()){ |
|  | next\_order\_num = unprocessed\_order\_nums\_.front(); |
|  | } |
|  |  |
|  | while(!order\_fence\_queue\_.empty()){ |
|  | constOrderFence& order\_fence = order\_fence\_queue\_.top(); |
|  | // It's possible for the fence's order number to equal next order |
|  | // number. This happens when the wait was enqueued with an order number |
|  | // greater than the last unprocessed order number. So don't release the |
|  | // fence yet. |
|  | if(!next\_order\_num \|\| order\_fence.order\_num < next\_order\_num){ |
|  | ensure\_releases.push\_back(order\_fence); |
|  | order\_fence\_queue\_.pop(); |
|  | continue; |
|  | } |
|  | break; |
|  | } |
|  | } |
|  | } |
|  |  |
|  | for(OrderFence& order\_fence : ensure\_releases){ |
|  | order\_fence.client\_state->EnsureWaitReleased(order\_fence.fence\_release, |
|  | order\_fence.callback\_id); |
|  | } |
|  | } |
|  |  |
|  | uint64\_tSyncPointOrderData::ValidateReleaseOrderNumber( |
|  | scoped\_refptr<SyncPointClientState> client\_state, |
|  | uint32\_t wait\_order\_num, |
|  | uint64\_t fence\_release){ |
|  | client\_state->fence\_sync\_lock\_.AssertAcquired();// Can't statically check. |
|  | base::AutoLock lock(lock\_); |
|  |  |
|  | if(destroyed\_) |
|  | return0; |
|  |  |
|  | if(sync\_point\_manager\_->graph\_validation\_enabled()){ |
|  | returnGenerateCallbackId(); |
|  | } |
|  |  |
|  | // We should have unprocessed order numbers which could potentially release |
|  | // this fence. |
|  | if(unprocessed\_order\_nums\_.empty()){ |
|  | return0; |
|  | } |
|  |  |
|  | // We should have an unprocessed order number lower than the wait order |
|  | // number for the wait to be valid. It's not possible for wait order number to |
|  | // equal next unprocessed order number, but we handle that defensively. |
|  | if(wait\_order\_num <= unprocessed\_order\_nums\_.front()){ |
|  | return0; |
|  | } |
|  |  |
|  | // So far it could be valid, but add an order fence guard to be sure it |
|  | // gets released eventually. |
|  | uint32\_t expected\_order\_num = |
|  | std::min(unprocessed\_order\_nums\_.back(), wait\_order\_num); |
|  | uint64\_t callback\_id =GenerateCallbackId(); |
|  | order\_fence\_queue\_.emplace(expected\_order\_num, fence\_release, |
|  | std::move(client\_state), callback\_id); |
|  | return callback\_id; |
|  | } |
|  |  |
|  | SyncPointClientState::ReleaseCallback::ReleaseCallback( |
|  | uint64\_t release, |
|  | base::OnceClosure callback, |
|  | uint64\_t callback\_id) |
|  | : release\_count(release), |
|  | callback\_closure(std::move(callback)), |
|  | callback\_id(callback\_id){} |
|  |  |
|  | SyncPointClientState::ReleaseCallback::ReleaseCallback( |
|  | ReleaseCallback&& other)=default; |
|  |  |
|  | SyncPointClientState::ReleaseCallback::~ReleaseCallback()=default; |
|  |  |
|  | SyncPointClientState::SyncPointClientState( |
|  | SyncPointManager\* sync\_point\_manager, |
|  | scoped\_refptr<SyncPointOrderData> order\_data, |
|  | CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id) |
|  | : sync\_point\_manager\_(sync\_point\_manager), |
|  | order\_data\_(std::move(order\_data)), |
|  | namespace\_id\_(namespace\_id), |
|  | command\_buffer\_id\_(command\_buffer\_id){} |
|  |  |
|  | SyncPointClientState::~SyncPointClientState(){ |
|  | DCHECK\_EQ(UINT64\_MAX, fence\_sync\_release\_); |
|  | } |
|  |  |
|  | voidSyncPointClientState::Destroy(){ |
|  | sync\_point\_manager\_->DestroySyncPointClientState(base::WrapRefCounted(this)); |
|  | } |
|  |  |
|  | std::vector<base::OnceClosure> |
|  | SyncPointClientState::DestroyAndReturnCallbacks(){ |
|  | base::AutoLock lock(fence\_sync\_lock\_); |
|  | DCHECK(!destroyed\_.IsSet()); |
|  | destroyed\_.Set(); |
|  | std::vector<base::OnceClosure> callbacks; |
|  | callbacks.reserve(release\_callback\_queue\_.size()); |
|  | while(!release\_callback\_queue\_.empty()){ |
|  | callbacks.push\_back( |
|  | std::move(const\_cast<ReleaseCallback&>(release\_callback\_queue\_.top()) |
|  | .callback\_closure)); |
|  | release\_callback\_queue\_.pop(); |
|  | } |
|  | fence\_sync\_release\_ = UINT64\_MAX; |
|  | return callbacks; |
|  | } |
|  |  |
|  | boolSyncPointClientState::IsFenceSyncReleased(uint64\_t release){ |
|  | base::AutoLock lock(fence\_sync\_lock\_); |
|  | return release <= fence\_sync\_release\_; |
|  | } |
|  |  |
|  | boolSyncPointClientState::WaitForRelease(uint64\_t release, |
|  | uint32\_t wait\_order\_num, |
|  | base::OnceClosure callback){ |
|  | // Lock must be held the whole time while we validate otherwise it could be |
|  | // released while we are checking. |
|  | base::AutoLock auto\_lock(fence\_sync\_lock\_); |
|  |  |
|  | // Already released, do not run the callback. |
|  | if(release <= fence\_sync\_release\_) |
|  | returnfalse; |
|  |  |
|  | uint64\_t callback\_id = |
|  | order\_data\_->ValidateReleaseOrderNumber(this, wait\_order\_num, release); |
|  | if(callback\_id){ |
|  | // Add the callback which will be called upon release. |
|  | TRACE\_EVENT("gpu,toplevel.flow","SyncToken::Wait", |
|  | perfetto::Flow::ProcessScoped(callback\_id,"SyncToken")); |
|  | release\_callback\_queue\_.emplace(release, std::move(callback), callback\_id); |
|  | returntrue; |
|  | } |
|  |  |
|  | DLOG(ERROR) |
|  | <<"Client waiting on non-existent sync token or sequence destroyed"; |
|  | returnfalse; |
|  | } |
|  |  |
|  | voidSyncPointClientState::EnsureFenceSyncReleased(uint64\_t release, |
|  | ReleaseCause cause){ |
|  | // Call callbacks without the lock to avoid possible deadlocks. |
|  | std::vector<ReleaseCallback> callback\_list; |
|  | { |
|  | base::AutoLock auto\_lock(fence\_sync\_lock\_); |
|  |  |
|  | // Check that in the ReleaseCause::kExplicitClientRelease case, the |
|  | // release count must be larger than previously-seen release count from the |
|  | // client. |
|  | // |
|  | // For the ReleaseCause::kTaskCompletionRelease case, we relax the check a |
|  | // little bit to allow the release count to be "no less than" |
|  | // previously-seen release count from the client. That is because currently |
|  | // for some clients consecutive tasks may specify the same task release |
|  | // number, if no new fence sync is inserted. |
|  | // |
|  | // Please also note that if forceful release has happened to resolve invalid |
|  | // waits, the current \`fence\_sync\_release\_\` may be larger than \`release\`. |
|  | if((cause ==ReleaseCause::kExplicitClientRelease && |
|  | release <= client\_fence\_sync\_release\_)\|\| |
|  | (cause ==ReleaseCause::kTaskCompletionRelease && |
|  | release < client\_fence\_sync\_release\_)){ |
|  | staticconstexprchar error\_message\[\]= |
|  | "Client attempted to release a fence sync that has been released."; |
|  | if(!sync\_point\_manager\_->suppress\_fatal\_log\_for\_testing()){ |
|  | LOG(DFATAL)<< error\_message; |
|  | }else{ |
|  | LOG(ERROR)<< error\_message; |
|  | } |
|  | } |
|  |  |
|  | if(cause ==ReleaseCause::kExplicitClientRelease \|\| |
|  | cause ==ReleaseCause::kTaskCompletionRelease){ |
|  | client\_fence\_sync\_release\_ = release; |
|  | } |
|  |  |
|  | if(release <= fence\_sync\_release\_){ |
|  | DCHECK(release\_callback\_queue\_.empty()\|\| |
|  | release\_callback\_queue\_.top().release\_count > release); |
|  | return; |
|  | } |
|  | fence\_sync\_release\_ = release; |
|  |  |
|  | while(!release\_callback\_queue\_.empty()&& |
|  | release\_callback\_queue\_.top().release\_count <= release){ |
|  | ReleaseCallback& release\_callback = |
|  | const\_cast<ReleaseCallback&>(release\_callback\_queue\_.top()); |
|  | callback\_list.emplace\_back(std::move(release\_callback)); |
|  | release\_callback\_queue\_.pop(); |
|  | } |
|  | } |
|  |  |
|  | for(ReleaseCallback& callback : callback\_list){ |
|  | TRACE\_EVENT("gpu,toplevel.flow","SyncToken::Release", |
|  | perfetto::TerminatingFlow::ProcessScoped(callback.callback\_id, |
|  | "SyncToken")); |
|  | std::move(callback.callback\_closure).Run(); |
|  | } |
|  | } |
|  |  |
|  | voidSyncPointClientState::EnsureWaitReleased(uint64\_t release, |
|  | uint64\_t callback\_id){ |
|  | // This method should not be called if graph-based validation is enabled. |
|  | DCHECK(!sync\_point\_manager\_->graph\_validation\_enabled()); |
|  |  |
|  | // Call callbacks without the lock to avoid possible deadlocks. |
|  | base::OnceClosure callback; |
|  |  |
|  | { |
|  | base::AutoLock auto\_lock(fence\_sync\_lock\_); |
|  | if(release <= fence\_sync\_release\_) |
|  | return; |
|  |  |
|  | std::vector<ReleaseCallback> popped\_callbacks; |
|  | popped\_callbacks.reserve(release\_callback\_queue\_.size()); |
|  |  |
|  | while(!release\_callback\_queue\_.empty()&& |
|  | release\_callback\_queue\_.top().release\_count <= release){ |
|  | ReleaseCallback& top\_item = |
|  | const\_cast<ReleaseCallback&>(release\_callback\_queue\_.top()); |
|  | if(top\_item.release\_count == release && |
|  | top\_item.callback\_id == callback\_id){ |
|  | // Call the callback, and discard this item from the callback queue. |
|  | callback = std::move(top\_item.callback\_closure); |
|  | }else{ |
|  | // Store the item to be placed back into the callback queue later. |
|  | popped\_callbacks.emplace\_back(std::move(top\_item)); |
|  | } |
|  | release\_callback\_queue\_.pop(); |
|  | } |
|  |  |
|  | // Add back in popped items. |
|  | for(ReleaseCallback& popped\_callback : popped\_callbacks){ |
|  | release\_callback\_queue\_.emplace(std::move(popped\_callback)); |
|  | } |
|  | } |
|  |  |
|  | if(callback){ |
|  | // This effectively releases the wait without releasing the fence. |
|  | DLOG(ERROR)<<"Client did not release sync token as expected"; |
|  | TRACE\_EVENT( |
|  | "gpu,toplevel.flow","SyncToken::ForceEndWait", |
|  | perfetto::TerminatingFlow::ProcessScoped(callback\_id,"SyncToken")); |
|  | std::move(callback).Run(); |
|  | } |
|  | } |
|  |  |
|  | SyncPointManager::SyncPointManager() |
|  | : graph\_validation\_enabled\_(features::IsSyncPointGraphValidationEnabled()){ |
|  | // Order number 0 is treated as invalid, so increment the generator and return |
|  | // positive order numbers in GenerateOrderNumber() from now on. |
|  | order\_num\_generator\_.GetNext(); |
|  | } |
|  |  |
|  | SyncPointManager::~SyncPointManager(){ |
|  | DCHECK(order\_data\_map\_.empty()); |
|  | for(constClientStateMap& client\_state\_map : client\_state\_maps\_) |
|  | DCHECK(client\_state\_map.empty()); |
|  | } |
|  |  |
|  | scoped\_refptr<SyncPointOrderData>SyncPointManager::CreateSyncPointOrderData(){ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | SequenceId sequence\_id = sequence\_id\_generator\_.GenerateNextId(); |
|  | scoped\_refptr<SyncPointOrderData> order\_data = |
|  | newSyncPointOrderData(this, sequence\_id); |
|  | DCHECK(!order\_data\_map\_.count(sequence\_id)); |
|  | order\_data\_map\_.insert(std::make\_pair(sequence\_id, order\_data)); |
|  | return order\_data; |
|  | } |
|  |  |
|  | voidSyncPointManager::RemoveSyncPointOrderData( |
|  | scoped\_refptr<SyncPointOrderData> order\_data){ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | // destroyed\_ is the flag used to check the validity of SyncPointOrderData. It |
|  | // must be destroyed before removing it from order\_data\_map\_. |
|  | DCHECK(TS\_UNCHECKED\_READ(order\_data->destroyed\_)); |
|  | constint num\_erased = order\_data\_map\_.erase(order\_data->sequence\_id()); |
|  | DCHECK\_EQ(num\_erased,1); |
|  | } |
|  |  |
|  | scoped\_refptr<SyncPointClientState> |
|  | SyncPointManager::CreateSyncPointClientState( |
|  | CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id, |
|  | SequenceId sequence\_id){ |
|  | base::AutoLock auto\_lock(lock\_); |
|  |  |
|  | scoped\_refptr<SyncPointOrderData> order\_data = |
|  | GetSyncPointOrderData(sequence\_id); |
|  | scoped\_refptr<SyncPointClientState> client\_state =newSyncPointClientState( |
|  | this, order\_data, namespace\_id, command\_buffer\_id); |
|  |  |
|  | DCHECK\_GE(namespace\_id,0); |
|  | DCHECK\_LT(static\_cast<size\_t>(namespace\_id), std::size(client\_state\_maps\_)); |
|  | constauto\[\_, inserted\]= client\_state\_maps\_\[namespace\_id\].insert( |
|  | std::make\_pair(command\_buffer\_id, client\_state)); |
|  | CHECK(inserted); |
|  |  |
|  | return client\_state; |
|  | } |
|  |  |
|  | voidSyncPointManager::DestroySyncPointClientState( |
|  | scoped\_refptr<SyncPointClientState> client\_state){ |
|  | std::vector<base::OnceClosure> callbacks; |
|  | // First, destroy the client state (which marks it as destroyed). Its pending |
|  | // callbacks will be executed after we remove the client state from our map. |
|  | { |
|  | base::AutoLock lock(lock\_); |
|  | callbacks = client\_state->DestroyAndReturnCallbacks(); |
|  | constCommandBufferNamespace namespace\_id = client\_state->namespace\_id(); |
|  | constCommandBufferId command\_buffer\_id = client\_state->command\_buffer\_id(); |
|  | DCHECK\_GE(namespace\_id,0); |
|  | DCHECK\_LT(static\_cast<size\_t>(namespace\_id), std::size(client\_state\_maps\_)); |
|  | DCHECK(client\_state\_maps\_\[namespace\_id\].count(command\_buffer\_id)); |
|  | client\_state\_maps\_\[namespace\_id\].erase(command\_buffer\_id); |
|  | } |
|  | // At this point, if SyncPointClientState::Wait is called, it will (correctly) |
|  | // return false because client\_state is removed from our map. It is safe to |
|  | // call the callbacks. |
|  | for(auto& closure : callbacks){ |
|  | std::move(closure).Run(); |
|  | } |
|  | } |
|  |  |
|  | voidSyncPointManager::EnsureFenceSyncReleased(constSyncToken& release, |
|  | ReleaseCause cause){ |
|  | scoped\_refptr<SyncPointClientState> client\_state; |
|  | { |
|  | base::AutoLock lock(lock\_); |
|  |  |
|  | if(metrics\_subsampler\_.ShouldSample(0.01)){ |
|  | if(graph\_validation\_enabled\_){ |
|  | UMA\_HISTOGRAM\_ENUMERATION("GPU.FenceSyncRelease.GraphValidation.Cause", |
|  | cause); |
|  | }else{ |
|  | UMA\_HISTOGRAM\_ENUMERATION("GPU.FenceSyncRelease.OrderValidation.Cause", |
|  | cause); |
|  | } |
|  | } |
|  |  |
|  | if(cause ==ReleaseCause::kForceRelease){ |
|  | if(graph\_validation\_enabled\_){ |
|  | UMA\_HISTOGRAM\_ENUMERATION( |
|  | "GPU.FenceSyncRelease.GraphValidation.ForceReleaseNamespace", |
|  | release.namespace\_id(), |
|  | CommandBufferNamespace::NUM\_COMMAND\_BUFFER\_NAMESPACES); |
|  | }else{ |
|  | NOTREACHED()<<"ReleaseCause::kForceRelease is only used in " |
|  | "graph-based validation."; |
|  | } |
|  | } |
|  |  |
|  | client\_state =GetSyncPointClientState(release.namespace\_id(), |
|  | release.command\_buffer\_id()); |
|  | } |
|  | if(client\_state){ |
|  | // This must be called without holding \`lock\_\`, because it may call release |
|  | // callbacks which are not supposed to be called under \`lock\_\`. |
|  | client\_state->EnsureFenceSyncReleased(release.release\_count(), cause); |
|  | } |
|  | } |
|  |  |
|  | boolSyncPointManager::IsSyncTokenReleased(constSyncToken& sync\_token){ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | scoped\_refptr<SyncPointClientState> release\_state =GetSyncPointClientState( |
|  | sync\_token.namespace\_id(), sync\_token.command\_buffer\_id()); |
|  | // release\_state can't be destroyed while we hold lock\_. |
|  | if(release\_state) |
|  | return release\_state->IsFenceSyncReleased(sync\_token.release\_count()); |
|  | returntrue; |
|  | } |
|  |  |
|  | SequenceIdSyncPointManager::GetSyncTokenReleaseSequenceId( |
|  | constSyncToken& sync\_token){ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | returnGetSyncTokenReleaseSequenceIdInternal(sync\_token); |
|  | } |
|  |  |
|  | SequenceIdSyncPointManager::GetSyncTokenReleaseSequenceIdInternal( |
|  | constSyncToken& sync\_token){ |
|  | scoped\_refptr<SyncPointClientState> client\_state =GetSyncPointClientState( |
|  | sync\_token.namespace\_id(), sync\_token.command\_buffer\_id()); |
|  | if(client\_state){ |
|  | return client\_state->sequence\_id(); |
|  | } |
|  | returnSequenceId(); |
|  | } |
|  |  |
|  | uint32\_tSyncPointManager::GetProcessedOrderNum()const{ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | uint32\_t processed\_order\_num =0; |
|  | for(constauto& kv : order\_data\_map\_){ |
|  | processed\_order\_num = |
|  | std::max(processed\_order\_num, kv.second->processed\_order\_num()); |
|  | } |
|  | return processed\_order\_num; |
|  | } |
|  |  |
|  | uint32\_tSyncPointManager::GetUnprocessedOrderNum()const{ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | uint32\_t unprocessed\_order\_num =0; |
|  | for(constauto& kv : order\_data\_map\_){ |
|  | unprocessed\_order\_num = |
|  | std::max(unprocessed\_order\_num, kv.second->unprocessed\_order\_num()); |
|  | } |
|  | return unprocessed\_order\_num; |
|  | } |
|  |  |
|  | boolSyncPointManager::Wait(constSyncToken& sync\_token, |
|  | SequenceId sequence\_id, |
|  | uint32\_t wait\_order\_num, |
|  | base::OnceClosure callback){ |
|  | base::AutoLock auto\_lock(lock\_); |
|  | if(sequence\_id ==GetSyncTokenReleaseSequenceIdInternal(sync\_token)){ |
|  | returnfalse; |
|  | } |
|  |  |
|  | scoped\_refptr<SyncPointClientState> release\_state =GetSyncPointClientState( |
|  | sync\_token.namespace\_id(), sync\_token.command\_buffer\_id()); |
|  | if(release\_state && |
|  | release\_state->WaitForRelease(sync\_token.release\_count(), wait\_order\_num, |
|  | std::move(callback))){ |
|  | returntrue; |
|  | } |
|  | // Do not run callback if wait is invalid. |
|  | returnfalse; |
|  | } |
|  |  |
|  | uint32\_tSyncPointManager::GenerateOrderNumber(){ |
|  | return order\_num\_generator\_.GetNext(); |
|  | } |
|  |  |
|  | scoped\_refptr<SyncPointClientState>SyncPointManager::GetSyncPointClientState( |
|  | CommandBufferNamespace namespace\_id, |
|  | CommandBufferId command\_buffer\_id){ |
|  | if(namespace\_id >=0){ |
|  | DCHECK\_LT(static\_cast<size\_t>(namespace\_id), std::size(client\_state\_maps\_)); |
|  | ClientStateMap& client\_state\_map = client\_state\_maps\_\[namespace\_id\]; |
|  | auto it = client\_state\_map.find(command\_buffer\_id); |
|  | if(it != client\_state\_map.end()) |
|  | return it->second; |
|  | } |
|  | returnnullptr; |
|  | } |
|  |  |
|  | scoped\_refptr<SyncPointOrderData>SyncPointManager::GetSyncPointOrderData( |
|  | SequenceId sequence\_id){ |
|  | auto it = order\_data\_map\_.find(sequence\_id); |
|  | if(it != order\_data\_map\_.end()) |
|  | return it->second; |
|  | returnnullptr; |
|  | } |
|  |  |
|  | }// namespace gpu |