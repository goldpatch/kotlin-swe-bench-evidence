# Verifier result — sonnet-1

Claude Code, Sonnet 5.5, run 1 (earlier wording, no Interface section)

- Reward: **0**
- Verifier wall time: 48 min 32 s
- Gradle: 3638 tests completed, 7 failed, 112 skipped; BUILD FAILED in 48m 3s
- JUnit XML (`all-testsuites.xml`, merged by the verifier): 3944 test cases, 7 failed, 116 skipped
- Last lines of the verifier output: see the end of `test-stdout.txt`

## The 14 fail-to-pass tests

| Test | Result |
|---|---|
| `IntentSyncTest` :: sync intent respects disabled media sync | FAIL |
| `IntentSyncTest` :: sync intent respects metered connection policy | FAIL |
| `IntentSyncTest` :: sync intent schedules collection and media independently of the finishing activity | FAIL |
| `IntentSyncWorkTest` :: destroying the handler cancels its pending work query | FAIL |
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

Other failing tests (outside the 14): 1: `com.ichi2.anki.IntentSyncWorkTest.sync intent opens DeckPicker when no sync is pending`

## Failure messages

### `com.ichi2.anki.IntentSyncTest.sync intent respects disabled media sync`

```
java.lang.AssertionError: Verification failed: call 1 of 1: Companion(object Companion).start(eq(com.ichi2.anki.DeckPicker@16a1e2b8), any<SyncAuth>(), eq(false))) was not called
	at io.mockk.impl.recording.states.VerifyingState.failIfNotPassed(VerifyingState.kt:65)
	at io.mockk.impl.recording.states.VerifyingState.recordingDone(VerifyingState.kt:39)
	at io.mockk.impl.recording.CommonCallRecorder.done(CommonCallRecorder.kt:50)
	at io.mockk.impl.eval.RecordedBlockEvaluator.record(RecordedBlockEvaluator.kt:63)
	at io.mockk.impl.eval.VerifyBlockEvaluator.verify(VerifyBlockEvaluator.kt:32)
	at io.mockk.MockKDsl.internalVerify(API.kt:128)
	at io.mockk.MockKKt.verify(MockK.kt:240)
	at io.mockk.MockKKt.verify$default(MockK.kt:230)
	at com.ichi2.anki.IntentSyncTest$sync intent respects disabled media sync$1.invokeSuspend(IntentSyncTest.kt:62)
	at com.ichi2.anki.IntentSyncTest$sync intent respects disabled media sync$1.invoke(IntentSyncTest.kt)
	at com.ichi2.anki.IntentSyncTest$sync intent respects disabled media sync$1.invoke(IntentSyncTest.kt)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invokeSuspend(DeckPickerTest.kt:2048)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invoke(DeckPickerTest.kt)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invoke(DeckPickerTest.kt)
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
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncTest.sync intent respects metered connection policy`

```
java.lang.AssertionError: sync must not open a confirmation dialog
Expected: sameInstance(<androidx.appcompat.app.AlertDialog@7cd92ed9>)
     but: was <androidx.appcompat.app.AlertDialog@2afe0d6>
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:20)
	at com.ichi2.anki.IntentSyncTest$sync intent respects metered connection policy$1.invokeSuspend(IntentSyncTest.kt:77)
	at com.ichi2.anki.IntentSyncTest$sync intent respects metered connection policy$1.invoke(IntentSyncTest.kt)
	at com.ichi2.anki.IntentSyncTest$sync intent respects metered connection policy$1.invoke(IntentSyncTest.kt)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invokeSuspend(DeckPickerTest.kt:2048)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invoke(DeckPickerTest.kt)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invoke(DeckPickerTest.kt)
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
	at kotlinx.coroutines.test.TestBuildersKt.runTest-8Mi8wO0(TestBuilders.kt:1)
	at kotlinx.coroutines.test.TestBuildersKt__TestBuildersKt.runTest-8Mi8wO0(TestBuilders.kt:167)
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncTest.sync intent schedules collection and media independently of the finishing activity`

