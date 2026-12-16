# Instruction as run

The Sonnet 5.5 runs used an earlier wording; the Opus 5.5 runs used the committed one. The only difference is the Interface section:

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
