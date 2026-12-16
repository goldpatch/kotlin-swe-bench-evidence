# Verifier result — opus-2

Claude Code, Opus 5.5, run 2 (committed wording)

- Reward: **0**
- Verifier wall time: 49 min 56 s
- Gradle: 3645 tests completed, 2 failed, 112 skipped; BUILD FAILED in 49m 29s
- JUnit XML (`all-testsuites.xml`, merged by the verifier): 3951 test cases, 2 failed, 116 skipped
- Last lines of the verifier output: see the end of `test-stdout.txt`

## The 14 fail-to-pass tests

| Test | Result |
|---|---|
| `IntentSyncTest` :: sync intent respects disabled media sync | PASS |
| `IntentSyncTest` :: sync intent respects metered connection policy | PASS |
| `IntentSyncTest` :: sync intent schedules collection and media independently of the finishing activity | PASS |
| `IntentSyncWorkTest` :: destroying the handler cancels its pending work query | PASS |
| `IntentSyncWorkTest` :: finishing the handler before the work query completes prevents navigation | FAIL |
| `IntentSyncWorkTest` :: sync intent checks foreground sync after the work query completes | FAIL |
| `IntentSyncWorkTest` :: sync intent leaves foreground collection sync intact | PASS |
| `IntentSyncWorkTest` :: sync intent leaves pending background sync intact | PASS |
| `SyncWorkerFullSyncTest` :: automatic full sync follows direction and media preference | PASS |
| `SyncWorkerFullSyncTest` :: backup failure prevents full download | PASS |
| `SyncWorkerFullSyncTest` :: failed full sync reopens the collection without starting media | PASS |
| `SyncWorkerTest` :: cancelled sync advances the retry timestamp | PASS |
| `SyncWorkerTest` :: failed sync advances the retry timestamp | PASS |
| `SyncWorkerTest` :: failed sync still advances the retry timestamp when notifications are disabled | PASS |

Other failing tests (outside the 14): 0

## Failure messages

### `com.ichi2.anki.IntentSyncWorkTest.finishing the handler before the work query completes prevents navigation`

```
java.lang.AssertionError: a finishing handler must not launch DeckPicker
Expected: null
     but: was <Intent { act=com.ichi2.anki.DO_SYNC flg=0x4000000 xflg=0x4 cmp=com.ichi2.anki.debug/com.ichi2.anki.DeckPicker }>
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:20)
	at com.ichi2.anki.IntentSyncWorkTest$finishing the handler before the work query completes prevents navigation$1$1.invokeSuspend(IntentSyncWorkTest.kt:110)
	at com.ichi2.anki.IntentSyncWorkTest$finishing the handler before the work query completes prevents navigation$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$finishing the handler before the work query completes prevents navigation$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest.withPendingSyncQuery(IntentSyncWorkTest.kt:141)
	at com.ichi2.anki.IntentSyncWorkTest.access$withPendingSyncQuery(IntentSyncWorkTest.kt:30)
	at com.ichi2.anki.IntentSyncWorkTest$finishing the handler before the work query completes prevents navigation$1.invokeSuspend(IntentSyncWorkTest.kt:101)
	at com.ichi2.anki.IntentSyncWorkTest$finishing the handler before the work query completes prevents navigation$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$finishing the handler before the work query completes prevents navigation$1.invoke(IntentSyncWorkTest.kt)
	at kotlinx.coroutines.test.TestBuildersKt__TestBuildersKt$runTest$2$1$1.invokeSuspend(TestBuilders.kt:317)
	at kotlin.coroutines.jvm.internal.BaseContinuationImpl.resumeWith(ContinuationImpl.kt:34)
	at kotlinx.coroutines.DispatchedTask.run(DispatchedTask.kt:100)
	at kotlinx.coroutines.test.TestDispatcher.processEvent$kotlinx_coroutines_test(TestDispatcher.kt:24)
	at kotlinx.coroutines.test.TestCoroutineScheduler.tryRunNextTaskUnless$kotlinx_coroutines_test(TestCoroutineScheduler.kt:98)
	at kotlinx.coroutines.test.TestBuildersKt__TestBuildersKt$runTest$2$1$workRunner$1.invokeSuspend(TestBuilders.kt:326)
	at kotlin.coroutines.jvm.internal.BaseContinuationImpl.resumeWith(ContinuationImpl.kt:34)
	at kotlinx.coroutines.DispatchedTask.run(DispatchedTask.kt:100)
	at kotlinx.coroutines.EventLoopImplBase.processNextEvent(EventLoop.common.kt:256)
	at kotlinx.coroutines.BlockingCoroutine.joinBlocking(Builders.kt:54)
	at kotlinx.coroutines.BuildersKt__BuildersKt.runBlockingImpl(Builders.kt:30)
	at kotlinx.coroutines.BuildersKt.runBlockingImpl(Unknown Source)
	at kotlinx.coroutines.BuildersKt__Builders_concurrentKt.runBlockingK(Builders.concurrent.kt:172)
	at kotlinx.coroutines.BuildersKt.runBlockingK(Unknown Source)
	at kotlinx.coroutines.BuildersKt__Builders_concurrentKt.runBlockingK$default(Builders.concurrent.kt:157)
	at kotlinx.coroutines.BuildersKt.runBlockingK$default(Unknown Source)
	at kotlinx.coroutines.test.TestBuildersJvmKt.createTestResult(TestBuildersJvm.kt:10)
	at kotlinx.coroutines.test.TestBuildersKt__TestBuildersKt.runTest-8Mi8wO0(TestBuilders.kt:309)
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.sync intent checks foreground sync after the work query completes`