```
java.lang.AssertionError: Verification failed: call 1 of 1: Companion(object Companion).start(eq(com.ichi2.anki.DeckPicker@79669f4), matcher<SyncAuth>(), eq(true))) was not called
	at io.mockk.impl.recording.states.VerifyingState.failIfNotPassed(VerifyingState.kt:65)
	at io.mockk.impl.recording.states.VerifyingState.recordingDone(VerifyingState.kt:39)
	at io.mockk.impl.recording.CommonCallRecorder.done(CommonCallRecorder.kt:50)
	at io.mockk.impl.eval.RecordedBlockEvaluator.record(RecordedBlockEvaluator.kt:63)
	at io.mockk.impl.eval.VerifyBlockEvaluator.verify(VerifyBlockEvaluator.kt:32)
	at io.mockk.MockKDsl.internalVerify(API.kt:128)
	at io.mockk.MockKKt.verify(MockK.kt:240)
	at io.mockk.MockKKt.verify$default(MockK.kt:230)
	at com.ichi2.anki.IntentSyncTest$sync intent schedules collection and media independently of the finishing activity$1.invokeSuspend(IntentSyncTest.kt:50)
	at com.ichi2.anki.IntentSyncTest$sync intent schedules collection and media independently of the finishing activity$1.invoke(IntentSyncTest.kt)
	at com.ichi2.anki.IntentSyncTest$sync intent schedules collection and media independently of the finishing activity$1.invoke(IntentSyncTest.kt)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invokeSuspend(DeckPickerTest.kt:2048)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invoke(DeckPickerTest.kt)
	at com.ichi2.anki.DeckPickerTestKt$deckPicker$1.invoke(DeckPickerTest.kt)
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
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.destroying the handler cancels its pending work query`

```
java.lang.AssertionError: 
Expected: <1>
     but: was <0>
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:20)
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:6)
	at com.ichi2.anki.IntentSyncWorkTest$destroying the handler cancels its pending work query$1$1.invokeSuspend(IntentSyncWorkTest.kt:122)
	at com.ichi2.anki.IntentSyncWorkTest$destroying the handler cancels its pending work query$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$destroying the handler cancels its pending work query$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest.withPendingSyncQuery(IntentSyncWorkTest.kt:141)
	at com.ichi2.anki.IntentSyncWorkTest.access$withPendingSyncQuery(IntentSyncWorkTest.kt:30)
	at com.ichi2.anki.IntentSyncWorkTest$destroying the handler cancels its pending work query$1.invokeSuspend(IntentSyncWorkTest.kt:118)
	at com.ichi2.anki.IntentSyncWorkTest$destroying the handler cancels its pending work query$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$destroying the handler cancels its pending work query$1.invoke(IntentSyncWorkTest.kt)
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
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.finishing the handler before the work query completes prevents navigation`

```
java.lang.AssertionError: 
Expected: <1>
     but: was <0>
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:20)
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:6)
	at com.ichi2.anki.IntentSyncWorkTest$finishing the handler before the work query completes prevents navigation$1$1.invokeSuspend(IntentSyncWorkTest.kt:105)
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
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.sync intent checks foreground sync after the work query completes`

```
java.lang.AssertionError: 
Expected: <1>
     but: was <0>
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:20)
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:6)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1.invokeSuspend(IntentSyncWorkTest.kt:68)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest.withPendingSyncQuery(IntentSyncWorkTest.kt:141)
	at com.ichi2.anki.IntentSyncWorkTest.access$withPendingSyncQuery(IntentSyncWorkTest.kt:30)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1.invokeSuspend(IntentSyncWorkTest.kt:64)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1.invoke(IntentSyncWorkTest.kt)
	at com.ichi2.anki.IntentSyncWorkTest$sync intent checks foreground sync after the work query completes$1.invoke(IntentSyncWorkTest.kt)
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
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.sync intent opens DeckPicker when no sync is pending`

```
java.lang.NullPointerException: Cannot invoke "android.content.Intent.getComponent()" because "intent" is null
	at com.ichi2.anki.IntentSyncWorkTest.sync intent opens DeckPicker when no sync is pending(IntentSyncWorkTest.kt:94)
	Suppressed: org.robolectric.android.internal.AndroidTestEnvironment$UnExecutedRunnablesException: Main looper has queued unexecuted runnables. This might be the cause of the test failure. You might need a shadowOf(Looper.getMainLooper()).idle() call.
```

