# Instruction as run

Three wordings were run.

- `sonnet-runs.md`: the earlier wording, no Interface section (Sonnet 5.5 runs 1 to 3).
- `opus-runs.md`: the committed wording, identical to the task's `instruction.md` (Opus 5.5 runs 1 to 3).
- `opus-v3-run.md`: the committed wording with one Requirements bullet changed, used for the validation runs `v3-opus-1` to `v3-opus-3` (2026-12-17) and `v3-sonnet-1` (2026-12-18). It is not the committed task.

Earlier wording to committed wording:

```diff
--- sonnet-runs.md
+++ opus-runs.md
@@ -24,4 +24,9 @@
 Background collection and media sync use the configured Network timeout, as foreground sync does. The foreground path sets the timeout when it builds the sync auth (`Sync.kt`); the workers are only given hkey and endpoint and rebuild the auth without it.
 
+## Interface — The tests use these declarations:
+
+- `IntentHandler.Companion.DoSync().handleAsyncMessage(activity: AnkiActivity)` (existing): the handler for a sync intent's deferred work
+- `SyncWorker.start(activity: AnkiActivity, auth: SyncAuth, syncMedia: Boolean)` (existing companion function)
+
 ## Requirements
 
```

Committed wording to validation wording:

```diff
--- opus-runs.md
+++ opus-v3-run.md
@@ -33,3 +33,3 @@
 - A sync intent runs the sync through `SyncWorker` instead of the deck picker's foreground sync, and is dropped without any prompt when the metered-network policy blocks it, when rate limited, offline or logged out.
-- A sync intent that arrives while a sync is queued (`UniqueWorkNames.SYNC`, observed through `WorkManager.getWorkInfosForUniqueWorkFlow`) or while a foreground sync, full upload or full download holds the collection starts nothing and does not open the deck picker; the handler drops its work query when destroyed.
+- A sync intent that arrives while a sync is queued (`UniqueWorkNames.SYNC`, observed through `WorkManager.getWorkInfosForUniqueWorkFlow`) or while a foreground sync, full upload or full download holds the collection starts nothing and does not open the deck picker. `IntentHandler` makes the work query first and reads the collection lease only after the query completes; it drops the query when destroyed, and does not open the deck picker if it is already finishing when the result arrives.
 - A background sync follows a server-decided full upload or download (backup before a download, collection closed for the transfer and reopened after it, media sync only after the transfer); a direction the user must choose is skipped.
```
