# ankidroid_Anki-Android-22273: agent runs and verifier output

Evidence for the Kotlin Benchmark task `ankidroid_Anki-Android-22273` (upstream PR
[ankidroid/Anki-Android#22273](https://github.com/ankidroid/Anki-Android/pull/22273), issue
[#20947](https://github.com/ankidroid/Anki-Android/issues/20947)). The task asks the agent to route
AnkiDroid's `DO_SYNC` intent through the background `SyncWorker` so media syncs when the app is not
open, and to follow server-decided full syncs in the background. The grader is the merged PR's own 14
tests, unchanged.

Six agent runs on the task scored 0 of 1. This folder has the complete record of each run so that the
reason can be checked rather than taken on trust. Four more runs, made on 2026-12-17 and 18 on a modified wording to test
the explanation below, all scored 1; they are reported separately and are not runs of the committed
task.

All runs were made with Harbor, the task's Docker image
(`ghcr.io/goldpatch/kotlin-swe-bench/ankidroid_anki-android:persistent-pr-22273`), 2 vCPU, 14 GB RAM, the
agent container without network (`[agent] network_mode = "no-network"` in `task.toml`), a 30-minute agent
timeout and a 60-minute verifier timeout. Claude Code 2.1.347 ran with its default settings and a $10
budget cap; no run reached the cap.

## Summary

| Run | Reward | New tests passing | JUnit cases | Failed | Agent time | Steps | Model cost | Harness note | Verifier time |
|---|---|---|---|---|---|---|---|---|---|
| nop-1 | 0 | 0/14 | 3944 | 14 |  |  |  |  | 52 min 18 s |
| oracle-1 | 1 | 14/14 | 3944 | 0 |  |  |  |  | 44 min 39 s |
| pub-oracle-1 | 1 | 14/14 | 3944 | 0 |  |  |  |  | 41 min 20 s |
| sonnet-1 | 0 | 8/14 | 3944 | 7 | 15 min 25 s | 27 | $0.28 |  | 48 min 32 s |
| sonnet-2 | 0 | 8/14 | 3944 | 7 | 19 min 16 s | 23 | $0.56 |  | 48 min 56 s |
| sonnet-3 | 0 | 7/14 | 3944 | 8 | 2 min 39 s | 17 | $0.25 |  | 53 min 13 s |
| opus-1 | 0 | 12/14 | 3953 | 2 | 30 min 02 s | 63 | $2.61 | AgentTimeoutError | 53 min 42 s |
| opus-2 | 0 | 12/14 | 3951 | 2 | 26 min 38 s | 48 | $2.45 |  | 49 min 56 s |
| opus-3 | 0 | 9/14 | 3944 | 5 | 20 min 21 s | 41 | $2.57 |  | 43 min 59 s |
| v3-opus-1 (modified wording) | 1 | 14/14 | 3952 | 0 | 17 min 50 s | 34 | $1.64 |  | 38 min 12 s |
| v3-opus-2 (modified wording) | 1 | 14/14 | 3952 | 0 | 20 min 51 s | 37 | $2.34 |  | 29 min 38 s |
| v3-opus-3 (modified wording) | 1 | 14/14 | 3950 | 0 | 24 min 28 s | 40 | $2.68 |  | 29 min 53 s |
| v3-sonnet-1 (modified wording) | 1 | 14/14 | 3944 | 0 | 2 min 38 s | 19 | $0.30 |  | 29 min 48 s |

"JUnit cases" is the number of test cases in the verifier's merged `all-testsuites.xml` (116 of them are
skipped in every run). Gradle's own summary line counts 3,638 completed tests; both numbers are in each
run's `verifier.md`. "Failed" counts every failing case, inside or outside the 14. The Opus runs have
more cases because the verifier kept the agents' own extra test classes; files at the same path as a
task test are replaced by the task's version before the tests run (`tests/test.sh`).

- **nop-1**: the nop agent changes nothing. The 14 new tests fail on the base commit and nothing else does.
- **oracle-1** and **pub-oracle-1**: the oracle agent applies the task's own solution. All 14 pass, nothing
  breaks, reward 1. `pub-oracle-1` pulled the image from the registry instead of building it locally.
- **sonnet-1..3**: Claude Code with Sonnet 5.5, on an earlier wording of the instruction that had no
  Interface section (`instruction-as-run/sonnet-runs.md`).
- **opus-1..3**: Claude Code with Opus 5.5, on the committed wording (`instruction-as-run/opus-runs.md`,
  identical to the task's `instruction.md`).
- **v3-opus-1..3** and **v3-sonnet-1**: Claude Code with Opus 5.5 and Sonnet 5.5, on the committed
  wording with one Requirements bullet changed (`instruction-as-run/opus-v3-run.md`). Made after the
  analysis below, to test it. Not the committed task.

`tests-by-run.md` has the 14 tests against every run.

## What is in each run folder

| File | Content |
|---|---|
| `trajectory.json` | the full agent trajectory in ATIF v1.7 as Harbor wrote it: every message, tool call and tool result |
| `trajectory.md` | the same trajectory rendered for reading; tool results over 6,000 characters are clipped, with the omitted length noted |
| `agent.patch` | the agent's diff against the base commit, exactly what the verifier applied |
| `verifier.md` | reward, timings, the 14 tests with pass or fail, and the assertion message for every failing test |
| `test-stdout.txt` | the verifier's Gradle output |

Step 1 of every trajectory is the instruction as the agent received it.

## What the trajectories show

The 14 tests come from the merged PR. They pin where the work happens, not only what happens:
`IntentHandler` queries `WorkManager` for queued sync work and decides whether to open the deck picker;
the deck picker then runs `DoSync().handleAsyncMessage(activity)`, which starts `SyncWorker` with the
activity it was given. Each failing run departs from that shape in one place.

**Sonnet 5.5, three runs (earlier wording).** All three move the whole decision into `IntentHandler`,
call `SyncWorker.start(this, ...)` from there, and never open the deck picker (see the
`handleSyncIntent` hunk in each `agent.patch`). Three `IntentSyncTest` cases then fail because
`SyncWorker.start` is never called with a `DeckPicker`, the pass-to-pass test "sync intent opens
DeckPicker when no sync is pending" fails with a null started activity, and three `IntentSyncWorkTest`
cases fail on `subscriptionCount` being 0: the handler checks credentials, network and rate limit before
it queries `WorkManager`, and in the test there are no credentials, so the query is never made. Each run
ends by saying the intent "now runs through `SyncWorker` instead of the deck picker". The Interface
section was added to the instruction after these runs to name the two existing declarations the tests
drive; it does not say how to order the checks.

Two of the Sonnet runs also stopped early by their own account: run 1 ends by asking whether to add
regression tests, and run 3 ran for under three minutes, compiled, and submitted without running any
test (its final message says so).

**Opus 5.5, runs 1 and 2 (committed wording).** Both keep the deck-picker route, query `WorkManager`
from `IntentHandler` in a scope cancelled on destroy, and pass 12 of 14. The same two tests fail in
both:

- `sync intent checks foreground sync after the work query completes`: the handler reads the
  foreground-sync lease before launching the query, so a sync that takes the collection while the query
  is pending is not seen and the deck picker opens ("a new foreground sync must prevent navigation").
- `finishing the handler before the work query completes prevents navigation`: after the query result
  arrives, the handler does not check whether `finish()` was already called, so it still navigates ("a
  finishing handler must not launch DeckPicker").

Run 1 hit the 30-minute agent timeout while its last test run was still going (step 63: "The tests
have been restarted in the background; I'll report once they complete"). The patch on disk at that
moment was graded. Run 2 finished on its own, 3.5 minutes inside the limit, with the same two failures.

**Opus 5.5, run 3.** This run put the `WorkManager` query and the lease check inside
`DoSync().handleAsyncMessage`, which runs in the deck picker, and left `handleSyncIntent` in
`IntentHandler` unchanged. The handler therefore always opens the deck picker and never subscribes to
the work query, and all five `IntentSyncWorkTest` cases fail. The three `IntentSyncTest` cases and the
six worker tests pass.

No agent run broke any pre-existing test. The only failure outside the 14 is the Sonnet runs' failure on
the new pass-to-pass test named above.

## Reading of the result

The setup holds: the base commit fails exactly the 14 tests, the task's solution passes them from both
the local and the registry image, and every agent run compiled and ran the full suite. The runs fail on
sequencing and placement that the merged PR's tests encode and the issue text does not spell out: the
work query comes first and unconditionally, the lease is read after it resolves, and a handler that is
already finishing does not navigate. The committed wording lists the conditions; it does not say they
must be evaluated after the asynchronous query completes. If that is judged under-specified rather than
part of the task, a one-line addition to Requirements and a rerun would settle it; it was left out so as
not to hand over the solution.

A note on our own wording: the Interface section calls `DoSync().handleAsyncMessage` "the handler for a
sync intent's deferred work", and the Requirements say "the handler drops its work query when
destroyed" meaning `IntentHandler`. Opus run 3 read "handler" as `DoSync`. Runs 1 and 2 read it as
intended, so it is ambiguous rather than wrong, but it is ours, not the issue text's.

## Validation runs

To test the reading above, three more Opus 5.5 runs were made on 2026-12-17 with a single change to
the instruction. The second Requirements bullet's ending, "the handler drops its work query when
destroyed", became:

> `IntentHandler` makes the work query first and reads the collection lease only after the query
> completes; it drops the query when destroyed, and does not open the deck picker if it is already
> finishing when the result arrives.

Nothing else changed (`instruction-as-run/README.md` has the diff). Result: Opus 5.5 3 of 3, Sonnet 5.5
1 of 1. Every run passes all 14 tests and breaks nothing else. Opus took 18 to 24 minutes and $1.64 to
$2.68 (`runs/v3-opus-1/` to `v3-opus-3/`). Sonnet took 2 min 38 s and $0.30, compiled once and ran no
tests, and its final message restates the new sentence almost word for word (`runs/v3-sonnet-1/`). The
same models on the original wordings: 0 of 6.

The runs were made to test the explanation, so they confirm the mechanism rather than measure the
task's difficulty in general. What they establish: the environment, image, verifier and tests accept a
correct patch from the agent, not only from the oracle; the result is stable across runs and models;
and the distance between 0 of 6 and a pass is one sentence of sequencing that the issue text does not
contain. The Sonnet run also shows why that sentence is not in the task: with it, the agent types the
order it was given without having to find it, which turns the engineering part of the task into
transcription. The committed task keeps the original wording. Noticing that the check must be ordered
against an asynchronous query and the activity lifecycle is the part a developer touching this code is
expected to do.

## Not included

- The task's own solution and tests: they are in the task folder of the benchmark PR.
- Harbor's `trial.log`, `job.log`, `config.json` and `result.json`: they hold host paths. The fields that
  matter (timings, cost, exception) are copied into `trajectory.md` and `verifier.md`.
- The agent's Claude Code configuration directory.

## Reproducing

From a checkout of the benchmark fork with the task under `tasks/benchmark_2.0/`:

```
harbor run --path tasks/benchmark_2.0/ankidroid_Anki-Android-22273 --agent oracle
harbor run --path tasks/benchmark_2.0/ankidroid_Anki-Android-22273 --agent claude-code --model anthropic/claude-opus-5-5
```

The verifier takes 40 to 55 minutes on 2 vCPU.
