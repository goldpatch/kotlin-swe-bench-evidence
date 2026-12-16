# ankidroid_Anki-Android-22273 — sonnet-2

Claude Code, Sonnet 5.5, run 2 (earlier wording, no Interface section)

- Agent: claude-code 2.1.347, model `claude-sonnet-5-5`
- Agent wall time: 19 min 16 s
- Steps: 23; completion tokens: 12809; prompt tokens: 970685 (cached: 832219); cost: $0.56
- Trajectory format: ATIF v1.7 (`trajectory.json` in this folder is the complete record; long tool outputs are clipped below)
- Step 1 is the task instruction exactly as the agent received it.

---

## Step 1 · user · 09:17:39 UTC

```markdown
# Implement the issue(s) in ankidroid/Anki-Android:

## Issue: Media is not synced on DO_SYNC intent if AnkiDroid was not already opened/running normally

I tried to implement the syncing intent in a companion app. It mostly seems to work, syncing the cards always occurs (if within the 5 minutes limit). However, media syncing only occurs if AnkiDroid was already open in the background before this runs, and only once. If AnkiDroid is closed, media is never synced.

### Expected behaviour

Media should be synced at the same time as the collection.

## Issue: Background sync ignores the "Network timeout" setting

1. Set Settings > Sync > Network timeout to 300s
2. Use a custom sync server which accepts the connection and never replies
3. Start a sync in the foreground, then start the background sync worker (SyncWorker.start / SyncMediaWorker.start)

| | Foreground | Background worker |
|---|---|---|
| Collection (server silent for 40s) | 40.2s (waited for the server) | 31.2s: "Connection timed out" |
| Media (server silent for 130s) | 130.7s | 30.7s |

### Expected behaviour

Background collection and media sync use the configured Network timeout, as foreground sync does. The foreground path sets the timeout when it builds the sync auth (`Sync.kt`); the workers are only given hkey and endpoint and rebuild the auth without it.

## Requirements

- A sync intent runs the sync through `SyncWorker` instead of the deck picker's foreground sync, and is dropped without any prompt when the metered-network policy blocks it, when rate limited, offline or logged out.
- A sync intent that arrives while a sync is queued (`UniqueWorkNames.SYNC`, observed through `WorkManager.getWorkInfosForUniqueWorkFlow`) or while a foreground sync, full upload or full download holds the collection starts nothing and does not open the deck picker; the handler drops its work query when destroyed.
- A background sync follows a server-decided full upload or download (backup before a download, collection closed for the transfer and reopened after it, media sync only after the transfer); a direction the user must choose is skipped.
- `Prefs.lastSyncTime` is updated when a background sync attempt ends, whether it succeeded, failed or was cancelled, and is not updated when a sync intent is dropped before starting.
```


## Step 2 · agent · 09:17:41 UTC

**Tool call: Bash**
```bash
grep -rlE "SyncWorker|SyncMediaWorker|DO_SYNC" --include=*.kt --include=*.xml . | head -30
```

**Result**

```
AnkiDroid/src/test/java/com/ichi2/anki/ActivityStartupUnderBackupTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaWorkerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/BackgroundSyncAuthTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaSchedulingTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerLockTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncNetworkConstraintsTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/multiprofile/AppRestartTest.kt
AnkiDroid/src/main/AndroidManifest.xml
AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncMediaWorker.kt
AnkiDroid/src/main/java/com/ichi2/anki/receiver/CopyToClipboardReceiver.kt

[stdout]
AnkiDroid/src/test/java/com/ichi2/anki/ActivityStartupUnderBackupTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaWorkerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/BackgroundSyncAuthTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaSchedulingTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerLockTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncNetworkConstraintsTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/multiprofile/AppRestartTest.kt
AnkiDroid/src/main/AndroidManifest.xml
AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncMediaWorker.kt
AnkiDroid/src/main/java/com/ichi2/anki/receiver/CopyToClipboardReceiver.kt
[metadata] {"noOutputExpected": false}
```


## Step 3 · agent · 09:17:43 UTC

**Tool call: Bash**
```bash
cd AnkiDroid/src/main/java/com/ichi2/anki; cat worker/SyncWorker.kt worker/SyncMediaWorker.kt; cat IntentHandler.kt; grep -n "DO_SYNC\|SYNC" DeckPicker.kt dialogs/DialogHandler.kt; ls worker
```

**Result**

```
<persisted-output>
Output too large (43.1KB). Full output saved to: /logs/agent/sessions/projects/-home-Anki-Android/ea2f665e-3393-4e16-9512-6ba2009b4267/tool-results/bsnih2z7q.txt

Preview (first 2KB):
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.worker

import android.app.Notification
import android.content.Context
import android.content.pm.ServiceInfo
import android.os.Build
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.work.Constraints
import androidx.work.CoroutineWorker
import androidx.work.Data
import androidx.work.ExistingWorkPolicy
import androidx.work.ForegroundInfo
import androidx.work.OneTimeWorkRequestBuilder
import androidx.work.OutOfQuotaPolicy
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import anki.collection.Progress
import anki.sync.SyncCollectionResponse
import com.ichi2.anki.CollectionManager
import com.ichi2.anki.CollectionManager.TR
import com.ichi2.anki.CollectionManager.withCol
import com.ichi2.anki.CommonString
import com.ichi2.anki.NotificationChannel
import com.ichi2.anki.R
import com.ichi2.anki.cancelSync
import com.ichi2.anki.common.permissions.canPostNotifications
import com.ichi2.anki.notifications.NotificationId
import com.ichi2.anki.setLastSyncTimeToNow
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.sync.SyncAuth
import com.ichi2.anki.sync.syncCollection
import com.ichi2.anki.utils.ext.trySetForeground
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import timber.log.Timber
import kotlin.coroutines.cancellation.CancellationException

/**
 * Held while a background collection sync runs. A profile switch holds it until
 * the process dies, so a sync cannot start part way through a restart.
 */
val syncLock = Mutex()

/**
 * Syncs collection and media in the background.
 *
 * The collection will be blocked while synchronizing, so any component that
 * depends on it should be blocked as well until the task ends.
 *
...
</persisted-output>

[stdout]
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.worker

import android.app.Notification
import android.content.Context
import android.content.pm.ServiceInfo
import android.os.Build
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.work.Constraints
import androidx.work.CoroutineWorker
import androidx.work.Data
import androidx.work.ExistingWorkPolicy
import androidx.work.ForegroundInfo
import androidx.work.OneTimeWorkRequestBuilder
import androidx.work.OutOfQuotaPolicy
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import anki.collection.Progress
import anki.sync.SyncCollectionResponse
import com.ichi2.anki.CollectionManager
import com.ichi2.anki.CollectionManager.TR
import com.ichi2.anki.CollectionManager.withCol
import com.ichi2.anki.CommonString
import com.ichi2.anki.NotificationChannel
import com.ichi2.anki.R
import com.ichi2.anki.cancelSync
import com.ichi2.anki.common.permissions.canPostNotifications
import com.ichi2.anki.notifications.NotificationId
import com.ichi2.anki.setLastSyncTimeToNow
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.sync.SyncAuth
import com.ichi2.anki.sync.syncCollection
import com.ichi2.anki.utils.ext.trySetForeground
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.sync.Mutex
import timber.log.Timber
import kotlin.coroutines.cancellation.CancellationException

/**
 * Held while a background collection sync runs. A profile switch holds it until
 * the process dies, so a sync cannot start part way through a restart.
 */
val syncLock = Mutex()

/**
 * Syncs collection and media in the background.
 *
 * The collection will be blocked while synchronizing, so any component that
 * depends on it should be blocked as well until the task ends.
 *
 * Media is synced by enqueueing a [SyncMediaWorker] work, which doesn't block the collection.
 *
 * Note that one-way syncs will be ignored, since they require user input.
 *
 * That is useful when the user isn't interacting with
 * the app, like when doing an automatic sync after leaving the app.
 */
c

[... 26724 characters omitted here; the full text is in trajectory.json ...]

)
        val destination =
            if (search != null) {
                BrowserDestination.Search(query = search, allDecks = false)
            } else {
                BrowserDestination.Open
            }
        // 'back' should close this activity.
        navigate(destination)
        finish()
    }

    private fun handleReviewIntent(
        reloadIntent: Intent,
        reviewerIntent: Intent,
    ) {
        val deckId = intent.getLongExtra(EXTRA_DECK_ID, 0)
        Timber.i("Handling intent to review deck '%d'", deckId)

        val reviewIntent =
            if (Prefs.isNewStudyScreenEnabled) {
                ReviewerFragment.getIntent(this)
            } else {
                Intent(this, Reviewer::class.java).apply {
                    addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
                }
            }
        CollectionManager.getColUnsafe().decks.select(deckId)
        // Clean the stack out under the reviewer to avoid any incorrect activities / dia
[metadata] {"noOutputExpected": false, "persistedOutputPath": "/logs/agent/sessions/projects/-home-Anki-Android/ea2f665e-3393-4e16-9512-6ba2009b4267/tool-results/bsnih2z7q.txt", "persistedOutputSize": 44183}
```


## Step 4 · agent · 09:17:44 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; sed -n 50,400p worker/SyncWorker.kt
```

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; cat worker/SyncMediaWorker.kt | sed -n 1,400p
```

**Result**

```
/**
 * Syncs collection and media in the background.
 *
 * The collection will be blocked while synchronizing, so any component that
 * depends on it should be blocked as well until the task ends.
 *
 * Media is synced by enqueueing a [SyncMediaWorker] work, which doesn't block the collection.
 *
 * Note that one-way syncs will be ignored, since they require user input.
 *
 * That is useful when the user isn't interacting with
 * the app, like when doing an automatic sync after leaving the app.
 */
class SyncWorker(
    context: Context,
    parameters: WorkerParameters,
) : CoroutineWorker(context, parameters) {
    private val cancelIntent = WorkManager.getInstance(context).createCancelPendingIntent(id)
    private val notificationManager: NotificationManagerCompat? =
        if (canPostNotifications(context)) {
            NotificationManagerCompat.from(context)
        } else {
            null
        }

    override suspend fun doWork(): Result {
        Timber.v("SyncWorker::doWork")
        return syncLock.withLockUnlessSwitching { doWorkHoldingLock() }
    }

    private suspend fun doWorkHoldingLock(): Result {
        trySetForeground(getForegroundInfo())

        val auth = inputData.toSyncAuth() ?: return Result.failure()
        val shouldSyncMedia = inputData.getBoolean(SYNC_MEDIA_KEY, false)

        try {
            syncCollection(auth, shouldSyncMedia)
        } catch (cancellationException: CancellationException) {
            Timber.w(cancellationException, "SyncWorker cancelled (user tapped Cancel or WorkManager cancelled)")
            notificationManager?.cancel(NotificationId.SYNC)
            Timber.d("SyncWorker: progress notification cancelled after worker cancellation")
            cancelSync(CollectionManager.getBackend())
            throw cancellationException
        } catch (throwable: Throwable) {
            Timber.w(throwable, "SyncWorker failed")
            notify {
                setContentTitle(applicationContext.getString(CommonString.sync_error))
                throwable.localizedMessage?.let { message ->
                    setContentText(message)
                }
            }
            Timber.d("SyncWorker: showing failure notification")
            return Result.failure()
        }
        Timber.d("SyncWorker: cancelling progress notification (sync completed)")
        notificationManager?.cancel(NotificationId.SYNC)

        Timber.d("SyncWorker: success")
        setLastSyncTimeToNow()
        return Result.success()
    }

    private suspend fun syncCollection(
        auth: SyncAuth,
        syncMedia: Boolean,
    ) {
        Timber.v("SyncWorker::syncCollection")
        val response =
            coroutineScope {
                val monitor =
                    launch(Dispatchers.IO) {
                        val backend = CollectionManager.getBackend()
                        var syncProgress: Progress.NormalSync? = null
                        while (true) {
                            val progress = backend.latestProgress() // avoid sending repeated notifications
                            if (progress.hasNormalSync() && syncProgress != progress.normalSync) {
                                syncProgress = progress.normalSync
                                val text = syncProgress.run { "$added\n$removed" }
                                notify(getProgressNotification(text))
                            }
                            delay(SyncMediaWorker.NOTIFICATION_UPDATE_RATE)
                        }
                    }
                try {
                    withCol {
                        syncCollection(auth, syncMedia = false)
                    }
                } finally {
                    Timber.d("Collection sync completed. Cancelling monitor...")
                    // this doesn't wait for completion; the outer `coroutineScope` does.
                    monitor.cancel()
                }
            }
        Timber.i("Sync required: %s", response.required)
        when (response.required) {
            // a successful sync returns this value
            SyncCollectionResponse.ChangesRequired.NO_CHANGES -> {
                withCol { _loadScheduler() } // scheduler version may have changed
                if (!syncMedia) return
                val syncAuth =
                    if (response.hasNewEndpoint() && response.newEndpoint.isNotEmpty()) {
                        Prefs.currentSyncUri = response.newEndpoint
                

[... 11442 characters omitted here; the full text is in trajectory.json ...]


            context: Context,
            syncAuth: SyncAuth,
            syncMedia: Boolean,
        ) {
            val constraints =
                Constraints
                    .Builder()
                    .setRequiredNetworkType(MeteredSyncPolicy.getNetworkTypeRequiredForSync())
                    .build()

            val data =
                Data
                    .Builder()
                    .putAll(syncAuth.toWorkData())
                    .putBoolean(SYNC_MEDIA_KEY, syncMedia)
                    .build()

            val request =
                OneTimeWorkRequestBuilder<SyncWorker>()
                    .setInputData(data)
                    .setConstraints(constraints)
                    .setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)
                    .build()

            WorkManager
                .getInstance(context)
                .enqueueUniqueWork(UniqueWorkNames.SYNC, ExistingWorkPolicy.KEEP, request)
        }

        fun cancel(context: Context) {
            WorkManager
                .getInstance(context)
                .cancelUniqueWork(UniqueWorkNames.SYNC)
        }
    }
}
[metadata] {"noOutputExpected": false}
```

