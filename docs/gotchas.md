# Gotchas & Troubleshooting

## Specialized Observers Architecture

### What Changed

- The script now uses dedicated `MutationObserver` instances for each video context (Watch, Shorts, Miniplayer, Preview).
- **Session Management**: Active sessions are stored in a `Map<HTMLVideoElement, Session>`. This allows the script to iterate over all active videos for global cleanup during navigation or error states. Cleaning is explicit via `SessionOrchestrator.finalizeSession()`.
- **State Machine**: Sessions now follow a strict state machine (`starting` → `active` → `stopping`, etc.). If a session enters the `finalized` state, it is considered dead and its interval/listeners are destroyed.

### Common Behaviors

- **Save Interval**: Progress is saved every **1-2 seconds** by default (configurable in Settings).
- **Automatic Cleanup**: If a video element is removed from the DOM or hidden (0 width/height), the session is terminated.
- **Ad/Script Pause**: Observers are active watchers, but they will respect global pause states (like during ads) before attempting to save to storage.
- **Abortable Listeners**: Each session has its own `AbortController`. Event listeners added during a session are automatically removed when the session ends.

## Storage Backend Migration (IndexedDB + GM)

### What Changed

- The script uses **IndexedDB** as the primary video backend and **GM storage** as the durable fallback/bridge.
- GM video writes are reconciled with IDB by `timeWatched`; a cache-only success is never treated as persistence.
- Legacy `localStorage` entries are rescued/cleaned during migration, but localStorage is not the runtime fallback.

### Migration Behavior

- **First run**: Script detects legacy localStorage/GM data and migrates eligible video records to IndexedDB.
- **Migration flag**: The consolidated `YT_PLAYBACK_PLOX_migrationVersion` key prevents repeated normalization only after all keys succeed.
- **No data loss**: Legacy source entries are retained until their migration/backup step is confirmed.
- **Fallback**: If IndexedDB is unavailable or fails, video data is written to GM storage when the manager exposes it.

### Schema Migration (v5)

- **Automatic Type Normalization**: Legacy `videoType` values ('watch', 'regular') are automatically converted to 'video' or 'shorts'.
- **Prefix Cleanup**: Migrated keys are stripped of the `YT_PLAYBACK_PLOX_` prefix in IndexedDB for consistency.
- **Rescue Mode**: The script actively checks for and rescues any legacy data that might have been missed during the primary storage migration.

### Troubleshooting Storage Issues

#### Zombie IndexedDB connection ("Error in IndexedDB queue")

If a browser tab stops saving/resuming until reload and the console logs repeated `Error in IndexedDB queue ... runInStore/IndexedDBAdapter`, the cached `IDBDatabase` connection was left in a dead state (e.g. another tab triggered a `versionchange`, or storage was evicted/cleared). `openDatabase()` now registers `db.onclose`/`db.onversionchange` to invalidate `dbPromise` so the next operation reopens the connection. If this recurs with no `onclose`-related cause, check for `QuotaExceededError` (storage full - a user data problem, not a bug) - the "storage full" toast shows the real browser error since 0.0.12-4.

#### Reading storage error logs (since 0.0.12-5)

The in-script error log and copied logs now include the error type, so you can tell the failure mode from the first line:

- `Database open failed` at load → `indexedDB.open()` itself fails: corruption, blocked storage permissions, or a browser bug. Check the copied log header/`StorageAsync.getBackendInfo()` when available, Firefox `about:storage` for site usage, and test with a clean profile.
- `Error in IndexedDB queue (InvalidStateError | TransactionInactiveError)` → dead/closed connection mid-session, now self-healing via `onclose`.
- `Error in IndexedDB queue (QuotaExceededError)` → storage full; persists after reload until data is freed. Clear via `indexedDB.deleteDatabase('YTPlaybackPloxDB')` + reload (loses saved data).

#### Global error tracker attribution (v0.0.13)

`window.addEventListener('error')` only logs events it can attribute to this script: the `filename` must contain `youtube-playback-plox`, or `event.error.stack` must reference it. A source-less `Script error.` is cross-origin/browser noise and is dropped, not logged as `[DOM Error]`.

Consequences when reading logs:

- A genuine error whose `filename` and stack were both stripped by the browser will not appear. That is the intended trade-off: unattributable errors were pure noise and hid the ones that mattered.
- Each distinct message (message + source) is capped at 5 console lines per minute. The in-script `_errorLogs` history still keeps the last 50 entries, so the modal can show occurrences that the console budget suppressed.
- `unhandledrejection` follows the same rule: only rejections whose stack references this script (or whose message mentions `getCascadedVideoInfo`) are logged, with the same per-message budget.

#### YouTube-Helper-API was removed as a dependency (0.0.13)

`YouTube-Helper-API.js` (GreasyFork 549881) is **no longer** loaded via `@require`. Its `trackPlaybackProgress()` captured `appState.player.videoElement` for the guard but re-read the global inside the `timeupdate` handler:

```js
const videoElement = YouTubeDataManager.appState.player.videoElement;   // guard ok
if (!videoElement || …currentTrackedVideoElement === videoElement) return;
const updateProgress = () => { …appState.player.videoElement.currentTime; };   // throws
```

`appState.player.videoElement` is reassigned from `playerObject?.querySelector('video')` (line ~1013), so it becomes `undefined` as soon as the player has no container - during ads, Miniplayer teardown or a bfcache `pageshow`. The registered listener then throws `Uncaught TypeError: can't access property "currentTime" … videoElement is undefined` on **every** tick (chain: `pageshow` -> `handlePageshowEvent` -> `handlePlayerUpdate` -> `_processPlayerUpdate` -> `trackPlaybackProgress`).

- The stack is attributed to the userscript URL, not to `base.js`, because `@require` code is concatenated into the same evaluated wrapper. That is how to tell an upstream error from ours.
- Not fixable from here: `YouTubeDataManager` is a module-private `const` inside the library's IIFE and `ApiManager.publicApi` exposes only `debug`, `EVENTS`, `eventTarget` and data getters. Last published version is 1.1.1 (2026-06-03) and still contains the bug.
- Functional damage was nil: the throwing handler only feeds `appState.video.realCurrentProgress`, which this script never reads. It was console noise plus wasted CPU (and 78 KB parsed on every page load).

What is lost without the library (all were already optional):

- `getCascadedVideoInfo()` level 2 fallback for `title`/`channel`/`viewCount`/`description`/`playlistId`/`lengthSeconds` when the player API and the DOM both fail.
- `YTHelper.video.isCurrentlyLive` as a live fallback; `details.isLive`, `internalData.isLive` and context/DOM detection remain.
- The third navigation trigger `yt-helper-api-ready`; `yt-navigate-finish` and `yt-page-data-updated` already cover SPA navigation.

If another script injects the library into the page, the integration still detects it (`youtubeHelperApi`, `unsafeWindow.youtubeHelperApi`, `youtubeHelperRegistry`) and uses it purely as an extra metadata source. Absence is a `logLog`, not an error.

#### Block-scoped values used outside their block (v0.0.13)

The script is one ~19k-line IIFE, so a `const` declared inside an `if`/`try` block is invisible to the code after that block. `node --check` accepts it and `audit-lint.mjs` does not track scopes, so the failure only appears at runtime as a `ReferenceError`.

Rules of thumb:

- Declare a value in the scope that *uses* it, even when its only producer is a nested branch.
- A `ReferenceError` raised while evaluating arguments lands in the surrounding `catch` and looks like an unrelated failure - check the logged error name before assuming the operation itself is at fault.
- `node scripts/scope-check.mjs` (part of `pnpm run audit` and of CI) parses the file with acorn + eslint-scope and fails on any reference that does not resolve in scope. Names probed with `typeof x !== 'undefined'` (optional integrations such as `youtubeHelperApi`) are allow-listed; extend it with `--allow name1,name2` if a new optional global shows up.

#### A synchronous `try/catch` cannot catch an `async` failure (v0.0.13-1)

`try { someAsyncFn(); } catch (e) { ... }` only covers errors thrown before the
promise is returned. A rejection from `someAsyncFn()` lands in
`unhandledrejection` (and the global tracker drops it when the stack cannot be
attributed to this script), so the `catch` body is dead code. Every call to an
`async` function whose failure matters must use `await` inside the `try` or
`.catch(...)` on the returned promise. This applies to menu commands, the
deferred `showSettingsUI()` path, periodic jobs such as `checkGitHubBackup()`,
and fallback paths such as `processMediaVideo()`.

`logWarn`/`logError` always print, but `logLog`/`logInfo` are no-ops while
`level = L.silent` (logger system). Catch blocks that must leave a production
trace need `logWarn`, not a debug-level log.

Arguments are evaluated before the no-op call, so a hot debug message such as
`logLog('PlaybackController', \`... ${formatTime(t)} ...\`)` still pays for the
formatting every tick. Pass a thunk instead —
`logLog('PlaybackController', () => \`... ${formatTime(t)} ...\`)` — because
`resolveArgs()` invokes functions only when the level actually prints. Apply
the same rule to telemetry payloads built inside `logInfo` calls.

#### Unreadable records are quarantined, not fatal (v0.0.13)

`Malformed IndexedDB value for key "<id>"` / `Malformed IndexedDB JSON for key "<id>"` means a row in `savedVideos` exists but its value cannot be read (not a string, not a serializable object, or not valid JSON). Before 0.0.13 that single row failed the whole `getAll()` transaction, so `keys()` returned `Cannot enumerate a complete video key set from durable storage` (saved-videos modal shows only the error state) and `getSyncData()` failed, killing every export and GitHub backup for the whole database.

> **Known source of mass corruption (fixed in 0.0.13):** `setMany()` produced `{key, serialized}` entries while `IndexedDBAdapter.bulkPut()` destructured `{key, value}`, so **every imported record** was written as `{key, value: undefined, updatedAt}`. Imports never create a GM mirror (`reconcileGMFallbacksAfterIDB()` only refreshes mirrors that already exist, and `set()` mirrors only keys that already had one), so **that payload is unrecoverable from storage** - it must come back from a JSON/FreeTube export or a GitHub backup. Symptom: thousands of `row stores no value` / `unsupported stored value type "undefined"` keys, exports and Gist backups dead while playback of the remaining records seemed fine. After the fix, `bulkPut()` accepts both shapes, `setMany()` passes the canonical `{key, value}`, and rows that already store nothing are reported as `empty` and cleaned in one transaction by "Repair storage".

