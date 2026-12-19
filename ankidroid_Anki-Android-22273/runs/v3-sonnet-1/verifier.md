# Verifier result — v3-sonnet-1

Claude Code, Sonnet 5.5, validation run on the modified wording (one Requirements bullet changed, see instruction-as-run/)

- Reward: **1**
- Verifier wall time: 29 min 48 s
- Gradle: (no test summary line; see test-stdout.txt); BUILD SUCCESSFUL in 29m 24s
- JUnit XML (`all-testsuites.xml`, merged by the verifier): 3944 test cases, 0 failed, 116 skipped
- Last lines of the verifier output: see the end of `test-stdout.txt`

## The 14 fail-to-pass tests

| Test | Result |
|---|---|
| `IntentSyncTest` :: sync intent respects disabled media sync | PASS |
| `IntentSyncTest` :: sync intent respects metered connection policy | PASS |
| `IntentSyncTest` :: sync intent schedules collection and media independently of the finishing activity | PASS |
| `IntentSyncWorkTest` :: destroying the handler cancels its pending work query | PASS |
| `IntentSyncWorkTest` :: finishing the handler before the work query completes prevents navigation | PASS |
| `IntentSyncWorkTest` :: sync intent checks foreground sync after the work query completes | PASS |
| `IntentSyncWorkTest` :: sync intent leaves foreground collection sync intact | PASS |
| `IntentSyncWorkTest` :: sync intent leaves pending background sync intact | PASS |
| `SyncWorkerFullSyncTest` :: automatic full sync follows direction and media preference | PASS |
| `SyncWorkerFullSyncTest` :: backup failure prevents full download | PASS |
| `SyncWorkerFullSyncTest` :: failed full sync reopens the collection without starting media | PASS |
| `SyncWorkerTest` :: cancelled sync advances the retry timestamp | PASS |
| `SyncWorkerTest` :: failed sync advances the retry timestamp | PASS |
| `SyncWorkerTest` :: failed sync still advances the retry timestamp when notifications are disabled | PASS |

Other failing tests (outside the 14): 0