```
java.lang.AssertionError: a new foreground sync must prevent navigation
Expected: null
     but: was <Intent { act=com.ichi2.anki.DO_SYNC flg=0x4000000 xflg=0x4 cmp=com.ichi2.anki.debug/com.ichi2.anki.DeckPicker }>
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:20)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1$1$1.invokeSuspend(IntentSyncWorkTest.kt:74)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.CollectionManager$withLeaseForTest$2.invokeSuspend(CollectionManager.kt:228)
	at com.ichi2.anki.CollectionManager$withLeaseForTest$2.invoke(CollectionManager.kt)
	at com.ichi2.anki.CollectionManager$withLeaseForTest$2.invoke(CollectionManager.kt)
	at com.ichi2.anki.CollectionLeaseManager$withLease$3$1.invokeSuspend(CollectionLeaseManager.kt:70)
	at com.ichi2.anki.CollectionLeaseManager$withLease$3$1.invoke(CollectionLeaseManager.kt)
	at com.ichi2.anki.CollectionLeaseManager$withLease$3$1.invoke(CollectionLeaseManager.kt)
	at kotlinx.coroutines.intrinsics.UndispatchedKt.startUndispatched(Undispatched.kt:66)
	at kotlinx.coroutines.intrinsics.UndispatchedKt.startUndispatchedOrReturn(Undispatched.kt:43)
	at kotlinx.coroutines.CoroutineScopeKt.coroutineScope(CoroutineScope.kt:848)
	at com.ichi2.anki.CollectionLeaseManager.withLease(CollectionLeaseManager.kt:52)
	at com.ichi2.anki.CollectionLeaseManager.withLease$default(CollectionLeaseManager.kt:46)
	at com.ichi2.anki.CollectionManager.withLeaseForTest(CollectionManager.kt:227)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1.invokeSuspend(IntentSyncWorkTest.kt:70)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest.withPendingSyncQuery(IntentSyncWorkTest.kt:141)
	at com.ichi2.anki.IntentSyncWorkTest.access$withPendingSyncQuery(IntentSyncWorkTest.kt:30)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1.invokeSuspend(IntentSyncWorkTest.kt:64)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1.invoke(IntentSyncWorkTest.kt)
	at kotlinx.coroutines.test.TestBuildersKt__TestBuildersKt$runTest$2$1$1.invokeSuspend(TestBuilders.kt:317)
	at _COROUTINE._BOUNDARY._(CoroutineDebugging.kt:42)
	at com.ichi2.anki.CollectionLeaseManager.withLease(CollectionLeaseManager.kt:52)
[... stack trace truncated ...]
```