Current behaviour:

- `IndexedDBAdapter.getAllEntries({ onUnreadable, onRepaired })` classifies every row:
  - **readable** → normalized as before.
  - **repairable** → converted by `attemptStoredValueRepair()` and returned as a normal entry, so listings/exports keep seeing the record; `onRepaired` collects it and `persistRepairedRows()` writes it back in one transaction after the enumeration (deferred past the queue cut for exports). Strategies: `recovered-json` (BOM/whitespace/double-encoded payload) and `sanitized-object` (cycles, `BigInt`, `Date`, `Map`/`Set`).
  - **unrepairable** → reported through `onUnreadable` and skipped, so one damaged row cannot invalidate the whole enumeration. Without a reporter the historical fail-closed behaviour is preserved.
- Nothing is invented: a value is only accepted when it already looks like a record (`RECORD_FIELD_HINTS`), so a bare number or `{foo:'bar'}` stays unrepairable instead of becoming a phantom entry.
- Rows with no stored value at all are `kind: 'empty'`. They cannot be converted (there is no payload); the only recovery is a backup import, which overwrites them by key.
- `Storage.get()` marks a malformed read with `error.quarantined` and resolves `null` **only** when there is no GM mirror. A readable mirror supersedes the quarantine and rewrites a primary row that stores no value at all; a real backend failure (unavailable IDB, GM timeout) still throws for strict callers.
- Quarantining never logs one line per row: a single aggregated warning plus one toast per runtime, with the empty/unreadable split and a 5-key sample.
- **UI**: while any row is damaged, the saved-videos header shows `⚠ N damaged row(s)` with **Repair storage** and **Report** buttons (`.ypp-storage-damage`), and *Manage videos* adds a `Repair storage (N)` entry. `runStorageRepairFlow()` converts first, then offers the downloadable `storage-damage` report (`buildStorageDamageReport()` / `exportStorageDamageReport()`: every affected key with kind, reason and detection time), and only asks about deleting what remains afterwards. GM mirrors are never deleted.
- A successful save, a read that restores the mirror into IDB, or a read that resolves an empty row as absent clears the quarantine entry.
- `IDB quarantine: none | N unreadable row(s) excluded from the list: E empty, M unreadable (...)` in the copied log header.

#### Gist backup 404 (v0.0.13)

`GitHub backup error: 404` on `PATCH /gists/{id}` means the stored gist id no longer exists or belongs to another token. The backup now retries once as `POST /gists` (creating a new secret gist and persisting its id). If that second request also fails, the toast/log carries GitHub's own message - typically a token without the `gist` scope, which GitHub also answers with 404.

#### Memory-leak audit round 3 (0.0.13, verified live via Firefox MCP)

- Home serves 1 `<video>` plus `#movie_player`/`ytd-miniplayer`/`ytd-video-preview` shells; Watch serves a single `.video-stream.html5-main-video` in `#movie_player`; Shorts serves 2 preloaded `<video>` with `#shorts-player` + `ytd-shorts`. The queue/session design (resolver + 1 session per element + max 2 previews) matches this DOM; no selector rot.
- `seekPlayListeners` (`WeakMap`) and toast `transitionend` + fallback timer are intentionally manual: both are one-shot, paired with explicit `removeEventListener`, and die with their node. They were audited and left as-is.
- Empty saved-videos results previously kept the old `VirtualScroller` (scroll listener + rendered items) behind the empty state; `updateVideoList()` now destroys it first. Same guard applies when the scroller container is gone before `initVirtualScroller()`.
- `playlistNameFetchCooldowns` previously never deleted entries; expired entries are now removed on read with a sweep past 200 entries.

#### Log header diagnostics (since 0.0.12-6)

The copied log header now carries extra lines for triage:

- `Userscript Manager: Tampermonkey vX.Y` (from `GM_info.scriptHandler` + `GM_info.version`).
- `YouTube Client: <InnerTube version>` — correlates "stopped working" with a YouTube update.
- `Safe Mode: ACTIVE` → `FailSafeManager` detected repeated invalid transitions/invariant failures. It changes selected transition branches to safer finalize-and-requeue behavior; it is not a global storage kill switch.
- `Active Sessions: N` — if N is 0 while a video is playing, the session engine never started (detection problem, not storage).
- `IDB: open OK, v1, store 'savedVideos' (N entries)` → storage healthy. `IDB: open OK, store MISSING` → store vanished (corruption/partial clear). `IDB: open FAILED (name: message)` → `indexedDB.open()` rejects (corruption/permissions/version lock); since the open retries on every operation, a FAILED here is persistent, not a zombie.
- `IDB quarantine: none | N unreadable record(s): ...` → rows skipped during enumeration; the rest of the database still lists, exports and backs up (see "Unreadable records are quarantined, not fatal").
- `Persistent storage: granted/denied/unknown` → result of `navigator.storage.persist()`. `diagnose()` also reads the current `navigator.storage.persisted()` state.
- `Storage usage: X / Y MB` → `navigator.storage.estimate()`; if usage approaches quota, expect `QuotaExceededError`.

Things that **cannot** be auto-detected and must be verified manually: expand the error in DevTools (F12) for the real `DOMException.name`, check `about:preferences#privacy` for Strict Tracking Protection affecting youtube.com storage, and reproduce in a clean Firefox profile / normal (non-private) window.

#### Check Storage Backend Status

The internal storage layer exposes diagnostics through the copied log header. If debugging in a console context where the userscript scope is available, use `StorageAsync.getBackendInfo()` (not the public `Storage` wrapper):

This returns:

- `ready`: Whether `StorageAsync` is initialized
- `indexedDBSupported`: Browser IndexedDB support
- `activeBackend`: `idb`, `gm`, or an initialization fallback state
- `durableFallback`: Whether GM is currently the durable backend
- `cacheSize`: Number of items in the bounded memory cache

#### Force Re-migration

If you need to re-run normalization, reset the consolidated GM migration key in a userscript-manager storage editor, then reload. Do not delete video records just to trigger migration.

#### Clear IndexedDB (Reset)

```javascript
// Destructive: export first, then delete the entire IndexedDB database.
indexedDB.deleteDatabase('YTPlaybackPloxDB');
// Reload page; GM fallback/migration data is reconciled on startup.
```

Do **not** use this to recover from unreadable IDB rows: rows that hold data are still recoverable (convert them with **Repair storage** or restore them from their GM mirror), and deleting the database drops the primary copies.

### Performance Notes

- **Cache hits**: Most reads hit the in-memory cache (very fast)
- **Writes**: Asynchronous but queued to maintain order
- **Initial load**: Slightly slower on first run due to migration

### Playlist Title Fetch Cooldown

- If a playlist title resolves only to its ID (e.g., Mix `RD...`), the script waits before retrying the HTTP fetch.
- This reduces repeated network requests and improves page load performance.
- **Expected behavior**: The header may temporarily show the playlist ID until the cooldown expires.
- **Manual test**: Open the saved videos modal with a Mix playlist, confirm only the first open triggers a playlist request, then reopen within 15 minutes to ensure no new request fires.

### Mix (RD...) Stable Titles

- Mix playlists (`RD...`) use the **seed video** (`RD{videoId}`) title when available in your saved list, so the playlist header doesn't change when you scroll/sort.
- If the seed video isn't present in saved entries, the script falls back to the first visible item's title for that Mix.

### Browser Compatibility

- **Chrome/Edge**: Full IndexedDB support
- **Firefox**: Full IndexedDB support
- **Safari**: IndexedDB supported, but may have lower quotas
- **Private mode**: IndexedDB may be disabled; video writes use GM storage when available

### Data Recovery

If something goes wrong during migration:

1. Export a JSON backup before changing storage.
2. Inspect legacy localStorage/GM entries only as migration sources; they are not the current runtime store.
3. Reset the consolidated migration key and reload to retry normalization.
4. Use the Import/Export feature to restore data if normalization cannot complete.

## Common Issues

### Progress bar color after YouTube SPA video changes

- YouTube may replace the `.ytp-progress-bar` / Shorts progress host DOM node during a video change even when the computed progress color is identical to the previous video.
- `updateProgressBarGradient()` must treat a new progress container as requiring a fresh `--ytp-progress-color` application; color-only memoization can leave the new node at YouTube's/default color.
- Memoization must include `videoId`, not only container reference and color - two different videos at the same percentage (e.g. both at 0%) must still trigger a repaint.
- Do not store gradient memoization on `window` if resets clear module-scoped variables; use a single `progressGradientState` object per context.
- While the miniplayer is active on `/watch`, do not paint the main `#movie_player` progress bar from a watch session - the bar is hidden but keeps inline `--ytp-progress-color`, which leaks when the user expands another video. Reset all gradient state on miniplayer open/close, finalize watch sessions when miniplayer activates, and schedule a forced repaint (`requestAnimationFrame` ×2) after expand.
- Starting a new video in miniplayer must finalize any other active session of the same context (`supersededByNewVideo`); otherwise the previous video's interval can keep saving and painting the shared progress bar.
- User seeks must call `refreshProgressBarGradientForSession()` on `seeking`/`seeked`, not only inside `saveStatus` - backward jumps after a context change often hit save guards (`player_reset_detected`, `paused_no_seek`) before the gradient block at the end of `saveStatus`.
- Livestreams are tracked as `watch` sessions with `finalType: 'live'` - never call `updateProgressBarGradient` for live playback (`isLivePlaybackForGradient()`). DVR seek position must not be interpreted as VOD completion %. Reset gradient when live is detected via metadata or `.ytp-live` on the player.
- `resetProgressBarGradient()` must clear **all** context entries in `progressGradientState`, not only the requested type - watch and miniplayer often share the same `.ytp-progress-bar` node.
- Setting `--ytp-progress-color` only on `.ytp-progress-bar` may not change what you see: the injected rule defaults to `#ff4533` and YouTube paints via `.ytp-play-progress`. Always set inline `background` / `background-color` on `.ytp-play-progress` (and hover/scrubber targets) inside the active `#movie_player`.
- YouTube can also reuse the same player element (and progress bar container) when transitioning between videos. In this case, since the container persists, it retains the inline `--ytp-progress-color` style (e.g., green for completed). The script clears this style property and resets the internal color cache variables upon starting and finalizing tracking sessions, preventing the old color from leaking into a new video.
- When transitioning from Miniplayer to the Watch page (regular player) or vice versa, the script now uses context-aware selectors (`getWatchPlayer()` and `getMiniplayerPlayer()`) and separate cache variables (`progressGradientState.miniplayer`, `progressGradientState.watch`) to ensure it styles the correct progress bar container for that active session and does not cause cache collision or color loss. Additionally, colors are now applied immediately on session start and seek resume, avoiding any visual delay.