**Result**

```
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.worker

import android.app.Notification
import android.app.PendingIntent
import android.content.Context
import android.content.pm.ServiceInfo
import android.os.Build
import androidx.annotation.VisibleForTesting
import androidx.concurrent.futures.await
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.work.Constraints
import androidx.work.CoroutineWorker
import androidx.work.ExistingWorkPolicy
import androidx.work.ForegroundInfo
import androidx.work.NetworkType
import androidx.work.OneTimeWorkRequest
import androidx.work.OneTimeWorkRequestBuilder
import androidx.work.OutOfQuotaPolicy
import androidx.work.WorkManager
import androidx.work.WorkerParameters
import anki.sync.MediaSyncProgress
import com.ichi2.anki.CollectionManager
import com.ichi2.anki.CollectionManager.TR
import com.ichi2.anki.CommonString
import com.ichi2.anki.NotificationChannel
import com.ichi2.anki.R
import com.ichi2.anki.cancelMediaSync
import com.ichi2.anki.common.permissions.canPostNotifications
import com.ichi2.anki.notifications.NotificationId
import com.ichi2.anki.receiver.CopyToClipboardReceiver
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.sync.SyncAuth
import com.ichi2.anki.sync.syncMedia
import com.ichi2.anki.ui.internationalization.sentenceCase
import com.ichi2.anki.utils.ext.trySetForeground
import com.ichi2.utils.TruncatedString
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.delay
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import net.ankiweb.rsdroid.Backend
import timber.log.Timber
import java.util.UUID
import kotlin.time.Duration.Companion.milliseconds
import kotlin.time.Duration.Companion.seconds

/**
 * Held while a media sync runs. A profile switch holds it until the process dies,
 * so a media sync cannot start part way through a restart.
 */
val mediaSyncLock = Mutex()

class SyncMediaWorker(
    context: Context,
    parameters: WorkerParameters,
) : CoroutineWorker(context, parameters) {
    private val cancelIntent = WorkManager.getInstance(context).createCancelPendingIntent(id)
    private val notificationManager: NotificationManagerCompat? =
        if (canPostNotifications(context)) {
            NotificationManagerCompat.from(context)
        } else {
            null
        }

    override suspend fun doWork(): Result {
        Timber.v("SyncMediaWorker::doWork")
        return mediaSyncLock.withLockUnlessSwitching { doWorkHoldingLock() }
    }

    private suspend fun doWorkHoldingLock(): Result {
        try {
            val auth = requireNotNull(inputData.toSyncAuth())

            // The collection must be open, but we should not block collection operations while
            // `syncMedia` is executing, the app should be usable during a background media sync
            val backend = CollectionManager.getColUnsafe().backend
            backend.syncMedia(auth)

            delay(1.seconds) // avoid notifications if sync occurs too quickly
            if (backend.mediaSyncStatus().active) {
                Timber.i("Showing SyncMediaWorker's notification")
                trySetForeground(getForegroundInfo())
                monitorProgress(backend)
            }
        } catch (cancellationException: CancellationException) {
            Timber.w(cancellationException, "SyncMediaWorker cancelled (user tapped Cancel or WorkManager cancelled)")
            notificationManager?.cancel(NotificationId.SYNC_MEDIA)
            Timber.d("SyncMediaWorker: progress notification cancelled after worker cancellation")
            cancelMediaSync(CollectionManager.getBackend())
            throw cancellationException
        } catch (throwable: Throwable) {
            Timber.w(throwable, "SyncMediaWorker failed")
            notify {
                // TODO: add a contentIntent, so tapping the notification opens the app
                //  (ideally showing the media sync log: an AlertDialog in DeckPicker)
                setContentTitle(TR.syncMediaFailed())
                throwable.localizedMessage?.let { message ->
                    setContentText(message)
                    setStyle(
                        NotificationCompat
                            .BigTextStyle()
                            .bigText(message),
                    )
                    addAction(
                        R.drawable.baseline_conten

[... 16678 characters omitted here; the full text is in trajectory.json ...]

s.SYNC_MEDIA, ExistingWorkPolicy.KEEP, request).result.await()
                if (networkType == NetworkType.CONNECTED) {
                    manager.allowMeteredMediaSync(auth)
                }
            }
        }

        /**
         * Applies a new request's permission to use metered networks to retained media work.
         *
         * If a new request allows metered networks, it does not overwrite the old work due to
         * [ExistingWorkPolicy.KEEP], so explicitly update the work request.
         *
         * Call after `enqueueUniqueWork` has completed while holding [schedulingLock].
         */
        private suspend fun WorkManager.allowMeteredMediaSync(auth: SyncAuth) {
            val existing =
                getWorkInfosForUniqueWork(UniqueWorkNames.SYNC_MEDIA).await().firstOrNull {
                    !it.state.isFinished && it.constraints.requiredNetworkType == NetworkType.UNMETERED
                } ?: return
            val result = updateWork(getWorkRequest(auth, NetworkType.CONNECTED, existing.id)).await()
            Timber.i("Allowing metered media sync for work %s: %s", existing.id, result)
        }
    }
}
[metadata] {"noOutputExpected": false}
```


## Step 5 · agent · 09:17:45 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; cat IntentHandler.kt; grep -n "DO_SYNC\|SYNC\|fun toSyncAuth\|fun toWorkData" -r . | grep -v "^./IntentHandler"; ls sync worker
```

**Result**

```
<persisted-output>
Output too large (35.6KB). Full output saved to: /logs/agent/sessions/projects/-home-Anki-Android/ea2f665e-3393-4e16-9512-6ba2009b4267/tool-results/by7r3usrq.txt

Preview (first 2KB):
// SPDX-License-Identifier: GPL-3.0-or-later
// SPDX-FileCopyrightText: Copyright (c) 2015 Timothy Rae <perceptualchaos2@gmail.com>

package com.ichi2.anki

import android.content.Context
import android.content.Intent
import android.net.Uri
import android.os.Bundle
import android.os.Message
import androidx.annotation.CheckResult
import androidx.annotation.VisibleForTesting
import androidx.core.app.TaskStackBuilder
import androidx.core.content.FileProvider
import androidx.work.WorkManager
import com.ichi2.anki.common.analytics.reportPotentiallyDeadCode
import com.ichi2.anki.common.annotations.NeedsTest
import com.ichi2.anki.common.coroutines.applicationScope
import com.ichi2.anki.common.destinations.BrowserDestination
import com.ichi2.anki.common.destinations.NoteEditorDestination
import com.ichi2.anki.common.destinations.addNextIntent
import com.ichi2.anki.common.destinations.navigate
import com.ichi2.anki.common.preferences.sharedPrefs
import com.ichi2.anki.common.storage.CollectionHelper
import com.ichi2.anki.common.storage.StorageDecision
import com.ichi2.anki.common.storage.grantedStoragePermissions
import com.ichi2.anki.common.utils.android.showThemedToast
import com.ichi2.anki.common.utils.ext.getParcelableExtraCompat
import com.ichi2.anki.dialogs.DialogHandler.Companion.storeMessage
import com.ichi2.anki.dialogs.DialogHandlerMessage
import com.ichi2.anki.dialogs.requireDeckPickerOrShowError
import com.ichi2.anki.exception.SystemStorageException
import com.ichi2.anki.libanki.DeckId
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.shareddeck.SharedDecksDownloadFragment
import com.ichi2.anki.ui.windows.reviewer.ReviewerFragment
import com.ichi2.anki.utils.MimeTypeUtils
import com.ichi2.anki.worker.SyncWorker
import com.ichi2.utils.FileUtil
import com.ichi2.utils.ImportResult
import com.ichi2.utils.ImportUtils.handleFileImport
import com.ichi2.utils.ImportUtils.isInvalidViewIntent
import com.ichi2.utils.ImportUtils.showImportUnsuccessfulDialog
...
</persisted-output>

[stdout]
// SPDX-License-Identifier: GPL-3.0-or-later
// SPDX-FileCopyrightText: Copyright (c) 2015 Timothy Rae <perceptualchaos2@gmail.com>

package com.ichi2.anki

import android.content.Context
import android.content.Intent
import android.net.Uri
import android.os.Bundle
import android.os.Message
import androidx.annotation.CheckResult
import androidx.annotation.VisibleForTesting
import androidx.core.app.TaskStackBuilder
import androidx.core.content.FileProvider
import androidx.work.WorkManager
import com.ichi2.anki.common.analytics.reportPotentiallyDeadCode
import com.ichi2.anki.common.annotations.NeedsTest
import com.ichi2.anki.common.coroutines.applicationScope
import com.ichi2.anki.common.destinations.BrowserDestination
import com.ichi2.anki.common.destinations.NoteEditorDestination
import com.ichi2.anki.common.destinations.addNextIntent
import com.ichi2.anki.common.destinations.navigate
import com.ichi2.anki.common.preferences.sharedPrefs
import com.ichi2.anki.common.storage.CollectionHelper
import com.ichi2.anki.common.storage.StorageDecision
import com.ichi2.anki.common.storage.grantedStoragePermissions
import com.ichi2.anki.common.utils.android.showThemedToast
import com.ichi2.anki.common.utils.ext.getParcelableExtraCompat
import com.ichi2.anki.dialogs.DialogHandler.Companion.storeMessage
import com.ichi2.anki.dialogs.DialogHandlerMessage
import com.ichi2.anki.dialogs.requireDeckPickerOrShowError
import com.ichi2.anki.exception.SystemStorageException
import com.ichi2.anki.libanki.DeckId
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.shareddeck.SharedDecksDownloadFragment
import com.ichi2.anki.ui.windows.reviewer.ReviewerFragment
import com.ichi2.anki.utils.MimeTypeUtils
import com.ichi2.anki.worker.SyncWorker
import com.ichi2.utils.FileUtil
import com.ichi2.utils.ImportResult
import com.ichi2.utils.ImportUtils.handleFileImport
import com.ichi2.utils.ImportUtils.isInvalidViewIntent
import com.ichi2.utils.ImportUtils.showImportUnsuccessfulDialog
import com.ichi2.utils.IntentUtil.resolveMimeType
import com.ichi2.utils.NetworkUtils
import com.ichi2.utils.TruncatedString
import com.ichi2.utils.copyToClipboard
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import timber.log.Timber
import java.io.File
i

[... 26736 characters omitted here; the full text is in trajectory.json ...]

