# Instruction as run

Two wordings were run.

- `sonnet-runs.md`: the earlier wording, no Interface section (Sonnet 5.5 runs 1 to 3).
- `opus-runs.md`: the committed wording, identical to the task's `instruction.md` (Opus 5.5 runs 1 to 3).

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
