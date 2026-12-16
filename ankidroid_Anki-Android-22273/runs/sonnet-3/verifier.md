# Verifier result — sonnet-3

Claude Code, Sonnet 5.5, run 3 (earlier wording, no Interface section)

- Reward: **0**
- Verifier wall time: 53 min 13 s
- Gradle: 3638 tests completed, 8 failed, 112 skipped; BUILD FAILED in 52m 45s
- JUnit XML (`all-testsuites.xml`, merged by the verifier): 3944 test cases, 8 failed, 116 skipped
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
| `IntentSyncWorkTest` :: sync intent leaves pending background sync intact | FAIL |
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
java.lang.AssertionError: Verification failed: call 1 of 1: Companion(object Companion).start(eq(com.ichi2.anki.DeckPicker@21aa823a), any<SyncAuth>(), eq(false))) was not called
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
Expected: sameInstance(<androidx.appcompat.app.AlertDialog@234fec7a>)
     but: was <androidx.appcompat.app.AlertDialog@1958627c>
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
java.lang.AssertionError: Verification failed: call 1 of 1: Companion(object Companion).start(eq(com.ichi2.anki.DeckPicker@50a4783a), matcher<SyncAuth>(), eq(true))) was not called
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
org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	io.mockk.MockKException: no answer found for WorkManager(#4).cancelUniqueWork(sync) among the configured answers: (WorkManager(#4).getWorkInfosForUniqueWorkFlow(eq(sync))))
	java.lang.AssertionError: Robolectric leftover activities after test "destroying the handler cancels its pending work query": [com.ichi2.anki.IntentHandler]. Close ActivityControllers in the test that created them (saveControllerForCleanup / ActivityController.use / close). Retained AppCompat delegates can recreate activities on later night-mode changes.
	at org.robolectric.internal.SandboxTestRunner.access$000(SandboxTestRunner.java:64)
	at org.robolectric.internal.SandboxTestRunner$4.evaluate(SandboxTestRunner.java:294)
	at org.robolectric.internal.SandboxTestRunner$2.evaluate(SandboxTestRunner.java:260)
	at org.robolectric.internal.SandboxTestRunner$3.lambda$evaluate$0(SandboxTestRunner.java:280)
	at org.robolectric.internal.bytecode.Sandbox.lambda$runOnMainThreadWithClassLoader$1(Sandbox.java:112)
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:317)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1144)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:642)
	at java.base/java.lang.Thread.run(Thread.java:1583)
	Suppressed: io.mockk.MockKException: no answer found for WorkManager(#4).cancelUniqueWork(sync) among the configured answers: (WorkManager(#4).getWorkInfosForUniqueWorkFlow(eq(sync))))
		at io.mockk.impl.stub.MockKStub.defaultAnswer(MockKStub.kt:106)
		at io.mockk.impl.stub.MockKStub.answer(MockKStub.kt:59)
		at io.mockk.impl.recording.states.AnsweringState.call(AnsweringState.kt:18)
		at io.mockk.impl.recording.CommonCallRecorder.call(CommonCallRecorder.kt:65)
		at io.mockk.impl.stub.MockKStub.handleInvocation(MockKStub.kt:297)
		at io.mockk.impl.instantiation.JvmMockFactoryHelper$mockHandler$1.invocation(JvmMockFactoryHelper.kt:41)
		at io.mockk.proxy.jvm.advice.Interceptor.call(Interceptor.kt:27)
		at io.mockk.proxy.jvm.advice.BaseAdvice.handle(BaseAdvice.kt:51)
		at io.mockk.proxy.jvm.advice.jvm.JvmMockKProxyInterceptor.interceptNoSuper(JvmMockKProxyInterceptor.java:44)
		at androidx.work.WorkManager$Subclass0.cancelUniqueWork(Unknown Source)
		at com.ichi2.anki.worker.SyncWorker$Companion.cancel(SyncWorker.kt:318)
		at com.ichi2.anki.IntentHandler.onCreate(IntentHandler.kt:96)
		at android.app.Activity.performCreate(Activity.java:9155)
		at android.app.Activity.performCreate(Activity.java:9133)
		at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1521)
		at org.robolectric.android.internal.RoboMonitoringInstrumentation.callActivityOnCreate(RoboMonitoringInstrumentation.java:382)
		at org.robolectric.android.controller.ActivityController.lambda$create$0(ActivityController.java:136)
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.finishing the handler before the work query completes prevents navigation`

```
org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	io.mockk.MockKException: no answer found for WorkManager(#7).cancelUniqueWork(sync) among the configured answers: (WorkManager(#7).getWorkInfosForUniqueWorkFlow(eq(sync))))
	java.lang.AssertionError: Robolectric leftover activities after test "finishing the handler before the work query completes prevents navigation": [com.ichi2.anki.IntentHandler]. Close ActivityControllers in the test that created them (saveControllerForCleanup / ActivityController.use / close). Retained AppCompat delegates can recreate activities on later night-mode changes.
	at org.robolectric.internal.SandboxTestRunner.access$000(SandboxTestRunner.java:64)
	at org.robolectric.internal.SandboxTestRunner$4.evaluate(SandboxTestRunner.java:294)
	at org.robolectric.internal.SandboxTestRunner$2.evaluate(SandboxTestRunner.java:260)
	at org.robolectric.internal.SandboxTestRunner$3.lambda$evaluate$0(SandboxTestRunner.java:280)
	at org.robolectric.internal.bytecode.Sandbox.lambda$runOnMainThreadWithClassLoader$1(Sandbox.java:112)
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:317)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1144)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:642)
	at java.base/java.lang.Thread.run(Thread.java:1583)
	Suppressed: io.mockk.MockKException: no answer found for WorkManager(#7).cancelUniqueWork(sync) among the configured answers: (WorkManager(#7).getWorkInfosForUniqueWorkFlow(eq(sync))))
		at io.mockk.impl.stub.MockKStub.defaultAnswer(MockKStub.kt:106)
		at io.mockk.impl.stub.MockKStub.answer(MockKStub.kt:59)
		at io.mockk.impl.recording.states.AnsweringState.call(AnsweringState.kt:18)
		at io.mockk.impl.recording.CommonCallRecorder.call(CommonCallRecorder.kt:65)
		at io.mockk.impl.stub.MockKStub.handleInvocation(MockKStub.kt:297)
		at io.mockk.impl.instantiation.JvmMockFactoryHelper$mockHandler$1.invocation(JvmMockFactoryHelper.kt:41)
		at io.mockk.proxy.jvm.advice.Interceptor.call(Interceptor.kt:27)
		at io.mockk.proxy.jvm.advice.BaseAdvice.handle(BaseAdvice.kt:51)
		at io.mockk.proxy.jvm.advice.jvm.JvmMockKProxyInterceptor.interceptNoSuper(JvmMockKProxyInterceptor.java:44)
		at androidx.work.WorkManager$Subclass0.cancelUniqueWork(Unknown Source)
		at com.ichi2.anki.worker.SyncWorker$Companion.cancel(SyncWorker.kt:318)
		at com.ichi2.anki.IntentHandler.onCreate(IntentHandler.kt:96)
		at android.app.Activity.performCreate(Activity.java:9155)
		at android.app.Activity.performCreate(Activity.java:9133)
		at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1521)
		at org.robolectric.android.internal.RoboMonitoringInstrumentation.callActivityOnCreate(RoboMonitoringInstrumentation.java:382)
		at org.robolectric.android.controller.ActivityController.lambda$create$0(ActivityController.java:136)
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.sync intent checks foreground sync after the work query completes`

```
org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	io.mockk.MockKException: no answer found for WorkManager(#1).cancelUniqueWork(sync) among the configured answers: (WorkManager(#1).getWorkInfosForUniqueWorkFlow(eq(sync))))
	java.lang.AssertionError: Robolectric leftover activities after test "sync intent checks foreground sync after the work query completes": [com.ichi2.anki.IntentHandler]. Close ActivityControllers in the test that created them (saveControllerForCleanup / ActivityController.use / close). Retained AppCompat delegates can recreate activities on later night-mode changes.
	at org.robolectric.internal.SandboxTestRunner.access$000(SandboxTestRunner.java:64)
	at org.robolectric.internal.SandboxTestRunner$4.evaluate(SandboxTestRunner.java:294)
	at org.robolectric.internal.SandboxTestRunner$2.evaluate(SandboxTestRunner.java:260)
	at org.robolectric.internal.SandboxTestRunner$3.lambda$evaluate$0(SandboxTestRunner.java:280)
	at org.robolectric.internal.bytecode.Sandbox.lambda$runOnMainThreadWithClassLoader$1(Sandbox.java:112)
	at java.base/java.util.concurrent.FutureTask.run(FutureTask.java:317)
	at java.base/java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1144)
	at java.base/java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:642)
	at java.base/java.lang.Thread.run(Thread.java:1583)
	Suppressed: io.mockk.MockKException: no answer found for WorkManager(#1).cancelUniqueWork(sync) among the configured answers: (WorkManager(#1).getWorkInfosForUniqueWorkFlow(eq(sync))))
		at io.mockk.impl.stub.MockKStub.defaultAnswer(MockKStub.kt:106)
		at io.mockk.impl.stub.MockKStub.answer(MockKStub.kt:59)
		at io.mockk.impl.recording.states.AnsweringState.call(AnsweringState.kt:18)
		at io.mockk.impl.recording.CommonCallRecorder.call(CommonCallRecorder.kt:65)
		at io.mockk.impl.stub.MockKStub.handleInvocation(MockKStub.kt:297)
		at io.mockk.impl.instantiation.JvmMockFactoryHelper$mockHandler$1.invocation(JvmMockFactoryHelper.kt:41)
		at io.mockk.proxy.jvm.advice.Interceptor.call(Interceptor.kt:27)
		at io.mockk.proxy.jvm.advice.BaseAdvice.handle(BaseAdvice.kt:51)
		at io.mockk.proxy.jvm.advice.jvm.JvmMockKProxyInterceptor.interceptNoSuper(JvmMockKProxyInterceptor.java:44)
		at androidx.work.WorkManager$Subclass0.cancelUniqueWork(Unknown Source)
		at com.ichi2.anki.worker.SyncWorker$Companion.cancel(SyncWorker.kt:318)
		at com.ichi2.anki.IntentHandler.onCreate(IntentHandler.kt:96)
		at android.app.Activity.performCreate(Activity.java:9155)
		at android.app.Activity.performCreate(Activity.java:9133)
		at android.app.Instrumentation.callActivityOnCreate(Instrumentation.java:1521)
		at org.robolectric.android.internal.RoboMonitoringInstrumentation.callActivityOnCreate(RoboMonitoringInstrumentation.java:382)
		at org.robolectric.android.controller.ActivityController.lambda$create$0(ActivityController.java:136)
[... stack trace truncated ...]
```

### `com.ichi2.anki.IntentSyncWorkTest.sync intent leaves pending background sync intact`

```
java.lang.AssertionError: 
Expected: <ENQUEUED>
     but: was <CANCELLED>
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:20)
	at org.hamcrest.MatcherAssert.assertThat(MatcherAssert.java:6)
	at com.ichi2.anki.IntentSyncWorkTest.sync intent leaves pending background sync intact(IntentSyncWorkTest.kt:38)
	Suppressed: org.robolectric.android.internal.AndroidTestEnvironment$UnExecutedRunnablesException: Main looper has queued unexecuted runnables. This might be the cause of the test failure. You might need a shadowOf(Looper.getMainLooper()).idle() call.
```

### `com.ichi2.anki.IntentSyncWorkTest.sync intent opens DeckPicker when no sync is pending`

```
java.lang.NullPointerException: Cannot invoke "android.content.Intent.getComponent()" because "intent" is null
	at com.ichi2.anki.IntentSyncWorkTest.sync intent opens DeckPicker when no sync is pending(IntentSyncWorkTest.kt:94)
```

