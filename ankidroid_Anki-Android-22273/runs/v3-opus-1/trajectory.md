# ankidroid_Anki-Android-22273 — v3-opus-1

Claude Code, Opus 5.5, validation run 1 on the modified wording (one Requirements bullet changed, see instruction-as-run/)

- Agent: claude-code 2.1.351, model `claude-opus-5-5`
- Agent wall time: 17 min 50 s
- Steps: 34; completion tokens: 21775; prompt tokens: 2173706 (cached: 2022124); cost: $1.64
- Trajectory format: ATIF v1.7 (`trajectory.json` in this folder is the complete record; long tool outputs are clipped below)
- Step 1 is the task instruction exactly as the agent received it.

---

## Step 1 · user · 13:45:22 UTC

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

## Interface — The tests use these declarations:

- `IntentHandler.Companion.DoSync().handleAsyncMessage(activity: AnkiActivity)` (existing): the handler for a sync intent's deferred work
- `SyncWorker.start(activity: AnkiActivity, auth: SyncAuth, syncMedia: Boolean)` (existing companion function)

## Requirements

- A sync intent runs the sync through `SyncWorker` instead of the deck picker's foreground sync, and is dropped without any prompt when the metered-network policy blocks it, when rate limited, offline or logged out.
- A sync intent that arrives while a sync is queued (`UniqueWorkNames.SYNC`, observed through `WorkManager.getWorkInfosForUniqueWorkFlow`) or while a foreground sync, full upload or full download holds the collection starts nothing and does not open the deck picker. `IntentHandler` makes the work query first and reads the collection lease only after the query completes; it drops the query when destroyed, and does not open the deck picker if it is already finishing when the result arrives.
- A background sync follows a server-decided full upload or download (backup before a download, collection closed for the transfer and reopened after it, media sync only after the transfer); a direction the user must choose is skipped.
- `Prefs.lastSyncTime` is updated when a background sync attempt ends, whether it succeeded, failed or was cancelled, and is not updated when a sync intent is dropped before starting.
```


## Step 2 · agent · 13:45:25 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; cat CLAUDE.md; grep -rln "SyncWorker\|SyncMediaWorker\|DoSync" --include=*.kt . | grep -v build/; cat AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt | head -400
```

**Result**

```
## Refactoring Scope
- Constrain scope tightly: do not modify unrelated files, themes, or settings 'while you're in there'.

## Verification
- For bug fixes, write the failing regression test FIRST and confirm it fails before applying the fix.
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/BackgroundSyncAuthTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaWorkerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerLockTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaSchedulingTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncNetworkConstraintsTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/multiprofile/AppRestartTest.kt
AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncMediaWorker.kt
AnkiDroid/src/main/java/com/ichi2/anki/receiver/CopyToClipboardReceiver.kt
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
        val runIfStoragePermissions = { runnable: () -> Unit -> performAct

[... 29178 characters omitted here; the full text is in trajectory.json ...]

e granted on the device. If the device is not using legacy storage,
         *  it verifies if the app has been granted the necessary storage access permission.
         *  @return `true`: if granted, otherwise `false` and shows a missing permission toast
         *
         * @throws SystemStorageException if `getExternalFilesDir` returns null
         */
        fun grantedStoragePermissions(
            context: Context,
            showToast: Boolean,
        ): Boolean {
            val granted = grantedStoragePermissions(context)

            if (!granted && showToast) {
                showThemedToast(context, context.getString(CommonString.intent_handler_failed_no_storage_permission), false)
            }

            return granted
        }

        /** Whether this is the `anki://x-callback-url/browser` deep link that opens the [CardBrowser]. */
        private fun Intent.isBrowserDeepLink(): Boolean {
            val data = data ?: return false
            return action == Intent.ACTION_VIEW &&
                data.scheme == "anki" &&
                data.host == "x-callback-url" &&
                data.path == "/browser"
        }
[metadata] {"noOutputExpected": false}
```


## Step 3 · agent · 13:45:28 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; sed -n 400,700p AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt; cat AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
```

**Tool call: Bash**
```bash
cd /home/Anki-Android; cat AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncMediaWorker.kt
```

**Result**

```
@VisibleForTesting
        @CheckResult
        fun getLaunchType(intent: Intent): LaunchType {
            val action = intent.action
            return if (intent.isBrowserDeepLink()) {
                LaunchType.OPEN_BROWSER
            } else if (action == Intent.ACTION_SEND || (Intent.ACTION_VIEW == action && isValidViewIntent(intent))) {
                val mimeType = intent.resolveMimeType()
                when {
                    mimeType?.startsWith("image/") == true -> LaunchType.IMAGE_IMPORT
                    action == Intent.ACTION_SEND &&
                        intent.hasExtra(Intent.EXTRA_TEXT) &&
                        !intent.hasExtra(Intent.EXTRA_STREAM) -> LaunchType.SHARED_TEXT
                    textMimeTypes.contains(mimeType) -> LaunchType.TEXT_IMPORT
                    else -> LaunchType.FILE_IMPORT
                }
            } else if ("com.ichi2.anki.DO_SYNC" == action) {
                LaunchType.SYNC
            } else if (intent.hasExtra(EXTRA_DECK_ID)) {
                LaunchType.REVIEW
            } else if (action == CLIPBOARD_INTENT) {
                LaunchType.COPY_DEBUG_INFO
            } else {
                LaunchType.DEFAULT_START_APP_IF_NEW
            }
        }

        /**
         * Send a Message to AnkiDroidApp so that the DialogMessageHandler forces a sync
         */
        fun sendDoSyncMsg() {
            // Store the message in AnkiDroidApp message holder, which is loaded later in AnkiActivity.onResume
            storeMessage(DoSync().toMessage())
        }

        fun requiresCollectionAccess(launchType: LaunchType): Boolean =
            when (launchType) {
                LaunchType.SYNC,
                LaunchType.REVIEW,
                LaunchType.DEFAULT_START_APP_IF_NEW,
                LaunchType.FILE_IMPORT,
                LaunchType.TEXT_IMPORT,
                LaunchType.IMAGE_IMPORT,
                LaunchType.SHARED_TEXT,
                LaunchType.OPEN_BROWSER,
                -> true
                LaunchType.COPY_DEBUG_INFO -> false
            }

        class DoSync :
            DialogHandlerMessage(
                which = WhichDialogHandler.MSG_DO_SYNC,
                analyticName = "DoSyncDialog",
            ) {
            override fun handleAsyncMessage(activity: AnkiActivity) {
                // we may be called via any AnkiActivity but sync is a DeckPicker thing
                val deckPicker = activity.requireDeckPickerOrShowError() ?: return
                val res = deckPicker.resources
                val hkey = Prefs.hkey
                val millisecondsSinceLastSync = millisecondsSinceLastSync()
                val limited = millisecondsSinceLastSync < INTENT_SYNC_MIN_INTERVAL
                if (!limited && !hkey.isNullOrEmpty() && NetworkUtils.isOnline) {
                    deckPicker.sync()
                } else {
                    val err = res.getString(CommonString.sync_error)
                    if (limited) {
                        val remainingTimeInSeconds =
                            max((INTENT_SYNC_MIN_INTERVAL - millisecondsSinceLastSync) / 1000, 1)
                        // getQuantityString needs an int
                        val remaining = min(Int.MAX_VALUE.toLong(), remainingTimeInSeconds).toInt()
                        val message =
                            res.getQuantityString(
                                CommonPlurals.sync_automatic_sync_needs_more_time,
                                remaining,
                                remaining,
                            )
                        deckPicker.showSimpleNotification(err, message, NotificationChannel.SYNC)
                    } else {
                        deckPicker.showSimpleNotification(
                            err,
                            res.getString(CommonString.youre_offline),
                            NotificationChannel.SYNC,
                        )
                    }
                }
                deckPicker.finish()
            }

            override fun toMessage(): Message = emptyMessage(this.what)

            companion object {
                const val INTENT_SYNC_MIN_INTERVAL =
                    (
                        2 * 60000 // 2min minimum sync interval
                    ).toLong()
            }
        }

        /**
         * Returns an intent to review a specific deck.
         *
         * @param context
         * @param deckId the deck ID of the deck to review

[... 24422 characters omitted here; the full text is in trajectory.json ...]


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


## Step 4 · agent · 13:45:30 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "fun toSyncAuth\|fun toWorkData\|class SyncAuth\|fun syncAuth\|withEndpoint" --include=*.kt AnkiDroid/src/main libanki 2>/dev/null | grep -v build/; ls AnkiDroid/src/main/java/com/ichi2/anki/worker/ AnkiDroid/src/main/java/com/ichi2/anki/sync/
```

**Result**

```
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:57:fun syncAuth(): SyncAuth? {
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:204:        auth2 = auth.withEndpoint(output.newEndpoint)
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:154:                        auth.withEndpoint(response.newEndpoint)
AnkiDroid/src/main/java/com/ichi2/anki/sync/:
MeteredSyncPermission.kt
MeteredSyncPolicy.kt
SchemaChanges.kt

AnkiDroid/src/main/java/com/ichi2/anki/worker/:
SyncAuthWorkData.kt
SyncMediaWorker.kt
SyncWorker.kt
UniqueWorkNames.kt
WithLockUnlessSwitching.kt

[stdout]
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:57:fun syncAuth(): SyncAuth? {
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:204:        auth2 = auth.withEndpoint(output.newEndpoint)
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:154:                        auth.withEndpoint(response.newEndpoint)
AnkiDroid/src/main/java/com/ichi2/anki/sync/:
MeteredSyncPermission.kt
MeteredSyncPolicy.kt
SchemaChanges.kt

AnkiDroid/src/main/java/com/ichi2/anki/worker/:
SyncAuthWorkData.kt
SyncMediaWorker.kt
SyncWorker.kt
UniqueWorkNames.kt
WithLockUnlessSwitching.kt
[metadata] {"noOutputExpected": false}
```


## Step 5 · agent · 13:45:33 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; cat AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncAuthWorkData.kt AnkiDroid/src/main/java/com/ichi2/anki/worker/UniqueWorkNames.kt; cat AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt; cat AnkiDroid/src/test/java/com/ichi2/anki/worker/BackgroundSyncAuthTest.kt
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
    const val CUSTOM_SYNC_ENABLED = CUSTOM_SYNC_URI + VersatileTextWithASwitchPreference.SWITCH_SUFFIX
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


[... 36994 characters omitted here; the full text is in trajectory.json ...]

yncAuthReceivedByBackend(
        input: Data,
        media: Boolean,
    ): anki.sync.SyncAuth {
        val receivedAuth = CompletableDeferred<anki.sync.SyncAuth>()
        CollectionManager.discardBackend()
        BackendFactory.setOverride {
            object : Backend() {
                override fun syncCollection(
                    auth: anki.sync.SyncAuth,
                    syncMedia: Boolean,
                ): SyncCollectionResponse {
                    receivedAuth.complete(auth)
                    return syncCollectionResponse { required = SyncCollectionResponse.ChangesRequired.NO_CHANGES }
                }

                override fun syncMedia(input: anki.sync.SyncAuth) {
                    receivedAuth.complete(input)
                }
            }
        }
        val worker =
            if (media) {
                TestListenableWorkerBuilder<SyncMediaWorker>(targetContext, input).build()
            } else {
                TestListenableWorkerBuilder<SyncWorker>(targetContext, input).build()
            }
        assertThat(worker.doWork(), equalTo(Result.success()))
        return receivedAuth.await()
    }
}
[metadata] {"noOutputExpected": false}
```


## Step 6 · agent · 13:45:35 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; git log --oneline | head -5; grep -rn "DoSync\|sendDoSyncMsg\|MSG_DO_SYNC" --include=*.kt AnkiDroid/src | grep -v "^AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt"; grep -rln "enum class CollectionOperation" AnkiDroid/src/main
```

**Result**

```
ffe1bbd Restored padding so the FAB no longer hides on scroll or overlaps item
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt:113:                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt:127:        MSG_DO_SYNC(8),

[stdout]
ffe1bbd Restored padding so the FAB no longer hides on scroll or overlaps item
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt:113:                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt:127:        MSG_DO_SYNC(8),
[metadata] {"returnCodeInterpretation": "No matches found", "noOutputExpected": false}
```