### Unified video processing router

- `processMediaVideo(videoEl, type)` is now the single entry point for Watch, Shorts, Miniplayer, and Inline Preview processing.
- Context-specific behavior lives in `PROCESS_MEDIA_VIDEO_CONFIG`. Keep SPA URL/player ID validation for Watch and Shorts, local-player ID priority for Miniplayer, and debounce/miniplayer-conflict/ad-ID checks for Preview inside those hooks.
- Do not reintroduce separate `processWatchVideo`, `processShortsVideo`, `processMiniplayerVideo`, or `processPreviewVideo` functions unless a context needs a genuinely separate lifecycle.

### Unified saving engine (v0.0.11)

- `internalSaveVideoGeneric(player, currentTime, videoInfo, videoEl, finalType, logContext, options = {})` is the single saving interface. Do not write or restore separate `saveRegularVideo`, `saveMiniplayer`, `saveShortsVideo`, `savePreview`, or `saveLivestream` functions. All contexts are routed through `internalSaveVideoGeneric` with appropriate parameter flags.

### Playback display manager

- `PlaybackDisplayManager` owns player button-group identity, message priority, timeout cleanup, fixed-time display state, manual-save button targeting, and seek `play` listeners for Watch, Shorts, Miniplayer, and Preview.
- Legacy per-context message wrappers were removed; notification and cleanup paths should call `PlaybackDisplayManager.show()`, `PlaybackDisplayManager.clear()`, `PlaybackDisplayManager.destroy()`, or the existing `notifySeekOrProgress()` facade directly.
- Fixed-time and saved-state UI sync should target active sessions by `videoId` instead of scanning every display/player pair. If no active session exists, the next session will rebuild the UI from saved data.

### Live Content Visibility

- On Live streams, the script now forces both the "Live" badge and the original YouTube time current/duration to be visible alongside the script's injected button.
- **Why**: YouTube often hides these elements when it detects custom modifications in the time display area; forcing them back ensures a complete UI experience.

### Miniplayer progress not saving or UI not updating

- Check **Settings → Enable saving for → Miniplayer videos**
- When disabled, videos playing in miniplayer are treated as non-saveable.
- **UI Update (Fixed in 0.0.9-3)**: Previously, navigating to the Shorts page would freeze the miniplayer time display. The script now allows concurrent UI updates for both contexts.
- **Session Recovery on Video Change (Fixed in 0.0.9-11)**: YouTube can change the miniplayer's active video without mutating the `<video>` element's `src` attribute (API-driven swap). The interval kill-switch detects `hasIdChanged` and kills the session, but the MutationObserver's src-change path never fires → no re-enqueue. The fix adds the `requeueMiniplayer()` bridge in `VideoObserverManager` so the kill-switch can self-heal by re-enqueueing the element for the new video.
- **Anti Re-Seek Cooldown (Fixed in 0.0.9-11)**: `shouldSkipResumeForActivePlayback()` To prevent annoying playback jumps during rapid navigation (e.g. going from Search to Home while the Miniplayer is active), the script enforces a **5-second cooldown** for `resume()` attempts on the same video element.

### "Storage.set full" Errors

- **Before**: Required manual cleanup or caused data loss
- **Now**: Should not occur with IndexedDB, but GM fallback can also report quota errors
- **If it happens**: Check the copied log header / `StorageAsync.getBackendInfo()` and free space in the active backend.

### Slow Initial Load

- **Cause**: Migration of existing data to IndexedDB
- **Solution**: One-time operation; subsequent loads are fast
- **Large datasets**: Migration may take a few seconds

### Data Not Persisting

- **Check**: IndexedDB support and the active backend in the copied log header
- **Check**: No errors in console during save operations
- **Try**: Reload page and check if data persists

### Import/Export Issues

- **Format**: Still uses JSON/FreeTube formats
- **Storage**: Saves to IndexedDB with GM fallback; legacy localStorage is only a migration source
- **Compatibility**: Existing exports still work

## Advanced Usage

### Direct IndexedDB Access

For debugging or advanced usage:

```javascript
// Access the IndexedDB adapter
const adapter = IndexedDBAdapter;
// Check if supported
if (adapter.isSupported) {
    // Get all entries
    adapter.getAllEntries().then(console.log);
}
```

### Storage Statistics

```javascript
// Internal userscript scope; the copied log header exposes the same values.
const info = StorageAsync.getBackendInfo();
console.log(`Backend: ${info.activeBackend}`);
console.log(`Durable fallback: ${info.durableFallback}`);
console.log(`Cache size: ${info.cacheSize} items`);
```

### FreeTube Integration

- **Deduplication on Import**: FreeTube v0.23.15 Beta allows multiple entries for the same video in its history (using `_id`). The script collapses these entries to maintain its single-entry-per-videoId model, always keeping the one with the most recent `timeWatched`.
- **JSON-L Format**: The `.db` files exported by FreeTube are now NDJSON (one JSON line per object). The script handles this automatically in both import and export.

## Obsidian Integration Tool

### Usage in Local Environments (`file://`)

- **No Dependencies**: The tool at `tools/playback-to-obsidian.html` is fully self-contained. It does not require an internet connection or a web server to function.
- **CORS/Network**: Previously, the tool used a CDN for ZIP generation which failed in the `file://` protocol. This has been fixed with an **inline ZIP builder** (MiniZip).

### ZIP Export vs Single File

- **ZIP Mode (Recommended)**: Best for **Obsidian Bases**. It creates one file per video. If you have 1000 videos, you get 1000 small files. This allows Obsidian to sort and filter each video as a separate database entry.
- **Single File**: Best for quick reference or archival where you just want a long list of videos in a single note.

### Troubleshooting Converter

- **"Generando..." stuck**: This usually happened due to a script error or a missing dependency. The new version (0.0.9-6 logic) includes a global `try-catch` to prevent the UI from freezing. If it fails, check the browser console (`F12`) for the specific error.
- **Large Backups**: Converting thousands of videos into a ZIP may take a few seconds (usually < 2s). The browser might appear to lag slightly while building the ZIP Blob in memory.
- **Filenames**: The tool automatically sanitizes video titles to be safe for Windows/Linux/macOS filenames. Duplicates are handled by appending the `videoId` as a suffix.

## Space-Efficient Filter UI (v0.0.9-7+)

### Design Philosophy

- **Collapsible Section**: Advanced filters (Sort, Type, Ranges) are grouped in a collapsible container to prevent UI clutter, especially on small screens.
- **Persistent Search**: The search bar is deliberately kept outside the collapsible section so it remains accessible at all times.
- **Active Filter Badge**: A red badge on the "Advanced Filters" button indicates hidden active filters. If you delete a search query and still see fewer videos than expected, check for the numeric badge indicating active background filters.

### Behavior

- **Badge Calculation**: The badge counts any non-default state:
  - Sort is NOT "Most Recent"
  - Type is NOT "All"
  - View Range is NOT 0 to Infinity
  - Percent Range is NOT 0% to 100%
- **Toggle State**: The expanded/collapsed state resets when the modal is closed to maintain a clean "Search-First" starting point for the next session.

### Range Filters (Views/Percent) Behavior