ErrorDialog.Type.DIALOG_SYNC_SANITY_ERROR_CONFIRM_KEEP_REMOTE
dialogs/SyncErrorDialog.kt:32:import com.ichi2.anki.dialogs.SyncErrorDialog.Type.DIALOG_USER_NOT_LOGGED_IN_SYNC
dialogs/SyncErrorDialog.kt:73:            DIALOG_USER_NOT_LOGGED_IN_SYNC -> {
dialogs/SyncErrorDialog.kt:92:            DIALOG_SYNC_CONFLICT_RESOLUTION -> {
dialogs/SyncErrorDialog.kt:101:                        requireSyncErrorDialogListener().showSyncErrorDialog(DIALOG_SYNC_CONFLICT_CONFIRM_KEEP_LOCAL)
dialogs/SyncErrorDialog.kt:103:                        requireSyncErrorDialogListener().showSyncErrorDialog(DIALOG_SYNC_CONFLICT_CONFIRM_KEEP_REMOTE)
dialogs/SyncErrorDialog.kt:108:            DIALOG_SYNC_CONFLICT_CONFIRM_KEEP_LOCAL -> {
dialogs/SyncErrorDialog.kt:117:            DIALOG_SYNC_CONFLICT_CONFIRM_KEEP_REMOTE -> {
dialogs/SyncErrorDialog.kt:126:            DIALOG_SYNC_SANITY_ERROR -> {
dialogs/SyncErrorDialog.kt:130:                        requireSyncErrorDialogListener().showSyncErrorDialog(DIAL
[metadata] {"noOutputExpected": false, "persistedOutputPath": "/logs/agent/sessions/projects/-home-Anki-Android/ea2f665e-3393-4e16-9512-6ba2009b4267/tool-results/by7r3usrq.txt", "persistedOutputSize": 36480}
```


## Step 6 · agent · 09:17:47 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; grep -n -i "sync" IntentHandler.kt; grep -n "DO_SYNC\|DialogHandlerMessage.*Sync\|SyncMessage" -r . | head -20; ls sync worker; grep -n "toSyncAuth\|toWorkData" -r . | head
```

**Result**

```
38:import com.ichi2.anki.worker.SyncWorker
78:        // TODO block the UI with some kind of ProgressDialog instead of cancelling the sync work
81:                SyncWorker.cancel(this)
107:            LaunchType.SYNC -> runIfStoragePermissions { handleSyncIntent(reloadIntent, action) }
208:    private fun handleSyncIntent(
212:        Timber.i("Handling Sync Intent")
213:        sendDoSyncMsg()
352:        SYNC,
417:            } else if ("com.ichi2.anki.DO_SYNC" == action) {
418:                LaunchType.SYNC
429:         * Send a Message to AnkiDroidApp so that the DialogMessageHandler forces a sync
431:        fun sendDoSyncMsg() {
433:            storeMessage(DoSync().toMessage())
438:                LaunchType.SYNC,
450:        class DoSync :
452:                which = WhichDialogHandler.MSG_DO_SYNC,
453:                analyticName = "DoSyncDialog",
455:            override fun handleAsyncMessage(activity: AnkiActivity) {
456:                // we may be called via any AnkiActivity but sync is a DeckPicker thing
460:                val millisecondsSinceLastSync = millisecondsSinceLastSync()
461:                val limited = millisecondsSinceLastSync < INTENT_SYNC_MIN_INTERVAL
463:                    deckPicker.sync()
465:                    val err = res.getString(CommonString.sync_error)
468:                            max((INTENT_SYNC_MIN_INTERVAL - millisecondsSinceLastSync) / 1000, 1)
473:                                CommonPlurals.sync_automatic_sync_needs_more_time,
477:                        deckPicker.showSimpleNotification(err, message, NotificationChannel.SYNC)
482:                            NotificationChannel.SYNC,
492:                const val INTENT_SYNC_MIN_INTERVAL =
494:                        2 * 60000 // 2min minimum sync interval
IntentHandler.kt:417:            } else if ("com.ichi2.anki.DO_SYNC" == action) {
IntentHandler.kt:452:                which = WhichDialogHandler.MSG_DO_SYNC,
dialogs/SyncErrorDialog.kt:260:                    joinSyncMessages(dialogMessage, syncMessage)
dialogs/SyncErrorDialog.kt:271:    private fun joinSyncMessages(
dialogs/SyncErrorDialog.kt:373:    ) : DialogHandlerMessage(WhichDialogHandler.MSG_SHOW_SYNC_ERROR_DIALOG, "SyncErrorDialog") {
dialogs/DialogHandler.kt:113:                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
dialogs/DialogHandler.kt:127:        MSG_DO_SYNC(8),
sync:
MeteredSyncPermission.kt
MeteredSyncPolicy.kt
SchemaChanges.kt

worker:
SyncAuthWorkData.kt
SyncMediaWorker.kt
SyncWorker.kt
UniqueWorkNames.kt
WithLockUnlessSwitching.kt
worker/SyncWorker.kt:84:        val auth = inputData.toSyncAuth() ?: return Result.failure()
worker/SyncWorker.kt:244:                    .putAll(syncAuth.toWorkData())
worker/SyncAuthWorkData.kt:14:internal fun SyncAuth.toWorkData(): Data = workDataOf(SYNC_AUTH_KEY to toProto().toByteArray())
worker/SyncAuthWorkData.kt:16:internal fun Data.toSyncAuth(): SyncAuth? {
worker/SyncMediaWorker.kt:75:            val auth = requireNotNull(inputData.toSyncAuth())
worker/SyncMediaWorker.kt:222:                .setInputData(auth.toWorkData())

[stdout]
38:import com.ichi2.anki.worker.SyncWorker
78:        // TODO block the UI with some kind of ProgressDialog instead of cancelling the sync work
81:                SyncWorker.cancel(this)
107:            LaunchType.SYNC -> runIfStoragePermissions { handleSyncIntent(reloadIntent, action) }
208:    private fun handleSyncIntent(
212:        Timber.i("Handling Sync Intent")
213:        sendDoSyncMsg()
352:        SYNC,
417:            } else if ("com.ichi2.anki.DO_SYNC" == action) {
418:                LaunchType.SYNC
429:         * Send a Message to AnkiDroidApp so that the DialogMessageHandler forces a sync
431:        fun sendDoSyncMsg() {
433:            storeMessage(DoSync().toMessage())
438:                LaunchType.SYNC,
450:        class DoSync :
452:                which = WhichDialogHandler.MSG_DO_SYNC,
453:                analyticName = "DoSyncDialog",
455:            override fun handleAsyncMessage(activity: AnkiActivity) {
456:                // we may be called via any AnkiActivity but sync is a DeckPicker thing
460:                val millisecondsSinceLastSync = millisecondsSinceLastSync()
461:                val limited = millisecondsSinceLastSync < INTENT_SYNC_MIN_INTERVAL
463:                    deckPicker.sync()
465:                    val err = res.getString(CommonString.sync_error)
468:                            max((INTENT_SYN

[... 594 characters omitted here; the full text is in trajectory.json ...]

SyncErrorDialog.kt:260:                    joinSyncMessages(dialogMessage, syncMessage)
dialogs/SyncErrorDialog.kt:271:    private fun joinSyncMessages(
dialogs/SyncErrorDialog.kt:373:    ) : DialogHandlerMessage(WhichDialogHandler.MSG_SHOW_SYNC_ERROR_DIALOG, "SyncErrorDialog") {
dialogs/DialogHandler.kt:113:                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
dialogs/DialogHandler.kt:127:        MSG_DO_SYNC(8),
sync:
MeteredSyncPermission.kt
MeteredSyncPolicy.kt
SchemaChanges.kt

worker:
SyncAuthWorkData.kt
SyncMediaWorker.kt
SyncWorker.kt
UniqueWorkNames.kt
WithLockUnlessSwitching.kt
worker/SyncWorker.kt:84:        val auth = inputData.toSyncAuth() ?: return Result.failure()
worker/SyncWorker.kt:244:                    .putAll(syncAuth.toWorkData())
worker/SyncAuthWorkData.kt:14:internal fun SyncAuth.toWorkData(): Data = workDataOf(SYNC_AUTH_KEY to toProto().toByteArray())
worker/SyncAuthWorkData.kt:16:internal fun Data.toSyncAuth(): SyncAuth? {
worker/SyncMediaWorker.kt:75:            val auth = requireNotNull(inputData.toSyncAuth())
worker/SyncMediaWorker.kt:222:                .setInputData(auth.toWorkData())
[metadata] {"noOutputExpected": false}
```


## Step 7 · agent · 09:17:48 UTC

Update: the sync intent runs through `DeckPicker.sync()` today. I'm reading the auth work-data code, the intent handler and `Sync.kt` before changing anything.

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; cat worker/SyncAuthWorkData.kt worker/UniqueWorkNames.kt; sed -n 60,115p IntentHandler.kt; sed -n 200,220p IntentHandler.kt; sed -n 405,520p IntentHandler.kt; grep -n "timeout\|Timeout\|fun \|SyncAuth\|syncAuth" Sync.kt | head -120
```

**Result**

```
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.worker

import androidx.work.Data
import androidx.work.workDataOf
import anki.sync.syncAuth
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.sync.SyncAuth

private const val SYNC_AUTH_KEY = "syncAuth"

/** Preserve all sync settings, including the network timeout, when passing auth to either worker. */
internal fun SyncAuth.toWorkData(): Data = workDataOf(SYNC_AUTH_KEY to toProto().toByteArray())

internal fun Data.toSyncAuth(): SyncAuth? {
    getByteArray(SYNC_AUTH_KEY)?.let { return SyncAuth(anki.sync.SyncAuth.parseFrom(it)) }

    // Temporary workaround for an app update from <2.26.0
    val hkey = getString("hkey") ?: return null
    return SyncAuth(
        syncAuth {
            this.hkey = hkey
            getString("endpoint")?.let { endpoint = it }
            ioTimeoutSecs = Prefs.networkTimeoutSecs
        },
    )
}
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.worker

object UniqueWorkNames {
    const val SYNC = "sync"
    const val SYNC_MEDIA = "syncMedia"
}
 * @author Tim
 */
class IntentHandler : AbstractIntentHandler() {
    override fun onCreate(savedInstanceState: Bundle?) {
        // Note: This is our entry point from the launcher with intent: android.intent.action.MAIN
        if (showedActivityFailedScreen(savedInstanceState)) {
            return
        }
        super.onCreate(savedInstanceState)
        val intent = intent
        Timber.v(intent.toString())
        val reloadIntent = Intent(this, DeckPicker::class.java)
        reloadIntent.setDataAndType(getIntent().data, getIntent().type)
        val action = intent.action
        // #6157 - We want to block actions that need permissions we don't have, but not the default case
        // as this requires nothing
        val runIfStoragePermissions = { runnable: () -> Unit -> performActionIfStorageAccessible(reloadIntent, action) { runnable() } }
        val launchType = getLaunchType(intent)
        // TODO block the UI with some kind of ProgressDialog instead of cancelling the sync work
        if (requiresCollectionAccess(launchType)) {
            if (WorkManager.isInitialized()) {
                SyncWorker.cancel(this)
            } else {
                // #18899: suspected dead code now that backup recovery runs first.
                reportPotentiallyDeadCode("IntentHandler.WorkManagerNotInitialized")
            }
        }
        when (launchType) {
            LaunchType.FILE_IMPORT ->
                runIfStoragePermissions {
                    handleFileImport(intent, reloadIntent, action)
                }
            LaunchType.TEXT_IMPORT ->
                runIfStoragePermissions {
                    onSelectedCsvForImport(intent)
                    finish()
                }
            LaunchType.IMAGE_IMPORT ->
                runIfStoragePermissions {
                    handleImageImport(intent)
                    finish()
                }
            LaunchType.SHARED_TEXT ->
                runIfStoragePermissions {
                    handleSharedText(intent)
                    finish()
                }
            LaunchType.SYNC -> runIfStoragePermissions { handleSyncIntent(reloadIntent, action) }
            LaunchType.REVIEW -> runIfStoragePermissions { handleReviewIntent(reloadIntent, intent) }
            LaunchType.OPEN_BROWSER -> runIfStoragePermissions { handleBrowserIntent(intent) }
            LaunchType.DEFAULT_START_APP_IF_NEW -> {
                Timber.d("onCreate() performing default action")
                launchDeckPickerIfNoOtherTasks(reloadIntent)
            }
            LaunchType.COPY_DEBUG_INFO -> {
                copyDebugInfoToClipboard(intent)
        TaskStackBuilder
            .create(applicationContext)
            .addNextIntent(reloadIntent)
            .addNextIntent(reviewIntent)
            .startActivities()
        finish()
    }

    private fun handleSyncIntent(
        reloadIntent: Intent,
        action: String?,
    ) {
        Timber.i("Handling Sync Intent")
        sendDoSyncMsg()
        reloadIntent.action = action
        reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
        startActivity(reloadIntent)
        finish()
    }

    private fun handleFileImport(
            return if (intent.isBrowserDeepLink()) {
                LaunchType.OPEN_BROWSER
            } else if (action == Intent.ACTION_SEND || (Intent.ACTION_VIEW == action && isVa

[... 15006 characters omitted here; the full text is in trajectory.json ...]

.hkey.isNullOrEmpty()
92:fun millisecondsSinceLastSync() = TimeManager.time.intTimeMS() - Prefs.lastSyncTime
94:fun DeckPicker.handleNewSync(
99:    val auth = syncAuth() ?: return
114:            } catch (exc: BackendSyncException.BackendSyncAuthFailedException) {
149:private fun BackendSyncException.isClockOffException(): Boolean =
159:private fun BackendSyncException.isCollectionTooLargeException(): Boolean =
162:fun updateLogin(
170:fun cancelSync(backend: Backend) {
175:private suspend fun handleNormalSync(
177:    auth: SyncAuth,
250:private fun fullDownloadProgress(title: String): ProgressContext.() -> Unit =
252:        fun Progress.FullSync.toAmount() = ProgressContext.Amount(transferred.toLong(), total.toLong())
260:private suspend fun handleDownload(
262:    auth: SyncAuth,
308:private suspend fun handleUpload(
310:    auth: SyncAuth,
346:fun cancelMediaSync(backend: Backend) {
357:fun shouldFetchMedia(): Boolean {
363:suspend fun monitorMediaSync(deckPicker: DeckPicker) {
382:    fun showMessage(msg: String) = deckPicker.showSnackbar(msg, Snackbar.LENGTH_SHORT)
413:fun DeckPicker.showSyncLogMessage(
434:fun setLastSyncTimeToNow() {
[metadata] {"noOutputExpected": false}
```


## Step 8 · agent · 09:17:51 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "class SyncAuth" --include=*.kt . ; sed -n 50,100p AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt; sed -n 170,350p AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt; sed -n 425,450p AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt; cat AnkiDroid/src/main/java/com/ichi2/anki/sync/MeteredSyncPolicy.kt
```

**Result**

```
anki-common/src/test/kotlin/com/ichi2/anki/sync/SyncAuthTest.kt:10:class SyncAuthTest {
anki-common/src/main/kotlin/com/ichi2/anki/sync/SyncAuth.kt:15:class SyncAuth(
}

enum class ConflictResolution {
    FULL_DOWNLOAD,
    FULL_UPLOAD,
}

fun syncAuth(): SyncAuth? {
    // Grab custom sync certificate from preferences (default is the empty string) and set it in CollectionManager
    val currentSyncCertificate = Prefs.customSyncCertificate ?: ""
    CollectionManager.updateCustomCertificate(currentSyncCertificate)

    val resolvedEndpoint = getEndpoint()
    return Prefs.hkey?.let {
        syncAuth {
            this.hkey = it
            if (resolvedEndpoint != null) {
                this.endpoint = resolvedEndpoint
            }
            this.ioTimeoutSecs = Prefs.networkTimeoutSecs
        }.let(::SyncAuth)
    }
}

fun getEndpoint(): String? {
    val currentEndpoint = Prefs.currentSyncUri?.ifEmpty { null }
    val customEndpoint =
        if (Prefs.isCustomSyncEnabled) {
            Prefs.customSyncUri
        } else {
            null
        }
    return currentEndpoint ?: customEndpoint
}

/**
 * Whether the user has a sync account.
 * Returning true does not guarantee that the user actually synced recently,
 * or even that the ankiweb account is still valid.
 */
fun isLoggedIn(): Boolean = !Prefs.hkey.isNullOrEmpty()

fun millisecondsSinceLastSync() = TimeManager.time.intTimeMS() - Prefs.lastSyncTime

fun DeckPicker.handleNewSync(
    conflict: ConflictResolution?,
    syncMedia: Boolean,
    meteredSyncPermission: MeteredSyncPermission = MeteredSyncPermission.USE_PREFERENCES,
) {
    val auth = syncAuth() ?: return
    val mediaNetworkType = MeteredSyncPolicy.getNetworkTypeRequiredForSync(forMedia = true, permission = meteredSyncPermission)
fun cancelSync(backend: Backend) {
    backend.setWantsAbort()
    backend.abortSync()
}

private suspend fun handleNormalSync(
    deckPicker: DeckPicker,
    auth: SyncAuth,
    syncMedia: Boolean,
    mediaNetworkType: NetworkType,
) {
    Timber.i("Sync: Normal collection sync")
    var auth2 = auth
    val output =
        deckPicker.withProgress(
            extractProgress = {
                if (progress.hasNormalSync()) {
                    text = progress.normalSync.run { "$added\n$removed" }
                }
            },
            onCancel = ::cancelSync,
            manualCancelButton = CommonString.dialog_cancel,
        ) {
            withColExclusive(
                operation = CollectionOperation.SYNC,
                onCancel = ::cancelSync,
            ) {
                syncCollection(auth2, syncMedia = false) // media is synced by SyncMediaWorker
            }
        }

    if (output.hasNewEndpoint() && output.newEndpoint.isNotEmpty()) {
        Timber.i("sync endpoint updated")
        Prefs.currentSyncUri = output.newEndpoint
        auth2 = auth.withEndpoint(output.newEndpoint)
    }
    val mediaUsn =
        if (syncMedia) {
            output.serverMediaUsn
        } else {
            null
        }

    Timber.i("sync result: ${output.required}")
    when (output.required) {
        // a successful sync returns this value
        SyncCollectionResponse.ChangesRequired.NO_CHANGES -> {
            // scheduler version may have changed
            withCol { _loadScheduler() }
            val message = if (syncMedia) CommonString.col_synced_media_in_background else CommonString.sync_database_acknowledge
            deckPicker.showSyncLogMessage(message, output.serverMessage)
            deckPicker.refreshState()
            if (syncMedia) {
                SyncMediaWorker.start(deckPicker, auth2, mediaNetworkType)
            }
        }

        SyncCollectionResponse.ChangesRequired.FULL_DOWNLOAD -> {
            handleDownload(deckPicker, auth2, mediaUsn, mediaNetworkType)
        }

        SyncCollectionResponse.ChangesRequired.FULL_UPLOAD -> {
            handleUpload(deckPicker, auth2, mediaUsn, mediaNetworkType)
        }

        SyncCollectionResponse.ChangesRequired.FULL_SYNC -> {
            deckPicker.mediaUsnOnConflict = mediaUsn
            deckPicker.mediaNetworkTypeOnConflict = mediaNetworkType
            deckPicker.showSyncErrorDialog(SyncErrorDialog.Type.DIALOG_SYNC_CONFLICT_RESOLUTION)
        }

        SyncCollectionResponse.ChangesRequired.NORMAL_SYNC,
        SyncCollectionResponse.ChangesRequired.UNRECOGNIZED,
        null,
        -> {
            TODO("should never happen")
        }
    }
}

private f

[... 17806 characters omitted here; the full text is in trajectory.json ...]

ync earlier in this
     *   attempt (e.g. retry after conflict resolution); skips the warning.
     * @param onDialogShown invoked only if the warning dialog is displayed
     * @param onConfirm receives the metered-network permission for this attempt
     */
    context(context: Context)
    fun confirmThen(
        skipPrompt: Boolean = false,
        onDialogShown: () -> Unit,
        onConfirm: (permission: MeteredSyncPermission) -> Unit,
    ) {
        if (skipPrompt) {
            onConfirm(MeteredSyncPermission.ALLOW_METERED_SYNC_THIS_TIME)
            return
        }
        if (!shouldBlock()) {
            onConfirm(MeteredSyncPermission.USE_PREFERENCES)
            return
        }
        AlertDialog.Builder(context).show {
            message(CommonString.metered_sync_data_warning)
            positiveButton(CommonString.dialog_continue) { onConfirm(MeteredSyncPermission.ALLOW_METERED_SYNC_THIS_TIME) }
            negativeButton(CommonString.dialog_cancel)
            checkBoxPrompt(CommonString.button_do_not_show_again) { checked ->
                setAlwaysAllow(checked)
            }
        }
        onDialogShown()
    }
}
[metadata] {"noOutputExpected": false}
```


## Step 9 · agent · 09:17:53 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; cat anki-common/src/main/kotlin/com/ichi2/anki/sync/SyncAuth.kt; grep -rn "SyncWorker.start\|SyncMediaWorker.start\|SyncAuth(" --include=*.kt AnkiDroid/src/main | grep -v "^AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncAuth"; git log --oneline | head -5; grep -n "syncCollection\|fullUploadOrDownload" -r AnkiDroid/src/main --include=*.kt | grep "fun "
```

**Result**

```
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.sync

import anki.sync.SyncCollectionResponse
import anki.sync.SyncStatusResponse
import com.ichi2.anki.libanki.Collection
import net.ankiweb.rsdroid.Backend

/**
 * App representation of backend sync credentials.
 *
 * @see [anki.sync.SyncAuth]
 */
class SyncAuth(
    private val proto: anki.sync.SyncAuth,
) {
    val hkey: String
        get() = proto.hkey

    /** Null selects the default AnkiWeb server. */
    val endpoint: String?
        get() = proto.endpoint.takeIf { proto.hasEndpoint() }

    fun toProto(): anki.sync.SyncAuth = proto

    fun withEndpoint(endpoint: String): SyncAuth = SyncAuth(proto.toBuilder().setEndpoint(endpoint).build())
}

fun Backend.syncStatus(auth: SyncAuth): SyncStatusResponse = syncStatus(auth.toProto())

fun Backend.syncMedia(auth: SyncAuth) = syncMedia(input = auth.toProto())

fun Collection.syncCollection(
    auth: SyncAuth,
    syncMedia: Boolean,
): SyncCollectionResponse = syncCollection(auth.toProto(), syncMedia)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:223:                SyncMediaWorker.start(deckPicker, auth2, mediaNetworkType)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:300:            SyncMediaWorker.start(deckPicker, auth, mediaNetworkType)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:339:            SyncMediaWorker.start(deckPicker, auth, mediaNetworkType)
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1697:                        SyncMediaWorker.start(this, auth)
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1704:                        SyncWorker.start(this, auth, shouldFetchMedia())
AnkiDroid/src/main/java/com/ichi2/anki/account/LoginViewModel.kt:98:            SyncAuth(syncLogin(username, password, endpoint))
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncMediaWorker.kt:75:            val auth = requireNotNull(inputData.toSyncAuth())
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:84:        val auth = inputData.toSyncAuth() ?: return Result.failure()
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:177:        SyncMediaWorker.start(applicationContext, auth)
ffe1bbd Restored padding so the FAB no longer hides on scroll or overlaps item
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:114:    private suspend fun syncCollection(

[stdout]
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.sync

import anki.sync.SyncCollectionResponse
import anki.sync.SyncStatusResponse
import com.ichi2.anki.libanki.Collection
import net.ankiweb.rsdroid.Backend

/**
 * App representation of backend sync credentials.
 *
 * @see [anki.sync.SyncAuth]
 */
class SyncAuth(
    private val proto: anki.sync.SyncAuth,
) {
    val hkey: String
        get() = proto.hkey

    /** Null selects the default AnkiWeb server. */
    val endpoint: String?
        get() = proto.endpoint.takeIf { proto.hasEndpoint() }

    fun toProto(): anki.sync.SyncAuth = proto

    fun withEndpoint(endpoint: String): SyncAuth = SyncAuth(proto.toBuilder().setEndpoint(endpoint).build())
}

fun Backend.syncStatus(auth: SyncAuth): SyncStatusResponse = syncStatus(auth.toProto())

fun Backend.syncMedia(auth: SyncAuth) = syncMedia(input = auth.toProto())

fun Collection.syncCollection(
    auth: SyncAuth,
    syncMedia: Boolean,
): SyncCollectionResponse = syncCollection(auth.toProto(), syncMedia)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:223:                SyncMediaWorker.start(deckPicker, auth2, mediaNetworkType)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:300:            SyncMediaWorker.start(deckPicker, auth, mediaNetworkType)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:339:            SyncMediaWorker.start(deckPicker, auth, mediaNetworkType)
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1697:                        SyncMediaWorker.start(this, auth)
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1704:                        SyncWorker.start(this, auth, shouldFetchMedia())
AnkiDroid/src/main/java/com/ichi2/anki/account/LoginViewModel.kt:98:            SyncAuth(syncLogin(username, password, endpoint))
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncMediaWorker.kt:75:            val auth = requireNotNull(inputData.toSyncAuth())
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:84:        val auth = inputData.toSyncAuth() ?: return Result.failure()
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:177:        SyncMediaWorker.start(applicationContext, auth)
ffe1bbd Restored padding so the FAB no longer hides on scroll or overlaps item
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:114:    private suspend fun syncCollection(
[metadata] {"noOutputExpected": false}
```


## Step 10 · agent · 09:17:58 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; sed -n 1670,1715p DeckPicker.kt; grep -n "withColExclusive\|CollectionOperation\|isBusy\|Mutex\|fun \|val .*Lock" CollectionManager.kt | head -60; grep -rn "enum class CollectionOperation" -A12 .; grep -n "fun createBackup\|fun fullUploadOrDownload\|fun .*reopen\|fun .*close" -r . ../../../../../../../libanki/src/main 2>/dev/null| head
```

**Result**

```
-> false
                SyncStatusResponse.Required.FULL_SYNC,
                SyncStatusResponse.Required.NORMAL_SYNC,
                -> true
            }
        }

        fun syncIntervalPassed(): Boolean =
            (TimeManager.time.intTimeMS() - Prefs.lastSyncTime) > AUTOMATIC_SYNC_MINIMAL_INTERVAL.inWholeMilliseconds

        when {
            !Prefs.isAutoSyncEnabled -> Timber.d("autoSync: not enabled")
            MeteredSyncPolicy.shouldBlock() -> Timber.d("autoSync: blocked by metered connection")
            !NetworkUtils.isOnline -> Timber.d("autoSync: offline")
            !runInBackground && !syncIntervalPassed() -> Timber.d("autoSync: interval not passed")
            !isLoggedIn() -> Timber.d("autoSync: not logged in")
            else -> {
                // Startup may have failed to open the collection. Do not sync on exit in that case.
                val hasChanges = areThereChangesToSync()
                if (hasChanges == null) {
                    Timber.d("autoSync: collection not open")
                    return false
                }
                if (!hasChanges) {
                    Timber.d("autoSync: no collection changes to sync. Syncing media if set")
                    if (shouldFetchMedia()) {
                        val auth = syncAuth() ?: return false
                        SyncMediaWorker.start(this, auth)
                    }
                    setLastSyncTimeToNow()
                } else {
                    if (runInBackground) {
                        Timber.i("autoSync: starting background")
                        val auth = syncAuth() ?: return false
                        SyncWorker.start(this, auth, shouldFetchMedia())
                    } else {
                        Timber.i("autoSync: starting foreground")
                        sync()
                    }
                    return true
                }
            }
        }
        return false
    }

ugrep: warning: CollectionManager.kt: No such file or directory
BackendBackups.kt:60:private suspend fun createBackup(force: Boolean) =
BackendBackups.kt:65:private suspend fun createBackupHoldingLock(force: Boolean): Boolean {
AndroidTtsPlayer.kt:210:    override fun close() {
NoteTypeFieldEditor.kt:526:    private fun closeActivity() {
AnkiActivity.kt:684:    fun closeCollectionAndFinish() {
StudyOptionsFragment.kt:208:    private fun closeStudyOptions(result: Int) {
AbstractFlashcardViewer.kt:1967:    protected open fun closeReviewer(result: Int) {
NavigationDrawerActivity.kt:481:    private fun closeDrawer() {
DeckPickerFloatingActionMenu.kt:140:    fun closeFloatingActionMenu(
MetaDB.kt:168:    fun closeDB() {

[stdout]
                -> false
                SyncStatusResponse.Required.FULL_SYNC,
                SyncStatusResponse.Required.NORMAL_SYNC,
                -> true
            }
        }

        fun syncIntervalPassed(): Boolean =
            (TimeManager.time.intTimeMS() - Prefs.lastSyncTime) > AUTOMATIC_SYNC_MINIMAL_INTERVAL.inWholeMilliseconds

        when {
            !Prefs.isAutoSyncEnabled -> Timber.d("autoSync: not enabled")
            MeteredSyncPolicy.shouldBlock() -> Timber.d("autoSync: blocked by metered connection")
            !NetworkUtils.isOnline -> Timber.d("autoSync: offline")
            !runInBackground && !syncIntervalPassed() -> Timber.d("autoSync: interval not passed")
            !isLoggedIn() -> Timber.d("autoSync: not logged in")
            else -> {
                // Startup may have failed to open the collection. Do not sync on exit in that case.
                val hasChanges = areThereChangesToSync()
                if (hasChanges == null) {
                    Timber.d("autoSync: collection not open")
                    return false
                }
                if (!hasChanges) {
                    Timber.d("autoSync: no collection changes to sync. Syncing media if set")
                    if (shouldFetchMedia()) {
                        val auth = syncAuth() ?: return false
                        SyncMediaWorker.start(this, auth)
                    }
                    setLastSyncTimeToNow()
                } else {
                    if (runInBackground) {
                        Timber.i("autoSync: starting background")
                        val auth = syncAuth() ?: return false
                        SyncWorker.start(this, auth, shouldFetchMedia())
                    } else {
                        Timber.i("autoSync: starting foreground")
                        sync()
                    }
                    return true
                }
            }
        }
        return false
    }

ugrep: warning: CollectionManager.kt: No such file or directory
BackendBackups.kt:60:private suspend fun createBackup(force: Boolean) =
BackendBackups.kt:65:private suspend fun createBackupHoldingLock(force: Boolean): Boolean {
AndroidTtsPlayer.kt:210:    override fun close() {
NoteTypeFieldEditor.kt:526:    private fun closeActivity() {
AnkiActivity.kt:684:    fun closeCollectionAndFinish() {
StudyOptionsFragment.kt:208:    private fun closeStudyOptions(result: Int) {
AbstractFlashcardViewer.kt:1967:    protected open fun closeReviewer(result: Int) {
NavigationDrawerActivity.kt:481:    private fun closeDrawer() {
DeckPickerFloatingActionMenu.kt:140:    fun closeFloatingActionMenu(
MetaDB.kt:168:    fun closeDB() {
[metadata] {"noOutputExpected": false}
```


## Step 11 · agent · 09:18:00 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "fun withColExclusive\|enum class CollectionOperation\|object CollectionManager" --include=*.kt . ; grep -n "SYNC\b" -r --include=*.kt AnkiDroid/src/main | grep -i "CollectionOperation" 
```

**Result**

```
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLease.kt:18:enum class CollectionOperation {
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:56:object CollectionManager {
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:194:                operation = CollectionOperation.SYNC,

[stdout]
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLease.kt:18:enum class CollectionOperation {
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:56:object CollectionManager {
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:194:                operation = CollectionOperation.SYNC,
[metadata] {"noOutputExpected": false}
```


## Step 12 · agent · 09:18:01 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/anki-common/src/main/kotlin/com/ichi2/anki; cat CollectionLease.kt; grep -n "Lease\|exclusive\|Exclusive\|fun " CollectionManager.kt | head -80
```

**Result**

```
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki

import com.ichi2.anki.common.time.TimeManager
import com.ichi2.anki.libanki.EpochMilliseconds
import kotlinx.coroutines.CancellationException
import net.ankiweb.rsdroid.Backend

/**
 * A collection operation which blocks the collection for a long period of time (Sync, Import, etc...).
 *
 * NOTE: This is defined by duration; all collection operations block.
 *
 * @see CollectionManager.withColExclusive
 */
// TODO: #17551 Add leases for unused constants & profile the app to find more
enum class CollectionOperation {
    SYNC,
    FULL_DOWNLOAD,
    FULL_UPLOAD,
    IMPORT_COLLECTION_PACKAGE,
    CHECK_DATABASE,
    CHECK_MEDIA,
    EMPTY_CARDS,
}

/**
 * An in-flight [CollectionOperation]: either running on the collection queue, or waiting to enter
 * it, acting as an exclusive lock.
 *
 * @param operation what is holding the queue
 * @param cancelQueued cancels the coroutine waiting to enter the collection queue
 * @param cancelRunning requests cancellation of the running operation without waiting for it to end
 */
class CollectionLease internal constructor(
    val operation: CollectionOperation,
    val startedAt: EpochMilliseconds,
    private val cancelQueued: () -> Unit,
    private val cancelRunning: (Backend) -> Unit,
) {
    private sealed class State {
        data object Queued : State()

        /** @param backend the collection was opened against, for [cancelRunning] */
        data class Running(
            val backend: Backend,
        ) : State()

        data object Cancelled : State()

        data object Finished : State()
    }

    private val lock = Any()
    private var state: State = State.Queued

    /**
     * Skip a queued operation, or request cancellation of a running one. A running operation may
     * not stop immediately, or at all. Repeated requests and requests after completion do nothing.
     */
    val cancel: () -> Unit = {
        synchronized(lock) {
            // Keep the callback under the lock: it must finish before another operation starts
            // using the backend, otherwise an old Cancel button could abort that operation.
            when (val current = state) {
                State.Queued -> {
                    state = State.Cancelled
                    cancelQueued()
                }
                is State.Running -> {
                    state = State.Cancelled
                    cancelRunning(current.backend)
                }
                State.Cancelled, State.Finished -> {}
            }
        }
    }

    /**
     * Called inside the collection queue, after opening the collection.
     *
     * @param backend handed to [cancelRunning] if the operation is cancelled while it runs
     */
    internal fun <T> run(
        backend: Backend,
        block: () -> T,
    ): T {
        synchronized(lock) {
            if (state != State.Queued) throw CancellationException("Collection lease cancelled before execution")
            state = State.Running(backend)
        }
        try {
            return block()
        } finally {
            // Disable cancellation before leaving the queue, not when the caller resumes later.
            finish()
        }
    }

    internal fun finish() {
        synchronized(lock) {
            state = State.Finished
        }
    }

    /** Milliseconds elapsed since the operation started. Useful when diagnosing a blocked caller. */
    fun elapsedMs(): Long = TimeManager.time.intTimeMS() - startedAt

    override fun toString(): String = "CollectionLease($operation, held for ${elapsedMs()}ms)"
}
87:    private val leases = CollectionLeaseManager()
127:     *       context(Queue) suspend fun canOnlyBeRunInWithQueue()
129:    private suspend fun <T> withQueue(
160:    suspend inline fun <T> withCol(
175:    internal suspend fun <T> withColInternal(
189:     * * Offer cancellation via [CollectionLease.cancel]
192:     * @see withColExclusive
195:    val flowOfCollectionLease: StateFlow<CollectionLease?> = leases.flowOfLease
197:    /** @see flowOfCollectionLease */
198:    val collectionLease: CollectionLease? get() = leases.lease
201:     * [withCol], publishing a [CollectionLease] on [flowOfCollectionLease] for the duration.
208:    suspend fun <T> withColExclusive(
213:        leases.withLease(operation, onCancel) { lease ->
223:    suspend fun <T> withLeaseForTest(
227:        leases.withLease(operation) {
233:     * [CollectionLease] is held

[... 5888 characters omitted here; the full text is in trajectory.json ...]

olOrNull(
269:    fun getBackend(): Backend {
287:    fun compareAnswer(
299:    suspend fun discardBackend() {
306:    private fun discardBackendInner() {
317:    private suspend fun ensureBackend() {
324:    private fun ensureBackendInner() {
333:    suspend fun ensureClosed() {
340:    private fun ensureClosedInner() {
363:    suspend fun ensureOpen() {
378:    private fun ensureOpenInner() {
415:    suspend fun deleteCollectionDirectory() {
422:    fun getCollectionDirectory() = CollectionHelper.getCurrentAnkiDroidDirectory(appContext.sharedPrefs())
426:    fun collectionPathInValidFolder(): CollectionFiles {
438:    private fun <T> blockForQueue(block: CollectionManager.() -> T): T =
449:    fun closeCollectionBlocking() {
464:    fun getColUnsafe(): Collection =
479:    private fun <T> logUIHangs(block: () -> T): T {
514:    fun isOpenUnsafe(): Boolean =
529:    fun setColForTests(col: Collection?) {
550:    suspend fun importColpkg(colpkgPath: String) {
573:    fun setTestDispatcher(
596:    fun updateCustomCertificate(cert: String): Boolean {
623:        fun triggerFailure() {
634:fun Collection.reopen(afterFullSync: Boolean = false) =
[metadata] {"noOutputExpected": false}
```


## Step 13 · agent · 09:18:11 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; sed -n 1,48p Sync.kt; grep -rn "sendDoSyncMsg\|DoSync" /home/Anki-Android/AnkiDroid/src --include=*.kt | grep -v "IntentHandler.kt:4[3-5]"; grep -n "BackupManager\|createBackup" BackendBackups.kt | head
```

**Result**

```
// SPDX-License-Identifier: GPL-3.0-or-later
// SPDX-FileCopyrightText: Copyright (c) 2022 Ankitects Pty Ltd <http://apps.ankiweb.net>

package com.ichi2.anki

import androidx.annotation.StringRes
import androidx.appcompat.app.AlertDialog
import androidx.work.NetworkType
import anki.collection.Progress
import anki.sync.SyncCollectionResponse
import anki.sync.syncAuth
import com.google.android.material.snackbar.Snackbar
import com.ichi2.anki.CollectionManager.TR
import com.ichi2.anki.CollectionManager.withCol
import com.ichi2.anki.CollectionManager.withColExclusive
import com.ichi2.anki.common.time.TimeManager
import com.ichi2.anki.dialogs.SyncErrorDialog
import com.ichi2.anki.observability.ChangeManager.notifySubscribersAllValuesChanged
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.settings.enums.ShouldFetchMedia
import com.ichi2.anki.snackbar.showSnackbar
import com.ichi2.anki.sync.MediaSync
import com.ichi2.anki.sync.MeteredSyncPermission
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.sync.SyncAuth
import com.ichi2.anki.sync.fullUploadOrDownload
import com.ichi2.anki.sync.syncCollection
import com.ichi2.anki.ui.internationalization.sentenceCase
import com.ichi2.anki.worker.SyncMediaWorker
import com.ichi2.preferences.VersatileTextWithASwitchPreference
import com.ichi2.utils.NetworkUtils
import com.ichi2.utils.dismissSafely
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.cancel
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import net.ankiweb.rsdroid.Backend
import net.ankiweb.rsdroid.exceptions.BackendInterruptedException
import net.ankiweb.rsdroid.exceptions.BackendSyncException
import timber.log.Timber
import kotlin.time.Duration.Companion.milliseconds

object SyncPreferences {
    const val CURRENT_SYNC_URI = "currentSyncUri"
    const val CUSTOM_SYNC_URI = "syncBaseUrl"
/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:213:        sendDoSyncMsg()
/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt:113:                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
23: * @throws BackendException if backup creation or completion fails. See [Collection.createBackup]
31:    return createBackup(force = force)
55: * running backup to whichever caller asks first, and [createBackup] asks as soon
60:private suspend fun createBackup(force: Boolean) =
62:        createBackupHoldingLock(force)
65:private suspend fun createBackupHoldingLock(force: Boolean): Boolean {
69:            createBackup(
70:                BackupManager.getBackupDirectoryFromCollection(colDb),

[stdout]
// SPDX-License-Identifier: GPL-3.0-or-later
// SPDX-FileCopyrightText: Copyright (c) 2022 Ankitects Pty Ltd <http://apps.ankiweb.net>

package com.ichi2.anki

import androidx.annotation.StringRes
import androidx.appcompat.app.AlertDialog
import androidx.work.NetworkType
import anki.collection.Progress
import anki.sync.SyncCollectionResponse
import anki.sync.syncAuth
import com.google.android.material.snackbar.Snackbar
import com.ichi2.anki.CollectionManager.TR
import com.ichi2.anki.CollectionManager.withCol
import com.ichi2.anki.CollectionManager.withColExclusive
import com.ichi2.anki.common.time.TimeManager
import com.ichi2.anki.dialogs.SyncErrorDialog
import com.ichi2.anki.observability.ChangeManager.notifySubscribersAllValuesChanged
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.settings.enums.ShouldFetchMedia
import com.ichi2.anki.snackbar.showSnackbar
import com.ichi2.anki.sync.MediaSync
import com.ichi2.anki.sync.MeteredSyncPermission
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.sync.SyncAuth
import com.ichi2.anki.sync.fullUploadOrDownload
import com.ichi2.anki.sync.syncCollection
import com.ichi2.anki.ui.internationalization.sentenceCase
import com.ichi2.anki.worker.SyncMediaWorker
import com.ichi2.preferences.VersatileTextWithASwitchPreference
import com.ichi2.utils.NetworkUtils
import com.ichi2.utils.dismissSafely
import kotlinx.coroutines.CancellationException
import kotlinx.coroutines.CoroutineScope
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.cancel
import kotlinx.coroutines.delay
import kotlinx.coroutines.launch
import kotlinx.coroutines.withContext
import net.ankiweb.rsdroid.Backend
import net.ankiweb.rsdroid.exceptions.BackendInterruptedException
import net.ankiweb.rsdroid.exceptions.BackendSyncException
import timber.log.Timber
import kotlin.time.Duration.Companion.milliseconds

object SyncPreferences {
    const val CURRENT_SYNC_URI = "currentSyncUri"
    const val CUSTOM_SYNC_URI = "syncBaseUrl"
/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:213:        sendDoSyncMsg()
/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt:113:                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
23: * @throws BackendException if backup creation or completion fails. See [Collection.createBackup]
31:    return createBackup(force = force)
55: * running backup to whichever caller asks first, and [createBackup] asks as soon
60:private suspend fun createBackup(force: Boolean) =
62:        createBackupHoldingLock(force)
65:private suspend fun createBackupHoldingLock(force: Boolean): Boolean {
69:            createBackup(
70:                BackupManager.getBackupDirectoryFromCollection(colDb),
[metadata] {"noOutputExpected": false}
```


## Step 14 · agent · 09:18:13 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "object BackupManager\|class BackupManager\|fun .*createBackup(\|fun .*\.close(\|fun .*reopen\|fun .*fullUploadOrDownload" --include=*.kt . | grep -v test
```

**Result**

```
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:634:fun Collection.reopen(afterFullSync: Boolean = false) =
anki-common/src/main/kotlin/com/ichi2/anki/sync/FullSync.kt:29:fun Collection.fullUploadOrDownload(
AnkiDroid/src/main/java/com/ichi2/anki/BackupManager.kt:21:open class BackupManager {
AnkiDroid/src/main/java/com/ichi2/anki/BackendBackups.kt:60:private suspend fun createBackup(force: Boolean) =
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1548:    internal fun createBackup(): Job =
AnkiDroid/src/main/java/com/ichi2/anki/deckpicker/DeckPickerViewModel.kt:415:    suspend fun createBackup() =
AnkiDroid/src/main/java/com/ichi2/anki/cardviewer/CardMediaPlayer.kt:356:private fun Deferred<Closeable>.close(logPrefix: String) {
libanki/src/main/java/com/ichi2/anki/libanki/Sync.kt:9:fun Collection.fullUploadOrDownload(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:319:    fun reopen(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:439:    fun createBackup(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:1383:    fun fullUploadOrDownload(

[stdout]
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:634:fun Collection.reopen(afterFullSync: Boolean = false) =
anki-common/src/main/kotlin/com/ichi2/anki/sync/FullSync.kt:29:fun Collection.fullUploadOrDownload(
AnkiDroid/src/main/java/com/ichi2/anki/BackupManager.kt:21:open class BackupManager {
AnkiDroid/src/main/java/com/ichi2/anki/BackendBackups.kt:60:private suspend fun createBackup(force: Boolean) =
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1548:    internal fun createBackup(): Job =
AnkiDroid/src/main/java/com/ichi2/anki/deckpicker/DeckPickerViewModel.kt:415:    suspend fun createBackup() =
AnkiDroid/src/main/java/com/ichi2/anki/cardviewer/CardMediaPlayer.kt:356:private fun Deferred<Closeable>.close(logPrefix: String) {
libanki/src/main/java/com/ichi2/anki/libanki/Sync.kt:9:fun Collection.fullUploadOrDownload(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:319:    fun reopen(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:439:    fun createBackup(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:1383:    fun fullUploadOrDownload(
[metadata] {"noOutputExpected": false}
```


## Step 15 · agent · 09:18:16 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki; sed -n 1,120p worker/SyncWorkerTest.kt; grep -n "DO_SYNC" -B5 -A25 IntentHandlerTest.kt | head -80
```

**Result**

```
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.worker

import android.app.Notification
import android.app.NotificationManager
import androidx.core.content.getSystemService
import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.work.ListenableWorker.Result
import androidx.work.testing.TestListenableWorkerBuilder
import androidx.work.workDataOf
import anki.collection.Progress
import anki.collection.progress
import anki.sync.SyncAuth
import anki.sync.SyncCollectionResponse
import anki.sync.syncCollectionResponse
import com.ichi2.anki.CollectionManager
import com.ichi2.anki.RobolectricTest
import com.ichi2.anki.notifications.NotificationId
import kotlinx.coroutines.Deferred
import kotlinx.coroutines.Job
import kotlinx.coroutines.async
import kotlinx.coroutines.test.TestScope
import kotlinx.coroutines.test.runCurrent
import net.ankiweb.rsdroid.Backend
import net.ankiweb.rsdroid.BackendFactory
import org.junit.After
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.Shadows.shadowOf
import java.util.concurrent.CountDownLatch
import java.util.concurrent.TimeUnit
import kotlin.test.assertEquals
import kotlin.test.assertFalse
import kotlin.test.assertNotNull
import kotlin.test.assertNull
import kotlin.test.assertTrue

@RunWith(AndroidJUnit4::class)
class SyncWorkerTest : RobolectricTest() {
    /** The current collection sync notification, or null if it has been removed. */
    private val syncNotification: Notification?
        get() = shadowOf(targetContext.getSystemService<NotificationManager>()!!).getNotification(NotificationId.SYNC)

    /** Restores the default backend factory after each test. */
    @After
    fun resetBackendFactory() {
        BackendFactory.setOverride(null)
    }

    @Test
    fun `sync completion waits for the final progress update before removing notification`() =
        runTest {
            val work = runSyncWithBlockedProgress()

            assertEquals(Result.success(), work.await())
            assertNull(syncNotification)
        }

    @Test
    fun `sync failure waits for the final progress update before showing error`() =
        runTest {
            val work = runSyncWithBlockedProgress(syncError = IllegalStateException("sync failed"))

            assertEquals(Result.failure(), work.await())
            val notification = assertNotNull(syncNotification)
            assertEquals("sync failed", notification.extras.getString(Notification.EXTRA_TEXT))
            assertTrue(notification.flags and Notification.FLAG_ONGOING_EVENT == 0)
        }

    @Test
    fun `sync cancellation waits for the final progress update before removing notification`() =
        runTest {
            val work = runSyncWithBlockedProgress(cancelWorker = true)

            work.join()
            assertTrue(work.isCancelled)
            assertNull(syncNotification)
        }

    /** Runs sync with a paused progress update, checks cleanup ordering, then releases the update. */
    private suspend fun TestScope.runSyncWithBlockedProgress(
        syncError: Exception? = null,
        cancelWorker: Boolean = false,
    ): Deferred<Result> {
        val releaseProgress = CountDownLatch(1)
        setUpSyncBackend(releaseProgress, syncError)
        val worker = TestListenableWorkerBuilder<SyncWorker>(targetContext, workDataOf("hkey" to "test")).build()
        val work = async { worker.doWork() }
        try {
            assertCleanupWaitsForProgress(work, cancelWorker)
        } finally {
            releaseProgress.countDown()
        }
        return work
    }

    /** Installs a backend whose sync finishes while a progress update waits for [releaseProgress]. */
    private suspend fun setUpSyncBackend(
        releaseProgress: CountDownLatch,
        syncError: Exception?,
    ) {
        val progressStarted = CountDownLatch(1)
        CollectionManager.discardBackend()
        BackendFactory.setOverride {
            object : Backend() {
                override fun latestProgress(): Progress {
                    progressStarted.countDown()
                    check(releaseProgress.await(10, TimeUnit.SECONDS)) { "test did not release progress" }
                    return progress { normalSync = Progress.NormalSync.getDefaultInstance() }
                }

                override fun syncCollection(
                    auth: SyncAuth,
                    syncMedia: Boolean,
                ): SyncCollectionResponse {
                    check

[... 5990 characters omitted here; the full text is in trajectory.json ...]

yncCollectionResponse { required = SyncCollectionResponse.ChangesRequired.NO_CHANGES }
                }
45-        assertThat(expected, equalTo(LaunchType.FILE_IMPORT))
46-    }
47-
48-    @Test
49-    fun syncIntentReturnsSync() {
50:        val intent = Intent("com.ichi2.anki.DO_SYNC")
51-
52-        val expected = getLaunchType(intent)
53-
54-        assertThat(expected, equalTo(LaunchType.SYNC))
55-    }
56-
57-    @Test
58-    fun reviewIntentReturnsReview() {
59-        val intent = getReviewDeckIntent(Mockito.mock(Context::class.java), 1)
60-
61-        val expected = getLaunchType(intent)
62-
63-        assertThat(expected, equalTo(LaunchType.REVIEW))
64-    }
65-
66-    @Test
67-    fun browserDeepLinkReturnsOpenBrowser() {
68-        // `anki://x-callback-url/browser` is routed through IntentHandler (via a manifest alias) so it
69-        // passes the storage-decision gate before CardBrowser is opened.
70-        val intent = Intent(Intent.ACTION_VIEW, "anki://x-callback-url/browser?search=dog".toUri())
71-
72-        val expected = getLaunchType(intent)
73-
74-        assertThat(expected, equalTo(LaunchType.OPEN_BROWSER))
75-    }
[metadata] {"noOutputExpected": false}
```


## Step 16 · agent · 09:18:18 UTC

Regression test first, per CLAUDE.md: a failed background sync should still update `lastSyncTime`.

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/worker; python3 - <<'E'
p='SyncWorkerTest.kt'
s=open(p).read()
s=s.replace('''    @Test
    fun `sync cancellation waits''','''    @Test
    fun `last sync time is updated when sync fails`() =
        runTest {
            Prefs.lastSyncTime = 0
            val work = runSyncWithBlockedProgress(syncError = IllegalStateException("sync failed"))

            assertEquals(Result.failure(), work.await())
            assertTrue(Prefs.lastSyncTime > 0, "lastSyncTime should be updated after a failed sync")
        }

    @Test
    fun `last sync time is updated when sync is cancelled`() =
        runTest {
            Prefs.lastSyncTime = 0
            val work = runSyncWithBlockedProgress(cancelWorker = true)

            work.join()
            assertTrue(Prefs.lastSyncTime > 0, "lastSyncTime should be updated after a cancelled sync")
        }

    @Test
    fun `sync cancellation waits''',1)
s=s.replace('import com.ichi2.anki.notifications.NotificationId\n','import com.ichi2.anki.notifications.NotificationId\nimport com.ichi2.anki.settings.Prefs\n',1)
open(p,'w').write(s)
E
cd /home/Anki-Android; (timeout 580 ./gradlew --offline :AnkiDroid:testPlayDebugUnitTest --tests '*SyncWorkerTest*' -q 2>&1 | tail -30)
```
```json
{
 "timeout": 600000
}
```

**Result**

```
5 tests completed, 2 failed

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':AnkiDroid:testPlayDebugUnitTest'.
> There were failing tests. See the report at: file:///home/Anki-Android/AnkiDroid/build/reports/tests/testPlayDebugUnitTest/index.html

* Try:
> Run with --scan to get full insights from a Build Scan (powered by Develocity).

BUILD FAILED in 8m 46s

[stdout]
5 tests completed, 2 failed

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':AnkiDroid:testPlayDebugUnitTest'.
> There were failing tests. See the report at: file:///home/Anki-Android/AnkiDroid/build/reports/tests/testPlayDebugUnitTest/index.html

* Try:
> Run with --scan to get full insights from a Build Scan (powered by Develocity).

BUILD FAILED in 8m 46s
[metadata] {"noOutputExpected": false, "hiddenRunFailure": "tests"}
```


## Step 17 · agent · 09:27:10 UTC

The 2 new tests fail as expected, so the implementation comes next. First the worker.

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/worker; python3 - <<'E'
p='SyncWorker.kt'
s=open(p).read()
old_start=s.index('        try {\n            syncCollection(auth, shouldSyncMedia)')
old_end=s.index('    private suspend fun syncCollection(')
new='''        try {
            syncCollection(auth, shouldSyncMedia)
        } catch (cancellationException: CancellationException) {
            Timber.w(cancellationException, "SyncWorker cancelled (user tapped Cancel or WorkManager cancelled)")
            notificationManager?.cancel(NotificationId.SYNC)
            Timber.d("SyncWorker: progress notification cancelled after worker cancellation")
            cancelSync(CollectionManager.getBackend())
            setLastSyncTimeToNow()
            throw cancellationException
        } catch (throwable: Throwable) {
            Timber.w(throwable, "SyncWorker failed")
            notify {
                setContentTitle(applicationContext.getString(CommonString.sync_error))
                throwable.localizedMessage?.let { message ->
                    setContentText(message)
                }
            }
            Timber.d("SyncWorker: showing failure notification")
            setLastSyncTimeToNow()
            return Result.failure()
        }
        Timber.d("SyncWorker: cancelling progress notification (sync completed)")
        notificationManager?.cancel(NotificationId.SYNC)

        Timber.d("SyncWorker: success")
        setLastSyncTimeToNow()
        return Result.success()
    }

'''
s=s[:old_start]+new+s[old_end:]
s=s.replace('''            SyncCollectionResponse.ChangesRequired.NO_CHANGES -> {
                withCol { _loadScheduler() } // scheduler version may have changed
                if (!syncMedia) return
                val syncAuth =
                    if (response.hasNewEndpoint() && response.newEndpoint.isNotEmpty()) {
                        Prefs.currentSyncUri = response.newEndpoint
                        auth.withEndpoint(response.newEndpoint)
                    } else {
                        auth
                    }
                syncMedia(syncAuth)
            }
            SyncCollectionResponse.ChangesRequired.FULL_SYNC,
            SyncCollectionResponse.ChangesRequired.FULL_DOWNLOAD,
            SyncCollectionResponse.ChangesRequired.FULL_UPLOAD,
            -> {
                Timber.d("One-way sync required: Skipping background sync")
            }''','''            SyncCollectionResponse.ChangesRequired.NO_CHANGES -> {
                withCol { _loadScheduler() } // scheduler version may have changed
                if (syncMedia) syncMedia(syncAuth)
            }
            SyncCollectionResponse.ChangesRequired.FULL_DOWNLOAD -> {
                Timber.i("Full download decided by the server")
                fullUploadOrDownload(syncAuth, upload = false)
                if (syncMedia) syncMedia(syncAuth)
            }
            SyncCollectionResponse.ChangesRequired.FULL_UPLOAD -> {
                Timber.i("Full upload decided by the server")
                fullUploadOrDownload(syncAuth, upload = true)
                if (syncMedia) syncMedia(syncAuth)
            }
            SyncCollectionResponse.ChangesRequired.FULL_SYNC -> {
                Timber.d("User must choose the sync direction: Skipping background sync")
            }''')
s=s.replace('''        Timber.i("Sync required: %s", response.required)
''','''        Timber.i("Sync required: %s", response.required)
        val syncAuth =
            if (response.hasNewEndpoint() && response.newEndpoint.isNotEmpty()) {
                Prefs.currentSyncUri = response.newEndpoint
                auth.withEndpoint(response.newEndpoint)
            } else {
                auth
            }
''')
s=s.replace('''    private suspend fun syncMedia(auth: SyncAuth) {''','''    /** Transfers the whole collection. Media is only synced afterwards, by the caller. */
    private suspend fun fullUploadOrDownload(
        auth: SyncAuth,
        upload: Boolean,
    ) {
        withCol {
            if (!upload) {
                val created =
                    createBackup(
                        BackupManager.getBackupDirectoryFromCollection(colDb),
                        force = true,
                        waitForCompletion = true,
                    )
                if (!created) Timber.i("Backup skipped before full download: collection unchanged")
            }
            close(downgrade = false, forFullSync = true)
            try {
                fullUploadOrDownload(auth, upload = upload, mediaSync = MediaSync.Skip)
            } finally {
                reopen(afterFullSync = true)
            }
        }
    }

    private suspend fun syncMedia(auth: SyncAuth) {''')
s=s.replace('import com.ichi2.anki.CollectionManager\n','import com.ichi2.anki.BackupManager\nimport com.ichi2.anki.CollectionManager\n',1)
s=s.replace('import com.ichi2.anki.setLastSyncTimeToNow\n','import com.ichi2.anki.reopen\nimport com.ichi2.anki.setLastSyncTimeToNow\n',1)
s=s.replace('import com.ichi2.anki.sync.MeteredSyncPolicy\n','import com.ichi2.anki.sync.MediaSync\nimport com.ichi2.anki.sync.MeteredSyncPolicy\n',1)
s=s.replace('import com.ichi2.anki.sync.SyncAuth\n','import com.ichi2.anki.sync.SyncAuth\nimport com.ichi2.anki.sync.fullUploadOrDownload\n',1)
open(p,'w').write(s)
E
grep -n "fullUploadOrDownload" /home/Anki-Android/anki-common/src/main/kotlin/com/ichi2/anki/sync/FullSync.kt
```

**Result**

```
29:fun Collection.fullUploadOrDownload(
33:) = fullUploadOrDownload(

[stdout]
29:fun Collection.fullUploadOrDownload(
33:) = fullUploadOrDownload(
[metadata] {"noOutputExpected": false}
```


## Step 18 · agent · 09:27:22 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; python3 - <<'E'
p='worker/SyncWorker.kt'
s=open(p).read()
s=s.replace('private suspend fun fullUploadOrDownload(','private suspend fun transferCollection(')
s=s.replace('                fullUploadOrDownload(syncAuth, upload','                transferCollection(syncAuth, upload')
open(p,'w').write(s)

p='IntentHandler.kt'
s=open(p).read()
s=s.replace('''        if (requiresCollectionAccess(launchType)) {''','''        // A sync intent must not cancel the very sync work it asks for
        if (launchType != LaunchType.SYNC && requiresCollectionAccess(launchType)) {''')
s=s.replace('''        Timber.i("Handling Sync Intent")
        sendDoSyncMsg()
        reloadIntent.action = action
        reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
        startActivity(reloadIntent)
        finish()
    }
''','''        Timber.i("Handling Sync Intent")
        // cancelled with the activity, which drops the work query
        syncIntentJob =
            lifecycleScope.launch {
                try {
                    startBackgroundSyncIfAllowed()
                } finally {
                    finish()
                }
            }
    }

    private suspend fun startBackgroundSyncIfAllowed() {
        val millisecondsSinceLastSync = millisecondsSinceLastSync()
        when {
            MeteredSyncPolicy.shouldBlock() -> Timber.i("Sync intent dropped: blocked by metered connection")
            millisecondsSinceLastSync < DoSync.INTENT_SYNC_MIN_INTERVAL -> Timber.i("Sync intent dropped: rate limited")
            !NetworkUtils.isOnline -> Timber.i("Sync intent dropped: offline")
            !isLoggedIn() -> Timber.i("Sync intent dropped: not logged in")
            isForegroundSyncRunning() -> Timber.i("Sync intent dropped: collection is held by a foreground sync")
            else -> {
                val queued =
                    WorkManager
                        .getInstance(applicationContext)
                        .getWorkInfosForUniqueWorkFlow(UniqueWorkNames.SYNC)
                        .first()
                        .any { !it.state.isFinished }
                if (queued) {
                    Timber.i("Sync intent dropped: a sync is already queued")
                    return
                }
                val auth = syncAuth() ?: return
                SyncWorker.start(applicationContext, auth, shouldFetchMedia())
            }
        }
    }

    private fun isForegroundSyncRunning(): Boolean =
        when (CollectionManager.collectionLease?.operation) {
            CollectionOperation.SYNC,
            CollectionOperation.FULL_DOWNLOAD,
            CollectionOperation.FULL_UPLOAD,
            -> true
            else -> false
        }
''')
s=s.replace('''class IntentHandler : AbstractIntentHandler() {
''','''class IntentHandler : AbstractIntentHandler() {
    private var syncIntentJob: Job? = null

    override fun onDestroy() {
        syncIntentJob?.cancel()
        syncIntentJob = null
        super.onDestroy()
    }

''',1)
s=s.replace('import com.ichi2.anki.worker.SyncWorker\n','''import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.utils.ext.shouldFetchMediaPlaceholder
import com.ichi2.anki.worker.SyncWorker
import com.ichi2.anki.worker.UniqueWorkNames
import com.ichi2.utils.NetworkUtils
import kotlinx.coroutines.Job
import kotlinx.coroutines.flow.first
import kotlinx.coroutines.launch
import androidx.lifecycle.lifecycleScope
''',1).replace('import com.ichi2.anki.utils.ext.shouldFetchMediaPlaceholder\n','')
open(p,'w').write(s)
E
grep -n "^import" IntentHandler.kt | sed -n 1,80p | grep -n "NetworkUtils\|lifecycle\|Job\|launch"
```

**Result**

```
36:41:import com.ichi2.utils.NetworkUtils
37:42:import kotlinx.coroutines.Job
39:44:import kotlinx.coroutines.launch
40:45:import androidx.lifecycle.lifecycleScope
47:52:import com.ichi2.utils.NetworkUtils
51:56:import kotlinx.coroutines.launch

[stdout]
36:41:import com.ichi2.utils.NetworkUtils
37:42:import kotlinx.coroutines.Job
39:44:import kotlinx.coroutines.launch
40:45:import androidx.lifecycle.lifecycleScope
47:52:import com.ichi2.utils.NetworkUtils
51:56:import kotlinx.coroutines.launch
[metadata] {"noOutputExpected": false}
```


## Step 19 · agent · 09:27:31 UTC

Duplicate imports were already there; remove mine except new ones, then compile.

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; python3 - <<'E'
p='IntentHandler.kt'
s=open(p).read()
s=s.replace('import com.ichi2.utils.NetworkUtils\nimport kotlinx.coroutines.Job','import kotlinx.coroutines.Job',1)
s=s.replace('import kotlinx.coroutines.launch\nimport androidx.lifecycle.lifecycleScope\n','import androidx.lifecycle.lifecycleScope\n',1)
open(p,'w').write(s)
E
sed -n 36,70p IntentHandler.kt; grep -n "fun shouldFetchMedia" Sync.kt
cd /home/Anki-Android; timeout 590 ./gradlew --offline :AnkiDroid:compilePlayDebugKotlin -q 2>&1 | grep -E "^e:|error|FAIL" | head
```
```json
{
 "timeout": 600000
}
```

**Result**

```
import com.ichi2.anki.ui.windows.reviewer.ReviewerFragment
import com.ichi2.anki.utils.MimeTypeUtils
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.worker.SyncWorker
import com.ichi2.anki.worker.UniqueWorkNames
import kotlinx.coroutines.Job
import kotlinx.coroutines.flow.first
import androidx.lifecycle.lifecycleScope
import com.ichi2.utils.FileUtil
import com.ichi2.utils.ImportResult
import com.ichi2.utils.ImportUtils.handleFileImport
import com.ichi2.utils.ImportUtils.isInvalidViewIntent
import com.ichi2.utils.ImportUtils.showImportUnsuccessfulDialog
import com.ichi2.utils.IntentUtil.resolveMimeType
import com.ichi2.utils.NetworkUtils
import com.ichi2.utils.TruncatedString
import com.ichi2.utils.copyToClipboard
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import timber.log.Timber
import java.io.File
import kotlin.math.max
import kotlin.math.min

/**
 * Class which handles how the application responds to different intents, forcing it to always be single task,
 * but allowing custom behavior depending on the intent
 * It inherits from [AbstractIntentHandler]
 *
 * @author Tim
 */
class IntentHandler : AbstractIntentHandler() {
    private var syncIntentJob: Job? = null

    override fun onDestroy() {
357:fun shouldFetchMedia(): Boolean {
e: file:///home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:229:13 Candidate 'val LifecycleOwner.lifecycleScope: LifecycleCoroutineScope' is inapplicable because of a receiver type mismatch.
FAILURE: Build failed with an exception.
       Kotlin compiler error
BUILD FAILED in 12s

[stdout]
import com.ichi2.anki.ui.windows.reviewer.ReviewerFragment
import com.ichi2.anki.utils.MimeTypeUtils
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.worker.SyncWorker
import com.ichi2.anki.worker.UniqueWorkNames
import kotlinx.coroutines.Job
import kotlinx.coroutines.flow.first
import androidx.lifecycle.lifecycleScope
import com.ichi2.utils.FileUtil
import com.ichi2.utils.ImportResult
import com.ichi2.utils.ImportUtils.handleFileImport
import com.ichi2.utils.ImportUtils.isInvalidViewIntent
import com.ichi2.utils.ImportUtils.showImportUnsuccessfulDialog
import com.ichi2.utils.IntentUtil.resolveMimeType
import com.ichi2.utils.NetworkUtils
import com.ichi2.utils.TruncatedString
import com.ichi2.utils.copyToClipboard
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.launch
import timber.log.Timber
import java.io.File
import kotlin.math.max
import kotlin.math.min

/**
 * Class which handles how the application responds to different intents, forcing it to always be single task,
 * but allowing custom behavior depending on the intent
 * It inherits from [AbstractIntentHandler]
 *
 * @author Tim
 */
class IntentHandler : AbstractIntentHandler() {
    private var syncIntentJob: Job? = null

    override fun onDestroy() {
357:fun shouldFetchMedia(): Boolean {
e: file:///home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:229:13 Candidate 'val LifecycleOwner.lifecycleScope: LifecycleCoroutineScope' is inapplicable because of a receiver type mismatch.
FAILURE: Build failed with an exception.
       Kotlin compiler error
BUILD FAILED in 12s
[metadata] {"noOutputExpected": false}
```


## Step 20 · agent · 09:27:47 UTC

`AbstractIntentHandler` isn't a `LifecycleOwner`, so I'll use a scope owned by the handler and cancelled in `onDestroy`.

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; python3 - <<'E'
p='IntentHandler.kt'
s=open(p).read()
s=s.replace('import androidx.lifecycle.lifecycleScope\n','',1)
s=s.replace('import kotlinx.coroutines.Job\n','import kotlinx.coroutines.CoroutineScope\nimport kotlinx.coroutines.Job\n',1)
s=s.replace('import kotlinx.coroutines.Dispatchers\n','import kotlinx.coroutines.Dispatchers\nimport kotlinx.coroutines.SupervisorJob\n',1)
s=s.replace('    private var syncIntentJob: Job? = null\n','    private val handlerScope = CoroutineScope(SupervisorJob() + Dispatchers.Main)\n',1)
s=s.replace('''        syncIntentJob?.cancel()
        syncIntentJob = null
''','''        handlerScope.cancel() // drops the sync work query
''')
s=s.replace('        syncIntentJob =\n            lifecycleScope.launch {','        handlerScope.launch {')
s=s.replace('import kotlinx.coroutines.Job\n','import kotlinx.coroutines.cancel\n')
open(p,'w').write(s)
E
sed -n 222,240p IntentHandler.kt
cd /home/Anki-Android; timeout 590 ./gradlew --offline :AnkiDroid:compilePlayDebugKotlin -q 2>&1 | grep -E "^e:|error|FAIL" | head
```
```json
{
 "timeout": 600000
}
```

**Result**

```
private fun handleSyncIntent(
        reloadIntent: Intent,
        action: String?,
    ) {
        Timber.i("Handling Sync Intent")
        // cancelled with the activity, which drops the work query
        handlerScope.launch {
                try {
                    startBackgroundSyncIfAllowed()
                } finally {
                    finish()
                }
            }
    }

    private suspend fun startBackgroundSyncIfAllowed() {
        val millisecondsSinceLastSync = millisecondsSinceLastSync()
        when {
            MeteredSyncPolicy.shouldBlock() -> Timber.i("Sync intent dropped: blocked by metered connection")

[stdout]
    private fun handleSyncIntent(
        reloadIntent: Intent,
        action: String?,
    ) {
        Timber.i("Handling Sync Intent")
        // cancelled with the activity, which drops the work query
        handlerScope.launch {
                try {
                    startBackgroundSyncIfAllowed()
                } finally {
                    finish()
                }
            }
    }

    private suspend fun startBackgroundSyncIfAllowed() {
        val millisecondsSinceLastSync = millisecondsSinceLastSync()
        when {
            MeteredSyncPolicy.shouldBlock() -> Timber.i("Sync intent dropped: blocked by metered connection")
[metadata] {"noOutputExpected": false}
```


## Step 21 · agent · 09:29:30 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; python3 - <<'E'
p='IntentHandler.kt'
s=open(p).read()
s=s.replace('''    private fun handleSyncIntent(
        reloadIntent: Intent,
        action: String?,
    ) {''','''    private fun handleSyncIntent() {''')
s=s.replace('handleSyncIntent(reloadIntent, action)','handleSyncIntent()')
open(p,'w').write(s)
E
cd /home/Anki-Android; ./gradlew --offline ktlintFormat -q 2>&1 | tail -5; git status --short; timeout 590 ./gradlew --offline :AnkiDroid:testPlayDebugUnitTest --tests '*SyncWorkerTest*' --tests '*IntentHandlerTest*' --tests '*SyncMediaWorkerTest*' -q 2>&1 | tail -15
```
```json
{
 "timeout": 600000
}
```

**Result**

```
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 3s
 M AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
 M AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
 M AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerTest.kt
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

[stdout]
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 3s
 M AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
 M AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
 M AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerTest.kt
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
[metadata] {"noOutputExpected": false, "hiddenRunFailure": "other"}
```


## Step 22 · agent · 09:36:45 UTC

Tests pass. `ktlintFormat` isn't available here, so I'll fix the indentation by hand.

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki; python3 - <<'E'
p='IntentHandler.kt'
s=open(p).read()
s=s.replace('''        handlerScope.launch {
                try {
                    startBackgroundSyncIfAllowed()
                } finally {
                    finish()
                }
            }
''','''        handlerScope.launch {
            try {
                startBackgroundSyncIfAllowed()
            } finally {
                finish()
            }
        }
''')
open(p,'w').write(s)
E
cd /home/Anki-Android; git diff --stat
```

**Result**

```
.../src/main/java/com/ichi2/anki/IntentHandler.kt  | 70 ++++++++++++++++++----
 .../main/java/com/ichi2/anki/worker/SyncWorker.kt  | 64 +++++++++++++++-----
 .../java/com/ichi2/anki/worker/SyncWorkerTest.kt   | 21 +++++++
 3 files changed, 130 insertions(+), 25 deletions(-)

[stdout]
 .../src/main/java/com/ichi2/anki/IntentHandler.kt  | 70 ++++++++++++++++++----
 .../main/java/com/ichi2/anki/worker/SyncWorker.kt  | 64 +++++++++++++++-----
 .../java/com/ichi2/anki/worker/SyncWorkerTest.kt   | 21 +++++++
 3 files changed, 130 insertions(+), 25 deletions(-)
[metadata] {"noOutputExpected": false}
```


## Step 23 · agent · 09:36:53 UTC

The sync intent now runs through `SyncWorker` instead of the deck picker. `SyncWorkerTest`, `IntentHandlerTest` and `SyncMediaWorkerTest` pass. I did not run any test of the intent handler itself, and nothing exercises the full upload/download path. I also made a last indentation fix in `IntentHandler.kt` after that run and didn't rerun the tests.

Following CLAUDE.md, I wrote two failing tests first, then the fix. They check that `Prefs.lastSyncTime` is updated after a failed sync and after a cancelled one. I confirmed both failed before the change.

**Sync intent (`IntentHandler.kt`)**
- **Worker:** the intent calls `SyncWorker.start(...)` with `shouldFetchMedia()`, so media syncs alongside the collection even when AnkiDroid wasn't already open.
- **Dropped silently (no prompt, no deck picker, `lastSyncTime` untouched):** metered policy blocks it, the 2-minute rate limit applies, offline, or logged out. It is also dropped if a foreground SYNC/FULL_UPLOAD/FULL_DOWNLOAD holds the collection, or if the `UniqueWorkNames.SYNC` work is already queued.
- **Existing behaviour I had to change:** `onCreate` was cancelling `SyncWorker` for every launch type that needs collection access, and that included the sync intent itself. It now skips that cancel for the sync intent.
- **Work query:** the query uses `getWorkInfosForUniqueWorkFlow(...).first()` in a scope that `onDestroy` cancels.
- **Behaviour change:** the old rate-limit and offline notifications are gone, since the requirement says to drop without a prompt.

**`SyncWorker.kt`**
- **Full upload/download:** a server-decided full download or upload now runs in the background. A download backs up first. Both close the collection for the transfer and reopen it afterwards, with the media sync starting only after the transfer. A `FULL_SYNC` conflict, where the user must choose a direction, is skipped.
- **Last sync time:** `lastSyncTime` is now updated on success, failure and cancellation.
- **Endpoint:** the redirected endpoint from the server is now used for the full transfer and the media sync.

**Network timeout:** I made no change for this. The tree already carries the timeout through `SyncAuth.toWorkData()` and `toSyncAuth()`, and both workers use it. I haven't checked the 31s and 30s symptoms against a silent server.

**Not done:** I didn't remove the now-unused `DoSync` handler class or `sendDoSyncMsg()` from `IntentHandler.kt`, to keep the change small.