## Step 7 · agent · 13:45:38 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "CollectionOperation\b" --include=*.kt AnkiDroid/src/main | head -30; grep -rn "fun withColExclusive\|lease\|Lease" --include=*.kt AnkiDroid/src/main | head -30
```

**Result**

```
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:194:                operation = CollectionOperation.SYNC,
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:274:            operation = CollectionOperation.FULL_DOWNLOAD,
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:322:            operation = CollectionOperation.FULL_UPLOAD,
AnkiDroid/src/main/java/com/ichi2/anki/AbstractFlashcardViewer.kt:663:        tts.releaseTts(this)
AnkiDroid/src/main/java/com/ichi2/anki/BackendBackups.kt:52: * finishes after it has released the collection.
AnkiDroid/src/main/java/com/ichi2/anki/BackendBackups.kt:68:            // this two-step approach releases the backend lock after the initial copy
AnkiDroid/src/main/java/com/ichi2/anki/CoroutineHelpers.kt:455:// TODO: #17551 add a lease-owned progress UI, with `CollectionLease.cancel` as its Cancel handler.
AnkiDroid/src/main/java/com/ichi2/anki/Info.kt:128:                /* The order of below javascript code must not change (this order works both in debug and release mode)
AnkiDroid/src/main/java/com/ichi2/anki/AnkiDroidApp.kt:272:        // It never emits ON_DESTROY, so remove the observer here to release this application.
AnkiDroid/src/main/java/com/ichi2/anki/BackendExporting.kt:41:    launchCatchingTask(skipCrashReport = { it.message == TR.errorsPleaseCheckMedia() }) {
AnkiDroid/src/main/java/com/ichi2/anki/BackendExporting.kt:112: *  See [anki.i18n.GeneratedTranslations.errorsPleaseCheckMedia]
AnkiDroid/src/main/java/com/ichi2/anki/ReadText.kt:400:    fun releaseTts(context: Context) {
AnkiDroid/src/main/java/com/ichi2/anki/MediaRegistration.kt:40:        /** [Something went wrong, please try again[CommonString.something_wrong] */
AnkiDroid/src/main/java/com/ichi2/anki/MediaRegistration.kt:50:        /** [The image is too large, please insert the image manually][CommonString.note_editor_image_too_large] */
AnkiDroid/src/main/java/com/ichi2/anki/MediaRegistration.kt:53:        /** [The video file is too large, please insert the video manually][CommonString.note_editor_video_too_large] */
AnkiDroid/src/main/java/com/ichi2/anki/MediaRegistration.kt:56:        /** [The audio file is too large, please insert the audio manually][CommonString.note_editor_audio_too_large] */
AnkiDroid/src/main/java/com/ichi2/anki/NotificationChannel.kt:19: * https://cs.android.com/android/platform/superproject/+/android-latest-release:frameworks/base/core/java/android/app/NotificationManager.java;l=675;drc=e13ace5dabea6d65c05dbfd9d19dc697a687d7be
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1954:            if (VersionUtils.isReleaseVersion) {
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoicePlayer.kt:54:    private var released = false
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoicePlayer.kt:81:        if (released) return
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoicePlayer.kt:126:        if (released) return
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoicePlayer.kt:127:        released = true
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoicePlayer.kt:129:        player?.release()
AnkiDroid/src/main/java/com/ichi2/anki/recorder/AudioRecorder.kt:174:     * Stops recording and releases the [MediaRecorder] resources.
AnkiDroid/src/main/java/com/ichi2/anki/recorder/AudioRecorder.kt:184:            recorder?.release()
AnkiDroid/src/main/java/com/ichi2/anki/pages/DeckOptions.kt:299:     * 3. Reading the response body calls [finished]: success releases the reload; failure cancels it.
AnkiDroid/src/main/java/com/ichi2/anki/pages/RemoveAccountFragment.kt:169:         * > We've sent an email to email@exmaple.com to confirm your address is valid. If that is not your correct address, please change it.
AnkiDroid/src/main/java/com/ichi2/anki/pages/RemoveAccountFragment.kt:171:         * > Your email provider has accepted the email we sent. If you do not see it in the next few minutes, please check your spam folder. Please click the link in the email to proceed.
AnkiDroid/src/main/java/com/ichi2/anki/startup/SetupStorage.kt:172:    // in previous releases as we dereference. We can't recover but for purposes of triage,
AnkiDroid/src/main/java/com/ichi2/anki/preferences/AboutFragment.kt:145:     * Click listener which enables developer options on release builds
AnkiDroid/src/main/java/com/ichi2/anki/snackbar/SensibleSwipeDismissBehavior.kt:101:        override fun onViewReleased(
AnkiDroid/src/main/java/com/ichi2/anki/snackbar/Snackbars.kt:234:            override fun onShown(snackbar: Snackba

[... 3592 characters omitted here; the full text is in trajectory.json ...]

 failure cancels it.
AnkiDroid/src/main/java/com/ichi2/anki/pages/RemoveAccountFragment.kt:169:         * > We've sent an email to email@exmaple.com to confirm your address is valid. If that is not your correct address, please change it.
AnkiDroid/src/main/java/com/ichi2/anki/pages/RemoveAccountFragment.kt:171:         * > Your email provider has accepted the email we sent. If you do not see it in the next few minutes, please check your spam folder. Please click the link in the email to proceed.
AnkiDroid/src/main/java/com/ichi2/anki/startup/SetupStorage.kt:172:    // in previous releases as we dereference. We can't recover but for purposes of triage,
AnkiDroid/src/main/java/com/ichi2/anki/preferences/AboutFragment.kt:145:     * Click listener which enables developer options on release builds
AnkiDroid/src/main/java/com/ichi2/anki/snackbar/SensibleSwipeDismissBehavior.kt:101:        override fun onViewReleased(
AnkiDroid/src/main/java/com/ichi2/anki/snackbar/Snackbars.kt:234:            override fun onShown(snackbar: Snackbar) = release(snackbar)
AnkiDroid/src/main/java/com/ichi2/anki/snackbar/Snackbars.kt:239:            ) = release(snackbar)
[metadata] {"noOutputExpected": false}
```


## Step 8 · agent · 13:45:40 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "class CollectionLease\|enum class CollectionOperation\|fun withColExclusive\|object CollectionLease" --include=*.kt . | grep -v /build/
```

**Result**

```
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLeaseManager.kt:21:internal class CollectionLeaseManager {
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLease.kt:18:enum class CollectionOperation {
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLease.kt:36:class CollectionLease internal constructor(
AnkiDroid/src/test/java/com/ichi2/anki/CollectionLeaseTest.kt:40:class CollectionLeaseTest : RobolectricTest() {

[stdout]
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLeaseManager.kt:21:internal class CollectionLeaseManager {
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLease.kt:18:enum class CollectionOperation {
anki-common/src/main/kotlin/com/ichi2/anki/CollectionLease.kt:36:class CollectionLease internal constructor(
AnkiDroid/src/test/java/com/ichi2/anki/CollectionLeaseTest.kt:40:class CollectionLeaseTest : RobolectricTest() {
[metadata] {"noOutputExpected": false}
```


## Step 9 · agent · 13:45:41 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; cat anki-common/src/main/kotlin/com/ichi2/anki/CollectionLease.kt anki-common/src/main/kotlin/com/ichi2/anki/CollectionLeaseManager.kt; grep -n "lease\|Lease\|withColExclusive\|currentOperation" anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt | head -40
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
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki

import com.ichi2.anki.common.time.TimeManager
import kotlinx.coroutines.CompletableDeferred
import kotlinx.coroutines.cancel
import kotlinx.coroutines.coroutineScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import net.ankiweb.rsdroid.Backend
import timber.log.Timber

/**
 * Owns [collection lease][CollectionLease] acquisition, publication and cleanup.
 *
 * @see withLease
 */
internal class CollectionLeaseManager {
    // Serialize ownership before entering the collection queue, so a waiter cannot replace its owner.
    private val mutex = Mutex()

    /**
     * Used in both [tryWithoutLease] and [withLease], so a lease waits for all previously accepted calls.

[... 11340 characters omitted here; the full text is in trajectory.json ...]

) {
                        briefCallsFinished.also { briefCallsFinished = null }
                    } else {
                        null
                    }
                }
            // Resume the waiting lease outside the lock.
            finished?.complete(Unit)
        }
    }
}
87:    private val leases = CollectionLeaseManager()
189:     * * Offer cancellation via [CollectionLease.cancel]
192:     * @see withColExclusive
195:    val flowOfCollectionLease: StateFlow<CollectionLease?> = leases.flowOfLease
197:    /** @see flowOfCollectionLease */
198:    val collectionLease: CollectionLease? get() = leases.lease
201:     * [withCol], publishing a [CollectionLease] on [flowOfCollectionLease] for the duration.
208:    suspend fun <T> withColExclusive(
213:        leases.withLease(operation, onCancel) { lease ->
217:                lease.run(backend!!) { block(collection!!) }
221:    /** Holds a lease for [operation] without occupying the queue, which a real operation would. */
223:    suspend fun <T> withLeaseForTest(
227:        leases.withLease(operation) {
233:     * [CollectionLease] is held.
240:        leases.tryWithoutLease {
[metadata] {"noOutputExpected": false}
```


## Step 10 · agent · 13:45:44 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; wc -l AnkiDroid/src/test/java/com/ichi2/anki/worker/*.kt; cat AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerTest.kt
```

**Result**

```
140 AnkiDroid/src/test/java/com/ichi2/anki/worker/BackgroundSyncAuthTest.kt
  195 AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaSchedulingTest.kt
   68 AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncMediaWorkerTest.kt
   83 AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncNetworkConstraintsTest.kt
   59 AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerLockTest.kt
  138 AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerTest.kt
  683 total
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
                override fun latestProgress(): P

[... 5932 characters omitted here; the full text is in trajectory.json ...]

{ "test did not release progress" }
                    return progress { normalSync = Progress.NormalSync.getDefaultInstance() }
                }

                override fun syncCollection(
                    auth: SyncAuth,
                    syncMedia: Boolean,
                ): SyncCollectionResponse {
                    check(progressStarted.await(10, TimeUnit.SECONDS)) { "progress monitor did not start" }
                    syncError?.let { throw it }
                    return syncCollectionResponse { required = SyncCollectionResponse.ChangesRequired.NO_CHANGES }
                }
            }
        }
    }

    /** Checks that [work] stays incomplete while progress is blocked, including after cancellation. */
    private fun TestScope.assertCleanupWaitsForProgress(
        work: Job,
        cancelWorker: Boolean,
    ) {
        runCurrent()
        assertFalse(work.isCompleted, "cleanup must wait for the in-flight progress update")
        if (cancelWorker) {
            work.cancel()
            runCurrent()
            assertFalse(work.isCompleted, "cancellation must also wait for the in-flight update")
        }
    }
}
[metadata] {"noOutputExpected": false}
```


## Step 11 · agent · 13:45:46 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -n "fun sync(\|MeteredSync\|shouldFetchMedia\|fun syncAuth\|SyncWorker" AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt | head; cat AnkiDroid/src/main/java/com/ichi2/anki/sync/MeteredSyncPolicy.kt
```

**Result**

```
184:import com.ichi2.anki.sync.MeteredSyncPolicy
206:import com.ichi2.anki.worker.SyncWorker
1682:            MeteredSyncPolicy.shouldBlock() -> Timber.d("autoSync: blocked by metered connection")
1695:                    if (shouldFetchMedia()) {
1704:                        SyncWorker.start(this, auth, shouldFetchMedia())
2095:    override fun sync(conflict: ConflictResolution?) {
2104:        MeteredSyncPolicy.confirmThen(
2110:            handleNewSync(conflict, shouldFetchMedia(), meteredSyncPermission = permission)
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.sync

import android.content.Context
import androidx.appcompat.app.AlertDialog
import androidx.work.NetworkType
import com.ichi2.anki.CommonString
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.settings.enums.ShouldFetchMedia
import com.ichi2.utils.NetworkUtils.isActiveNetworkMetered
import com.ichi2.utils.checkBoxPrompt
import com.ichi2.utils.message
import com.ichi2.utils.negativeButton
import com.ichi2.utils.positiveButton
import com.ichi2.utils.show

/**
 * Single source of truth for the "warn the user before syncing on a metered connection"
 * preference. All reads of [Prefs.allowSyncOnMeteredConnections] should go through here
 * so that the gating policy lives in one place.
 */
object MeteredSyncPolicy {
    /** True when sync should be blocked/prompted because the network is metered. */
    fun shouldBlock(): Boolean = getNetworkTypeRequiredForSync() == NetworkType.UNMETERED && isActiveNetworkMetered()

    /**
     * Capture the network restriction in queued work so WorkManager can enforce it if the
     * network changes before or during sync. Checking only the current connection is insufficient.
     */
    fun getNetworkTypeRequiredForSync(
        forMedia: Boolean = false,
        permission: MeteredSyncPermission = MeteredSyncPermission.USE_PREFERENCES,
    ): NetworkType =
        when {
            permission == MeteredSyncPermission.USE_PREFERENCES && !Prefs.allowSyncOnMeteredConnections -> NetworkType.UNMETERED
            forMedia && Prefs.shouldFetchMedia == ShouldFetchMedia.ONLY_UNMETERED -> NetworkType.UNMETERED
            else -> NetworkType.CONNECTED
        }

    /** Persist the user's "don't ask again" choice from the warning dialog. */
    fun setAlwaysAllow(allow: Boolean) {
        Prefs.allowSyncOnMeteredConnections = allow
    }

    /**
     * Run [onConfirm] immediately if the network is unmetered, metered-network sync is
     * allowed, or [skipPrompt] is set; otherwise show a warning dialog and run [onConfirm] when
     * 'Continue' is pressed.
     *
     * @param skipPrompt `true` if the user has already accepted a metered sync earlier in this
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

[stdout]
184:import com.ichi2.anki.sync.MeteredSyncPolicy
206:import com.ichi2.anki.worker.SyncWorker
1682:            MeteredSyncPolicy.shouldBlock() -> Timber.d("autoSync: blocked by metered connection")
1695:                    if (shouldFetchMedia()) {
1704:                        SyncWorker.start(this, auth, shouldFetchMedia())
2095:    override fun sync(conflict: ConflictResolution?) {
2104:        MeteredSyncPolicy.confirmThen(
2110:            handleNewSync(conflict, shouldFetchMedia(), meteredSyncPermission = permission)
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.sync

import android.con

[... 2088 characters omitted here; the full text is in trajectory.json ...]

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


## Step 12 · agent · 13:45:49 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; sed -n 1670,1715p AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt; sed -n 90,140p AnkiDroid/src/main/java/com/ichi2/anki/dialogs/DialogHandler.kt; grep -n "fun requireDeckPickerOrShowError" -A15 -r AnkiDroid/src/main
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

 * As this is provided as the intent from [AnkiActivity.showExportReadyNotification]
 */
abstract class DialogHandlerMessage protected constructor(
    val which: WhichDialogHandler,
    val analyticName: String,
) {
    val what = which.what

    abstract fun handleAsyncMessage(activity: AnkiActivity)

    protected fun emptyMessage(what: Int): Message = Message.obtain().apply { this.what = what }

    // TODO: See if toMessage + fromMessage can be made parcelable
    abstract fun toMessage(): Message

    companion object {
        fun fromMessage(message: Message): DialogHandlerMessage =
            when (WhichDialogHandler.fromInt(message.what)) {
                WhichDialogHandler.MSG_SHOW_COLLECTION_LOADING_ERROR_DIALOG -> CollectionLoadingErrorDialog()
                WhichDialogHandler.MSG_SHOW_COLLECTION_IMPORT_REPLACE_DIALOG -> ImportUtils.CollectionImportReplace.fromMessage(message)
                WhichDialogHandler.MSG_SHOW_COLLECTION_IMPORT_ADD_DIALOG -> ImportUtils.CollectionImportAdd.fromMessage(message)
                WhichDialogHandler.MSG_SHOW_SYNC_ERROR_DIALOG -> SyncErrorDialog.SyncErrorDialogMessageHandler.fromMessage(message)
                WhichDialogHandler.MSG_SHOW_DATABASE_ERROR_DIALOG -> DatabaseErrorDialog.ShowDatabaseErrorDialog.fromMessage(message)
                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
            }
    }

    /** A list of unique values to be used in [DialogHandler]
     * @param what Ensures that a [Message] is provided with a unique value */
    enum class WhichDialogHandler(
        val what: Int,
    ) {
        MSG_SHOW_COLLECTION_LOADING_ERROR_DIALOG(0),
        MSG_SHOW_COLLECTION_IMPORT_REPLACE_DIALOG(1),
        MSG_SHOW_COLLECTION_IMPORT_ADD_DIALOG(2),
        MSG_SHOW_SYNC_ERROR_DIALOG(3),
        MSG_SHOW_DATABASE_ERROR_DIALOG(6),
        MSG_DO_SYNC(8),
        ;

        companion object {
            fun fromInt(value: Int) = entries.first { it.what == value }
        }
    }
}

/**
 * If the receiver is a [DeckPicker], return it.
 * Otherwise, show an error and return `null`
 */
fun AnkiActivity.requireDeckPickerOrShowError(): DeckPicker? {

[stdout]
                -> false
                SyncStatusResponse.Required.FULL_SYNC,
                SyncStatusResponse.Required.NORMAL_SYNC,
                -> true
            }
        }

        fun syncIntervalPassed(): Boolean =
            (TimeManager.time.intTimeMS() - Prefs.lastSyncTime) > AUTOMATIC_SYNC_MINIMAL_INTERVAL.inWholeMilliseconds

  

[... 2690 characters omitted here; the full text is in trajectory.json ...]

ialogHandler.MSG_SHOW_SYNC_ERROR_DIALOG -> SyncErrorDialog.SyncErrorDialogMessageHandler.fromMessage(message)
                WhichDialogHandler.MSG_SHOW_DATABASE_ERROR_DIALOG -> DatabaseErrorDialog.ShowDatabaseErrorDialog.fromMessage(message)
                WhichDialogHandler.MSG_DO_SYNC -> IntentHandler.Companion.DoSync()
            }
    }

    /** A list of unique values to be used in [DialogHandler]
     * @param what Ensures that a [Message] is provided with a unique value */
    enum class WhichDialogHandler(
        val what: Int,
    ) {
        MSG_SHOW_COLLECTION_LOADING_ERROR_DIALOG(0),
        MSG_SHOW_COLLECTION_IMPORT_REPLACE_DIALOG(1),
        MSG_SHOW_COLLECTION_IMPORT_ADD_DIALOG(2),
        MSG_SHOW_SYNC_ERROR_DIALOG(3),
        MSG_SHOW_DATABASE_ERROR_DIALOG(6),
        MSG_DO_SYNC(8),
        ;

        companion object {
            fun fromInt(value: Int) = entries.first { it.what == value }
        }
    }
}

/**
 * If the receiver is a [DeckPicker], return it.
 * Otherwise, show an error and return `null`
 */
fun AnkiActivity.requireDeckPickerOrShowError(): DeckPicker? {
[metadata] {"returnCodeInterpretation": "No matches found", "noOutputExpected": false}
```


## Step 13 · agent · 13:46:13 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "requiresCollectionAccess\|LaunchType.SYNC\|DoSync\|lastSyncTime" AnkiDroid/src/test | head -20; grep -rn "fun createBackup\|fun close(\|fun reopen(\|fun fullUploadOrDownload\|fun getBackupDirectoryFromCollection" --include=*.kt . | grep -v /build/
```

**Result**

```
AnkiDroid/src/test/java/com/ichi2/anki/SyncTest.kt:239:        Prefs.lastSyncTime = 0
AnkiDroid/src/test/java/com/ichi2/anki/SyncTest.kt:243:        advanceRobolectricLooperUntil { Prefs.lastSyncTime != 0L }
AnkiDroid/src/test/java/com/ichi2/anki/SyncConflictTest.kt:147:        Prefs.lastSyncTime = 0
AnkiDroid/src/test/java/com/ichi2/anki/SyncConflictTest.kt:152:            advanceRobolectricLooperUntil { Prefs.lastSyncTime != 0L }
AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerTest.kt:54:        assertThat(expected, equalTo(LaunchType.SYNC))
AnkiDroid/src/test/java/com/ichi2/anki/ForegroundMediaNetworkTest.kt:57:        Prefs.lastSyncTime = 0
AnkiDroid/src/test/java/com/ichi2/anki/ForegroundMediaNetworkTest.kt:114:            Prefs.lastSyncTime = 0
AnkiDroid/src/test/java/com/ichi2/anki/ForegroundMediaNetworkTest.kt:207:        advanceRobolectricLooperUntil { Prefs.lastSyncTime != 0L }
AnkiDroid/src/test/java/com/ichi2/anki/ForegroundMediaNetworkTest.kt:209:            Prefs.lastSyncTime = 0
AnkiDroid/src/test/java/com/ichi2/anki/ForegroundMediaNetworkTest.kt:218:            advanceRobolectricLooperUntil { Prefs.lastSyncTime != 0L }
AnkiDroid/src/test/java/com/ichi2/anki/DeckPickerLoginSyncStateTest.kt:68:        Prefs.lastSyncTime = 0
AnkiDroid/src/test/java/com/ichi2/anki/DeckPickerLoginSyncStateTest.kt:79:            assertEquals(0L, Prefs.lastSyncTime, "Skipping sync must not update the last sync time")
AnkiDroid/src/test/java/com/ichi2/anki/DeckPickerAutomaticSyncTest.kt:54:            assertEquals(0L, Prefs.lastSyncTime)
AnkiDroid/src/test/java/com/ichi2/anki/DeckPickerAutomaticSyncTest.kt:118:        Prefs.lastSyncTime = 0
buildSrc/src/main/kotlin/com/ichi2/anki/gradle/BackendTempLibraryService.kt:33:    override fun close() {
compat/src/main/java/com/ichi2/anki/compat/BaseCompat.kt:186:            override fun close() {
compat/src/main/java/com/ichi2/anki/compat/FileStream.kt:37:    override fun close()
compat/src/main/java/com/ichi2/anki/compat/CompatV26.kt:106:            override fun close() {
anki-common/src/test/kotlin/com/ichi2/anki/sync/FullSyncTest.kt:29:                override fun fullUploadOrDownload(input: FullUploadOrDownloadRequest) {
AnkiDroid/src/test/java/com/ichi2/anki/ForegroundMediaNetworkTest.kt:74:                override fun fullUploadOrDownload(input: FullUploadOrDownloadRequest) {
AnkiDroid/src/test/java/com/ichi2/anki/dialogs/BackupSelectionCancellationTest.kt:54:    private fun createBackup() {
AnkiDroid/src/test/java/com/ichi2/anki/utils/ext/JsonReaderTest.kt:91:                override fun close() = Unit
AnkiDroid/src/test/java/com/ichi2/anki/utils/ext/JsonWriterTest.kt:77:                override fun close() = Unit
AnkiDroid/src/test/java/com/ichi2/anki/utils/ext/JsonWriterTest.kt:98:                override fun close() = Unit
AnkiDroid/src/test/java/com/ichi2/testutils/TtsVoicesCacheOverride.kt:26:    override fun close() {
AnkiDroid/src/test/java/com/ichi2/testutils/FragmentCoroutineTracker.kt:54:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/BackendBackups.kt:60:private suspend fun createBackup(force: Boolean) =
AnkiDroid/src/main/java/com/ichi2/anki/BackendBackups.kt:65:private suspend fun createBackupHoldingLock(force: Boolean): Boolean {
AnkiDroid/src/main/java/com/ichi2/anki/AndroidTtsPlayer.kt:210:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/MetaDB.kt:693:    fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/BackupManager.kt:41:        fun getBackupDirectoryFromCollection(col: File): String = getBackupDirectory(col.parentFile!!).absolutePath
AnkiDroid/src/main/java/com/ichi2/anki/Info.kt:200:    private fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/DeckPicker.kt:1548:    internal fun createBackup(): Job =
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoiceRecorder.kt:149:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoicePlayer.kt:125:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/recorder/AudioRecorder.kt:177:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/deckpicker/DeckPickerViewModel.kt:415:    suspend fun createBackup() =
AnkiDroid/src/main/java/com/ichi2/anki/provider/LazyCursor.kt:82:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/cardviewer/CardMediaPlayer.kt:224:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/widget/cardanalysis/CardAnalysisWidgetConfig.kt:185:    private fun close() {
libanki/src/main/java/com

[... 4114 characters omitted here; the full text is in trajectory.json ...]

Picker.kt:1548:    internal fun createBackup(): Job =
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoiceRecorder.kt:149:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/recorder/VoicePlayer.kt:125:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/recorder/AudioRecorder.kt:177:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/deckpicker/DeckPickerViewModel.kt:415:    suspend fun createBackup() =
AnkiDroid/src/main/java/com/ichi2/anki/provider/LazyCursor.kt:82:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/anki/cardviewer/CardMediaPlayer.kt:224:    override fun close() {
AnkiDroid/src/main/java/com/ichi2/widget/cardanalysis/CardAnalysisWidgetConfig.kt:185:    private fun close() {
libanki/src/main/java/com/ichi2/anki/libanki/DB.kt:28:    fun close() {
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:289:    fun close(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:319:    fun reopen(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:439:    fun createBackup(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:1383:    fun fullUploadOrDownload(
[metadata] {"noOutputExpected": false}
```


## Step 14 · agent · 13:46:19 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "WorkManager" AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt AnkiDroid/src/test/java/com/ichi2/testutils/*.kt | head; cat AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerLockTest.kt | sed -n 1,59p; sed -n 40,130p AnkiDroid/src/test/java/com/ichi2/anki/ForegroundMediaNetworkTest.kt
```

**Result**

```
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:23:import androidx.work.testing.WorkManagerTestInitHelper
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:171:        WorkManagerTestInitHelper.initializeTestWorkManager(targetContext, config)
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:234:        WorkManagerTestInitHelper.closeWorkDatabase()
// SPDX-License-Identifier: GPL-3.0-or-later
// SPDX-FileCopyrightText: 2026 Ashish Yadav <mailtoashish693@gmail.com>

package com.ichi2.anki.worker

import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.work.CoroutineWorker
import androidx.work.ListenableWorker
import androidx.work.testing.TestListenableWorkerBuilder
import com.ichi2.anki.RobolectricTest
import kotlinx.coroutines.sync.Mutex
import kotlinx.coroutines.sync.withLock
import kotlinx.coroutines.test.runTest
import org.junit.Test
import org.junit.runner.RunWith
import kotlin.test.assertFalse
import kotlin.test.assertIs
import kotlin.test.assertTrue

/**
 * A [RobolectricTest] because running a worker creates a backend through `TR`, and its
 * teardown is what discards the backend. A leftover backend defeats tests that swap
 * the backend factory, such as `BackendEmulatingOpenConflictTest`.
 */
@RunWith(AndroidJUnit4::class)
class SyncWorkerLockTest : RobolectricTest() {
    private inline fun <reified W : CoroutineWorker> worker(): W = TestListenableWorkerBuilder<W>(targetContext).build()

    private suspend fun assertDroppedWhileSwitching(
        lock: Mutex,
        run: suspend () -> ListenableWorker.Result,
    ) = lock.withLock {
        assertIs<ListenableWorker.Result.Failure>(run(), "rescheduled, it would run later with the AnkiWeb key of the profile being left")
        assertTrue(lock.isLocked, "the worker must not release a lock the switch holds")
    }

    private suspend fun assertReleasesAfterRunning(
        lock: Mutex,
        run: suspend () -> ListenableWorker.Result,
    ) {
        runCatching { run() }
        assertFalse(lock.isLocked, "a finished sync must not leave switching blocked")
    }

    @Test
    fun `a sync is dropped while a profile switch holds its lock`() =
        runTest { assertDroppedWhileSwitching(syncLock) { worker<SyncWorker>().doWork() } }

    @Test
    fun `a media sync is dropped while a profile switch holds its lock`() =
        runTest { assertDroppedWhileSwitching(mediaSyncLock) { worker<SyncMediaWorker>().doWork() } }

    @Test
    fun `a sync releases its lock when it finishes`() = runTest { assertReleasesAfterRunning(syncLock) { worker<SyncWorker>().doWork() } }

    @Test
    fun `a media sync releases its lock when it finishes`() =
        runTest { assertReleasesAfterRunning(mediaSyncLock) { worker<SyncMediaWorker>().doWork() } }
}
class ForegroundMediaNetworkTest : RobolectricTest() {
    private var metered = false
    private var syncRequired = SyncCollectionResponse.ChangesRequired.NO_CHANGES
    private var fullSyncRequest: FullUploadOrDownloadRequest? = null

    override fun getCollectionStorageMode() = CollectionStorageMode.ON_DISK

    override fun setupTestDispatcher(dispatcher: TestDispatcher) {
        super.setupTestDispatcher(dispatcher)
        // Keep UI continuations on Robolectric's main looper after real background work.
        Dispatchers.resetMain()
    }

    @Before
    fun prepareSync() {
        BackupManagerTestUtilities.setupSpaceForBackup(targetContext)
        Prefs.hkey = "test"
        Prefs.lastSyncTime = 0
        Prefs.allowSyncOnMeteredConnections = false
        Prefs.putEnum(R.string.sync_fetch_media_key, ShouldFetchMedia.ALWAYS)
        mockkObject(NetworkUtils)
        every { NetworkUtils.isActiveNetworkMetered() } answers { metered }
        runBlocking { CollectionManager.discardBackend() }
        BackendFactory.setOverride {
            object : Backend() {
                override fun syncCollection(
                    auth: anki.sync.SyncAuth,
                    syncMedia: Boolean,
                ): SyncCollectionResponse {
                    // The network changes between the collection sync and the media handoff.
                    metered = true
                    return syncCollectionResponse { required = syncRequired }
                }

                override fun fullUploadOrDownload(input: FullUploadOrDownloadRequest) {
                    fullSyncRequest = input
                }
            }
        }
    }

    @After
    fun resetSync() {
      

[... 7090 characters omitted here; the full text is in trajectory.json ...]

reference", Prefs.allowSyncOnMeteredConnections, equalTo(false))
            assertThat(request.constraints.requiredNetworkType, equalTo(NetworkType.CONNECTED))
        }

    @Test
    fun `one-time metered confirmation releases media already waiting for wifi`() =
        deckPicker {
            val waiting = syncAndGetMediaWork()
            assertThat(waiting.state, equalTo(WorkInfo.State.ENQUEUED))
            assertThat(waiting.constraints.requiredNetworkType, equalTo(NetworkType.UNMETERED))
            Prefs.lastSyncTime = 0

            val approved = syncAndGetMediaWork(confirmWarning = true)

            assertThat(Prefs.allowSyncOnMeteredConnections, equalTo(false))
            assertThat(approved.id, equalTo(waiting.id))
            assertThat(approved.constraints.requiredNetworkType, equalTo(NetworkType.CONNECTED))
        }

    @Test
    fun `media-only restriction survives a network change during collection sync`() =
        deckPicker {
            Prefs.allowSyncOnMeteredConnections = true
            Prefs.putEnum(R.string.sync_fetch_media_key, ShouldFetchMedia.ONLY_UNMETERED)

            val request = syncAndGetMediaWork()
[metadata] {"noOutputExpected": false}
```


## Step 15 · agent · 13:46:24 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rln "IntentHandler::class\|Robolectric.buildActivity(IntentHandler\|startActivity<IntentHandler\|IntentHandler>" AnkiDroid/src/test | head; grep -n "isOnline" -A5 AnkiDroid/src/main/java/com/ichi2/utils/NetworkUtils.kt | head
```

**Result**

```
AnkiDroid/src/test/java/com/ichi2/anki/AllActivitiesScreenshotTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/AllActivitiesRecreationTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/CoroutineHelpersRobolectricTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/ActivityStartupUnderBackupTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerImportTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/startup/StartupGuardsTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/ui/windows/managespace/ManageSpaceNoExternalFilesDirTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/multiprofile/AppRestartTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/shareddeck/SharedDecksDownloadFragmentTest.kt
20:        isOnline &&
21-            connectivityManager
22-                ?.isActiveNetworkMetered
23-                ?: true
24-
25-    /**
--
28:    val isOnline: Boolean
29-        get() {
30-            val cm = connectivityManager ?: return false

[stdout]
AnkiDroid/src/test/java/com/ichi2/anki/AllActivitiesScreenshotTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/AllActivitiesRecreationTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/CoroutineHelpersRobolectricTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/ActivityStartupUnderBackupTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerImportTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/startup/StartupGuardsTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/ui/windows/managespace/ManageSpaceNoExternalFilesDirTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/multiprofile/AppRestartTest.kt
AnkiDroid/src/test/java/com/ichi2/anki/shareddeck/SharedDecksDownloadFragmentTest.kt
20:        isOnline &&
21-            connectivityManager
22-                ?.isActiveNetworkMetered
23-                ?: true
24-
25-    /**
--
28:    val isOnline: Boolean
29-        get() {
30-            val cm = connectivityManager ?: return false
[metadata] {"noOutputExpected": false}
```


## Step 16 · agent · 13:46:27 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -n "IntentHandler" -B3 -A25 AnkiDroid/src/test/java/com/ichi2/anki/IntentHandlerImportTest.kt | head -90
```

**Result**

```
25-import kotlin.test.assertIs
26-import kotlin.test.assertTrue
27-
28:/** Import handling tests for [IntentHandler]. */
29-@RunWith(AndroidJUnit4::class)
30:class IntentHandlerImportTest : RobolectricTest() {
31-    @Before
32-    fun prepareImport() {
33-        setIntroductionSlidesShown(true)
34-        mockkObject(ImportUtils)
35-    }
36-
37-    @After
38-    fun resetImport() {
39-        unmockkObject(ImportUtils)
40-    }
41-
42-    @Test
43-    fun `import failure stays visible until dismissed`() {
44-        val failure = ImportResult.Failure("The selected file is no longer available")
45-        every { ImportUtils.handleFileImport(any(), any()) } returns failure
46-
47-        val activity = launchImport()
48-
49-        val dialog = assertIs<AlertDialog>(ShadowDialog.getLatestDialog())
50-        assertEquals(failure.humanReadableMessage, dialog.message)
51-        assertTrue(dialog.isShowing)
52-        assertFalse(activity.isFinishing)
53-
54-        dialog.getButton(AlertDialog.BUTTON_POSITIVE).performClick()
55-        shadowOf(Looper.getMainLooper()).idle()
--
70-        assertTrue(launchImport().isFinishing)
71-    }
72-
73:    private fun launchImport(): IntentHandler {
74-        val intent = Intent(Intent.ACTION_VIEW, "content://import/deck.apkg".toUri())
75:        val controller = Robolectric.buildActivity(IntentHandler::class.java, intent)
76-        saveControllerForCleanup(controller)
77-        return controller.create().get()
78-    }
79-}

[stdout]
25-import kotlin.test.assertIs
26-import kotlin.test.assertTrue
27-
28:/** Import handling tests for [IntentHandler]. */
29-@RunWith(AndroidJUnit4::class)
30:class IntentHandlerImportTest : RobolectricTest() {
31-    @Before
32-    fun prepareImport() {
33-        setIntroductionSlidesShown(true)
34-        mockkObject(ImportUtils)
35-    }
36-
37-    @After
38-    fun resetImport() {
39-        unmockkObject(ImportUtils)
40-    }
41-
42-    @Test
43-    fun `import failure stays visible until dismissed`() {
44-        val failure = ImportResult.Failure("The selected file is no longer available")
45-        every { ImportUtils.handleFileImport(any(), any()) } returns failure
46-
47-        val activity = launchImport()
48-
49-        val dialog = assertIs<AlertDialog>(ShadowDialog.getLatestDialog())
50-        assertEquals(failure.humanReadableMessage, dialog.message)
51-        assertTrue(dialog.isShowing)
52-        assertFalse(activity.isFinishing)
53-
54-        dialog.getButton(AlertDialog.BUTTON_POSITIVE).performClick()
55-        shadowOf(Looper.getMainLooper()).idle()
--
70-        assertTrue(launchImport().isFinishing)
71-    }
72-
73:    private fun launchImport(): IntentHandler {
74-        val intent = Intent(Intent.ACTION_VIEW, "content://import/deck.apkg".toUri())
75:        val controller = Robolectric.buildActivity(IntentHandler::class.java, intent)
76-        saveControllerForCleanup(controller)
77-        return controller.create().get()
78-    }
79-}
[metadata] {"noOutputExpected": false}
```


## Step 17 · agent · 13:46:29 UTC

**Tool call: Write**
`/home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/SyncIntentTest.kt`

```
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki

import android.content.Intent
import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.work.WorkInfo
import androidx.work.WorkManager
import com.ichi2.anki.IntentHandler.Companion.DoSync
import com.ichi2.anki.common.time.TimeManager
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.sync.MeteredSyncPolicy
import com.ichi2.anki.worker.SyncWorker
import com.ichi2.anki.worker.UniqueWorkNames
import com.ichi2.utils.NetworkUtils
import io.mockk.every
import io.mockk.mockkObject
import io.mockk.unmockkObject
import kotlinx.coroutines.runBlocking
import org.junit.After
import org.junit.Before
import org.junit.Test
import org.junit.runner.RunWith
import org.robolectric.Robolectric
import org.robolectric.Shadows.shadowOf
import kotlin.test.assertEquals
import kotlin.test.assertNull
import kotlin.test.assertTrue

/** A `com.ichi2.anki.DO_SYNC` intent runs a background sync, see [DoSync]. */
@RunWith(AndroidJUnit4::class)
class SyncIntentTest : RobolectricTest() {
    private var online = true
    private var meteredBlocks = false

    @Before
    fun prepare() {
        Prefs.hkey = "test"
        Prefs.lastSyncTime = 0
        mockkObject(NetworkUtils)
        every { NetworkUtils.isOnline } answers { online }
        mockkObject(MeteredSyncPolicy)
        every { MeteredSyncPolicy.shouldBlock() } answers { meteredBlocks }
    }

    @After
    fun reset() {
        unmockkObject(NetworkUtils)
        unmockkObject(MeteredSyncPolicy)
    }

    private val syncWork: List<WorkInfo>
        get() = WorkManager.getInstance(targetContext).getWorkInfosForUniqueWork(UniqueWorkNames.SYNC).get()

    private fun handleDoSync() = DoSync().handleAsyncMessage(startRegularActivity<DeckPicker>())

    @Test
    fun `sync intent runs a background sync`() {
        handleDoSync()

        assertEquals(1, syncWork.size)
        assertEquals(0L, Prefs.lastSyncTime, "set when the background sync ends")
    }

    @Test
    fun `sync intent is dropped when logged out`() {
        Prefs.hkey = ""
        handleDoSync()
        assertTrue(syncWork.isEmpty())
    }

    @Test
    fun `sync intent is dropped when offline`() {
        online = false
        handleDoSync()
        assertTrue(syncWork.isEmpty())
    }

    @Test
    fun `sync intent is dropped on a blocked metered network`() {
        meteredBlocks = true
        handleDoSync()
        assertTrue(syncWork.isEmpty())
    }

    @Test
    fun `sync intent is dropped when rate limited`() {
        val now = TimeManager.time.intTimeMS()
        Prefs.lastSyncTime = now
        handleDoSync()
        assertTrue(syncWork.isEmpty())
        assertEquals(now, Prefs.lastSyncTime)
    }

    @Test
    fun `sync intent does not open the deck picker while a sync is queued`() {
        SyncWorker.start(targetContext, syncAuth()!!, syncMedia = false)

        val handler = launchSyncIntent()

        assertTrue(handler.isFinishing)
        assertNull(shadowOf(handler).nextStartedActivity)
        assertEquals(1, syncWork.size)
    }

    @Test
    fun `sync intent does not open the deck picker while a foreground sync holds the collection`() =
        runBlocking {
            CollectionManager.withLeaseForTest(CollectionOperation.SYNC) {
                val handler = launchSyncIntent()

                assertTrue(handler.isFinishing)
                assertNull(shadowOf(handler).nextStartedActivity)
            }
        }

    @Test
    fun `sync intent opens the deck picker otherwise`() {
        val handler = launchSyncIntent()

        assertTrue(handler.isFinishing)
        val started = shadowOf(handler).nextStartedActivity
        assertEquals(DeckPicker::class.java.name, started.component?.className)
    }

    private fun launchSyncIntent(): IntentHandler {
        val intent = Intent("com.ichi2.anki.DO_SYNC")
        val controller = Robolectric.buildActivity(IntentHandler::class.java, intent)
        saveControllerForCleanup(controller)
        val handler = controller.create().get()
        advanceRobolectricLooper()
        return handler
    }
}

```

**Result**

```
File created successfully at: /home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/SyncIntentTest.kt (file state is current in your context — no need to Read it back)

[metadata] {"type": "create", "filePath": "/home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/SyncIntentTest.kt", "content": "// SPDX-License-Identifier: GPL-3.0-or-later\n\npackage com.ichi2.anki\n\nimport android.content.Intent\nimport androidx.test.ext.junit.runners.AndroidJUnit4\nimport androidx.work.WorkInfo\nimport androidx.work.WorkManager\nimport com.ichi2.anki.IntentHandler.Companion.DoSync\nimport com.ichi2.anki.common.time.TimeManager\nimport com.ichi2.anki.settings.Prefs\nimport com.ichi2.anki.sync.MeteredSyncPolicy\nimport com.ichi2.anki.worker.SyncWorker\nimport com.ichi2.anki.worker.UniqueWorkNames\nimport com.ichi2.utils.NetworkUtils\nimport io.mockk.every\nimport io.mockk.mockkObject\nimport io.mockk.unmockkObject\nimport kotlinx.coroutines.runBlocking\nimport org.junit.After\nimport org.junit.Before\nimport org.junit.Test\nimport org.junit.runner.RunWith\nimport org.robolectric.Robolectric\nimport org.robolectric.Shadows.shadowOf\nimport kotlin.test.assertEquals\nimport kotlin.test.assertNull\nimport kotlin.test.assertTrue\n\n/** A `com.ichi2.anki.DO_SYNC` intent runs a background sync, see [DoSync]. */\n@RunWith(AndroidJUnit4::class)\nclass SyncIntentTest : RobolectricTest() {\n    private var online = true\n    private var meteredBlocks = false\n\n    @Before\n    fun prepare() {\n        Prefs.hkey = \"test\"\n        Prefs.lastSyncTime = 0\n        mockkObject(NetworkUtils)\n        every { NetworkUtils.isOnline } answers { online }\n        mockkObject(MeteredSyncPolicy)\n        every { MeteredSyncPolicy.shouldBlock() } answers { meteredBlocks }\n    }\n\n    @After\n    fun reset() {\n        unmockkObject(NetworkUtils)\n        unmockkObject(MeteredSyncPolicy)\n    }\n\n    private val syncWork: List<WorkInfo>\n        get() = WorkManager.getInstance(targetContext).getWorkInfosForUniqueWork(UniqueWorkNames.SYNC).get()\n\n    private fun handleDoSync() = DoSync().handleAsyncMessage(startRegularActivity<DeckPicker>())\n\n    @Test\n    fun `sync intent runs a background sync`() {\n        handleDoSync()\n\n        assertEquals(1, syncWork.size)\n        assertEquals(0L, Prefs.lastSyncTime, \"set when the background sync ends\")\n    }\n\n    @Test\n    fun `sync intent is dropped when logged out`() {\n        Prefs.hkey = \"\"\n        handleDoSync()\n        assertTrue(syncWork.isEmpty())\n    }\n\n    @Test\n    fun `sync intent is dropped when offline`() {\n        online = false\n        handleDoSync()\n        assertTrue(syncWork.isEmpty())\n    }\n\n    @Test\n    fun `sync intent is dropped on a blocked metered network`() {\n        meteredBlocks = true\n        handleDoSync()\n        assertTrue(syncWork.isEmpty())\n    }\n\n    @Test\n    fun `sync intent is dropped when rate limited`() {\n        val now = TimeManager.time.intTimeMS()\n        Prefs.lastSyncTime = now\n        handleDoSync()\n        assertTrue(syncWork.isEmpty())\n        assertEquals(now, Prefs.lastSyncTime)\n    }\n\n    @Test\n    fun `sync intent does not open the deck picker while a sync is queued`() {\n        SyncWorker.start(targetContext, syncAuth()!!, syncMedia = false)\n\n        val handler = launchSyncIntent()\n\n        assertTrue(handler.isFinishing)\n        assertNull(shadowOf(handler).nextStartedActivity)\n        assertEquals(1, syncWork.size)\n    }\n\n    @Test\n    fun `sync intent does not open the deck picker while a foreground sync holds the collection`() =\n        runBlocking {\n            CollectionManager.withLeaseForTest(CollectionOperation.SYNC) {\n                val handler = launchSyncIntent()\n\n                assertTrue(handler.isFinishing)\n                assertNull(shadowOf(handler).nextStartedActivity)\n            }\n        }\n\n    @Test\n    fun `sync intent opens the deck picker otherwise`() {\n        val handler = launchSyncIntent()\n\n        assertTrue(handler.isFinishing)\n        val started = shadowOf(handler).nextStartedActivity\n        assertEquals(DeckPicker::class.java.name, started.component?.className)\n    }\n\n    private fun launchSyncIntent(): IntentHandler {\n        val intent = Intent(\"com.ichi2.anki.DO_SYNC\")\n        val controller = Robolectric.buildActivity(IntentHandler::class.java, intent)\n        saveControllerForCleanup(controller)\n        val handler = controller.create().get()\n        advanceRobolectricLooper()\n        return handler\n    }\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```


## Step 18 · agent · 13:46:43 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -n "fun startRegularActivity\|fun advanceRobolectricLooper\b\|fun advanceRobolectricLooper(\|fun saveControllerForCleanup\|fun withLeaseForTest" -A3 AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt
```

**Result**

```
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:96:    protected fun saveControllerForCleanup(controller: ActivityController<*>) {
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-97-        controllersForCleanup.add(controller)
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-98-    }
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-99-
--
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:287:        fun advanceRobolectricLooper() {
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-288-            Shadows.shadowOf(Looper.getMainLooper()).runToEndOfTasks()
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-289-        }
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-290-

[stdout]
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:96:    protected fun saveControllerForCleanup(controller: ActivityController<*>) {
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-97-        controllersForCleanup.add(controller)
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-98-    }
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-99-
--
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:287:        fun advanceRobolectricLooper() {
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-288-            Shadows.shadowOf(Looper.getMainLooper()).runToEndOfTasks()
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-289-        }
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt-290-
[metadata] {"noOutputExpected": false}
```


## Step 19 · agent · 13:46:45 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "fun <.*> startRegularActivity\|fun startRegularActivity\|inline fun <reified T : .*> startRegularActivity" AnkiDroid/src/test | head -3; sed -n 215,235p anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt
```

**Result**

```
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:423:    internal inline fun <reified T : Activity?> startRegularActivity(): T = startRegularActivity(null)
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:425:    internal inline fun <reified T : Activity?> startRegularActivity(i: Intent? = null): T =
                ensureOpenInner()
                // non-null after ensureOpenInner: passed on so `onCancel` never enters the queue
                lease.run(backend!!) { block(collection!!) }
            }
        }

    /** Holds a lease for [operation] without occupying the queue, which a real operation would. */
    @VisibleForTesting
    suspend fun <T> withLeaseForTest(
        operation: CollectionOperation,
        block: suspend () -> T,
    ): T =
        leases.withLease(operation) {
            block()
        }

    /**
     * Use this for quick, disposable work. [block] is not executed and `null` is returned if
     * [CollectionLease] is held.
     *
     * Example usage: obtaining deck counts while a sync may be ongoing.

[stdout]
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:423:    internal inline fun <reified T : Activity?> startRegularActivity(): T = startRegularActivity(null)
AnkiDroid/src/test/java/com/ichi2/anki/RobolectricTest.kt:425:    internal inline fun <reified T : Activity?> startRegularActivity(i: Intent? = null): T =
                ensureOpenInner()
                // non-null after ensureOpenInner: passed on so `onCancel` never enters the queue
                lease.run(backend!!) { block(collection!!) }
            }
        }

    /** Holds a lease for [operation] without occupying the queue, which a real operation would. */
    @VisibleForTesting
    suspend fun <T> withLeaseForTest(
        operation: CollectionOperation,
        block: suspend () -> T,
    ): T =
        leases.withLease(operation) {
            block()
        }

    /**
     * Use this for quick, disposable work. [block] is not executed and `null` is returned if
     * [CollectionLease] is held.
     *
     * Example usage: obtaining deck counts while a sync may be ongoing.
[metadata] {"noOutputExpected": false}
```


## Step 20 · agent · 13:46:47 UTC

Now the worker tests (full sync and `lastSyncTime`):

**Tool call: Write**
`/home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt`

```
// SPDX-License-Identifier: GPL-3.0-or-later

package com.ichi2.anki.worker

import androidx.test.ext.junit.runners.AndroidJUnit4
import androidx.work.ListenableWorker.Result
import androidx.work.WorkManager
import androidx.work.testing.TestListenableWorkerBuilder
import anki.sync.FullUploadOrDownloadRequest
import anki.sync.SyncCollectionResponse
import anki.sync.syncAuth
import anki.sync.syncCollectionResponse
import com.ichi2.anki.CollectionManager
import com.ichi2.anki.RobolectricTest
import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.sync.SyncAuth
import com.ichi2.testutils.BackupManagerTestUtilities
import kotlinx.coroutines.runBlocking
import net.ankiweb.rsdroid.Backend
import net.ankiweb.rsdroid.BackendFactory
import org.junit.After
import org.junit.Before
import org.junit.Test
import org.junit.runner.RunWith
import kotlin.test.assertEquals
import kotlin.test.assertFalse
import kotlin.test.assertNotEquals
import kotlin.test.assertNotNull
import kotlin.test.assertNull
import kotlin.test.assertTrue

/** A background sync follows a server-decided one-way sync. */
@RunWith(AndroidJUnit4::class)
class SyncWorkerFullSyncTest : RobolectricTest() {
    private var required = SyncCollectionResponse.ChangesRequired.NO_CHANGES
    private var syncError: Exception? = null
    private var fullSyncRequest: FullUploadOrDownloadRequest? = null

    /** Whether the collection was closed while the full sync ran. */
    private var closedDuringTransfer = false

    override fun getCollectionStorageMode() = CollectionStorageMode.ON_DISK

    @Before
    fun prepare() {
        BackupManagerTestUtilities.setupSpaceForBackup(targetContext)
        Prefs.lastSyncTime = 0
        runBlocking { CollectionManager.discardBackend() }
        BackendFactory.setOverride {
            object : Backend() {
                override fun syncCollection(
                    auth: anki.sync.SyncAuth,
                    syncMedia: Boolean,
                ): SyncCollectionResponse {
                    syncError?.let { throw it }
                    return syncCollectionResponse { this.required = this@SyncWorkerFullSyncTest.required }
                }

                override fun fullUploadOrDownload(input: FullUploadOrDownloadRequest) {
                    closedDuringTransfer = CollectionManager.isOpenUnsafe().not()
                    fullSyncRequest = input
                }
            }
        }
    }

    @After
    fun reset() {
        BackupManagerTestUtilities.reset()
        BackendFactory.setOverride(null)
    }

    private val mediaWork
        get() = WorkManager.getInstance(targetContext).getWorkInfosForUniqueWork(UniqueWorkNames.SYNC_MEDIA).get()

    private suspend fun runWorker(syncMedia: Boolean = true): Result {
        val input = SyncWorker.getInputData(SyncAuth(syncAuth { hkey = "test" }), syncMedia)
        return TestListenableWorkerBuilder<SyncWorker>(targetContext, input).build().doWork()
    }

    @Test
    fun `full download is performed in the background`() =
        runTest {
            required = SyncCollectionResponse.ChangesRequired.FULL_DOWNLOAD

            assertEquals(Result.success(), runWorker())

            val request = assertNotNull(fullSyncRequest)
            assertFalse(request.upload)
            assertTrue(closedDuringTransfer, "the collection is closed for the transfer")
            assertTrue(CollectionManager.isOpenUnsafe(), "the collection is reopened after the transfer")
            assertEquals(1, mediaWork.size, "media is synced after the transfer")
        }

    @Test
    fun `full upload is performed in the background`() =
        runTest {
            required = SyncCollectionResponse.ChangesRequired.FULL_UPLOAD

            assertEquals(Result.success(), runWorker(syncMedia = false))

            assertTrue(assertNotNull(fullSyncRequest).upload)
            assertTrue(CollectionManager.isOpenUnsafe())
            assertTrue(mediaWork.isEmpty())
        }

    @Test
    fun `a direction the user must choose is skipped`() =
        runTest {
            required = SyncCollectionResponse.ChangesRequired.FULL_SYNC

            runWorker()

            assertNull(fullSyncRequest)
            assertTrue(mediaWork.isEmpty())
        }

    @Test
    fun `last sync time is updated on success`() =
        runTest {
            runWorker(syncMedia = false)
            assertNotEquals(0L, Prefs.lastSyncTime)
        }

    @Test
    fun `last sync time is updated on failure`() =
        runTest {
            syncError = IllegalStateException("sync failed")
            assertEquals(Result.failure(), runWorker())
            assertNotEquals(0L, Prefs.lastSyncTime)
        }
}

```

**Result**

```
File created successfully at: /home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt (file state is current in your context — no need to Read it back)

[metadata] {"type": "create", "filePath": "/home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt", "content": "// SPDX-License-Identifier: GPL-3.0-or-later\n\npackage com.ichi2.anki.worker\n\nimport androidx.test.ext.junit.runners.AndroidJUnit4\nimport androidx.work.ListenableWorker.Result\nimport androidx.work.WorkManager\nimport androidx.work.testing.TestListenableWorkerBuilder\nimport anki.sync.FullUploadOrDownloadRequest\nimport anki.sync.SyncCollectionResponse\nimport anki.sync.syncAuth\nimport anki.sync.syncCollectionResponse\nimport com.ichi2.anki.CollectionManager\nimport com.ichi2.anki.RobolectricTest\nimport com.ichi2.anki.settings.Prefs\nimport com.ichi2.anki.sync.SyncAuth\nimport com.ichi2.testutils.BackupManagerTestUtilities\nimport kotlinx.coroutines.runBlocking\nimport net.ankiweb.rsdroid.Backend\nimport net.ankiweb.rsdroid.BackendFactory\nimport org.junit.After\nimport org.junit.Before\nimport org.junit.Test\nimport org.junit.runner.RunWith\nimport kotlin.test.assertEquals\nimport kotlin.test.assertFalse\nimport kotlin.test.assertNotEquals\nimport kotlin.test.assertNotNull\nimport kotlin.test.assertNull\nimport kotlin.test.assertTrue\n\n/** A background sync follows a server-decided one-way sync. */\n@RunWith(AndroidJUnit4::class)\nclass SyncWorkerFullSyncTest : RobolectricTest() {\n    private var required = SyncCollectionResponse.ChangesRequired.NO_CHANGES\n    private var syncError: Exception? = null\n    private var fullSyncRequest: FullUploadOrDownloadRequest? = null\n\n    /** Whether the collection was closed while the full sync ran. */\n    private var closedDuringTransfer = false\n\n    override fun getCollectionStorageMode() = CollectionStorageMode.ON_DISK\n\n    @Before\n    fun prepare() {\n        BackupManagerTestUtilities.setupSpaceForBackup(targetContext)\n        Prefs.lastSyncTime = 0\n        runBlocking { CollectionManager.discardBackend() }\n        BackendFactory.setOverride {\n            object : Backend() {\n                override fun syncCollection(\n                    auth: anki.sync.SyncAuth,\n                    syncMedia: Boolean,\n                ): SyncCollectionResponse {\n                    syncError?.let { throw it }\n                    return syncCollectionResponse { this.required = this@SyncWorkerFullSyncTest.required }\n                }\n\n                override fun fullUploadOrDownload(input: FullUploadOrDownloadRequest) {\n                    closedDuringTransfer = CollectionManager.isOpenUnsafe().not()\n                    fullSyncRequest = input\n                }\n            }\n        }\n    }\n\n    @After\n    fun reset() {\n        BackupManagerTestUtilities.reset()\n        BackendFactory.setOverride(null)\n    }\n\n    private val mediaWork\n        get() = WorkManager.getInstance(targetContext).getWorkInfosForUniqueWork(UniqueWorkNames.SYNC_MEDIA).get()\n\n    private suspend fun runWorker(syncMedia: Boolean = true): Result {\n        val input = SyncWorker.getInputData(SyncAuth(syncAuth { hkey = \"test\" }), syncMedia)\n        return TestListenableWorkerBuilder<SyncWorker>(targetContext, input).build().doWork()\n    }\n\n    @Test\n    fun `full download is performed in the background`() =\n        runTest {\n            required = SyncCollectionResponse.ChangesRequired.FULL_DOWNLOAD\n\n            assertEquals(Result.success(), runWorker())\n\n            val request = assertNotNull(fullSyncRequest)\n            assertFalse(request.upload)\n            assertTrue(closedDuringTransfer, \"the collection is closed for the transfer\")\n            assertTrue(CollectionManager.isOpenUnsafe(), \"the collection is reopened after the transfer\")\n            assertEquals(1, mediaWork.size, \"media is synced after the transfer\")\n        }\n\n    @Test\n    fun `full upload is performed in the background`() =\n        runTest {\n            required = SyncCollectionResponse.ChangesRequired.FULL_UPLOAD\n\n            assertEquals(Result.success(), runWorker(syncMedia = false))\n\n            assertTrue(assertNotNull(fullSyncRequest).upload)\n            assertTrue(CollectionManager.isOpenUnsafe())\n            assertTrue(mediaWork.isEmpty())\n        }\n\n    @Test\n    fun `a direction the user must choose is skipped`() =\n        runTest {\n            required = SyncCollectionResponse.ChangesRequired.FULL_SYNC\n\n            runWorker()\n\n            assertNull(fullSyncRequest)\n            assertTrue(mediaWork.isEmpty())\n        }\n\n    @Test\n    fun `last sync time is updated on success`() =\n        runTest {\n            runWorker(syncMedia = false)\n            assertNotEquals(0L, Prefs.lastSyncTime)\n        }\n\n    @Test\n    fun `last sync time is updated on failure`() =\n        runTest {\n            syncError = IllegalStateException(\"sync failed\")\n            assertEquals(Result.failure(), runWorker())\n            assertNotEquals(0L, Prefs.lastSyncTime)\n        }\n}\n", "structuredPatch": [], "originalFile": null, "userModified": false}
```


## Step 21 · agent · 13:47:01 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -n "fun isOpenUnsafe\|fun discardBackend" anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt; python3 - <<'EOF'
p='AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt'
s=open(p).read()
s=s.replace('''        val input = SyncWorker.getInputData(SyncAuth(syncAuth { hkey = "test" }), syncMedia)''','''        val input =
            Data
                .Builder()
                .putAll(SyncAuth(syncAuth { hkey = "test" }).toWorkData())
                .putBoolean("syncMedia", syncMedia)
                .build()''')
s=s.replace("import androidx.work.ListenableWorker.Result\n","import androidx.work.Data\nimport androidx.work.ListenableWorker.Result\n")
open(p,'w').write(s)
EOF
```

**Result**

```
299:    suspend fun discardBackend() {
306:    private fun discardBackendInner() {
514:    fun isOpenUnsafe(): Boolean =

[stdout]
299:    suspend fun discardBackend() {
306:    private fun discardBackendInner() {
514:    fun isOpenUnsafe(): Boolean =
[metadata] {"noOutputExpected": false, "bashEditDiff": {"files": [{"filePath": "/home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt", "hunks": [{"oldStart": 3, "oldLines": 6, "newStart": 3, "newLines": 7, "lines": [" package com.ichi2.anki.worker", " ", " import androidx.test.ext.junit.runners.AndroidJUnit4", "+import androidx.work.Data", " import androidx.work.ListenableWorker.Result", " import androidx.work.WorkManager", " import androidx.work.testing.TestListenableWorkerBuilder"]}, {"oldStart": 74, "oldLines": 7, "newStart": 75, "newLines": 12, "lines": ["         get() = WorkManager.getInstance(targetContext).getWorkInfosForUniqueWork(UniqueWorkNames.SYNC_MEDIA).get()", " ", "     private suspend fun runWorker(syncMedia: Boolean = true): Result {", "-        val input = SyncWorker.getInputData(SyncAuth(syncAuth { hkey = \"test\" }), syncMedia)", "+        val input =", "+            Data", "+                .Builder()", "+                .putAll(SyncAuth(syncAuth { hkey = \"test\" }).toWorkData())", "+                .putBoolean(\"syncMedia\", syncMedia)", "+                .build()", "         return TestListenableWorkerBuilder<SyncWorker>(targetContext, input).build().doWork()", "     }", " "]}]}], "moreFiles": 0, "changedFiles": ["/home/Anki-Android/AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt"], "screened": false}}
```


## Step 22 · agent · 13:47:05 UTC

Running the new tests against the unfixed code to confirm they fail:

**Tool call: Bash**
```bash
cd /home/Anki-Android; timeout 1500 ./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.SyncIntentTest' --tests 'com.ichi2.anki.worker.SyncWorkerFullSyncTest' --offline -q 2>&1 | grep -v "^w:" | tail -50
```
```json
{
 "timeout": 1600000
}
```

**Result**

```
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

13 tests completed, 7 failed

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':AnkiDroid:testPlayDebugUnitTest'.
> There were failing tests. See the report at: file:///home/Anki-Android/AnkiDroid/build/reports/tests/testPlayDebugUnitTest/index.html

* Try:
> Run with --scan to get full insights from a Build Scan (powered by Develocity).

BUILD FAILED in 2m 46s

[stdout]
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

13 tests completed, 7 failed

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':AnkiDroid:testPlayDebugUnitTest'.
> There were failing tests. See the report at: file:///home/Anki-Android/AnkiDroid/build/reports/tests/testPlayDebugUnitTest/index.html

* Try:
> Run with --scan to get full insights from a Build Scan (powered by Develocity).

BUILD FAILED in 2m 46s
[metadata] {"noOutputExpected": false, "hiddenRunFailure": "tests"}
```


## Step 23 · agent · 13:49:56 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/build/test-results/testPlayDebugUnitTest; for f in TEST-com.ichi2.anki.SyncIntentTest.xml TEST-com.ichi2.anki.worker.SyncWorkerFullSyncTest.xml; do python3 -c "
import sys,xml.etree.ElementTree as E
for t in E.parse('$f').getroot().iter('testcase'):
  f=t.find('failure'); print(('FAIL ' if f is not None else 'ok   ')+t.get('name'), (f.get('message') or '')[:200] if f is not None else '')
"; done
```

**Result**

```
ok   sync intent is dropped when logged out 
FAIL sync intent does not open the deck picker while a sync is queued org.opentest4j.AssertionFailedError: actual value is not null ==> expected: <null> but was: <Intent { act=com.ichi2.anki.DO_SYNC flg=0x4000000 xflg=0x4 cmp=com.ichi2.anki.debug/com.ichi2.anki.DeckPick
ok   sync intent is dropped when rate limited 
FAIL sync intent is dropped on a blocked metered network java.lang.NullPointerException
FAIL sync intent does not open the deck picker while a foreground sync holds the collection org.opentest4j.AssertionFailedError: actual value is not null ==> expected: <null> but was: <Intent { act=com.ichi2.anki.DO_SYNC flg=0x4000000 xflg=0x4 cmp=com.ichi2.anki.debug/com.ichi2.anki.DeckPick
ok   sync intent opens the deck picker otherwise 
FAIL sync intent runs a background sync org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	org.opentest4j.AssertionFailedError: expected: <1> but was: <0>
	java.lang.IllegalStateException: unhandled exception
ok   sync intent is dropped when offline 
FAIL full download is performed in the background org.opentest4j.AssertionFailedError: actual value is null ==> expected: not <null>
FAIL full upload is performed in the background org.opentest4j.AssertionFailedError: actual value is null ==> expected: not <null>
ok   a direction the user must choose is skipped 
ok   last sync time is updated on success 
FAIL last sync time is updated on failure org.opentest4j.AssertionFailedError: expected: not equal but was: <0>

[stdout]
ok   sync intent is dropped when logged out 
FAIL sync intent does not open the deck picker while a sync is queued org.opentest4j.AssertionFailedError: actual value is not null ==> expected: <null> but was: <Intent { act=com.ichi2.anki.DO_SYNC flg=0x4000000 xflg=0x4 cmp=com.ichi2.anki.debug/com.ichi2.anki.DeckPick
ok   sync intent is dropped when rate limited 
FAIL sync intent is dropped on a blocked metered network java.lang.NullPointerException
FAIL sync intent does not open the deck picker while a foreground sync holds the collection org.opentest4j.AssertionFailedError: actual value is not null ==> expected: <null> but was: <Intent { act=com.ichi2.anki.DO_SYNC flg=0x4000000 xflg=0x4 cmp=com.ichi2.anki.debug/com.ichi2.anki.DeckPick
ok   sync intent opens the deck picker otherwise 
FAIL sync intent runs a background sync org.opentest4j.MultipleFailuresError: Multiple Failures (2 failures)
	org.opentest4j.AssertionFailedError: expected: <1> but was: <0>
	java.lang.IllegalStateException: unhandled exception
ok   sync intent is dropped when offline 
FAIL full download is performed in the background org.opentest4j.AssertionFailedError: actual value is null ==> expected: not <null>
FAIL full upload is performed in the background org.opentest4j.AssertionFailedError: actual value is null ==> expected: not <null>
ok   a direction the user must choose is skipped 
ok   last sync time is updated on success 
FAIL last sync time is updated on failure org.opentest4j.AssertionFailedError: expected: not equal but was: <0>
[metadata] {"noOutputExpected": false}
```


## Step 24 · agent · 13:49:57 UTC

7 of the 13 new tests fail on the unfixed code, as expected. Now I'll implement the fix, starting with `SyncWorker`:

**Tool call: Bash**
```bash
cd /home/Anki-Android && python3 - <<'EOF'
p='AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt'
s=open(p).read()
old_try='''        try {
            syncCollection(auth, shouldSyncMedia)
        } catch (cancellationException: CancellationException) {'''
new_try='''        try {
            syncCollection(auth, shouldSyncMedia)
        } catch (cancellationException: CancellationException) {'''
# lastSyncTime: wrap in try/finally
old='''    private suspend fun doWorkHoldingLock(): Result {
        trySetForeground(getForegroundInfo())

        val auth = inputData.toSyncAuth() ?: return Result.failure()
        val shouldSyncMedia = inputData.getBoolean(SYNC_MEDIA_KEY, false)

'''
new='''    private suspend fun doWorkHoldingLock(): Result {
        trySetForeground(getForegroundInfo())

        val auth = inputData.toSyncAuth() ?: return Result.failure()
        val shouldSyncMedia = inputData.getBoolean(SYNC_MEDIA_KEY, false)

        try {
            return syncAndNotify(auth, shouldSyncMedia)
        } finally {
            // Whatever the outcome, so a failing sync is not retried in a loop (#19776)
            setLastSyncTimeToNow()
        }
    }

    private suspend fun syncAndNotify(
        auth: SyncAuth,
        shouldSyncMedia: Boolean,
    ): Result {
'''
assert old in s; s=s.replace(old,new)
old='''        Timber.d("SyncWorker: success")
        setLastSyncTimeToNow()
        return Result.success()'''
new='''        Timber.d("SyncWorker: success")
        return Result.success()'''
assert old in s; s=s.replace(old,new)
old='''        Timber.i("Sync required: %s", response.required)
        when (response.required) {
            // a successful sync returns this value
            SyncCollectionResponse.ChangesRequired.NO_CHANGES -> {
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
            }'''
new='''        Timber.i("Sync required: %s", response.required)
        val syncAuth =
            if (response.hasNewEndpoint() && response.newEndpoint.isNotEmpty()) {
                Prefs.currentSyncUri = response.newEndpoint
                auth.withEndpoint(response.newEndpoint)
            } else {
                auth
            }
        when (response.required) {
            // a successful sync returns this value
            SyncCollectionResponse.ChangesRequired.NO_CHANGES -> {
                withCol { _loadScheduler() } // scheduler version may have changed
                if (syncMedia) syncMedia(syncAuth)
            }
            SyncCollectionResponse.ChangesRequired.FULL_DOWNLOAD -> {
                fullSync(syncAuth, upload = false)
                if (syncMedia) syncMedia(syncAuth)
            }
            SyncCollectionResponse.ChangesRequired.FULL_UPLOAD -> {
                fullSync(syncAuth, upload = true)
                if (syncMedia) syncMedia(syncAuth)
            }
            SyncCollectionResponse.ChangesRequired.FULL_SYNC -> {
                Timber.d("One-way sync direction must be chosen by the user: Skipping background sync")
            }'''
assert old in s; s=s.replace(old,new)
old='''    private suspend fun syncMedia(auth: SyncAuth) {'''
new='''    /**
     * Performs a one-way sync which the server decided on. The collection is closed for the
     * transfer and reopened afterwards. A full download is preceded by a backup.
     *
     * Media is not synced here: it is synced by [SyncMediaWorker] after the transfer.
     */
    private suspend fun fullSync(
        auth: SyncAuth,
        upload: Boolean,
    ) {
        Timber.i("SyncWorker: full %s", if (upload) "upload" else "download")
        withCol {
            try {
                if (!upload) {
                    val created =
                        createBackup(
                            BackupManager.getBackupDirectoryFromCollection(colDb),
                            force = true,
                            waitForCompletion = true,
                        )
                    if (!created) {
                        Timber.i("SyncWorker: Backup skipped before full download: collection unchanged")
                    }
                }
                close(downgrade = false, forFullSync = true)
                fullUploadOrDownload(auth, upload = upload, mediaSync = MediaSync.Skip)
            } finally {
                reopen(afterFullSync = true)
            }
        }
    }

    private suspend fun syncMedia(auth: SyncAuth) {'''
assert old in s; s=s.replace(old,new)
s=s.replace('''import com.ichi2.anki.CollectionManager
''','''import com.ichi2.anki.BackupManager
import com.ichi2.anki.CollectionManager
''',1)
s=s.replace('''import com.ichi2.anki.sync.MeteredSyncPolicy
''','''import com.ichi2.anki.sync.MediaSync
import com.ichi2.anki.sync.MeteredSyncPolicy
''',1)
s=s.replace('''import com.ichi2.anki.sync.SyncAuth
''','''import com.ichi2.anki.sync.SyncAuth
import com.ichi2.anki.sync.fullUploadOrDownload
''',1)
s=s.replace(''' * Note that one-way syncs will be ignored, since they require user input.''',''' * One-way syncs decided by the server are performed. A conflict, where the user must choose
 * the direction, is ignored since it requires user input.''')
open(p,'w').write(s)
EOF
grep -rn "fun .*fullUploadOrDownload\|class MediaSync\|object MediaSync" --include=*.kt anki-common/src/main libanki/src/main | head
```

**Result**

```
anki-common/src/main/kotlin/com/ichi2/anki/sync/FullSync.kt:29:fun Collection.fullUploadOrDownload(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:1383:    fun fullUploadOrDownload(
libanki/src/main/java/com/ichi2/anki/libanki/Sync.kt:9:fun Collection.fullUploadOrDownload(

[stdout]
anki-common/src/main/kotlin/com/ichi2/anki/sync/FullSync.kt:29:fun Collection.fullUploadOrDownload(
libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt:1383:    fun fullUploadOrDownload(
libanki/src/main/java/com/ichi2/anki/libanki/Sync.kt:9:fun Collection.fullUploadOrDownload(
[metadata] {"noOutputExpected": false, "bashEditDiff": {"files": [{"filePath": "/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt", "hunks": [{"oldStart": 19, "oldLines": 6, "newStart": 19, "newLines": 7, "lines": [" import androidx.work.WorkerParameters", " import anki.collection.Progress", " import anki.sync.SyncCollectionResponse", "+import com.ichi2.anki.BackupManager", " import com.ichi2.anki.CollectionManager", " import com.ichi2.anki.CollectionManager.TR", " import com.ichi2.anki.CollectionManager.withCol"]}, {"oldStart": 30, "oldLines": 8, "newStart": 31, "newLines": 10, "lines": [" import com.ichi2.anki.notifications.NotificationId", " import com.ichi2.anki.setLastSyncTimeToNow", " import com.ichi2.anki.settings.Prefs", "+import com.ichi2.anki.sync.MediaSync", " import com.ichi2.anki.sync.MeteredSyncPolicy", " import com.ichi2.anki.sync.SyncAuth", "+import com.ichi2.anki.sync.fullUploadOrDownload", " import com.ichi2.anki.sync.syncCollection", " import com.ichi2.anki.utils.ext.trySetForeground", " import kotlinx.coroutines.Dispatchers"]}, {"oldStart": 56, "oldLines": 7, "newStart": 59, "newLines": 8, "lines": ["  *", "  * Media is synced by enqueueing a [SyncMediaWorker] work, which doesn't block the collection.", "  *", "- * Note that one-way syncs will be ignored, since they require user input.", "+ * One-way syncs decided by the server are performed. A conflict, where the user must choose", "+ * the direction, is ignored since it requires user input.", "  *", "  * That is useful when the user isn't interacting with", "  * the app, like when doing an automatic sync after leaving the app."]}, {"oldStart": 85, "oldLines": 6, "newStart": 89, "newLines": 18, "lines": ["         val shouldSyncMedia = inputData.getBoolean(SYNC_MEDIA_KEY, false)", " ", "         try {", "+            return syncAndNotify(auth, shouldSyncMedia)", "+        } finally {", "+            // Whatever the outcome, so a failing sync is not retried in a loop (#19776)", "+            setLastSyncTimeToNow()", "+        }", "+    }", "+", "+    private suspend fun syncAndNotify(", "+        auth: SyncAuth,", "+        shouldSyncMedia: Boolean,", "+    ): Result {", "+        try {", "             syncCollection(auth, shouldSyncMedia)", "         } catch (cancellationException: CancellationException) {", "             Timber.w(cancellationException, \"SyncWorker cancelled (user tapped Cancel or WorkManager cancelled)\")"]}, {"oldStart": 107, "oldLines": 7, "newStart": 123, "newLines": 6, "lines": ["         notificationManager?.cancel(NotificationId.SYNC)", " ", "         Timber.d(\"SyncWorker: success\")", "-        setLastSyncTimeToNow()", "         return Result.success()", "     }", " "]}, {"oldStart": 143, "oldLines": 26, "newStart": 158, "newLines": 30, "lines": ["                 }", "             }", "         Timber.i(\"Sync required: %s\", response.required)", "+        val syncAuth =", "+            if (response.hasNewEndpoint() && response.newEndpoint.isNotEmpty()) {", "+                Prefs.currentSyncUri = response.newEndpoint", "+                auth.withEndpoint(response.newEndpoint)", "+            } else {", "+                auth", "+            }", "         when (response.required) {", "             // a successful sync returns this value", "             SyncCollectionResponse.ChangesRequired.NO_CHANGES -> {", "                 withCol { _loadScheduler() } // scheduler version may have changed", "-                if (!syncMedia) return", "-                val syncAuth =", "-                    if (response.hasNewEndpoint() && response.newEndpoint.isNotEmpty()) {", "-                        Prefs.currentSyncUri = response.newEndpoint", "-                        auth.withEndpoint(response.newEndpoint)", "-                    } else {", "-                        auth", "-                    }", "-                syncMedia(sy

[... 1728 characters omitted here; the full text is in trajectory.json ...]

"upload\" else \"download\")", "+        withCol {", "+            try {", "+                if (!upload) {", "+                    val created =", "+                        createBackup(", "+                            BackupManager.getBackupDirectoryFromCollection(colDb),", "+                            force = true,", "+                            waitForCompletion = true,", "+                        )", "+                    if (!created) {", "+                        Timber.i(\"SyncWorker: Backup skipped before full download: collection unchanged\")", "+                    }", "+                }", "+                close(downgrade = false, forFullSync = true)", "+                fullUploadOrDownload(auth, upload = upload, mediaSync = MediaSync.Skip)", "+            } finally {", "+                reopen(afterFullSync = true)", "+            }", "+        }", "+    }", "+", "     private suspend fun syncMedia(auth: SyncAuth) {", "         Timber.i(\"Enqueuing SyncMediaWorker\")", "         SyncMediaWorker.start(applicationContext, auth)"]}]}], "moreFiles": 0, "changedFiles": ["/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt"], "screened": false}}
```


## Step 25 · agent · 13:50:15 UTC

Now `IntentHandler` and `DoSync`:

**Tool call: Bash**
```bash
python3 - <<'EOF'
p='AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt'
s=open(p).read()
old='''        if (requiresCollectionAccess(launchType)) {'''
new='''        // A sync intent must not cancel a queued sync: it would be dropped while that sync is queued
        if (requiresCollectionAccess(launchType) && launchType != LaunchType.SYNC) {'''
assert old in s; s=s.replace(old,new)
old='''        Timber.i("Handling Sync Intent")
        sendDoSyncMsg()
        reloadIntent.action = action
        reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
        startActivity(reloadIntent)
        finish()
    }'''
new='''        Timber.i("Handling Sync Intent")
        // cancelled if the activity is destroyed
        lifecycleScope.launch {
            val queued =
                WorkManager
                    .getInstance(this@IntentHandler)
                    .getWorkInfosForUniqueWorkFlow(UniqueWorkNames.SYNC)
                    .first()
                    .any { !it.state.isFinished }
            // read after the query: a foreground sync may have started meanwhile
            val lease = CollectionManager.collectionLease
            when {
                queued -> Timber.i("Sync intent dropped: a sync is queued")
                lease?.operation in SYNC_OPERATIONS -> Timber.i("Sync intent dropped: %s", lease)
                isFinishing -> Timber.i("Sync intent dropped: IntentHandler is finishing")
                else -> {
                    sendDoSyncMsg()
                    reloadIntent.action = action
                    reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
                    startActivity(reloadIntent)
                }
            }
            finish()
        }
    }'''
assert old in s; s=s.replace(old,new)

old='''            override fun handleAsyncMessage(activity: AnkiActivity) {
                // we may be called via any AnkiActivity but sync is a DeckPicker thing
                val deckPicker = activity.requireDeckPickerOrShowError() ?: return
                val res = deckPicker.resources
                val hkey = Prefs.hkey
                val millisecondsSinceLastSync = millisecondsSinceLastSync()
                val limited = millisecondsSinceLastSync < INTENT_SYNC_MIN_INTERVAL
                if (!limited && !hkey.isNullOrEmpty() && NetworkUtils.isOnline) {
                    deckPicker.sync()
                } else {
                    val err = res.getString(CommonString.sync_error)
                    if (limited) {
                        val remainingTimeInSeconds =
                            max((INTENT_SYNC_MIN_INTERVAL - millisecondsSinceLastSync) / 1000, 1)
                        // getQuantityString needs an int
                        val remaining = min(Int.MAX_VALUE.toLong(), remainingTimeInSeconds).toInt()
                        val message =
                            res.getQuantityString(
                                CommonPlurals.sync_automatic_sync_needs_more_time,
                                remaining,
                                remaining,
                            )
                        deckPicker.showSimpleNotification(err, message, NotificationChannel.SYNC)
                    } else {
                        deckPicker.showSimpleNotification(
                            err,
                            res.getString(CommonString.youre_offline),
                            NotificationChannel.SYNC,
                        )
                    }
                }
                deckPicker.finish()
            }'''
new='''            /**
             * Runs the sync in the background through [SyncWorker], so media is synced
             * even if the app is closed straight afterwards.
             *
             * The intent is dropped without a prompt if it can't run now.
             */
            override fun handleAsyncMessage(activity: AnkiActivity) {
                startBackgroundSync(activity)
                // the DeckPicker was only opened to handle this message
                if (activity is DeckPicker) activity.finish()
            }

            private fun startBackgroundSync(activity: AnkiActivity) {
                when {
                    MeteredSyncPolicy.shouldBlock() -> Timber.i("Sync intent dropped: blocked by metered connection")
                    millisecondsSinceLastSync() < INTENT_SYNC_MIN_INTERVAL -> Timber.i("Sync intent dropped: rate limited")
                    !NetworkUtils.isOnline -> Timber.i("Sync intent dropped: offline")
                    !isLoggedIn() -> Timber.i("Sync intent dropped: not logged in")
                    else -> {
                        val auth = syncAuth() ?: return
                        Timber.i("Sync intent: starting background sync")
                        SyncWorker.start(activity, auth, shouldFetchMedia())
                    }
                }
            }'''
assert old in s; s=s.replace(old,new)
old='''        fun requiresCollectionAccess('''
new='''        /** Operations holding the collection lease during which a sync intent is dropped. */
        private val SYNC_OPERATIONS =
            setOf(
                CollectionOperation.SYNC,
                CollectionOperation.FULL_UPLOAD,
                CollectionOperation.FULL_DOWNLOAD,
            )

        fun requiresCollectionAccess('''
assert old in s; s=s.replace(old,new)
s=s.replace('''import androidx.core.content.FileProvider
''','''import androidx.core.content.FileProvider
import androidx.lifecycle.lifecycleScope
''')
s=s.replace('''import com.ichi2.anki.settings.Prefs
''','''import com.ichi2.anki.settings.Prefs
import com.ichi2.anki.sync.MeteredSyncPolicy
''')
s=s.replace('''import com.ichi2.anki.worker.SyncWorker
''','''import com.ichi2.anki.worker.SyncWorker
import com.ichi2.anki.worker.UniqueWorkNames
''')
s=s.replace('''import kotlinx.coroutines.Dispatchers
''','''import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.flow.first
''')
for imp in ['import com.ichi2.anki.dialogs.requireDeckPickerOrShowError\n','import kotlin.math.max\n','import kotlin.math.min\n']:
    s=s.replace(imp,'')
open(p,'w').write(s)
EOF
grep -n "Prefs\.\|CommonPlurals\|NotificationChannel" AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
```

**Result**

```
192:            if (Prefs.isNewStudyScreenEnabled) {

[stdout]
192:            if (Prefs.isNewStudyScreenEnabled) {
[metadata] {"noOutputExpected": false, "bashEditDiff": {"files": [{"filePath": "/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt", "hunks": [{"oldStart": 12, "oldLines": 6, "newStart": 12, "newLines": 7, "lines": [" import androidx.annotation.VisibleForTesting", " import androidx.core.app.TaskStackBuilder", " import androidx.core.content.FileProvider", "+import androidx.lifecycle.lifecycleScope", " import androidx.work.WorkManager", " import com.ichi2.anki.common.analytics.reportPotentiallyDeadCode", " import com.ichi2.anki.common.annotations.NeedsTest"]}, {"oldStart": 28, "oldLines": 14, "newStart": 29, "newLines": 15, "lines": [" import com.ichi2.anki.common.utils.ext.getParcelableExtraCompat", " import com.ichi2.anki.dialogs.DialogHandler.Companion.storeMessage", " import com.ichi2.anki.dialogs.DialogHandlerMessage", "-import com.ichi2.anki.dialogs.requireDeckPickerOrShowError", " import com.ichi2.anki.exception.SystemStorageException", " import com.ichi2.anki.libanki.DeckId", " import com.ichi2.anki.settings.Prefs", "+import com.ichi2.anki.sync.MeteredSyncPolicy", " import com.ichi2.anki.shareddeck.SharedDecksDownloadFragment", " import com.ichi2.anki.ui.windows.reviewer.ReviewerFragment", " import com.ichi2.anki.utils.MimeTypeUtils", " import com.ichi2.anki.worker.SyncWorker", "+import com.ichi2.anki.worker.UniqueWorkNames", " import com.ichi2.utils.FileUtil", " import com.ichi2.utils.ImportResult", " import com.ichi2.utils.ImportUtils.handleFileImport"]}, {"oldStart": 46, "oldLines": 11, "newStart": 48, "newLines": 10, "lines": [" import com.ichi2.utils.TruncatedString", " import com.ichi2.utils.copyToClipboard", " import kotlinx.coroutines.Dispatchers", "+import kotlinx.coroutines.flow.first", " import kotlinx.coroutines.launch", " import timber.log.Timber", " import java.io.File", "-import kotlin.math.max", "-import kotlin.math.min", " ", " /**", "  * Class which handles how the application responds to different intents, forcing it to always be single task,"]}, {"oldStart": 76, "oldLines": 7, "newStart": 77, "newLines": 8, "lines": ["         val runIfStoragePermissions = { runnable: () -> Unit -> performActionIfStorageAccessible(reloadIntent, action) { runnable() } }", "         val launchType = getLaunchType(intent)", "         // TODO block the UI with some kind of ProgressDialog instead of cancelling the sync work", "-        if (requiresCollectionAccess(launchType)) {", "+        // A sync intent must not cancel a queued sync: it would be dropped while that sync is queued", "+        if (requiresCollectionAccess(launchType) && launchType != LaunchType.SYNC) {", "             if (WorkManager.isInitialized()) {", "                 SyncWorker.cancel(this)", "             } else {"]}, {"oldStart": 210, "oldLines": 11, "newStart": 212, "newLines": 29, "lines": ["         action: String?,", "     ) {", "         Timber.i(\"Handling Sync Intent\")", "-        sendDoSyncMsg()", "-        reloadIntent.action = action", "-        reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)", "-        startActivity(reloadIntent)", "-        finish()", "+        // cancelled if the activity is destroyed", "+        lifecycleScope.launch {", "+            val queued =", "+                WorkManager", "+                    .getInstance(this@IntentHandler)", "+                    .getWorkInfosForUniqueWorkFlow(UniqueWorkNames.SYNC)", "+                    .first()", "+                    .any { !it.state.isFinished }", "+            // read after the query: a foreground sync may have started meanwhile", "+            val lease = CollectionManager.collectionLease", "+            when {", "+                queued -> Timber.i(\"Sync intent dropped: a sync is queued\")", "+                lease?.operation in SYNC_OPERATIONS -> Timber.i(\"Sync intent dropped: %s\", lease)", "+                isFinishing -> Timber.i(\"Sync intent dropped: IntentHandler is finishing\")", "+                else -> {", "+                    sendDoSyncMsg()", "+                    reloadIntent.action = action", "+                    reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)", "+                    startActivity(reloadIntent)", "+                }", "+            }", "+            finish()", "+        }", "     }", " ", "     private fun handleFileImport("]}, {"oldStart": 433, "oldLines": 6, "newStar

[... 3051 characters omitted here; the full text is in trajectory.json ...]

             if (activity is DeckPicker) activity.finish()", "+            }", "+", "+            private fun startBackgroundSync(activity: AnkiActivity) {", "+                when {", "+                    MeteredSyncPolicy.shouldBlock() -> Timber.i(\"Sync intent dropped: blocked by metered connection\")", "+                    millisecondsSinceLastSync() < INTENT_SYNC_MIN_INTERVAL -> Timber.i(\"Sync intent dropped: rate limited\")", "+                    !NetworkUtils.isOnline -> Timber.i(\"Sync intent dropped: offline\")", "+                    !isLoggedIn() -> Timber.i(\"Sync intent dropped: not logged in\")", "+                    else -> {", "+                        val auth = syncAuth() ?: return", "+                        Timber.i(\"Sync intent: starting background sync\")", "+                        SyncWorker.start(activity, auth, shouldFetchMedia())", "                     }", "                 }", "-                deckPicker.finish()", "             }", " ", "             override fun toMessage(): Message = emptyMessage(this.what)"]}]}], "moreFiles": 0, "changedFiles": ["/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt"], "screened": false}}
```


## Step 26 · agent · 13:50:32 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "requireDeckPickerOrShowError" --include=*.kt AnkiDroid/src | grep -v "fun Anki"; timeout 1500 ./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.SyncIntentTest' --tests 'com.ichi2.anki.worker.*' --tests 'com.ichi2.anki.IntentHandler*' --offline -q 2>&1 | grep -v "^w:" | tail -30
```
```json
{
 "timeout": 1600000
}
```

**Result**

```
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/SyncErrorDialog.kt:377:                .requireDeckPickerOrShowError()
e: file:///home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:216:9 Candidate 'val LifecycleOwner.lifecycleScope: LifecycleCoroutineScope' is inapplicable because of a receiver type mismatch.
e: file:///home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:221:17 No value passed for parameter 'databaseBuilder'.

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':AnkiDroid:compilePlayDebugKotlin' (registered by plugin 'com.android.internal.application').
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
   > Kotlin compiler: UNRESOLVED_REFERENCE_WRONG_RECEIVER
       Kotlin compiler error
         Candidate 'val LifecycleOwner.lifecycleScope: LifecycleCoroutineScope' is inapplicable because of a receiver type mismatch.
         Location: /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:216

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 10s

[stdout]
AnkiDroid/src/main/java/com/ichi2/anki/dialogs/SyncErrorDialog.kt:377:                .requireDeckPickerOrShowError()
e: file:///home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:216:9 Candidate 'val LifecycleOwner.lifecycleScope: LifecycleCoroutineScope' is inapplicable because of a receiver type mismatch.
e: file:///home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:221:17 No value passed for parameter 'databaseBuilder'.

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':AnkiDroid:compilePlayDebugKotlin' (registered by plugin 'com.android.internal.application').
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
   > Kotlin compiler: UNRESOLVED_REFERENCE_WRONG_RECEIVER
       Kotlin compiler error
         Candidate 'val LifecycleOwner.lifecycleScope: LifecycleCoroutineScope' is inapplicable because of a receiver type mismatch.
         Location: /home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt:216

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 10s
[metadata] {"noOutputExpected": false, "hiddenRunFailure": "other"}
```


## Step 27 · agent · 13:50:46 UTC

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -rn "class AbstractIntentHandler" -A3 AnkiDroid/src/main; grep -n "fun reopen" -A8 libanki/src/main/java/com/ichi2/anki/libanki/Collection.kt; grep -rn "reopen(" --include=*.kt AnkiDroid/src/main anki-common/src/main | head
```

**Result**

```
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt:16:abstract class AbstractIntentHandler : Activity() {
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt-17-    /** Stop intent dispatch when Android's backup mode has skipped application and provider initialization. */
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt-18-    protected fun showedActivityFailedScreen(savedInstanceState: Bundle?) =
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt-19-        showedActivityFailedScreen(
319:    fun reopen(
320-        afterFullSync: Boolean = false,
321-        databaseBuilder: (Backend) -> DB,
322-    ): Boolean {
323-        val reopenArgs =
324-            when (collectionFiles) {
325-                is InMemory, is CollectionFiles.InMemoryWithMedia -> OpenDbArgs.InMemory
326-                is FolderBasedCollection -> {
327-                    OpenDbArgs.Path(collectionFiles.colDb)
AnkiDroid/src/main/java/com/ichi2/anki/BackendExporting.kt:125:    reopen()
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:295:                reopen(afterFullSync = true)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:334:                reopen(afterFullSync = true)
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:221:                reopen(afterFullSync = true)
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:634:fun Collection.reopen(afterFullSync: Boolean = false) =
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:635:    this.reopen(afterFullSync = afterFullSync) { backend -> createDatabaseUsingRustBackend(backend) }

[stdout]
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt:16:abstract class AbstractIntentHandler : Activity() {
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt-17-    /** Stop intent dispatch when Android's backup mode has skipped application and provider initialization. */
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt-18-    protected fun showedActivityFailedScreen(savedInstanceState: Bundle?) =
AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt-19-        showedActivityFailedScreen(
319:    fun reopen(
320-        afterFullSync: Boolean = false,
321-        databaseBuilder: (Backend) -> DB,
322-    ): Boolean {
323-        val reopenArgs =
324-            when (collectionFiles) {
325-                is InMemory, is CollectionFiles.InMemoryWithMedia -> OpenDbArgs.InMemory
326-                is FolderBasedCollection -> {
327-                    OpenDbArgs.Path(collectionFiles.colDb)
AnkiDroid/src/main/java/com/ichi2/anki/BackendExporting.kt:125:    reopen()
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:295:                reopen(afterFullSync = true)
AnkiDroid/src/main/java/com/ichi2/anki/Sync.kt:334:                reopen(afterFullSync = true)
AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt:221:                reopen(afterFullSync = true)
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:634:fun Collection.reopen(afterFullSync: Boolean = false) =
anki-common/src/main/kotlin/com/ichi2/anki/CollectionManager.kt:635:    this.reopen(afterFullSync = afterFullSync) { backend -> createDatabaseUsingRustBackend(backend) }
[metadata] {"noOutputExpected": false}
```


## Step 28 · agent · 13:50:48 UTC

`IntentHandler` is a plain `Activity`, so it has no `lifecycleScope`. I'll give it its own `MainScope` and cancel it in `onDestroy`.

**Tool call: Bash**
```bash
cd /home/Anki-Android; grep -n "onDestroy" AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt AnkiDroid/src/main/java/com/ichi2/anki/AbstractIntentHandler.kt; python3 - <<'EOF'
p='AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt'
s=open(p).read()
s=s.replace('import androidx.lifecycle.lifecycleScope\n','')
s=s.replace('import kotlinx.coroutines.Dispatchers\n','import kotlinx.coroutines.Dispatchers\nimport kotlinx.coroutines.MainScope\nimport kotlinx.coroutines.cancel\n')
s=s.replace('''        // cancelled if the activity is destroyed
        lifecycleScope.launch {''','''        // cancelled if the activity is destroyed
        scope.launch {''')
old='''class IntentHandler : AbstractIntentHandler() {
'''
new='''class IntentHandler : AbstractIntentHandler() {
    /** Work tied to this activity, cancelled in [onDestroy]. */
    private val scope = MainScope()

    override fun onDestroy() {
        scope.cancel()
        super.onDestroy()
    }

'''
s=s.replace(old,new)
open(p,'w').write(s)
p='AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt'
s=open(p).read()
s=s.replace('import com.ichi2.anki.notifications.NotificationId\n','import com.ichi2.anki.notifications.NotificationId\nimport com.ichi2.anki.reopen\n')
open(p,'w').write(s)
EOF
timeout 1500 ./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.SyncIntentTest' --tests 'com.ichi2.anki.worker.*' --tests 'com.ichi2.anki.IntentHandler*' --offline -q 2>&1 | grep -v "^w:" | tail -30
```
```json
{
 "timeout": 1600000
}
```

**Result**

```
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended

[stdout]
OpenJDK 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
[metadata] {"noOutputExpected": false, "bashEditDiff": {"files": [{"filePath": "/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt", "hunks": [{"oldStart": 12, "oldLines": 7, "newStart": 12, "newLines": 6, "lines": [" import androidx.annotation.VisibleForTesting", " import androidx.core.app.TaskStackBuilder", " import androidx.core.content.FileProvider", "-import androidx.lifecycle.lifecycleScope", " import androidx.work.WorkManager", " import com.ichi2.anki.common.analytics.reportPotentiallyDeadCode", " import com.ichi2.anki.common.annotations.NeedsTest"]}, {"oldStart": 48, "oldLines": 6, "newStart": 47, "newLines": 8, "lines": [" import com.ichi2.utils.TruncatedString", " import com.ichi2.utils.copyToClipboard", " import kotlinx.coroutines.Dispatchers", "+import kotlinx.coroutines.MainScope", "+import kotlinx.coroutines.cancel", " import kotlinx.coroutines.flow.first", " import kotlinx.coroutines.launch", " import timber.log.Timber"]}, {"oldStart": 61, "oldLines": 6, "newStart": 62, "newLines": 14, "lines": ["  * @author Tim", "  */", " class IntentHandler : AbstractIntentHandler() {", "+    /** Work tied to this activity, cancelled in [onDestroy]. */", "+    private val scope = MainScope()", "+", "+    override fun onDestroy() {", "+        scope.cancel()", "+        super.onDestroy()", "+    }", "+", "     override fun onCreate(savedInstanceState: Bundle?) {", "         // Note: This is our entry point from the launcher with intent: android.intent.action.MAIN", "         if (showedActivityFailedScreen(savedInstanceState)) {"]}, {"oldStart": 213, "oldLines": 7, "newStart": 222, "newLines": 7, "lines": ["     ) {", "         Timber.i(\"Handling Sync Intent\")", "         // cancelled if the activity is destroyed", "-        lifecycleScope.launch {", "+        scope.launch {", "             val queued =", "                 WorkManager", "                     .getInstance(this@IntentHandler)"]}]}, {"filePath": "/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt", "hunks": [{"oldStart": 29, "oldLines": 6, "newStart": 29, "newLines": 7, "lines": [" import com.ichi2.anki.cancelSync", " import com.ichi2.anki.common.permissions.canPostNotifications", " import com.ichi2.anki.notifications.NotificationId", "+import com.ichi2.anki.reopen", " import com.ichi2.anki.setLastSyncTimeToNow", " import com.ichi2.anki.settings.Prefs", " import com.ichi2.anki.sync.MediaSync"]}]}], "moreFiles": 0, "changedFiles": ["/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt", "/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt"], "screened": false}}
```


## Step 29 · agent · 13:53:34 UTC

All targeted tests pass. Next I'll run the wider sync and DeckPicker suites, plus ktlint:

**Tool call: Bash**
```bash
cd /home/Anki-Android; timeout 2400 ./gradlew :AnkiDroid:testPlayDebugUnitTest --tests 'com.ichi2.anki.Sync*' --tests 'com.ichi2.anki.DeckPicker*' --tests 'com.ichi2.anki.ForegroundMediaNetworkTest' --tests 'com.ichi2.anki.dialogs.*' --tests 'com.ichi2.anki.multiprofile.*' --tests 'com.ichi2.anki.CollectionLeaseTest' --offline -q 2>&1 | grep -v "^w:" | tail -30; ./gradlew ktlintCheck --offline -q 2>&1 | tail -20
```
```json
{
 "timeout": 2700000
}
```

**Result**

```
> Could not resolve io.github.oshai:kotlin-logging:5.1.0.
        Required by:
            project ':common:android'
         > No cached version of io.github.oshai:kotlin-logging:5.1.0 available for offline mode.
         > No cached version of io.github.oshai:kotlin-logging:5.1.0 available for offline mode.
         > No cached version of io.github.oshai:kotlin-logging:5.1.0 available for offline mode.
      > Could not resolve io.github.detekt.sarif4k:sarif4k:0.5.0.
        Required by:
            project ':common:android'
         > No cached version of io.github.detekt.sarif4k:sarif4k:0.5.0 available for offline mode.
         > No cached version of io.github.detekt.sarif4k:sarif4k:0.5.0 available for offline mode.
         > No cached version of io.github.detekt.sarif4k:sarif4k:0.5.0 available for offline mode.

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 3s

[stdout]
      > Could not resolve io.github.oshai:kotlin-logging:5.1.0.
        Required by:
            project ':common:android'
         > No cached version of io.github.oshai:kotlin-logging:5.1.0 available for offline mode.
         > No cached version of io.github.oshai:kotlin-logging:5.1.0 available for offline mode.
         > No cached version of io.github.oshai:kotlin-logging:5.1.0 available for offline mode.
      > Could not resolve io.github.detekt.sarif4k:sarif4k:0.5.0.
        Required by:
            project ':common:android'
         > No cached version of io.github.detekt.sarif4k:sarif4k:0.5.0 available for offline mode.
         > No cached version of io.github.detekt.sarif4k:sarif4k:0.5.0 available for offline mode.
         > No cached version of io.github.detekt.sarif4k:sarif4k:0.5.0 available for offline mode.

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 3s
[metadata] {"noOutputExpected": false, "hiddenRunFailure": "other"}
```


## Step 30 · agent · 14:02:11 UTC

ktlint can't run offline because dependencies are missing from the cache. I'll check the test results directly:

**Tool call: Bash**
```bash
cd /home/Anki-Android/AnkiDroid/build/test-results/testPlayDebugUnitTest; ls *.xml | wc -l; grep -l "<failure" *.xml; grep -ho 'tests="[0-9]*"' *.xml | awk -F'"' '{s+=$2} END {print s}'
```

**Result**

```
58
679

[stdout]
58
679
[metadata] {"noOutputExpected": false}
```


## Step 31 · agent · 14:02:13 UTC

All 679 tests in those 58 classes pass. Trying ktlint on just the AnkiDroid module:

**Tool call: Bash**
```bash
cd /home/Anki-Android; ./gradlew :AnkiDroid:ktlintCheck --offline -q 2>&1 | tail -5; git status --short; git diff --stat
```

**Result**

```
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 2s
 M AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
 M AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
?? AnkiDroid/src/test/java/com/ichi2/anki/SyncIntentTest.kt
?? AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt
 .../src/main/java/com/ichi2/anki/IntentHandler.kt  | 105 +++++++++++++--------
 .../main/java/com/ichi2/anki/worker/SyncWorker.kt  |  84 +++++++++++++----
 2 files changed, 135 insertions(+), 54 deletions(-)

[stdout]
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

BUILD FAILED in 2s
 M AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
 M AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt
?? AnkiDroid/src/test/java/com/ichi2/anki/SyncIntentTest.kt
?? AnkiDroid/src/test/java/com/ichi2/anki/worker/SyncWorkerFullSyncTest.kt
 .../src/main/java/com/ichi2/anki/IntentHandler.kt  | 105 +++++++++++++--------
 .../main/java/com/ichi2/anki/worker/SyncWorker.kt  |  84 +++++++++++++----
 2 files changed, 135 insertions(+), 54 deletions(-)
[metadata] {"noOutputExpected": false}
```


## Step 32 · agent · 14:02:21 UTC

ktlint can't run offline, so I'll check the diff for leftover imports by hand:

**Tool call: Bash**
```bash
cd /home/Anki-Android; for i in CommonString NetworkUtils Message CheckResult showThemedToast; do echo "$i $(grep -c "$i" AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt)"; done; git diff AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt | head -80
```

**Result**

```
CommonString 3
NetworkUtils 2
Message 9
CheckResult 2
showThemedToast 3
diff --git a/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt b/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
index ca424c2..db97e0a 100644
--- a/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
+++ b/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
@@ -28,14 +28,15 @@ import com.ichi2.anki.common.utils.android.showThemedToast
 import com.ichi2.anki.common.utils.ext.getParcelableExtraCompat
 import com.ichi2.anki.dialogs.DialogHandler.Companion.storeMessage
 import com.ichi2.anki.dialogs.DialogHandlerMessage
-import com.ichi2.anki.dialogs.requireDeckPickerOrShowError
 import com.ichi2.anki.exception.SystemStorageException
 import com.ichi2.anki.libanki.DeckId
 import com.ichi2.anki.settings.Prefs
+import com.ichi2.anki.sync.MeteredSyncPolicy
 import com.ichi2.anki.shareddeck.SharedDecksDownloadFragment
 import com.ichi2.anki.ui.windows.reviewer.ReviewerFragment
 import com.ichi2.anki.utils.MimeTypeUtils
 import com.ichi2.anki.worker.SyncWorker
+import com.ichi2.anki.worker.UniqueWorkNames
 import com.ichi2.utils.FileUtil
 import com.ichi2.utils.ImportResult
 import com.ichi2.utils.ImportUtils.handleFileImport
@@ -46,11 +47,12 @@ import com.ichi2.utils.NetworkUtils
 import com.ichi2.utils.TruncatedString
 import com.ichi2.utils.copyToClipboard
 import kotlinx.coroutines.Dispatchers
+import kotlinx.coroutines.MainScope
+import kotlinx.coroutines.cancel
+import kotlinx.coroutines.flow.first
 import kotlinx.coroutines.launch
 import timber.log.Timber
 import java.io.File
-import kotlin.math.max
-import kotlin.math.min
 
 /**
  * Class which handles how the application responds to different intents, forcing it to always be single task,
@@ -60,6 +62,14 @@ import kotlin.math.min
  * @author Tim
  */
 class IntentHandler : AbstractIntentHandler() {
+    /** Work tied to this activity, cancelled in [onDestroy]. */
+    private val scope = MainScope()
+
+    override fun onDestroy() {
+        scope.cancel()
+        super.onDestroy()
+    }
+
     override fun onCreate(savedInstanceState: Bundle?) {
         // Note: This is our entry point from the launcher with intent: android.intent.action.MAIN
         if (showedActivityFailedScreen(savedInstanceState)) {
@@ -76,7 +86,8 @@ class IntentHandler : AbstractIntentHandler() {
         val runIfStoragePermissions = { runnable: () -> Unit -> performActionIfStorageAccessible(reloadIntent, action) { runnable() } }
         val launchType = getLaunchType(intent)
         // TODO block the UI with some kind of ProgressDialog instead of cancelling the sync work
-        if (requiresCollectionAccess(launchType)) {
+        // A sync intent must not cancel a queued sync: it would be dropped while that sync is queued
+        if (requiresCollectionAccess(launchType) && launchType != LaunchType.SYNC) {
             if (WorkManager.isInitialized()) {
                 SyncWorker.cancel(this)
             } else {
@@ -210,11 +221,29 @@ class IntentHandler : AbstractIntentHandler() {
         action: String?,
     ) {
         Timber.i("Handling Sync Intent")
-        sendDoSyncMsg()
-        reloadIntent.action = action
-        reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
-        startActivity(reloadIntent)
-        finish()
+        // cancelled if the activity is destroyed
+        scope.launch {
+            val queued =
+                WorkManager
+                    .getInstance(this@IntentHandler)
+                    .getWorkInfosForUniqueWorkFlow(UniqueWorkNames.SYNC)
+                    .first()
+                    .any { !it.state.isFinished }
+            // read after the query: a foreground sync may have started meanwhile
+            val lease = CollectionManager.collectionLease

[stdout]
CommonString 3
NetworkUtils 2
Message 9
CheckResult 2
showThemedToast 3
diff --git a/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt b/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
index ca424c2..db97e0a 100644
--- a/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
+++ b/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt
@@ -28,14 +28,15 @@ import com.ichi2.anki.common.utils.android.showThemedToast
 import com.ichi2.anki.common.utils.ext.getParcelableExtraCompat
 import com.ichi2.anki.dialogs.DialogHandler.Companion.storeMessage
 import com.ichi2.anki.dialogs.DialogHandlerMessage
-import com.ichi2.anki.dialogs.requireDeckPickerOrShowError
 import c

[... 1956 characters omitted here; the full text is in trajectory.json ...]

-        if (requiresCollectionAccess(launchType)) {
+        // A sync intent must not cancel a queued sync: it would be dropped while that sync is queued
+        if (requiresCollectionAccess(launchType) && launchType != LaunchType.SYNC) {
             if (WorkManager.isInitialized()) {
                 SyncWorker.cancel(this)
             } else {
@@ -210,11 +221,29 @@ class IntentHandler : AbstractIntentHandler() {
         action: String?,
     ) {
         Timber.i("Handling Sync Intent")
-        sendDoSyncMsg()
-        reloadIntent.action = action
-        reloadIntent.addFlags(Intent.FLAG_ACTIVITY_CLEAR_TOP)
-        startActivity(reloadIntent)
-        finish()
+        // cancelled if the activity is destroyed
+        scope.launch {
+            val queued =
+                WorkManager
+                    .getInstance(this@IntentHandler)
+                    .getWorkInfosForUniqueWorkFlow(UniqueWorkNames.SYNC)
+                    .first()
+                    .any { !it.state.isFinished }
+            // read after the query: a foreground sync may have started meanwhile
+            val lease = CollectionManager.collectionLease
[metadata] {"noOutputExpected": false}
```


## Step 33 · agent · 14:02:23 UTC

Fixing the import order (`sync` sorts after `shareddeck`):

**Tool call: Bash**
```bash
cd /home/Anki-Android; python3 - <<'EOF'
p='AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt'
s=open(p).read()
s=s.replace('import com.ichi2.anki.sync.MeteredSyncPolicy\nimport com.ichi2.anki.shareddeck.SharedDecksDownloadFragment\n','import com.ichi2.anki.shareddeck.SharedDecksDownloadFragment\nimport com.ichi2.anki.sync.MeteredSyncPolicy\n')
open(p,'w').write(s)
EOF
git diff AnkiDroid/src/main/java/com/ichi2/anki/worker/SyncWorker.kt | grep "^[+-]import"
```

**Result**

```
+import com.ichi2.anki.BackupManager
+import com.ichi2.anki.reopen
+import com.ichi2.anki.sync.MediaSync
+import com.ichi2.anki.sync.fullUploadOrDownload

[stdout]
+import com.ichi2.anki.BackupManager
+import com.ichi2.anki.reopen
+import com.ichi2.anki.sync.MediaSync
+import com.ichi2.anki.sync.fullUploadOrDownload
[metadata] {"noOutputExpected": false, "bashEditDiff": {"files": [{"filePath": "/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt", "hunks": [{"oldStart": 31, "oldLines": 8, "newStart": 31, "newLines": 8, "lines": [" import com.ichi2.anki.exception.SystemStorageException", " import com.ichi2.anki.libanki.DeckId", " import com.ichi2.anki.settings.Prefs", "-import com.ichi2.anki.sync.MeteredSyncPolicy", " import com.ichi2.anki.shareddeck.SharedDecksDownloadFragment", "+import com.ichi2.anki.sync.MeteredSyncPolicy", " import com.ichi2.anki.ui.windows.reviewer.ReviewerFragment", " import com.ichi2.anki.utils.MimeTypeUtils", " import com.ichi2.anki.worker.SyncWorker"]}]}], "moreFiles": 0, "changedFiles": ["/home/Anki-Android/AnkiDroid/src/main/java/com/ichi2/anki/IntentHandler.kt"], "screened": false}}
```


## Step 34 · agent · 14:03:07 UTC

I've implemented both issues. The new tests pass, and so do the existing sync, DeckPicker, dialog and worker suites (679 tests in 58 classes). I couldn't run ktlint: it needs dependencies that aren't cached and the build is offline. I sorted imports by hand, but formatting still needs a real ktlint run. Following CLAUDE.md, I wrote the regression tests first, and 7 of the 13 failed on the old code.

**Network timeout:** this was already fixed on this branch, so I made no change. The workers now get the whole sync auth, timeout included (`SyncAuthWorkData.kt`), and `BackgroundSyncAuthTest` covers it.

**Media not synced on a sync intent:** the intent now runs the sync in the background worker (`SyncWorker`) instead of the deck picker's foreground sync. Media is then synced by the background media worker, so it no longer depends on AnkiDroid already being open.

What changed, in `IntentHandler.kt` and `SyncWorker.kt`:

- **Sync intents are dropped silently.** When the metered-network setting blocks the sync, when rate limited, offline or logged out, the intent is dropped with only a log line. The old offline and rate-limit notifications are gone, because the requirement says no prompt.
- **No duplicate syncs.** `IntentHandler` first checks whether a sync is already queued, then whether a foreground sync, full upload or full download holds the collection. In either case it starts nothing, doesn't open the deck picker, and just closes. The check is cancelled if the activity is destroyed, and the deck picker isn't opened if the activity is already finishing.
- **Sync intents no longer cancel a queued sync.** Other intent types still cancel it on launch as before. Without this exception, the "sync already queued" check could never be true.
- **Background full sync.** When the server decides on a full upload or download, the worker now does it: a backup before a download, the collection closed during the transfer and reopened after, and media synced only once the transfer is done. When the user has to choose the direction, the background sync skips it, as before.
- **`lastSyncTime`.** It's now set when the worker finishes, whether the sync succeeded, failed or was cancelled. It isn't touched when an intent is dropped.

**Other behaviour changes:**
- If the sync message is handled by an activity other than the deck picker, it now starts the sync from that activity, and only a deck picker gets closed. Before, it showed an error and did nothing.
- A background full sync only shows the generic "Syncing" notification, with no byte-level progress.

**New tests:** `SyncIntentTest.kt` and `worker/SyncWorkerFullSyncTest.kt`.