- **Input Type**: These inputs use `type="text"` instead of `type="number"`.
- **Reason**: Standard `type="number"` inputs do not expose "invalid" characters (like 'e' or letters) to the `.value` property in some browsers-they simply return an empty string. By using `type="text"`, the script can intercept these characters via the `input" event and sanitize them using`replace(/\D/g, '')`.
- **Mobile Support**: The attributes `inputmode="numeric"` and `pattern="[0-9]*"` are used to ensure mobile devices still display the numeric keypad.
- **Auto-Clamping**: Leading zeros are automatically removed, and values are clamped to their respective ranges (e.g., 0-100 for percentage) after typing.

## Theater Mode & Layout Shifts

- **Behavior**: Toggling Theater Mode or changing the player size (Delhi UI pills) often triggers a `yt-navigate-finish` event.
- **Optimization**: The script now uses a **Navigation Guard** (`lastHandledVideoId` and `lastHandledPageType`) to ignore these events if they occur within the same video and page context.
- **Benefit**: This prevents the script from performing a full teardown and re-applying a `seek` (re-positioning the video), ensuring playback remains fluid during layout changes.
- **Edge Case**: If you navigate from a Miniplayer back to the Watch page for the *same* video, the `pageType` changes (from `home`/`search` to `watch`), which *will* trigger a session refresh to ensure the UI buttons are correctly injected into the new container.

## `handleNavigation` Guard Mechanics (v0.0.9-12)

### How the Guard Works

`handleNavigation` is called by two debounced listeners (`yt-navigate-finish` and `yt-page-data-updated`) and by the YTHelper `yt-helper-api-ready` callback. All three fire multiple times during a single SPA navigation. To prevent redundant teardowns, `handleNavigation` has **three early-return guards**:

| Guard | Condition | Reason |
| --- | --- | --- |
| **Session Guard** | `currentVideoId && hasActiveSession && isSamePageContext` | Skip if an active Watch/Shorts session exists for the current URL's videoId and we haven't changed page type |
| **Miniplayer Guard** | `!currentVideoId && newPageType !== 'watch' && isSamePageContext && hasActiveMiniplayerSession` | Skip if browsing Home/Search while Miniplayer is playing - prevents killing mini session on re-fires |
| **Preview Guard** | `!currentVideoId && isSamePageContext && hasActivePreviewSession` | Skip if a Preview (inline hover) session is active - `yt-helper-api-ready` can refire without a real route change |

`isSamePageContext` is defined as:

```js
const isSamePageContext = lastHandledPageType === null || newPageType === lastHandledPageType;
```

### Initial Load Race Condition (Fixed in v0.0.9-12)

**Symptom in logs**: Two session cycles on every hard page load - session`:1` is aborted ~600ms after being created, and session`:2` is the real one that runs normally.

**Root cause - step by step**:

1. `initializeGlobal` runs → `VideoObserverManager.init()` → `bootstrap()` finds `<video>` → enqueues for Watch
2. ~800ms later: `processBatch()` → `startProcessingSession()` → `SessionOrchestrator.startSession()` registers session`:1` in `activeProcessingSessions`
3. ~600ms after that: `yt-navigate-finish` fires → `handleNavigation()` evaluates the Session Guard:
   - `currentVideoId` ✅ (extracted from URL)
   - `hasActiveSession` ✅ (session`:1` is in `activeProcessingSessions`)
   - `isSamePageContext` ❌ because `lastHandledPageType === null` (never been set) and `null !== 'watch'`
4. Guard fails → full teardown → `stopAllSessions()` kills session`:1` → new bootstrap → session`:2` starts
5. Now `lastHandledPageType = 'watch'` → subsequent nav events for the same page are correctly ignored

**The fix**: `isSamePageContext` now evaluates `lastHandledPageType === null` as `true`, treating the first navigation event as same-context. This allows the Session Guard to fire on initial load and skip the redundant teardown.

**Why this is safe**: The guard already requires `currentVideoId && hasActiveSession`, so it only skips teardown when there is a confirmed active session for the exact same videoId that's in the current URL. Genuine cross-video navigations always change `currentVideoId`, so the guard never fires for those.

**When the guard correctly allows teardown despite same videoId**:

- Navigating from Watch → Home and back: `currentVideoId` becomes `null` on Home, so the Session Guard doesn't apply; the Miniplayer/Preview guards take over
- Navigating from one video to a different video: `currentVideoId` changes → `hasActiveSession` will be false for the new ID

## Ad Detection & "Ping-Pong" Resilience (v0.0.9-11)

### The "Ping-Pong" Effect

- **Symptoms**: Logs showing multiple "Session started" and "Session stopped - Ad detected" events for the same video in a few seconds.
- **Cause**: YouTube's DOM markers (like `ad-showing`) can be inconsistent or late. If the script detects an ad, waits only 500ms, and re-evaluates while the DOM is still "dirty", it might prematurely start a session only to stop it 1 second later.
- **Fix**:
  - **Throttling**: The ad re-evaluation interval (grace period) has been increased to **3000ms** (3s).
  - **High-Fidelity Signals**: The script now queries `player.getPlayerResponse()?.adPlacements`. This API-level data is populated by YouTube *before* most DOM elements or classes appear, providing near-instant and robust detection.

### Preview Ad Association

- **Context**: Video Previews (hovering on Home/Search) run in an isolated `#inline-preview-player`.
- **Challenge**: The player doesn't always have ad classes, but the *metadata* says it's an ad.
- **Solution**: The script uses a **Link Association** strategy. It finds the thumbnail or grid item that triggered the preview and checks it for "Sponsored" or "Ad" badges. If found, the preview is blocked before a session even starts.
- **Troubleshooting**: If a specific ad is still being saved, check if the grid item has a standard `ytd-thumbnail` or `ytd-rich-item-renderer` structure.

## Technical Safeguards (v0.0.9-11+)

### Zombie Session Prevention

- **Problem**: Async operations (like fetching video metadata) could finish *after* a user had already navigated away, causing a "ghost" session to start and log errors forever.
- **Protection**:
    1. **Post-Fetch Validation**: Every async step verifies `sessionRef.isFinalized` before continuing.
    2. **Immediate Registration**: The `intervalId` is registered *before* any setup logic so `finalizeSession` can clear it even if the session hasn't fully "started" yet.
    3. **Interval Self-Destruct**: If an interval tick detects its session is no longer active in `activeProcessingSessions`, it kills itself.

### Quality Change Detection

- **Problem**: Changing video quality (e.g., 720p to 1080p) or activating audio improvements changes the `<video>.src`, which normally triggers a session restart and a "resume" seek, causing a small playback jump.
- **Fix**: The script compares the `videoId` before and after a `src` change. If the ID is identical, it's marked as a `isPlayerSettingsChange`. The session is preserved and the initial seek is skipped, ensuring seamless quality transitions.

### Context Flipping Protection

- **Problem**: Rapidly moving between Watch and Miniplayer could cause sessions to "flip-flop" or save progress under the wrong context.
- **Solution**: The `RouteContextResolver` uses an active-node scoring system and a **Context Lock**. Once a session starts for a specific video element in a specific context (e.g., `miniplayer`), it is locked. Any save attempt that doesn't match the lock is rejected.

### GitHub Export Limits

- **GitHub Gists**: Limited to **10MB** for JSON exports.
- **GitHub Repositories**: Limited to **50MB** to prevent API timeouts and maintain Git performance.
- **Validation**: The script checks these limits locally before attempting an upload.

## Safety & Stability (FailSafeManager)

### Safe Mode

- **What it is**: A protective state that triggers if the script detects repeated invalid session transitions or navigation invariant failures in a short period (e.g., during a YouTube site update that breaks selectors). Routine duplicate enqueues are telemetry-only.
- **Behavior**: When active, the script may throttle session starts or logs structured telemetry to help diagnose the issue.
- **Indicator**: You might see `[safeModeEntered]` in the browser console logs.
- **Recovery**: The script attempts to exit Safe Mode automatically after 45 seconds of stability. If it persists, a page reload is recommended.

## Logged-in Accounts & External Conflicts (v0.0.9-13)

### YouTube Helper API: TypeError on `querySelector`

- **Symptom**: Console error `TypeError: appState.player.playerObject.querySelector is not a function` in lines 521/729 of the external library.
- **Cause**: In logged-in or Premium accounts, YouTube may serve a player object that is not a standard DOM element (e.g., a Kevlar proxy), which lacks the `.querySelector` method.
- **Impact**: The external library may crash or stop emitting metadata updates.
- **Mitigation**: The script now uses **fallback UI selectors** (`.ytp-left-controls`) and catches library errors in `getCascadedVideoInfo`, ensuring the core functionality (history button and progress tracking) continues even if the library is in a "zombie" state.

### Native Resume Conflict (Backwards Jumps)

- **Symptom**: After the script resumes a video at (e.g.) 17:02, the video suddenly jumps back to an older time (e.g. 07:02).
- **Cause**: Conflict with YouTube's native resume system. YouTube's internal state may force its own progress marker shortly after the script's seek.
- **Fix (Persistence Check)**: The script now performs a **verification seek 800ms after resume**. If it detects a backwards jump of >5s, it re-applies the correct seek once more.
- **Fix (Anti-Overwrite)**: `saveStatus` now blocks any save attempt that detects a significant backwards jump within the first 10 seconds of a session. This prevents YouTube's "stale" progress from overwriting the script's more accurate local history.

### Structural Layout Shifts (Watch/Miniplayer)

- **Issue**: The progress bar gradient or the history button might fail to appear in some account types.
- **Solution**: Expanded container lookups to include `.ytp-left-controls` as a fallback for `.ytp-time-wrapper`. This ensures the UI is injected correctly regardless of YouTube's experimental layout variations.

## Saved videos modal UI (toolbar / overflow) (v0.0.10)

