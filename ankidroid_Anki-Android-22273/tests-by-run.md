# The 14 fail-to-pass tests, by run

PASS = the test passed in that run's verifier. The nop run shows the 14 tests failing on the base commit; the two oracle runs show them passing with the task's own solution.

| Test | nop-1 | oracle-1 | pub-oracle-1 | sonnet-1 | sonnet-2 | sonnet-3 | opus-1 | opus-2 | opus-3 | v3-opus-1 | v3-opus-2 | v3-opus-3 | v3-sonnet-1 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| `IntentSyncTest` :: sync intent respects disabled media sync | fail | PASS | PASS | fail | fail | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `IntentSyncTest` :: sync intent respects metered connection policy | fail | PASS | PASS | fail | fail | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `IntentSyncTest` :: sync intent schedules collection and media independently of the finishing activity | fail | PASS | PASS | fail | fail | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `IntentSyncWorkTest` :: destroying the handler cancels its pending work query | fail | PASS | PASS | fail | fail | fail | PASS | PASS | fail | PASS | PASS | PASS | PASS |
| `IntentSyncWorkTest` :: finishing the handler before the work query completes prevents navigation | fail | PASS | PASS | fail | fail | fail | fail | fail | fail | PASS | PASS | PASS | PASS |
| `IntentSyncWorkTest` :: sync intent checks foreground sync after the work query completes | fail | PASS | PASS | fail | fail | fail | fail | fail | fail | PASS | PASS | PASS | PASS |
| `IntentSyncWorkTest` :: sync intent leaves foreground collection sync intact | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS | fail | PASS | PASS | PASS | PASS |
| `IntentSyncWorkTest` :: sync intent leaves pending background sync intact | fail | PASS | PASS | PASS | PASS | fail | PASS | PASS | fail | PASS | PASS | PASS | PASS |
| `SyncWorkerFullSyncTest` :: automatic full sync follows direction and media preference | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `SyncWorkerFullSyncTest` :: backup failure prevents full download | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `SyncWorkerFullSyncTest` :: failed full sync reopens the collection without starting media | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `SyncWorkerTest` :: cancelled sync advances the retry timestamp | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `SyncWorkerTest` :: failed sync advances the retry timestamp | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
| `SyncWorkerTest` :: failed sync still advances the retry timestamp when notifications are disabled | fail | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS | PASS |