- **Separate storage key**: Toolbar toggles, row-button opacity mode, slot lists, `toolbarSectionExpanded`, and `showOverflowMenu` are stored under `CONFIG.STORAGE_KEYS.buttonsSavedVideosEntries` (`YT_PLAYBACK_PLOX_buttonsSavedVideosEntries`), not under main user settings (`userSettings`). Clearing or exporting only script settings may leave this object intact until you reset it explicitly.
- **Visibility without list rebuild**: Primary row buttons are toggled via `data-ypp-act-*` on `.ypp-videosContainer` and CSS; changing a toggle does not call `updateVideoList()`. The ⋯ button is hidden with `data-ypp-overflow-menu="off"` when the user disables **More actions (⋯) button** in the collapsible panel.
- **Collapsible panel**: The slot/opacity/overflow controls live in a section that starts collapsed (`toolbarSectionExpanded: false` by default) so the search row stays compact during normal browsing.
- **Grid row spacing**: Vertical spacing in Grid View is owned by `VirtualScroller.itemGap`, not by hidden margins/padding on `.ypp-grid-row`. Row heights should use rendered DOM measurements when available and estimated heights only before a row has been rendered.
- **"Always expand items" removes the collapse affordance**: with `gridAlwaysExpanded` on, `buildVirtualItems()` marks every item expanded, so `createVideoGridRow()` skips the chevron trigger and the click-to-collapse listener instead of rendering a control that would only collapse until the next refresh. The item gets `.is-always-expanded` (which clips content to the card's rounded corners, previously capped by the chevron); toggling the option rebuilds the list and restores both.
- **Modal height is fixed**: `.ypp-videosContainer` now sets `height: 85vh` (`90vh` under 600px), so the modal never resizes when the skeleton is replaced by the list, when filters change, or when the list is empty. `#video-list-container` just fills the remaining flex space; do not reintroduce a content-driven height (the old `.ypp-list-loading` min-height reservation is gone) or the skeleton-to-list transition will pulse again.
- **The stats bar height is reserved too**: `.ypp-virtual-stats` keeps a stable single-line height (`min-height: calc(max(20px, 1.5em) + 16px)`, `white-space: nowrap`) and `.ypp-storage-usage` reserves its filled footprint (`min-height: max(20px, 1.5em)`) because `updateStorageUsageIndicator()` fills it asynchronously with text plus a 16 px icon. Without the reservation the bar grows a few pixels after opening and steals them from the list. The empty pill shows a pulsing text skeleton (`:empty::before`).
- **The stats bar is updated in place**: `updateStatsBar()` owns the bar's two stable children (`.ypp-stats-count` and `#ypp-storage-usage`) and never rebuilds the pill. Filter/search refreshes do not touch storage, so re-running the usage estimate there only made the pill flicker; the indicator now runs only when the pill is empty or `scriptStorageUsageCache` was invalidated by a real write (the storage layer nulls it on every durable mutation). Do not go back to `setInnerHTML()` on the whole bar.
- **The skeleton is always an overlay**: `showLoadingState()` renders `.ypp-skeleton-container` as `position: absolute` in every case (first render included). A skeleton in normal flow would change the list height instead of overlaying it; `initVirtualScroller()` therefore hides the overlay only *after* the scroller container is attached and its first render pass completed.
- **A destroyed scroller leaves its element behind**: `VirtualScroller.destroy()` only removes the spacer, so `#ypp-virtual-scroller-container` can survive. `initVirtualScroller()` removes any stale one (plus `DOMHelpers.removeExact('vsc:container')`) before appending the new container, otherwise the list ends up with two elements sharing that id.
- **Playlist header copy/open are icon-only with a fixed box**: `#ypp-playlist-copy-link-btn` / `#ypp-playlist-open-link-btn` use `.ypp-playlist-icon-btn` (30×30) inside `.ypp-playlist-creation-header` (not `.ypp-playlist-header`, which is the saved-list row header). `copyToClipboard()` swaps only the icon and an `is-copied`/`is-error` tint plus `title`/`aria-label` — never text or `className` — so feedback cannot reflow the footer. Rapid re-copies clear the pending restore timeout first; the restore guards `button.isConnected` because footer rebuilds drop the node.
- **Dismiss buttons share one corner by convention, not by JS**: in every modal footer the dismiss action (Cancel/Close) is the last child pinned to inline-end — `.ypp-playlist-actions > :last-child` and `.ypp-footer-row-bottom > :last-child` use `margin-inline-start: auto`, the management danger section uses the same logical property, and `.ypp-settings-footer` uses `justify-content: flex-end`. All footer rows wrap (`flex-wrap`), so on narrow viewports buttons reflow to a second line instead of clipping; the dismiss control stays trailing on whatever line it lands on. Do not center single-line footer rows: with icon+text labels in long locales they overflow and cut the trailing button. When adding a new footer, append its dismiss control last and let the CSS pin it.

## Time Display Visual Context (v0.0.10)

### What Changed

- **Surface vs Media Type**: The script now distinguishes between the **visual surface** (`watch`, `shorts`, `miniplayer`, `preview`) and the **media type** (`live`, `video`, `shorts`).
- **Context Handling**: The script uses the surface context provided by the session (Watch, Shorts, Miniplayer, Preview) to determine where to show notifications. This avoids redundant DOM lookups during save ticks and ensures consistent UI feedback regardless of the media type (video or livestream).

### Technical Distinction

- **Notification Kinds**: Notifications are now semantically categorized as `fixed` (user-defined), `seek` (automatic resume), `manual` (user-triggered save), or `progress` (periodic auto-save).
- **Persistence Rescue Bugfix**: `forceResumeTime` is now strictly reserved for user-defined fixed start times. Technical re-seeks (like the rescue mechanism that recovers from 0s stalls) no longer "manufacture" a `forceResumeTime`, preventing the UI from incorrectly showing stopwatch/pin icons for videos that were simply completed.

## Session Lifecycle & Silent Failures (v0.0.12-7)

### Handoff = finalize + re-enqueue, never a manual session

- **Rule**: `SessionOrchestrator.handoffSession()` only finalizes the previous session. It must NEVER insert a replacement session into `activeProcessingSessions` directly: a session without `intervalId`/tick loop would be accepted by the same-identity guard in `startProcessingSession` and the video would be tracked by a session that saves nothing.
- **Recovery paths must invalidate `videoTypeCache`**: `enqueueVideo` silently drops re-enqueues when the cache already maps the element to the same type (ad recovery, `context_mismatch` timer). Use `VideoObserverManager.invalidateTypeCache(videoEl)` before re-enqueueing.

### Save throttle marker is transactional

- `videoEl.dataset.lastSavedTime` is written BEFORE the async save (blocks fast ticks during the await) but restored on failure/exception. If you add new early-failure return paths after that write point, restore the marker or the failed progress will never retry.

### TrustedTypes in setInnerHTML

- Both `innerHTML=` AND `Range.createContextualFragment` are TT sinks. The only enforcement-safe fallback is DOMParser + `replaceChildren`. Policy creation failure is memoized (`_ttPolicyFailed`) with a randomized policy name suffix; do not revert to a deterministic name (collides on hot-reload).

### DOMHelpers does not cache absence

- Nullish getter results are not cached: during SPA transitions YouTube legitimately has no player mounted for a while; caching null would delay detection by up to the TTL. Entries older than 5s are swept opportunistically.

### Migration version bump is conditional

- `cleanupNonVideoData` only writes `MIGRATION_KEY` when zero keys failed. If you see repeated migration toasts on every startup, some key is failing normalization - check logs for `Error normalizing key`, do NOT force-bump the version.

## UI Dropdowns & Toasts (v0.0.12-7)

- **Outside-click closers**: never register document click closers with `{ once: true }`; the first click anywhere (including inside the menu) disarms them and the menu gets stuck open. Use a persistent listener removed by the close function.
- **Toast container cache**: the container element is removed from the DOM when its last toast fades out; its `DOMHelpers` entry must be invalidated at the same time or new toasts render into a detached node (invisible for up to the TTL).
- **Menu command teardown**: `GM_unregisterMenuCommand` is optional at runtime. The main userscript grants it, but a manager that installs from the metadata-only update file may not expose it; old commands can then remain until the manager removes them.
- **createElement option keys**: only `className/id/text/html/onClickEvent/events/attributes/props/styles/children/store` are supported. Unknown keys like `value`, `style` or `ariaLabel` are silently discarded - use `props`, object `styles`, and `attributes['aria-label']`.

## Metadata Cache & Playlists

- The 5-minute metadata cache may hold playlist association from a previous visit. The early-return path validates it against the current URL playlist and drops stale associations instead of attaching an unrelated playlist to a standalone view.

## Durable storage, imports and async ownership (v0.0.13)

- **Never treat an in-memory write as persistence**: if IndexedDB is unsupported or fails, `StorageAsync` uses GM storage and exposes `activeBackend`/`durableFallback` in diagnostics. IDB and GM values are compared by `timeWatched`; do not reintroduce a cache-only success path.
- **Raw migration keys are different from video keys**: `StorageAsync.rawKeys()` includes legacy metadata/GM keys for cleanup. Ordinary `StorageAsync.keys()` intentionally returns video keys only, so migration must use the raw API.
- **Import concurrency**: imports read with strict error propagation, merge with newest-wins, and batch IDB writes. GM has no multi-key transaction; a failed GM batch can be partial, so callers must inspect the returned result and not assume atomicity.
- **Session identity after await**: any async resume/save/metadata operation started by a session must compare `activeProcessingSessions.get(videoEl)` with the captured session before applying UI or writing. A stale result is `stale_session`, not a successful save.
- **Same-node context changes**: a reused `<video>` can change from Watch to Miniplayer (or another context) without changing its video ID. `startProcessingSession()` must finalize that old session before putting the replacement in `activeProcessingSessions`; skipping this leaves the old interval running while the Map points at the new session.
- **Durable mutation ordering**: `StorageAsync` serializes writes, batches and deletes within one runtime, and reads wait for the current mutation tail. This prevents an in-flight save from finishing after a replacement save/delete or merging an older completion history. Import batches re-read and merge inside that queue; delete/restore operations also recheck the expected `timeWatched`. It is not a distributed compare-and-swap: separate tabs still require IDB/GM reconciliation and can briefly disagree.
- **Exports are snapshot captures, not revision equality**: `storageCacheRevision` is a cache-invalidation signal, not a durable database revision. `getCompleteVideoSnapshot()` reserves the durable queue only for the serialized IDB rows and fresh GM inventory, then parses/merges after releasing it; a same-tab save therefore occurs before or after the capture instead of aborting it. Do not restore the old keys-plus-thousands-of-`Storage.get()` loop or compare the global cache revision after capture.
- **Tombstones are ambiguous across tabs**: a GM tombstone with a surviving IDB record must not delete that record; reads never issue a second delete after observing IDB absence, and explicit writes re-read before attempting marker repair. Once an IDB delete commits, finish GM cleanup even if the session guard becomes stale, otherwise the mirror can resurrect the record; tombstone-backed deletions must broadcast both fallback presence and deletion state.
- **Complete enumeration is fail-closed**: `keys({ requireComplete: true })`, `rawKeys()` and complete snapshots use strict IDB row validation and must reject when `GM_listValues` is missing, errors, or returns a non-array while GM storage APIs exist. A listed GM key that cannot be read is not a confirmed absence. A supported IDB that has not completed an inventory is also unknown, not empty. Complete inventories must not seed from the bounded LRU.
- **The LRU is not a storage inventory**: exact script usage must use a complete durable snapshot. A failed usage calculation or unavailable `navigator.storage.estimate()` must render an unknown/error value instead of returning and caching `0`, which would misreport a large database as empty. Storage mutations invalidate the usage cache.
- **Storage provider operations are bounded**: all GM reads, writes, deletes, listings and batch probes use timeouts/overall deadlines so a stalled userscript-manager promise cannot hold initialization, settings, migration, a durable queue or a backup open indefinitely; timed-out mutations quarantine their key until a successful read.
- **Pre-migration backups must be persisted**: `opened` only means a blob tab was opened. Structural migration may continue only for `shared`, `saved`, `downloaded` or `copied` backup statuses.
- **Backend read errors are not absence**: a failed IDB read with no confirmed GM record must reject strict reads; callers must not turn an unavailable primary into a new record or resume from zero.
- **Fallback writes are newest-wins**: before replacing a GM mirror, compare `timeWatched`; a newer mirror is preserved and returned as the canonical session record.
- **GM deletion capability**: when a manager lacks `GM_deleteValue`, the script writes an explicit GM tombstone sentinel instead of a bare `null`; the normal metadata grant uses `GM_deleteValue`.
- **Hot reload ownership**: every initialization stage must call `assertActiveInstance()` after awaiting external work. The replacement `window.__YPP__` object is the ownership token; a detached promise must not create observers, modals or backup timers. Same-version reinjection intentionally destroys and replaces the old instance. Runtime toasts and recovery actions are tracked separately so teardown cancels their timers/listeners without invoking destructive callbacks.
- **Grid item ownership**: a virtual item that is evicted must dispose its row store. The same applies to rebuilt toolbars, overflow menus and toasts; attaching a listener to a node without a lifecycle store retains detached UI until page unload. `updateFooterButtons()` rebuilds the footer from scratch, so it must dispose the previous render's store *before* removing the containers; `renderStorageDamageNotice()` does the same because `setInnerHTML()` replaces every child of the notice.
- **Explicit listener stores**: `createElement()` defaults to `store = null` and `addDisposableListener()` falls back to `GlobalDisposables`, so omitting `store` silently promotes a short-lived node to a page-lifetime retention. Any listener on a node owned by a modal, footer, row, display or transient toast must pass that owner's `DisposableStore`.
- **Forwarding a store is part of the contract**: a builder that accepts a `store` and then calls another builder must pass it through. `createRangeFilter()` took `store` as a parameter but dropped it when creating its `createCustomDropdown()`, which defaulted to `GlobalDisposables` - two stores plus an expanded dropdown's `document` capture listener per modal open, none released until page teardown. When adding a parameter to a UI builder, document it in the JSDoc and grep every nested builder call for it; a store that is accepted but not forwarded is indistinguishable from a leak at the call site.
- **A rebuild must release what it drops**: `updateFooterButtons()` removes `#ypp-playlist-area` and re-creates it, so its `ypp-selection-changed` listener must live in that rebuild's store. Tracking it through module-level variables is not enough - the next rebuild overwrites them and the detached node can no longer be reached by any cleanup path. Same rule as `Grid item ownership`, one layer up.
- **Disposing a store is not unregistering it**: `ModalDisposables`/`GlobalDisposables` are `Set`s of store objects, so `previous.dispose()` empties the inner set but leaves the outer entry (and its captured closures) in place. Call `store.remove(previous)` before disposing it.
- **Toast fades must be disarmed by the action**: a toast created with an explicit duration has its removal scheduled at construction, before any click. An async `keepOpenOnFailure` action must clear that armed timer when it starts, or the toast disappears mid-operation. A fade requested while `_yppActionInFlight` sets `_yppFadePending`, which must then be *read* - re-arming the fade after the grace period rather than dropping it.
- **Disposers self-retire**: `addDisposableListener()` returns a disposer that unregisters itself from its store. Handing back the closure while leaving it in the store keeps the target element reachable for as long as the store lives. Keep that behaviour when adding new registration helpers.
- **Never rebind the callee of a closure into itself**: the self-retiring disposer was written as `let dispose = removeListener; const self = () => { dispose(); store.remove(self); }; dispose = self;` - the last line made `dispose()` call `self()`, so every disposal threw `RangeError: too much recursion` and silently skipped the actual `removeEventListener`. A self-removing closure must call a **differently named** helper, and `DisposableStore.clear()` iterates a **snapshot** (`[...this._disposables]`) because each disposer deletes itself mid-iteration. Regression-tested; a broken disposer fails *silently* inside `clear()`'s `try`/`catch`, so it can ship unnoticed.
- **Queues must be drainable**: `isBatchProcessing` is the guard that schedules `processBatch()`. It must be released wherever the queue is emptied (`cleanup()`, `clearCache()`) and released from a `finally`, never from a branch an exception can skip. A per-item `try`/`catch` is required because context resolution reads the DOM and YouTube recycles grid/Shorts nodes between enqueue and drain; log that path as recoverable (`logWarn`) so it does not feed the global error tracker.
- **Observed elements need an explicit release**: the grid `ResizeObserver` must be disconnected whenever its container leaves the DOM (`disconnectVirtualScrollerObserver()`), not only when the modal closes.
- **Display ownership**: playback split-button/manual-save listeners belong to a per-display `DisposableStore`, not `GlobalDisposables`; destroy the store before removing a display node. Preview debounce markers and delayed gradient repaints must carry an instance/session token so a hot reload or context handoff cannot mutate the replacement UI.
- **Saved-video render generations**: `savedVideosModalGeneration` protects modal lifetime, but concurrent refreshes within one modal also need `savedVideosRenderGeneration`. Ignore stale results after every storage await and destroy a late `VirtualScroller` instead of attaching it to a newer render.
- **Body scroll ownership**: Settings and History may overlap while Settings hides History. Use the shared owner set (`acquireBodyOverflow`/`releaseBodyOverflow`) so closing one modal does not restore `body.style.overflow` while the other still owns the lock.
- **Thumbnail probe**: the visible `<img>` is the probe and fallback target. A hidden probe image doubles network work; do not require `isConnected` before assigning a URL because virtual rows are built before insertion.
- **Focus ownership**: when Settings hides History, only the top modal handles Escape/Tab. The History key handler yields while `settingsModalCleanup` is active, and the shared body-overflow owner restores the original value only after the last modal releases it.

## Dev tooling: pnpm (v0.0.13)

- **Single package manager**: commands are `pnpm install`, `pnpm run <script>` (`lint`, `lint:syntax`, `validate:translations`, `structure`, `structure:check`, `audit`). Do not use `npm install`/`npm run`; mixing managers desyncs lockfiles.
- **`pnpm-lock.yaml` is versioned, `node_modules/` is not**: CI runs `pnpm install --frozen-lockfile`, so any `package.json` change without a regenerated lockfile fails the build by design.
- **Zero-dependency lockfile is expected**: the repo ships no npm dependencies (only `node scripts/*.mjs`), so `pnpm-lock.yaml` contains just `lockfileVersion` + an empty importer. Do not delete it as "empty".
- **Pinned toolchain**: `packageManager: pnpm@11.20.0` + `engines: node>=22.13` + `.npmrc` `engine-strict=true`. With Corepack enabled (`corepack enable`), the correct pnpm activates automatically.
- **Node must be 22.13+ (CI uses 24)**: pnpm 11 loads the built-in `node:sqlite`, so on Node 20 every pnpm command dies with `ERR_UNKNOWN_BUILTIN_MODULE` — including the `pnpm store path` that `actions/setup-node`'s `cache: pnpm` runs. A workflow asking for `node-version: '20'` while pinning `pnpm@11.x` fails at the Node setup step, before `pnpm install`. Keep the workflow Node >= 22.13 (24 recommended, matches local dev) whenever the pinned pnpm is 11+.
- **The structure doc must stay reproducible**: `generate-structure.mjs` used to stamp `new Date()` into `docs/userscript-structure.md`, which made the CI staleness check fail on the calendar, not on the code (a doc regenerated yesterday is "stale" today, and every line that carries a line number makes the diff look huge). The header is now `Auto-generated from … · version X` with no date, and `--check` only reports real drift (it also normalizes CRLF, so a Windows checkout does not produce false positives). Locally: `pnpm run structure` rewrites, `pnpm run structure:check` verifies (it is part of `pnpm run audit`). In CI the doc is regenerated and committed back on `main`; on PRs the job fails with `pnpm run structure`, because a fork branch cannot be pushed from the workflow.

## Mobile support: m.youtube.com (v0.0.13)

- **Injection**: `@match https://m.youtube.com/*` (+ `live_chat` exclude) in both `.user.js` and `.meta.js`. Desktop UA hitting `m.youtube.com` redirects to `www.youtube.com/?app=desktop` (same DOM), so the new match is zero-risk on desktop.
- **URL parsing needs no change**: `parseYouTubeResource` accepts any `*.youtube.com` host.
- **DOM map**: watch exposes the same `#movie_player` + `video.video-stream.html5-main-video`, but as a top-level sticky player (`#player-container-id`), not inside `ytd-watch-flexy` (container is `ytm-watch`); Shorts reuses `#movie_player` inside `shorts-video#shorts-video` — there is no `#shorts-player`, `#shorts-container` or `ytd-shorts`. New selectors: `YTM_APP`, `YTM_WATCH`, `MWEB_SHORTS_VIDEO`, `MWEB_SHORTS_PAGE`, `MWEB_PLAYER_TIME_DISPLAY`, class `MWEB_TIME_PILL`, id `PLAYER_CONTAINER`.
- **Page type needs no change**: `detectFromURL` already returns `watch`/`shorts`/`home` from the path; the `ytd-page-manager`/`ytd-app` layers return null on mobile and fall through to it. Browse-subtype refinement stays desktop-only.
- **Navigation events differ**: mobile SPA fires `state-change` (twice per watch→watch hop), never `yt-navigate-finish`/`yt-page-data-updated`; all three are subscribed (debounced, idempotent).
- **Player API invisible through Xray (Firefox isolated worlds)**: `typeof el.getPlayerState` is `undefined` from a raw content-script world on both hosts, while `el.wrappedJSObject.getVideoData()` works. `getPlayerApi(playerEl)` helper: direct access first, `wrappedJSObject` fallback second, null otherwise. The holder is for API calls only — the element stays for DOM (`querySelector`, `closest`, `instanceof`).
- **ID-mismatch stall after SPA transitions**: the player API lags the URL (old ID), so `resolveVideoId` aborts with no retry — permanent until reload. `scheduleIdMismatchRetry` re-enqueues bounded (4 × 1s, URL-pinned, session-aware, busts the 2s player-ID cache that outlives the 1s cadence).
- **Watch display anchor tiers**: inside YouTube's own time pill (`.ytwPlayerTimeDisplayPill`, transparent 22px blend), else its flex row (needs `margin-right: auto` — the row is `space-between`), else floating over `#player-container-id`. Auto-hide/positioning stay with YouTube. Firefox mobile has slimmer chrome (no time pill/row), so it uses floating.
- **Mobile progress line**: no `.ytp-progress-bar`; the `ytProgressBar*` line (same classes as Shorts, rendered only with controls shown) is painted via the Shorts painter as fallback, desktop `.ytp-progress-bar` keeps priority.
- **Saved-videos rows**: with all actions hidden the buttons container collapses and the absolute ⋯ overflows the clipped row — container keeps `min-height: 52px` under 600px (no-op with visible actions). `data-ypp-no-actions` (all actions off/hidden and no ⋯) hides the container entirely.
- **No miniplayer / inline previews on mobile**: `ytd-miniplayer` and `miniplayer-is-active` never appear (sticky player persists); desktop preview containers absent (`ytm-video-preview-portal` is tap-navigated). All getters return null and callers are null-safe, so these contexts stay dormant.
- **Small screens**: saved-videos modal fits via the 600px media query; toasts cap at 300px; floating button defaults off.

## Save-clock vs player-API clock + GM probe timeout (v0.0.13)

- **A legitimate element `currentTime` of `0` is data, not a missing value**: `videoEl.currentTime || api.getCurrentTime()` treated `0` as absent and persisted the player-API clock, which on livestreams lives in a different coordinate space (observed `watchProgress: 6121747`, modal showed "Progress 1700:29:07"). Resolve both clocks with explicit finite-number checks (`0` never triggers the API fallback); wrap API reads so a throwing getter degrades to "no fallback" instead of an exception.
- **Never persist a time that overshoots the known duration**: if `currentTime > duration * 1.05 + 1`, reject the save as `implausible_time`. Both new reasons (`implausible_time`, `element_reset_unconfirmed`) count toward the silent-failure toast like the other indicative save reasons.
- **A `0` report with known progress is a reset, not a save**: when the element reports `< 1 s` while `dataset.lastSavedTime`, `session.savedData.watchProgress` or `cachedSavedData.watchProgress` exceeds `PERSISTENCE_RESCUE_MIN_SEEK_S` (10 s), reject as `element_reset_unconfirmed` instead of clobbering real progress. Manual saves bypass this (explicit user intent); the tick's `isResumePending` early-return already shields the pre-seek window.
- **Except when playback never began**: if the session never saw the element past 1 s (`session.sawPlayback`, reset only when it advances) and the element is paused or has no metadata (`readyState < 1`), a `0` report means the video is sitting at its start position — user paused it before starting it, nothing loaded yet. Nothing was lost and there is nothing to persist, so `saveStatus` returns the benign `awaiting_first_playback` instead: no `element_reset_unconfirmed`, no entry in the silent-failure toast. Once playback advances (or a save commits), the reset branch applies again.
- **The save-blocked toast fires once per reason per session** (`session.reportedSaveBlocks`): before this, the 8-consecutive-blocks counter reset after every toast, so a reason that never cleared (element stuck at 0, storage blocked) produced a new toast every 8 s for the whole session.
- **A slow/unreadable GM mirror must not veto the IndexedDB write**: the per-write `getGMFallback` probe (5 s timeout) used to throw before the IDB commit, losing the save. It now only warns; the IDB commit proceeds, the read path keeps IDB on ambiguous tombstones, and the next write re-probes. Verified live by delaying `GM_getValue` 7 s: `set()` returns success and IDB holds the new value (previously `storage_error` + lost write).
- **Test-key hygiene**: keys starting with `ypp_` are non-video keys (`isNonVideoStorageKey`) and go straight to GM, bypassing `StorageAsync.set`. Live storage tests must use video-shaped keys (e.g. `dQw4w9WgXcQ`); `ypp_test_*` silently tests the wrong path.
- **Live dual-clock model**: the element clock (`videoEl.currentTime`/`duration`) is DVR-window-relative and slides; the player API clock (`getCurrentTime()`/`getDuration()`) is stream-start-based and grows unbounded (50-day live: `46790 s` vs `4365163 s`). Never mix them into one position: `watchProgress`/`lengthSeconds` stay window-relative (modal display, progress bar), while `liveAbsoluteTime`/`liveAbsoluteDuration` carry the absolute reference for resume mapping only.
- **Resume mapping is window-aware**: target = `savedAbs - max(0, apiDurNow - elDurNow)`, tolerance ±5 s, clamped to `[0, elDur - 1]`. Out-of-window (fell off the left, absurd future, unusable clocks) returns null and the seek is skipped — the tick keeps saving the live edge so the record self-heals. `forceResumeTime` and completed records bypass the mapping (explicit intent wins).
- **Legacy live records (no absolute fields) use age + liveness**: tick saves keep `timeWatched` fresh while the tab is open, so an old `timeWatched` proves a previous browsing session. Older than `LIVE_LEGACY_STALE_MS` (2 h) → skip (rejoin live edge or start the VOD); fresh records keep the legacy seek (the window barely moved). This is what makes the fix work on the first visit after updating from ≤0.0.12-7.
- **Live→VOD conversion**: the timeline shape decides the branch — API duration more than `LIVE_WINDOW_DRIFT_S` (30 s) ahead of the element duration means a live DVR window (window mapping); otherwise the timeline is fixed and the VOD position is `elDur - (savedLiveAbsDur - savedLiveAbs)`, because the VOD ends at the stream end. `candidate === elDur` (user was at the live edge) clamps to the last second; negative candidates (fell off the retained range) skip the seek. A missing `liveAbsoluteDuration` falls back to using the absolute offset directly when it fits the VOD.
- **Live saves show a DVR position, not a wall clock**: YouTube starts a live at its live edge, and that edge sits ~12:59:50 into the DVR window of a multi-day stream, so `watchProgress` (and the modal row) shows that offset. It is the only meaningful position inside the window; `liveAbsoluteTime`/`liveAbsoluteDuration` carry the absolute reference used for resume. Do not "fix" this by storing the API clock in `watchProgress`.
- **Ended lives degrade gracefully**: when the stream becomes VOD, `apiDur == elDur` so the window start is 0 and the mapping reduces to the saved absolute position. Records saved before this change have no absolute fields and use the legacy window-relative seek.
- **Large-string harness transmission corrupts**: pasting multi-KB base64 through tool calls can silently duplicate/drop segments (observed: 7870 chars stored for a 3935-char chunk; eval `SyntaxError` on byte-different assembly). For live validation, gzip the patch set, transmit ≤4 KB, and compare a djb2 hash + length in-page against the node-computed values *before* evaluating.

## Session-scoped latches & selector interpolation (v0.0.13)

- **`isUserSeeking` is a bounded latch, not a permanent flag**: it is set on a user `seeked` (never on a script seek, which goes through `_scriptSeekPending`) and cleared by a session-scoped timeout after `USER_SEEK_HOLD_MS` (1.5 s). Every new user seek re-arms it via a `_userSeekToken` guard, so a scrub does not extend forever; the timer is a `createSessionTimeout` and dies with `finalizeSession`. Do not reintroduce a latch with no release path: the persistence rescue (tick), the rebound re-seek (after resume) and the resume retry all check it, and one stuck `true` silently disables all three for the session.
- **The anti re-seek guard is per context set** (`RESUME_REAPPLY_GUARD_CONTEXTS` = watch/shorts/miniplayer): a session rebuilt after a mid-roll ad must not re-apply the saved seek when playback is already at/past it. `preview` and `live` are deliberately outside the set — their resume paths were never guarded and are left untouched. `forceResumeTime` always wins (the guard returns `false`).
- **Never interpolate an unvalidated id into a CSS selector**: `AdDetector.isVideoIdAnAd` builds `a[href*="…"]` / `ytd-thumbnail[video-id="…"]` from a video id. A quote or bracket throws `SyntaxError` on every call — the catch fails open (treated as "not an ad") and spams the log each tick. Ids are validated against `VIDEO_ID_PATTERN` first (shared with `parseYouTubeResource`); note `CSS.escape` is NOT a substitute, it escapes identifiers, not the contents of a quoted attribute value.
- **`resetProgressBarGradient(type)` scopes its sweep**: `shorts` skips the `#movie_player` scan (a Shorts context owns no movie player), while watch/miniplayer keep the full `resetTargets` list because mobile watch paints the Shorts `ytProgressBar*` line. Both NodeList lookups run through `DOMHelpers.get` with a 250 ms TTL; that cache is what makes the per-tick call cheap, so do not replace it with a fresh `document.querySelectorAll` — and remember a cached static NodeList cannot see elements mounted inside the TTL (harmless for a reset, fatal for a lookup that must be fresh).

## Ad lifecycle: the tick must not mistake an ad for a context mismatch (v0.0.13)

- **Root cause of the dead tracking during ads**: `RouteContextResolver.isContextLocked()` answers `false` with `canProcessFailed(within_ad_container)` while an ad runs, and the tick evaluated that lock *before* its kill switch. The 3-tick mismatch tolerance then finalized the session as `context_mismatch`, so the `waitForAdClear()` branch at the kill switch — the code that exists exactly to re-enqueue after an ad — was unreachable. Saving only came back when something else mutated the DOM (YouTube reassigning `src`, a navigation).
- **The fix keeps one source of truth**: the tick computes `isAdUnlock = !isLocked && AdDetector.isNodeWithinAdContainer(videoEl)` only when the context is already unlocked (a healthy tick pays nothing) and treats that as "locked", so the ad flows through the regular kill switch: finalize reason `Ad detected` + `VideoObserverManager.waitForAdClear(videoEl, type)`, which polls (1 s) plus `timeupdate`/`play` and re-enqueues when the ad clears. The kill switch reuses that same scan (`isCurrentlyAd ?? (isAdUnlock || …)`), so the unlocked tick costs exactly one scan.
- **Don't "simplify" this away**: if the ad ever stops being treated as a definite state (e.g. moving the check back after the lock, or making `isContextLocked` lie in the other direction), the session dies again with the wrong reason and the recovery monitor is never scheduled.

## Init must never wait on the network (v0.0.13)

- **The remote translations file is an enhancement, not a precondition**: `loadTranslations()` tries two URLs with a 5 s timeout each (up to 10 s) and fetches ~1.25 MB of every language, while the script already embeds `FALLBACK_TRANSLATIONS` — which contains **only `en-US`**, so no other language can be validated locally. It used to be awaited inside `Promise.all` with the settings load, so a blackholed network froze the whole script: no observers, no tracking, no UI.
- **Current shape**: init awaits only the local settings read, paints with the embedded fallback, and applies the remote payload in a `.then()` guarded by `isInstanceActive()`, re-validating the language with `resolveStartupLanguage()`. If you touch this, keep the fallback synchronous and the swap idempotent — `t()` cascades to `FALLBACK_TRANSLATIONS` only while `TRANSLATIONS` is empty.
- **`loadTranslations()` resolves with the embedded `LOCAL_FALLBACK` when the network fails**, so "a payload arrived" is NOT "the remote catalog arrived". The guard is an identity check (`payload.TRANSLATIONS !== FALLBACK_TRANSLATIONS`); anything that makes that check true for the local fallback re-opens the bug where a stored language is discarded and overwritten with `en-US`.
- **Language resolution has two modes on purpose**: while no remote catalog has been applied (`remoteTranslationsApplied === false`), `setLanguage()` and the startup resolver **trust** the requested language, because a language missing from both sources proves nothing yet. Once a catalog lands, the normal validation applies and a stale stored language is corrected (and persisted) through `resolveStartupLanguage()`. Do not "simplify" the two modes into one check: with only `en-US` embedded, a single unconditional check resets every non-English user.
- **`startupLanguageApplied` exists to break a real race**: the translations `.then()` can correct the language before the startup block finishes writing `cachedSettings.language`. It is declared before the handler is registered (reading it from the handler before the `let` evaluates would be a TDZ `ReferenceError`), and the startup block skips its own assignment/save when the correction already ran.
- **Known offline limitation (by design)**: with no remote catalog the language list in the settings modal only contains the embedded `en-US`, so a non-English user sees a single English option while their language stays active. Fixing it needs a name source for codes absent from `LANGUAGE_FLAGS`; the strings still cascade to the embedded fallback in the meantime.

## Finishing a video is not an element reset (v0.0.13)

- **A finished video drops the element clock to `0`, and that is not a failure**: on the ended screen YouTube resets `videoEl.currentTime` (and may unload the media, leaving `duration` unusable) while `dataset.lastSavedTime` / `session.savedData.watchProgress` still hold the near-end position. The reset guard used to answer `element_reset_unconfirmed` on every tick: a "Save blocked" toast after 8 blocks and a Persistence Rescue that sought back to the end, which ended the video again and reset the clock to `0` — an endless save/rescue loop.
- **The completion zone alone cannot prove the end when ticks were throttled**: a background tab throttles the save interval to ~1/min, so the last save can sit at 92 % of the video (observed: `16:34` of a `17:59` video) when playback actually finished. The `staticFinishPercent` threshold (95 %) legitimately rejects that as a reset, so the completion zone cannot carry the decision on its own.
- **`session.naturalEnd` is the reliable signal**: a per-session `ended` listener sets it and persists the completion while the element clock still reports the end (`saveStatus` with `expectedSession`, one retry if a tick save was in flight). It is independent from `videoEl.ended`, which the reset to `0` clears. `session.knownDuration` remembers the largest duration seen while the media was loaded, because the ended screen unloads it.
- **Signals that mark the natural end**: `videoEl.ended`, `session.naturalEnd`, `isPlayerReportingEnd(player)` (`getPlayerState() === 0`, still ENDED after the clock reset), `session.savedData.isCompleted`, or a known progress inside `isProgressInCompletionZone(progress, duration)` (same `staticFinishPercent` threshold `internalSaveVideoGeneric` uses, 1 s tolerance; the duration falls back to `session.videoInfo.lengthSeconds` / `session.knownDuration` / `session.savedData.lengthSeconds`). Any of them makes `saveStatus` return the benign `playback_completed_reset` (outside `indicativeReasons`, one `logInfo` per session through `session.completionResetLogged`) and keeps the known progress.
- **The rescue is gated by the same state**: `rescueDue` requires `!videoEl.ended`, `!session.naturalEnd`, `!isPlayerReportingEnd(player)`, `!savedData.isCompleted` and `!isProgressInCompletionZone(...)`. Do not remove those conditions: seeking a completed record to its own end only replays the last seconds and reproduces the loop.
- **The session is intentionally not finalized on `ended`**: YouTube's replay restarts playback on the same `<video>` without a `src` mutation, and the observer only re-enqueues on `src`/childList changes. The session stays alive, ended ticks return the benign reason, and normal saving resumes as soon as `currentTime` moves past 1 s (`completionResetLogged` is re-armed there, and `naturalEnd` is cleared only when the element is playing more than 5 s below the known end, so the ended element itself never clears it).

## Redundancy refactor invariants (v0.0.13)

- **Never pass a `const` function reference to a factory before its declaration**: a factory that stores its callback for later (e.g. `createClearSelectionButton(store, refreshPlaylistState)`) evaluates it while the arrow is still in the temporal dead zone (`ReferenceError`). Pass a thunk (`() => refreshPlaylistState()`); function declarations are hoisted and need no thunk.
- **`commitImportedEntries()` returns four counters with different meanings**: `writtenCount` (batch writes), `rereadSkippedCount` (re-read merge rejected the incoming record), `batchSkippedCount` (`setMany` merge skipped) and `unwrittenCount` (`refreshed - written - batchSkipped`, only meaningful when `success === false`). The JSON importer adds `reread + batch + unwritten` to `skipped`; the FreeTube importer adds only `reread` to `skippedCount` and `unwritten` to `failedCount`. Do not collapse them into one "skipped" field: doing so silently changes both toasts.
- **Shared helpers cannot log with a dynamic module name**: `audit-lint` W02 rejects `logError(variable, ...)`. `commitImportedEntries()` wraps the re-read failure in an `Error` whose message names the key (`{ cause }` keeps the original) and lets each caller log with its own literal module name.
- **`isSessionStale(videoEl, null)` is `true` on purpose**: it treats a missing session as stale. Sites that previously checked only `session.isFinalized` and relied on `null` meaning "nothing to do" must keep their own `session &&` guard or verify that returning early is equivalent. The helper replaced only the exact `activeProcessingSessions.get(videoEl) !== session || session.isFinalized` forms (and the positive `=== … && !isFinalized` form).
- **`_clearRenderedState()` forgets, it does not dispose**: it clears `renderedItems`, `renderingItems` and `renderingVersions` only. Callers must dispose first: `updateItems()` disposes orphan DOM nodes found in the spacer, `refresh()`/`destroy()` call `_disposeRenderedItem()` for every tracked value. Calling the helper alone leaks detached item resources and skips `onItemDispose`.
- **`cancelPendingDisplayClear()` deletes the timeout it cancels**: `scheduleDisplayClear()` calls it before installing the new timer, so the map never holds a fired or replaced id. Replacing the helper with a bare `clearTimeout` without the `delete` reactivates the stale-timeout path the refactor removed.
- **The focus trap keeps DOM order across scopes**: `trapTabFocus(event, scopes)` filters disconnected scopes, concatenates their focusables in the order given, then filters by `offsetParent !== null`. Swapping the order (e.g. footer menu before the video list) changes which element receives focus on wrap.
- **`ensure('watch')` deletes the miniplayer display on purpose**: `destroy('miniplayer')` is called unconditionally inside the watch branch because `destroy()` is what deletes `displayIdentity.get('miniplayer')`. Guarding it with `if (miniplayerTimeDisplay)` looks like a free optimization but leaves a stale identity: `clear()` starts with `matchesIdentity()`, which returns `false` when the stored identity belongs to a different element, so every later miniplayer clear would be silently skipped. The call is cheap after the first one (`getDisplay()` is already `null`, `disposeDisplayNode(null)` returns immediately), so the repeat per save tick costs a WeakMap lookup plus a `clearTimeout`, not a rebuild.
- **`PENDING_VIDEOS_SWEEP_THRESHOLD` must stay above `enqueueVideo`'s body**: it is read while `pendingVideos` is being filled, which happens during the same evaluation pass that declares the module constants. Moving it down with the modal/UI constants (where it used to live, next to `RECALC_MIN_ANIMATION_MS`) leaves it in the temporal dead zone for any enqueue that runs before the declaration is evaluated.
- **`logRoutingDecision()` drops absent fields, it does not default them**: the payload is rebuilt from `ROUTING_DECISION_FIELDS`, so a field that is not in that list is discarded even when the call site passes it. Add new routing attributes to the list; also remember `undefined`/`null` values are omitted rather than logged, which is what keeps the payload shape stable.

## Toast layout with actions (v0.0.13)

- **`.has-actions` is derived, never carried over**: `showFloatingToast()` toggles it after computing `actions`, because a reused `persistent` toast keeps its classes across `setInnerHTML(toast, '')`. Adding the class only when the toast is created leaves a later plain message rendered with the action layout.
- **The action layout relies on wrapping, not on shrinking the message**: the message `<span>` gets `flex: 1 1 100%` and the action row `flex: 1 1 100%`, so buttons always occupy their own row. Removing those basis values brings back the original bug: the inline buttons squeeze the text column until `overflow: hidden` clips it (most visible with two long localized labels, e.g. Spanish "Descargar copia de respaldo" + "Deshacer").
- **`.ypp-toast` is `content-box`, `.ypp-toast.has-actions` is `border-box` on purpose**: the plain toast caps content at 300px and the padding is outside it. The action layout must include its larger right padding (44px, reserved for the pinned close button) in the viewport cap, otherwise the toast overflows the left edge on narrow phones.
- **`min-width: 0` + `overflow-wrap: anywhere` on the message span** is what allows unbreakable strings (URLs, file names) to wrap instead of being clipped by the toast's `overflow: hidden`.

## Hot-path optimizations (2026-12-06)

### Theme memo and `applyTheme`

`isYouTubeDarkTheme()` memoizes its `getComputedStyle()` result for 1 s because the progress-bar color calls it on every save tick. `applyTheme()` is the reaction to the actual `dark` attribute change: it must call `computeYouTubeDarkTheme()` (bypassing the memo) and replace the cached value. Otherwise a theme toggle inside the memo window would re-apply the previous theme and no further event would correct it.

### Paused tick skip

`sessionTick` returns before `PlaybackController.saveStatus()` when the element is paused, not seeking, and the clock did not move. The kill switch (ad, id change, hidden miniplayer/preview ghost) still runs first. A seek made while paused changes `currentTime`, so it still reaches the save; manual saves use their own path and are unaffected.

### Save in flight

A tick backs off while `session.isSaving` (10 s cap measured from `saveStartedAt`). This only avoids duplicated pre-save checks: `saveStatus()` remains the authority that rejects concurrent writes, and `finalizeSession()` still clears the interval.
