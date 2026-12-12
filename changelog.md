
# Changelog

## 0.0.13-1

### Fixed

- **Async failures in the delayed Settings menu and the auto-backup check escaped error handling**: the `document.body`-missing branch of the ⚙️ menu command used a synchronous `try/catch` around `showSettingsUI()`, so a rejected promise never reached the `catch` (the adjacent history handler had already been fixed for this exact pattern). `checkGitHubBackup()` read its settings with an unguarded `await Storage.get()` and was invoked with `void` / from `setInterval` without a rejection handler, so a failed read aborted the whole backup cycle and surfaced only as an unhandled rejection. The menu now uses `.catch(logWarn)`, the backup check logs and returns early when settings cannot be read, and a synchronous throw from `indexedDB.open()` is logged like its asynchronous counterpart instead of only rejecting.
- **Saved-videos search lowercased the query once per item**: `filterItems()` recomputed `currentSearchQuery.toLowerCase()` inside the per-row `.filter()`, so a refresh over thousands of records did thousands of identical string operations. The normalized query is now computed once before the filter chain; behavior is unchanged for empty/null queries.
- **Two metadata/network failures were silent**: `fetchInnerTubeJson()` returned `null` without a word when `ytcfg` or its API key/context was missing (the only logged path was the fetch itself), and `getCascadedVideoInfo()` defaulted `author` to "Unknown" before `finalizeInfo()` validated it, so a complete waterfall failure looked healthy. Both now emit a `logWarn` naming the affected video/endpoint.
- **Two floating async calls had ineffective error handling**: the fixed-time replay path called `PlaybackController.resume()` without `await`/`.catch` (it self-catches today, but any throw before its `try` would have been silent), and the preview fallback used a synchronous `try/catch` around `processMediaVideo()`. Both now attach `.catch(logWarn)`.
- **Duplicate history button after a script re-injection**: the per-context time display was only tracked in memory, so a second instance (hot reload, two installed copies, or sandboxed realms that cannot share `window.__YPP__`) injected a second button group next to the first one. `ensure()` now adopts an existing display by its id before creating a new one, the same way Shorts already reuses `.ypp-shorts-time-display`. The adopted node keeps updating, and if its owner is torn down the remaining instance rebuilds it with fresh listeners.

### Changed

- **Grid view no longer offers collapse while "Always expand items" is on**: every card was rebuilt expanded, but it still showed the chevron bar, and a click anywhere on the card collapsed it until the next refresh. The chevron trigger and the click-to-collapse handler are now skipped while the option is active, and the card clips its content to the rounded bottom corners the chevron used to cap. Turning the option off restores both.
- **Steady-state work per tick is reduced without changing save decisions**: the 1 s session tick could overlap a save that was still in flight and repeat the ad/context/player-id checks for a result `saveStatus` already rejects; a tick now backs off while a save is pending (with a 10 s cap so a hung save cannot freeze the session) and skips the save pipeline while the element is paused with no clock movement, keeping the kill switch (ads, id changes, hidden miniplayer/preview ghosts) active. The paused skip still lets a seek made while paused through because it changes the clock.
- **Repeated hot-path probes are memoized or throttled**: `isYouTubeDarkTheme()` cached its `getComputedStyle()` result for 1 s (`applyTheme()` bypasses the memo on a real theme change), `saveStatus` passes its already-resolved liveness to the progress-bar painter instead of re-probing the DOM and player API, Watch/Preview mutation handlers skip `querySelector('video')` for added nodes without element children, and repeated context-lock/ad warnings are limited to one per reason every 2 s instead of flooding the console during an ad.
- **Remaining hot-path cleanups**: `resolveContext()` now resolves every context root in a single ancestor walk instead of up to five `closest()` searches per call, the per-second progress message reuses its SVG icon node and only updates the trailing text, and the preview watchdog performs the cached preview lookup before the miniplayer visibility probe (which may force layout).
- **The saved-videos list read 2,000 records one by one and blocked on a storage snapshot**: `loadVideoItems()` called `Storage.get()` per key (each with its own initialize/queue/revision checks), and `initVirtualScroller()` awaited the full storage-usage calculation before creating the scroller. Measured on youtube.com with 2,001 records: 663 ms in `loadVideoItems`, ~730 ms to the first rendered row (`filter`/`sort`/`build` together were ~2 ms). The list now consumes the existing `Storage.getCompleteVideoSnapshot()` (one queued cut, one backend inventory), the usage indicator fills in asynchronously, and the virtual scroller yields to the event loop between entries so a batch is no longer one long task. Same dataset: `loadVideoItems` 43 ms, first row 130 ms.
- **The session fallback watchdog kept re-checking after the session was already saving**: it now clears itself as soon as a real save succeeded (`session.hasRealSave`); the fallback exists for sessions that never start, not for ones that already proved they are alive. Measured on youtube.com: with 4 saves in 5 s the fallback telemetry dropped to the two startup events (retry + first watchdog) before the first save.
- **Userscript metadata did not declare the hosts reached through `GM_xmlhttpRequest`**: `@connect` is now set for `raw.githubusercontent.com`, `cdn.jsdelivr.net` and `api.github.com` (translations cache and GitHub Gist/repo backup). Without it Tampermonkey asks for confirmation and ScriptCat/Violentmonkey can block the requests.
- **Removed the write-only batch storage cache**: `cachedBatchStorageData` / `isBatchStorageCacheValid` had no readers once the saved-videos list moved to the complete snapshot; their assignments across the storage layer are gone, keeping the quarantined-record deletes they guarded.
- **Per-tick debug logs no longer build strings that are thrown away**: with `level = L.silent`, `logLog`/`logInfo` are no-ops but their template literals and `SessionTelemetry` payloads were still evaluated every tick. The hot messages (`formatTime()` in `saveStatus`, the telemetry merge) now pass thunks, which `resolveArgs()` evaluates only when logging is enabled. `logWarn`/`logError` are unchanged.
- **`AGENTS.md` no longer describes a dependency that was removed in 0.0.13**: it still listed `YouTube-Helper-API.js` as an `@require` and the YTHelper global as an always-present instance, which could lead a future agent to reintroduce the upstream tick error. It now states there is no external runtime dependency, marks the YTHelper metadata level as optional, records mobile-site coverage and refreshes the stale line count.

## 0.0.13

### Fixed

- **Auto-cleanup toast clipped its own message**: while the toast offered both "Download backup" and "Undo", the buttons stayed inline and squeezed the text column until it was cut off (and long unbreakable strings overflowed the toast). A toast that renders actions now gets a `has-actions` class: the message takes its own row, the buttons wrap onto a second row with the close button pinned to the corner, and the width is capped to the viewport so nothing leaves the screen. Non-action toasts keep their previous look, and long strings wrap instead of being clipped.
- **The console flooded with `[DOM Error] Script error.`**: the global `error` tracker attributed every source-less event (cross-origin frames, browser internals) to Playback Plox and re-logged identical messages on every occurrence. Errors are now logged only when the event `filename` or its stack identifies this script, and each distinct message gets 5 console lines per minute; the capped `_errorLogs` history is unchanged. The same budget covers `unhandledrejection`, whose "no stack" branch no longer logs unattributable reasons. Genuine Playback Plox errors keep their full message and stack.
- **Startup no longer depends on the translations network, and a stored language survives it**: `initializeGlobal` awaited `loadTranslations()` inside `Promise.all` — up to 10 s (two CDNs × 5 s) with no observers, tracking or UI, downloading ~1.25 MB even though `FALLBACK_TRANSLATIONS` is embedded. Init now paints with the embedded fallback and applies the remote payload when it lands. A failed fetch resolves with that same embedded fallback, so "a payload arrived" is no longer confused with "the remote catalog arrived" (identity check against `FALLBACK_TRANSLATIONS`), and the stored language is trusted until a real catalog is applied — then validated and corrected once. A saved `es-ES` is no longer reset to English at startup or overwritten when the request fails. Verified live: init in ~28 ms with both URLs timing out, `es-ES` kept, and Spanish strings within 150 ms when the payload lands.
- **An ad killed the session with the wrong reason and the recovery never ran**: `isContextLocked()` unlocks while a video sits inside an ad container, so the tick ended the session as `context_mismatch` after the 3-tick tolerance instead of reaching the kill switch that calls `waitForAdClear()` — progress saving stayed dead until the next DOM mutation or navigation. The tick now checks the ad state when the context is already unlocked and routes it through the ad branch (correct reason, recovery monitor scheduled). Verified live: finalize reason `Ad detected` on the first tick and the session rebuilt itself within ~1.5 s of the ad ending; a healthy tick pays no extra scan.
- **One user scrub disabled every recovery seek for the rest of the session**: `isUserSeeking` was set to `true` on the first user `seeked` and no path ever cleared it, so the persistence rescue, the rebound re-seek and the resume retry all stayed disabled after a single scrub. The latch is now a bounded event: it is re-armed on every user seek and released by a session-scoped timeout after `USER_SEEK_HOLD_MS` (1.5 s, cleaned up with the session by `createSessionTimeout`).
- **Every mid-roll ad re-applied the resume in watch/shorts**: the anti re-seek guard only covered `miniplayer`, so a session rebuilt after an ad seeked backwards and toasted "Resumiendo en…" on each ad. `shouldSkipResumeForActivePlayback` now covers `watch`, `shorts` and `miniplayer`; previews and live sessions keep their previous path.
- **A malformed video id threw a `SyntaxError` per tick**: `AdDetector.isVideoIdAnAd` interpolated the raw id into CSS attribute selectors (`a[href*="…"]`). The id is now validated against the shared `VIDEO_ID_PATTERN` (the same shape `parseYouTubeResource` uses, now hoisted out of that function) before the selector scan.
- **`resetProgressBarGradient` ignored its `type` argument and swept the document twice per call**: the parameter was dead (nine of ten call sites pass `'all'`, the tick passes the context) and both `querySelectorAll` ran outside `DOMHelpers`. The parameter now skips the `#movie_player` scan for shorts (mobile watch still keeps the full target list, since it paints the Shorts progress line) and both NodeList lookups go through `DOMHelpers.get` with a 250 ms TTL.
- **Toast spam when a video is left paused before starting it**: the element sat at `0s` while a larger progress was known, so every tick logged a blocked save and the Persistence Rescue retried forever. Three fixes: (1) a video that never leaves `0s` because playback never began is no longer reported as an element reset — `saveStatus` returns the benign `awaiting_first_playback` and nothing reaches the user; (2) the Persistence Rescue is bounded to 5 retries per session (`PERSISTENCE_RESCUE_MAX_ATTEMPTS`), re-armed as soon as the element advances past 1 s, with a single give-up log instead of an endless loop; (3) the blocked-save toast now fires once per reason per session instead of every 8 ticks. Saved progress stays protected in every branch (a real reset is still rejected and reported).
- **Finishing a video is recognized as a natural end, not an element reset**: YouTube drops the element clock to `0` (and often unloads the media) while the saved progress stays near the end, so the reset guard answered `element_reset_unconfirmed` every tick — a "Save blocked" toast after 8 blocks and a Persistence Rescue that sought back to the end, which ended the video again and reproduced the loop. The save gate now treats `videoEl.ended`, a per-session `ended` listener (`session.naturalEnd`, which survives the reset), `getPlayerState() === 0`, a completed record or a known progress inside the completion zone as the natural end, returns the benign `playback_completed_reset` once per session and skips the rescue. `session.knownDuration` keeps the last duration seen before the media unloads, and the completion is persisted even when a throttled background tab left the last save at 92 % (observed `16:34` of `17:59`), so a finished video shows no error toast, no re-seek, and still records its completion.
- **Stuck after video→livestream / livestream→livestream transitions**: on SPA navigation the player API can still report the previous video while the URL already changed, so no session started until reload or another navigation. A bounded retry now re-enqueues the video through the normal pipeline.
- **Progress-bar gradient missing on mobile watch**: the mobile progress line is now painted, with desktop behavior unchanged.
- **Overflow (⋯) button could disappear when all row actions were hidden**: the buttons container now keeps room for it on narrow screens.
- **Blank strip when all row actions and the overflow button are off**: the empty buttons container is now hidden entirely, on mobile and desktop.
- **Video tracking could die for the whole page**: a recycled grid/Shorts node could throw mid-batch and wedge the queue guard, stopping all progress saving until reload. Each item is now isolated and the guard resets reliably.
- **Modal footer and notice listeners leaked**: footer rebuilds (normal/management/playlist), the storage-damage notice and spent modal stores accumulated listeners on every rebuild. Rebuilds now release the previous store first.
- **Listeners were never detached (`addDisposableListener` recursion)**: the self-retiring disposer recursed instead of removing the DOM listener, so no tracked listener was ever actually detached. Fixed, with disposers self-retiring from their store.
- **Virtual scroller and grid observer teardown**: stale scrollers, rendered items and the grid `ResizeObserver` are now released on empty results, errors, orphaned containers and modal close; detached queue entries are swept on fast scrolling.
- **Filter dropdowns and playlist toggles leaked listeners**: range-filter preset dropdowns and the playlist selection listener now follow the caller's lifecycle store.
- **Unbounded key sets are now capped**: GM fallback/tombstone sets and playlist-name cooldowns are bounded/pruned.
- **Toast actions cut off by their own fade timer**: the pending removal is disarmed while an action runs and deferred instead of dropped.
- **Damaged storage rows are repaired, not deleted**: recoverable values are converted in place and included in listings/exports; unrecoverable ones are listed in the header with Repair and Report actions.
- **One bad record can no longer abort an export**: non-record rows are skipped and quarantined.
- **Gist backups recover from a stale gist id**: a 404 on update retries once by creating a fresh secret gist.
- **JSON import accepts near-miss files**: BOM/whitespace stripped, arrays and common wrappers unwrapped, with specific errors for HTML pages, empty files and FreeTube exports.
- **Saved-videos modal no longer resizes while loading**: skeleton is an absolute overlay with reserved list height.
- **Complete exports during active playback**: exports capture a consistent snapshot instead of failing when a save lands mid-export.
- **Storage durability hardening**: fail-closed reads/enumeration (no more confirmed `null` or partial lists from failed backends), newest-wins ordering across IDB/GM mirrors, tombstone safety, timeout-bounded GM operations, serialized durable mutations, and GM fallback when IndexedDB is unavailable.
- **Session and runtime lifecycle hardening**: stale-session guards after async work, ordered teardown on reinjection/navigation/handoffs, undo snapshots that survive partial failures, and modal/observer/toast cleanup tied to their owners.
- **Imports preserve local data**: completion histories unioned, playlist associations and protection/fixed-time fields preserved, newer local progress never replaced by older imports.
- **Watch-next markup migration**: recommendations now render as `yt-lockup-view-model`; tracking accepts the new anchors.
- **Livestream progress no longer corrupted by the player-API clock**: `saveStatus` treated an element `currentTime` of `0` as missing (`||` fallback) and persisted `player.getCurrentTime()` instead — on livestreams that clock lives in a different coordinate space (observed `watchProgress: 6121747`, shown as "Progress 1700:29:07"). The element clock now wins (explicit finite-number checks + exception-safe API reads), times overshooting the known duration are rejected (`implausible_time`), and a `0` report while a much larger progress is already known is rejected (`element_reset_unconfirmed`) instead of clobbering real progress.
- **Multi-day livestreams resume the right content**: the element clock is DVR-window-relative and slides, so a saved offset goes stale (observed: element `46790 s` vs absolute stream clock `4365163 s` on a 50-day live). Live saves now also persist the absolute stream clock (`liveAbsoluteTime`/`liveAbsoluteDuration`); on resume it is mapped onto the current window (`savedAbs - max(0, apiDur - elDur)`, ±5 s tolerance). Positions that fell out of the window skip the seek and rejoin live instead of landing on the wrong content. Records without absolute fields (older saves, VODs) keep the previous behavior, except stale legacy live records: older than `LIVE_LEGACY_STALE_MS` (2 h) while the stream is still live, resume also rejoins live edge instead of seeking a probably-stale offset (ended streams keep the legacy seek — VOD timelines don't slide).
- **A livestream that becomes a VOD no longer resumes at the live position**: the saved live offset is a DVR coordinate, so seeking it on the converted recording landed on the wrong content (e.g. 12 h into a 2 h VOD). When the stream is no longer live the saved absolute position is converted with the seconds the user was behind the live edge (`vodDuration - (liveAbsoluteDuration - liveAbsoluteTime)`, clamped); when it falls outside the retained range the seek is skipped instead of jumping to the end. Legacy records without absolute data also skip rather than seek the DVR offset on the VOD.
- **A slow GM mirror no longer vetoes the IndexedDB write**: the per-write GM fallback probe (`5 s` timeout) used to abort the whole `Storage.set` before the IDB commit, losing the save. Probe failures now only warn and the IDB commit proceeds; the mirror is re-probed on the next write and the read path keeps IDB on ambiguous tombstones.

### Added

- **Mobile YouTube support (`m.youtube.com`)**: the script now runs on the mobile site with watch and Shorts save/resume, the time display integrated into YouTube's native time pill, the progress-bar gradient painted on the mobile player, and the saved-videos modal adapted to small screens. Shorts auto-save stays opt-in, same as desktop.
- **`scripts/scope-check.mjs` (new lint gate in `pnpm run audit` and CI)**: fails on unresolved identifier references that `node --check` cannot see, such as a block-scoped `const` used outside its block.

### Changed

- **Playlist copy button no longer resizes the footer**: copy/open are now fixed-size icon buttons; feedback swaps the icon instead of the label.
- **Playlist Cancel no longer clips on mobile**: action rows wrap and dismiss controls pin to the trailing corner (RTL-safe).
- **YouTube-Helper-API.js is no longer a dependency**: (v1.1.1) it threw on every tick once the player had no video element (ads, Miniplayer teardown) and its internals are not patchable from here. Still used as an optional metadata source if another script injects it.
- **Dev tooling migrated from npm to pnpm** (`package.json` version synced to `0.0.13`).
- **CI runs on Node 24**: the Audit workflow asked for Node 20 while `packageManager` pins `pnpm@11.20.0`, which needs Node >= 22.13 (`node:sqlite`), so the pnpm cache step aborted with `ERR_UNKNOWN_BUILTIN_MODULE`. The workflow now uses Node 24 and `engines` requires `node >=22.13` / `pnpm >=11`, so the CI Node matches local development.
- **The structure-doc gate no longer fails on its own timestamp**: `generate-structure.mjs` stamped the generation date into `docs/userscript-structure.md`, so the CI check (`git diff --exit-code`) failed the day after any regeneration even with an untouched source. The header is now deterministic (`Auto-generated from … · version X`), `--check` compares in memory (CRLF-normalized, prints the first divergent line) and the Audit workflow regenerates the doc and commits it back on `main`; pull requests keep the hard failure with the `pnpm run structure` hint. `audit` now runs the new `structure:check` step.
- **Selector fallback chains use `queryFirst(root, selectors)`**: watch time-wrapper, playlist title/browse lookups and cascade title/author lookups keep identical match order with less code.
- **Visibility checks share one result per frame**: `isVisiblyDisplayed` caches per element (250ms, `WeakMap`) so tick/score/ad-scan callers pay a single reflow+style recalc.
- **Ticks skip the storage re-read when absence is already known**: the session fast-path marks `savedDataResolved`; invalidation resets it. Kills 1-2 IDB miss-reads per new video.
- **Tick pays one ad-container scan instead of two**: persistence-rescue gates its scan on cheap conditions; the kill switch reuses the same-tick result (identical decisions).
- **Ad-UI scan gated on a cheap pre-filter**: `findVisibleAdUi` first tries the same families without `:not()` qualifiers (proven superset); the full scan + visibility validation run only on hit.
- **Shared bounded-set helper in storage**: `markLocalDeletion` / `rememberGMFallbackKey` / `rememberGMTombstone` use `boundedSetAdd` (same sets, caps, eviction order).
- **Blocked-save telemetry covers the new guards**: `implausible_time` and `element_reset_unconfirmed` count toward the silent-failure toast (8 consecutive blocks), same as the other indicative save reasons. The toast itself fires once per reason per session, so a reason that never clears cannot repeat every 8 s.
- **Codebase cleanup (no behavior change)**: duplicated UI and session paths now have a single implementation each (focus traps, toolbar mode rows, playlist palette, display timers, watch-player wait, VirtualScroller eviction/reset, save-result absorption, seek application, skipped-entry summaries), JSON and FreeTube imports share one durable commit path, `isSessionStale(videoEl, session)` is the single staleness predicate (mandated after any `await` in `startProcessingSession`), dead parameters and write-only state were removed, `parseYouTubeResource` is memoized (cap 100), and the seven storage-revision retries share `storageRevisionRetryNeeded`.
- **Silent failures are now diagnosable**: `initializeGlobal`'s `setLanguage`/`setSettings` rejections and the `setFilters` queue-reset catch route through `logWarn` instead of empty `.catch(() => {})`.
- **Routing telemetry has one payload shape**: the seven `routingDecision` emits (enqueue, dedupe, start, stop, handoff and the two reject paths) now go through `logRoutingDecision()`, which drops absent fields instead of logging `undefined` and keeps a canonical key order (`decision`, `reason`, `context`, `videoId`, `toVideoId`, `sessionId`, `transitionToken`, `handoffMode`) so log lines stay comparable.
- **Player-ID cache invalidation has one entry point**: the seven `playerVideoIdCache.delete()` calls scattered across watch/shorts/miniplayer/preview src changes, the ID-retry path and the Shorts mismatch check now share `invalidatePlayerVideoIdCache(player)`, which no-ops on a nullish player (one call site deleted unguarded and could throw on a missing player).
- **`PENDING_VIDEOS_SWEEP_THRESHOLD` is declared before its reader**: the constant lived with the modal/UI constants ~4 300 lines below `enqueueVideo()`, which reads it while filling `pendingVideos`. No call reached the temporal dead zone in practice, but the ordering was a latent `ReferenceError`; it now sits at the top of the Video Observer Manager section.

## 0.0.12-7

### Fixed

- **Second clipboard fallback also copied nothing** (`copyExportDataToClipboard`): another `createElement('textarea', { value })` call used an unsupported option key, producing an empty copy on browsers without the Clipboard API. Found by the new `scripts/audit-lint.mjs` static checker.
- **Advanced-filters badge was always visible / dummy stats never hidden**: two `createElement()` calls passed `style: 'display: none;'` as a string, a key that is silently ignored - elements rendered visible instead of hidden. Converted to object-based `styles`.
- **Empty catch blocks now comply with logging conventions**: fallback-chain catches in `downloadBlobMobileSafe`, GitHub SHA lookup, FreeTube DB parser and page-type detection previously carried intent only as comments; they now emit debug-level `logLog` entries so failures are diagnosable without polluting production logs.

- **`YPP.destroy` threw `ReferenceError` - teardown never ran**: `destroy()` referenced a non-existent `cleanup` identifier, so on re-injection/hot-reload the previous instance's observers, intervals, sessions and listeners were never torn down (error swallowed by the caller's try/catch). `destroy` now performs a real teardown: `VideoObserverManager.cleanup(false)` + theme observer + global/modal stores, displays and menu commands.
- **Init guard marked `'initialized'` before bootstrap ran**: `YPP.status` flipped to `'initialized'` thousands of lines before observers/config existed; a mid-evaluation throw left an unrecoverable half-initialized state that re-injection refused to fix ("Already initialized"). Status is now set to `'initialized'` only after full setup. Also preserved `initializationPromise` after completion so a late re-invocation can't duplicate menu commands/listeners/floating button.
- **Ad recovery was dead code**: when a session was killed by an ad, `videoTypeCache` kept its stale entry, so the post-ad re-enqueue was silently dropped by the "already processed" guard. The cache is now invalidated before re-enqueue (ad recovery) and in the `context_mismatch` recovery timer via new `VideoObserverManager.invalidateTypeCache()`.
- **`handoffSession` created a zombie session blocking the real one**: it inserted an interval-less session into `activeProcessingSessions`; the same-identity guard in `startProcessingSession` then rejected building a complete session - zero progress recorded. Handoff now only finalizes; callers re-enqueue through the normal pipeline (preview path gained an explicit `enqueueWithResolver`).
- **`setInnerHTML` fallback broke under Trusted Types enforcement**: the `createContextualFragment` fallback is itself a TT sink, and a failed policy creation (name collision) retried forever while every render failed. Policy failure is now memoized with a randomized policy name suffix; fallback uses `DOMParser` + `replaceChildren` (not a TT sink).
- **Clipboard fallback copied nothing but reported success**: `createElement('textarea', { value, style })` used unsupported option keys (silently discarded), producing an empty visible textarea and a false "copied" state. Now uses `props: { value }` and object-based `styles`.
- **Invisible toasts for up to 3s**: the empty toast container was removed from the DOM but stayed cached in `DOMHelpers`, so new toasts were appended to a detached node. Cache entry is invalidated on removal and `createToastContainer` guards against disconnected cache hits.
- **Migration marked complete despite failed keys**: per-key errors were swallowed and the migration version bumped unconditionally, permanently skipping failed keys. Version is now only bumped when zero keys fail; failures are logged/toasted and retried next startup.
- **Failed saves silently throttled away**: `dataset.lastSavedTime` was written before the async save and never rolled back, so a transient storage error suppressed retries ("time_not_changed"). Previous value is restored when a save fails or throws.
- **Gist backup could hang forever**: an uncaught exception in `GM_xmlhttpRequest.onload` (invalid JSON, missing id, storage failure) never resolved the promise, stalling the whole auto-backup chain. onload body wrapped in try/catch with guaranteed `resolve(false)`; added 60s timeout + `ontimeout`; remote error messages are sanitized before HTML toast.
- **Stale metadata playlist leaked onto standalone views**: the metadata cache early-return attached a previously visited playlist to a standalone viewing within the 5-min TTL unless URL confirms it; stale association is dropped instead.
- **Playlist name fetch could pend forever**: `getPlaylistName`'s `GM_xmlhttpRequest` had no timeout, poisoning the dedup map with an eternally-pending promise. Added 15s timeout/ontimeout.
- **Dropdown menus stuck open**: outside-click closers used `{ once: true }`, disarming after any first click (even inside), so later outside clicks didn't close the menu. Persistent self-removing listeners in all three dropdown implementations.
- **Settings "view videos" button leaked state**: bypassed `closeModal()`, leaving settings disposables alive and `body.overflow` locked. Now routes through `closeModal()`.
- **Display manager served detached nodes**: watch/miniplayer/preview `ensure()` early-returns didn't verify `isConnected`, keeping displays invisible after YouTube rebuilt player controls.
- **Shorts panel observer/timers survived leaving Shorts**: retry timers and a document-wide MutationObserver kept running off-Shorts; added page-type guards plus `stopShortsPanelObserver()` teardown.
- **FailSafeManager entered safe mode spuriously**: routine duplicate enqueues and legitimate preview concurrency counted as failures toward the safe-mode threshold. Both are now informational telemetry only (`note()`); real invalid transitions still count.
- **`Storage.del` could reject from its own catch**: `gmKey` was block-scoped inside `try`, so the warning log path itself threw a `ReferenceError`. Hoisted above the try.
- **`/@handle/live` classified as `channel`**: handle-based URLs returned early, making the `/live` detection unreachable for vanity livestream pages.
- **Failed manual save showed "Progress saved"**: notification kind mapping now distinguishes manual success from manual failure (`errorSaving` message + error icon).

### Changed

- **Memory/perf hardening**: `VirtualScroller` now evicts items rendered outside the visible range (previously retained every scrolled item until modal close); `DOMHelpers` no longer caches transient nullish results and opportunistically sweeps expired entries; repo backup base64 conversion is chunked (was char-by-char concatenation freezing multi-MB backups) and reuses the already-computed JSON string; translations cache stores the expected script version so a remote/script version mismatch no longer permanently kills the 6h TTL; eager DOM-querying debug log in `getWatchPlayer` converted to lazy thunk (zero cost when silenced); thumbnails unchanged.
- **Lifecycle tracking**: `addDisposableListener` falls back to `GlobalDisposables` even when explicitly passed `null` (previously untracked); persistent-toast reuse cancels inherited fade timers and resets dismissal state; dead code removed (set-then-delete dataset fields, broken commented CSS block, duplicate padding declaration).
- **CSS fixes**: undefined custom properties `--ypp-bg-hover`/`--ypp-text-primary` replaced with existing tokens (hover had no effect); invalid pseudo-elements corrected (`::-webkit-inner/outer-spin-button`, removed bogus `::input-placeholder`).
- **Robustness**: `clearAllData` reuses a single key listing (TOCTOU between snapshot and delete could delete auto-saved data not present in the undo snapshot); `getSavedVideoData` rejects corrupted non-object records instead of spreading primitives into garbage objects; menu commands await the async modal open so storage failures are caught/logged; empty catches now log via `logWarn` (`getUrlTimeParamSeconds`, `findVisibleAdUi`, `getInnerTubeClientVersion`, storage usage indicator); `formatTime` downgraded to `logWarn` to avoid flooding the support ring buffer; `SimpleLRUCache.has()` refreshes recency consistently with `get()`.

## 0.0.12-6

### Added

- **More debug context in copied logs header**: The "Copy Logs" output now includes `Userscript Manager` (`GM_info.scriptHandler` + `GM_info.version`), an `IDB` health line from a new `IndexedDBAdapter.diagnose()` (open OK?, store `savedVideos` present?, entry count via `store.count()`, on-disk DB version, current `navigator.storage.persisted()` grant, distinct `open FAILED (name: message)` on corruption/permission issues), and `Persistent storage` (granted/denied/unknown from the existing `navigator.storage.persist()` call, now captured instead of discarded). `getBackendInfo()` exposes `persistentStorageGranted`. `Safe Mode` (whether `FailSafeManager` has tripped - saving is disabled while active), `Active Sessions` (`activeProcessingSessions.size`, whether the session engine is running), and `Storage usage` (`navigator.storage.estimate()` in MB, to spot `QuotaExceededError` without opening `about:storage`).
  - `YouTube Client` reads via a fallback chain because `window.yt`/`window.ytcfg` are page-world globals invisible from the userscript sandbox: `window.yt.config_` → `ytcfg.get()` → `ytcfg.data_` → `movie_player.getPlayerResponse().context.client.clientVersion` (DOM expando, reachable from any world) → regex scan of the inline `ytcfg.set(...)` script.

## 0.0.12-5

### Fixed

- **Saves silently stopped until page reload ("Error in IndexedDB queue")**: `IndexedDBAdapter` cached the `IDBDatabase` connection (`dbPromise`) forever. If the connection died after opening (another tab triggering a `versionchange`, storage eviction/clearing), every later `runInStore()` reused the dead connection and all transactions failed. `openDatabase()` now registers `db.onclose` and `db.onversionchange` to invalidate `dbPromise` and close politely, so the next operation reopens a fresh connection instead of failing until reload. #56

### Changed

- **Diagnostic logging for storage errors**: The internal error log (`MyScriptLogger._internalPushLog`) now stores `Error.name: message` plus the stack instead of only the stack, so copied/modal logs show the error type. `IndexedDBAdapter.enqueue` logs the explicit error name/message (`Error in IndexedDB queue (QuotaExceededError): ...`). `openDatabase` now invalidates `dbPromise` and logs a distinct `Database open failed` message when `indexedDB.open()` itself fails, separating open-failure (corruption/permissions/quota-at-init) from mid-session transaction failures - both used to produce the identical log line.

## 0.0.12-4

### Changed

- **"Save blocked" toast hid the real error detail**: The `internalSaveVideoGeneric` return paths (both live and standard) discarded the underlying `error` from `Storage.set`, so the "Save blocked: storage_error" toast only showed the generic reason. `error` is now propagated and surfaced in the toast (truncated to 120 chars) alongside the reason for both the "Save blocked" alert and the persistent "storage full" alert, so users can report the actual browser error without opening the console/modal config. #56

## 0.0.12-3

### Fixed

- **Export/Import backup broken on mobile browsers in desktop mode**: Added `downloadBlobMobileSafe()` helper that replaces the broken `<a>.click()` download pattern with a mobile-safe fallback chain: Web Share API (iOS/Android), File System Access API (desktop Chrome/Edge), open blob in new tab (mobile fallback where user can long-press to save), then `<a>.click()` as last resort. The function now returns a status string (`'shared'`/`'saved'`/`'downloaded'`/`'failed'`) so callers show the correct toast - on mobile the user sees "select where to save from the share menu" instead of a misleading "download complete". Import menu options are now `<label>` elements that directly trigger hidden `<input type="file">` elements.
  - Fixed `downloadBlobMobileSafe` fallback chain - when `navigator.canShare({files})` returns `false` on mobile browsers in desktop mode, the clipboard/new-tab fallbacks were skipped because `triedShare` was never set. Now correctly enables mobile fallback path when the browser reports share API presence but can't share files.

### Added

- **Copy to clipboard button in export menus**: Each export format (JSON, FreeTube) in the Saved Videos modal now has a copy icon next to it. Clicking the format name downloads the file; clicking the copy icon copies the raw data to clipboard. Works for both "Export All" and "Export Selected".

### Changed

- **.ypp-thumb**: Add CSS rule to fully display thumbnails in grid mode
- **grid expand/collapse**: Replace max-height: 0/400px with grid-template-rows: 0fr/1fr, add transitionend listener for immediate scroller update, keep setTimeout as fallback for edge cases
- **Resume no longer overrides user seeks**: Added `isUserSeeking` flag per session, set automatically on detecting user-initiated seek events. Persistence Rescue, Rebound Seek, and Backward Jump Detection all check this flag before re-applying saved position. Only prevents retries - initial resume on video load still works normally. #54 - https://greasyfork.org/es/scripts/553387-youtube-playback-plox/discussions/336136

## 0.0.12-2

### Added

- **New setting "Respect ?t= from URL"**: When enabled, if a video URL contains `?t=` or `?start=` (e.g. `https://youtu.be/dQw4w9WgXcQ?t=10`), the saved position is not restored and the explicit URL time parameter is respected. Disabled by default. Located in General settings section. #53

### Changed

- **GitHub backup errors now always show toast with API message**: Removed `if (isManual)` guard from error toasts in `backupToGitHubGist` and `backupToGithubRepository`. Added `getGitHubErrorMsg()` helper that parses `response.responseText` for GitHub's JSON error message. All error paths (HTTP, network, SHA lookup, repo check) now show a toast with the API's own error description when available, falling back to a generic string.
- **Removed dead code**: Logger `group`/`groupEnd` methods, `noop` const, `deepFreeze` recursive freeze replaced with `Object.freeze`, zombie comment blocks in `Storage.set` and modal.
- **Simplified `formatTime`**: Removed unreachable string-parsing branches (MM:SS, HH:MM:SS). All callers pass a number. Validation reduced to `Number(input)` + range check. From ~70 lines to ~12.
- **Simplified `isNonVideoStorageKey`**: Replaced `Object.values().some()` iteration with precomputed `Set` lookup. Merged legacy prefix checks into single line. From 19 lines to 8.
- **Extracted `clearPlayerCache()` helper**: Replaced duplicated 4-line `DOMHelpers.removeExact` blocks in miniplayer observer with shared function.
- **Extracted GM key helpers**: `prefixKey()`, `stripPrefix()`, `hasPrefix()` replacing 6 inline duplications of `key.startsWith('YT_PLAYBACK_PLOX_')`.
- **Refactored `EventPreFilter`**: Object with single method → standalone `shouldDropVideoEvent()` function.
- **Removed unused SELECTORS utilities**: `concat`, `join`, `within`, `dynamic.*`, `DOM.*` - zero call sites.
- **Removed outer IIFE wrapper**: Main script `(() => {'use strict'; ... })()` removed - Tampermonkey already provides scope isolation.
- **Simplified `IndexedDBAdapter.isSupported`**: IIFE with try/catch → direct `typeof` check.
- **Youtube-Helper-API**: bump to version 1.1.1 (from 1.0.5)

## 0.0.12-1

### Fixed

- **Resume skipped after SPA back-navigation due to false `isPlayerSettingsChange`**: Fixed a race condition where navigating away and back to the same video caused the resume to be skipped. After SPA navigation, YouTube fires a `src` change on the `<video>` element as part of normal initialization. The `MutationObserver` detected this, found the just-created session with the same `videoId`, and incorrectly marked `isPlayerSettingsChange = true`. When `getSavedVideoData().then()` resolved, it saw the flag and skipped the resume. The fix adds an `isResumePending` guard: if the resume is still pending (initialization phase), the src change is not a settings change and the session is left untouched.

## 0.0.12

### Fixed

- **Complete `/live/{videoId}` support across all subsystems**: Extended the initial live URL fix to 16 additional locations that compared `currentPageType` only against `'watch'`. Without these, live pages suffered from: skipped playlist name resolution (`getPlaylistName`), degraded context scoring (`scoreVideoElement`), premature watch player wait abort (`tryProcess`), undetected video src changes (watch `MutationObserver`), miniplayer not destroyed on live pages (miniplayer `MutationObserver`), missing inline preview guard (preview `MutationObserver`), null titles/authors from DOM fallbacks (`getCascadedVideoInfo`), playlist ID not extracted from URL, empty title fallback, miniplayer incorrectly preserved during navigation (`handleNavigation`), and inline preview not blocked on live pages (`getIneligibilityReason`).
- **Live streams blocked by duration guard in `internalSaveVideoGeneric`**: Fixed a bug where the metadata availability check `if (!duration || !isFinite(duration) || duration <= 0)` blocked saves for live streams. The guard now skips when `finalType === 'live'`.
- **`parseFreeTubeDB` SQLite binary detection**: Added SQLite magic header validation (`"SQLite format 3\000"`) before attempting UTF-8 decode. SQLite binaries now route directly to heuristic character extraction instead of producing garbled output via TextDecoder.
- **Dead code cleanup in `exportToFreeTube`**: Removed unreachable newline sanitization block after `JSON.stringify()`, which never produces literal newlines.
- **Silent session loss from unhandled async rejections**: Added `.catch()` handlers to all fire-and-forget async calls in the video processing pipeline: `processMediaVideo` in `processBatch`, `startProcessingSession` in `processMediaVideo`, and `PlaybackController.resume` in both the fast-path and persistence rescue. Without these, any thrown error silently killed the entire session startup chain with no log output.
- **`processMediaVideo` missing top-level try/catch**: Wrapped the entire function body in try/catch. Previously, if `config.afterPlayerResolved` threw (e.g., DOM error during preview debounce), the rejection was unhandled and the video was never processed.
- **`StorageAsync.get` corrupted cache silently returns null**: Added `logWarn` and cache cleanup when a cached JSON value is corrupted. Previously, corrupted cache entries caused permanent data loss for that key until page reload.
- **`Storage.get` GM_* returns raw string on parse failure**: Changed `return raw` to `return null` with `logWarn`. Previously, a corrupted GM_* value produced `{...""}` (object with numeric keys), corrupting downstream data structures.
- **`PlaybackController.resume` silent early exit**: Added `logWarn` when resume is skipped due to missing parameters. Previously, the video started from 0s with zero user feedback.
- **`saveStatus` returns undefined on early exit**: Changed bare `return` to `return { success: false, reason: 'early_exit_no_element_or_ad' }`. Previously, callers could not distinguish "not saved" from "error".
- **`AdDetector.isVideoIdAnAd` silent error fallback**: Added `logWarn` in the outer catch block. Previously, any unexpected error silently returned `false`, potentially processing ad videos as normal content.
- **Persistent save failures silently ignored**: Added `silentFailureCount` per session in `sessionTick`. Only indicative failures (`invalid_time_metrics`, `duration_not_ready`, `missing_video_metadata`, `storage_error`, `storage_full`, `exception`) increment the counter. Normal/paused/transient states reset it. After 8 consecutive indicative failures, a toast notifies the user with the context type (`[video]`/`[short]`/`[miniplayer]`/`[preview]`) and failure reason.
- **Watchdog UI re-injection too slow**: Reduced `WATCHDOG_EVERY_N_TICKS` from 4 to 2.
- **`AdDetector.isNodeWithinAdContainer` detached node traversal**: Added `isConnected` guard before entering the try/catch. Detached nodes (e.g., during SPA transitions) now return `false` immediately without unnecessary DOM traversal.

## 0.0.11

### Fixed

- **Session killed by transient `context_mismatch` after user seek**: Fixed a bug where seeking forward in a video caused the session to be permanently killed by `context_mismatch` in `sessionTick`. During a seek, YouTube can briefly rebuild the player DOM, causing `videoEl.closest('#movie_player')` to momentarily return `null`. The `RouteContextResolver.resolveContext()` scoring system then assigns -999 to all contexts, `isContextLocked()` returns false, and the session is finalized with no recovery. The fix introduces: (1) a grace period of 3 consecutive ticks (~3s) for transient `context_mismatch` when the video element is still in the DOM, (2) a `contextMismatchRecovery` re-enqueue in `finalizeSession` that reschedules tracking after 500ms if the video is still connected, and (3) diagnostic logging in `isContextLocked` to identify the exact failure reason (`resolveReturnedNull`, `contextMismatch`, or `canProcessFailed`).
- **Duplicate sessions and UI buttons from double `processBatch` scheduling**: Fixed a bug where two rapid `src` change events from YouTube's MutationObserver both scheduled separate `setTimeout(processBatch, 0)` calls because `isBatchProcessing` was only checked (not set) at scheduling time. Both timers fired, both found the video in `pendingVideos`, creating two simultaneous sessions for the same video with duplicate save intervals and duplicate player bar buttons. The fix sets `isBatchProcessing = true` immediately in `enqueueVideo` when scheduling the timer, preventing double scheduling. The existing `queueMicrotask(processBatch)` at the end of `processBatch` already handles remaining queued videos correctly.
- **`backupToGithubRepository` crashes on non-JSON responses**: Fixed a bug where `JSON.parse(repoResponse.responseText)` was not wrapped in try/catch. If GitHub returned HTML (redirect, rate-limit, misconfigured token), the unhandled exception left the Promise permanently unresolved and the UI stuck on "Backing up...". Both `JSON.parse` calls (repo info and file SHA) are now wrapped in try/catch with proper error logging and user-facing toast.
- **`StorageAsync.set` cache desynced from IndexedDB**: Fixed a bug where `storageCache.set(key, serialized)` was called before the IndexedDB write. If IDB failed, the in-memory cache held a "phantom" value that was never persisted. The fix reverts the cache entry (`storageCache.delete(key)`) in the IDB catch block before re-throwing the error.
- **Anti-seek threshold too permissive in miniplayer**: Fixed a bug where `Math.abs(current - target) <= 3` caused resume skips for videos saved at positions like 2.5s when YouTube started at 0s. The threshold is now `<= 1.5` with `target > 1.5`, preventing false-positive skips on short videos or early positions.
- **Progress bar gradient stability and context-transition fixes**: Resolved multiple issues where the YouTube progress bar gradient failed to update, leaked colors between videos, lagged after seeks, or broke during Watch ↔ Miniplayer ↔ Live transitions. The solution unified gradient/cache state handling across contexts, added reliable live playback detection to disable coloring on livestreams, ensured immediate repainting on seeks and session changes, cleared stale DOM/player caches and inline styles during transitions, tracked `videoId` and DOM node changes to force correct reapplication, finalized zombie/superseded sessions, and improved player/container lookup logic so the correct progress bar is always repainted even when YouTube replaces or remaps player elements dynamically.
- **`sessionTick` async callback without try/catch**: Wrapped entire `sessionTick` body in try/catch with `logError` to prevent floating rejections from the `setInterval` callback.
- **`getSavedVideoData().then()` without `.catch()`**: Added `.catch()` with `logError` to the `getSavedVideoData` promise chain in `startProcessingSession`, preventing unhandled promise rejection.
- **`PlaybackController.resume()` without try/catch**: Wrapped main resume logic (after early returns) in try/catch with `logError`, catching unexpected errors during the async setup.
- **`createElement` events branch raw `addEventListener`**: Changed to `addDisposableListener` with the existing `store` parameter, enabling proper cleanup.
- **`applyNumericClamping()` raw `addEventListener`**: Added optional `store` parameter and switched to `addDisposableListener`. Updated all callers to pass `settingsDisposables` or `store` respectively.
- **`createRangeFilter`/`createSearchInput` raw listeners**: Added optional `store` parameter to both functions and replaced `addEventListener` with `addDisposableListener`. Callers in `showSavedVideosList` pass `ModalDisposables`.
- **`document.getElementById` without cache in `sessionTick` watchdog**: Replaced direct `document.getElementById` with `DOMHelpers.get()` for consistent DOM caching.
- **`document.querySelectorAll` loop in `getActiveShortsControlsContainer`**: Wrapped entire function body in `DOMHelpers.get()` with 250ms TTL to cache the visible Shorts controls container, eliminating repeated 9-selector DOM loops.
- **`item.playlistTitle` without `escapeHTML` in template**: Added `escapeHTML()` to `item.playlistTitle` in `renderItem` template string (XSS vector).
- **`Set` → `WeakSet` for `miniplayerTransitions`/`previewTransitions`**: Both sets only use `.add()`/`.has()`/`.delete()` with DOM element keys - no iteration - making `WeakSet` the correct choice for memory safety.
- **`Promise.all` → `Promise.allSettled` in `batchLoadStorageData` and autoCleanup**: Changed both `Promise.all` to `Promise.allSettled` with fulfilled/rejected filtering, preventing a single rejected promise from aborting the entire batch or cleanup operation.
- **6 raw `addEventListener` in `createFooterActionMenu` and `createCustomDropdown`**: Added `store` param to both functions with `addDisposableListener`. Callers pass `ModalDisposables`/`settingsDisposables`.
- **3 orphaned timers without SPA navigation cleanup**: Added `deferredMiniplayerTimer` tracked in VideoObserverManager cleanup, `shortsRetryTimers` clearing in cleanup, and `navigationBootstrapTimer` with cancel on re-navigation.
- **4 silent empty catch blocks**: Added `logWarn` to `loadTranslations` cache failure, `Storage.del` GM/IDB failures, 6 Shorts display reattachment failures, and `fetchShortsViews`/`fetchPlaylistTitle` network errors.
- **`updatedSettings.gist.url` unescaped in template (XSS vector)**: Replaced `setInnerHTML` with `createElement` + `replaceChildren` to safely set anchor href via DOM API (avoids `escapeHTML` URL corruption).
- **Memory leak in settings modal**: Converted raw `.addEventListener()` calls in `showSettingsUI()` to `addDisposableListener(..., settingsDisposables)` with `settingsDisposables.clear()` on modal close.
- **Empty catch blocks in SessionFallbackManager retry, watchdog, preview fast-path, rebound seek**: Added `logWarn` to 4 empty catch blocks for debuggability.
- **Inline preview click handler leak**: Converted raw inline listener to `addDisposableListener`.
- **`window.addEventListener('unload', ...)` not in GlobalDisposables**: Moved to `addDisposableListener(window, 'unload', ...)` via `GlobalDisposables`.
- **Interval callback leak in `startProcessingSession()`**: Extracted ~130-line inline arrow function to named `sessionTick` for explicit cleanup reference.
- **Promise constructor anti-pattern in `IndexedDBAdapter.get()`**: Replaced `new Promise((resolve, reject) => {...})` with direct `await` on IDBRequest.
- **`console.log`/`console.error` bypassing MyScriptLogger in init guard**: Replaced with `logLog`/`logError`.
- **Broken CSS selector `regular-item.ypp-fill-none`**: Added missing dot prefix → `.regular-item.ypp-fill-none`.
- **Undefined CSS variables** (`--ypp-primary-rgb`, `--ypp-success-dark`, `--ypp-primary-transparent`): Defined values for both light and dark themes, fixing broken `rgba()` backgrounds and hover/active states.
- **Duplicate CSS properties overwriting each other**: Merged double `transition` in `.ypp-toast`, removed double `animation` in `.ypp-modalBox` (dead `slideUp` overridden by `modalSlideIn`).
- **Duplicate CSS selectors**: Merged split definitions for `.ypp-videoWrapper`, `.ypp-virtual-item`, and `.ypp-modalOverlay` (first definition was fully overwritten).
- **Contradictory CSS declaration**: Removed `visibility: visible !important` in `.ytp-live` block where `display: none !important` already removes the element.
- **Dead `@keyframes slideUp`**: Removed (identical to `modalSlideIn`, no longer referenced).
- **Dead CSS comments**: Removed ~20 commented-out CSS properties and `.ypp-playlist-indicator` selector stubs.
- **Critical: User seek overridden by re-seek on blob URL change**: Fixed a bug where YouTube replacing the `<video>` element (blob URL change on quality switch, ABR, or manual seek) caused the observer to detect a "new" video with no session attached. Since `activeProcessingSessions.get(videoEl)` returned `null` for the new element, the `lastVideoId === currentVideoId` guard was bypassed, and a new session was started which reapplied the saved seek position - overriding the user's manual seek. The fix adds an anti-re-seek check in `startProcessingSession`: before resuming, it iterates `activeProcessingSessions` to see if another session already exists for the same `videoId`+`type` on a different `<video>` element. If found, the resume is skipped, allowing the existing session to clean itself up naturally on the next interval tick.
- **Progress bar gradient flicker on videos with chapters and livestreams**: Removed the script's `.ytp-progress-bar-container` gradient override (`linear-gradient` with `--ytp-progress-percent` color-stop) which fought YouTube's native 60fps progress bar. The script now only controls the **color** via `--ytp-progress-color` on `.ytp-play-progress` - YouTube handles positioning smoothly. Also skip gradient updates entirely for `type === 'live'` (DVR livestreams had `currentTime/duration` decrease as the buffer window grew, causing visible backward jumps). Changed `transition: background` (non-interpolable for gradients with CSS vars) to `transition: background-color 0.15s` (properly interpolated).
- **Critical: Resume Blocking Save Interval for Up to 10 Seconds**: Replaced the blocking `while (!isReady())` polling loop in `PlaybackController.resume()` (which called `getPlayerVideoId` every 500ms and blocked `isResumePending` from being released) with an event-driven approach using `loadedmetadata`/`canplay` DOM events with a 10s timeout fallback. Also changed the resume call in `startProcessingSession` to fire-and-forget (no `await`), allowing `isResumePending = false` to be set immediately - the save interval no longer waits for resume completion. Added a duration guard in `internalSaveVideoGeneric` to prevent saving with `duration=0` or `Infinity` as a safety net. Eliminates ~20 redundant `getPlayerVideoId` calls per session start.
- **Critical: `setInnerHTML` unsafe fallback bypassing Trusted Types**: Replaced the direct `element.innerHTML = html` fallback (line ~1249) with `document.createRange().createContextualFragment()` + `element.replaceChildren()`, ensuring no HTML sink bypasses Trusted Types even when the policy is unavailable.
- **Critical: `init()` fire-and-forget without sync error protection**: Wrapped the `init()` call in `setTimeout(() => init().catch(...), 0)` to guarantee that synchronous throw sites before the first `await` in `initializeGlobal` are caught and logged instead of crashing the script.
- **Critical: Session timeouts not abortable on `finalizeSession`**: Introduced `createSessionTimeout(sessionRef, fn, delayMs)` helper backed by a `WeakMap<session, Set<timeoutIds>>`. The 3 orphaned `setTimeout` calls (persistence check at 800ms, loading cleanup at 2500ms, preview fast-path at 220ms) now register via this helper and are automatically cleared by `finalizeSession()`, preventing stale callbacks from accessing finalized sessions or disconnected DOM elements.
- **Critical: Miniplayer Session Not Starting After Navigation Due to Context Stickiness**: Fixed a bug where `resolveContext`'s stickiness mechanism could override an explicit `preferredContext` passed by `processBatch`. When YouTube reuses the same `<video>` element for the miniplayer after navigation, the stickiness check (`activeSelection.videoEl === videoEl`) was true, and the stale score from the watch context triggered the override within the 220ms window. This caused `processBatch` to call `processMediaVideo` with `'watch'` instead of `'miniplayer'`, which failed on a non-watch page. The fix adds `!preferredContext` to the stickiness guard - when the caller already knows the context type, stickiness is skipped.
- **Critical: "Clear All" Undo Data Loss on Double-Click**: Fixed a critical bug where pressing "Clear All" twice before using the Undo action would silently overwrite the backup snapshot with an empty object, permanently destroying the ability to restore deleted videos. The system now preserves the original snapshot and blocks redundant clears while an undo is pending.
- **Critical: Undo State Leaks When Toast is Dismissed**: Fixed a bug where closing the "All data cleared" toast via the (X) button (without pressing Undo) left the `clearedData` reference orphaned in memory. Introduced a new `onDismiss` callback system in the toast infrastructure to guarantee cleanup regardless of how the toast is removed.
- **Auto-Cleanup Backup Memory Leak**: Fixed a bug where the `exportedDeletedData` backup object (created during auto-cleanup) was held in memory indefinitely after the cleanup toast was dismissed. The toast now receives an `onDismiss` callback that sets `exportedDeletedData = null` when the toast closes, releasing the backup from memory.
- **Critical: `undoClearAll` Crash on Corrupted Storage Entries**: Hardened the undo restoration loop with defensive checks against `null`/invalid entries returned by `Storage.get()`. Previously, a single corrupted key (e.g. deleted between listing and reading) caused a `TypeError` on `value.forceResumeTime` that aborted the entire restoration, leaving the user with partially restored data.
- **Shorts Export Count Always Zero in FreeTube Format**: Fixed incorrect field reference (`internal.videoType` -> `internal.type`) in `exportToFreeTubeFormat` that caused every exported video to be counted as a regular video, breaking Shorts statistics in the export log.
- **Auto-Cleanup `__metadata__` Pollution**: Fixed a bug where the internal `__metadata__` key was incorrectly included in the auto-cleanup backup export. The key is now filtered out during the export loop (`if (key !== '__metadata__')`), preventing a non-video key from being restored on Undo.
- **Fragile `ytInitialData` JSON Parser**: Replaced the naive brace-counting parser in `extractYtInitialData` with a string-aware implementation that correctly handles `{` and `}` characters inside JSON strings (common in video descriptions and titles). The previous parser would stop prematurely and return invalid JSON, breaking playlist title resolution.
- **Progress Bar Color Ignored Light Theme at 0%**: Fixed `getProgressColor()` always returning the dark-theme red when `percent <= 0`, regardless of the active YouTube theme. Now correctly resolves the theme-aware color cache.
- **False-Positive Video Lookup in `getSavedVideoData`**: Tightened the flexible key search from permissive `includes(videoId)` to strict `endsWith(_videoId)` matching, preventing unrelated videos (e.g. `"xyzabc"` matching query `"abc"`) from being returned as valid data.
- **Malformed HTML in Automatic Saving Settings**: Fixed mismatched heading tags (`<h3>` opened, `</h2>` closed) in `renderAutomaticSavingOptionsSection` that produced invalid DOM output.
- **Orphaned `</dfn>` Tag in Auto-Cleanup Section**: Removed stray closing `</dfn>` tag in `renderAutoCleanupSection` that had no matching opening tag.
- **Duplicate ID in GitHub Backup Section**: Removed colliding `id="ypp-github-help-content"` attribute from `renderGitHubBackupSection`.
- **Double-Escaped View Counts in Video List**: Removed redundant `escapeHTML()` wrapping in `createVideoEntry` when the result was already passed to `document.createTextNode()` (which auto-escapes), preventing literal `&amp;` entities from appearing in view counts.
- **Undefined Reference in Modal Settings Migration**: Removed reference to non-existent `d.dimColouredLabels` default in `normalizeSavedVideosModalSettings` that silently broke legacy settings migration.
- **Livestream `lengthSeconds` false-positive missing warning**: Fixed `finalizeInfo` in `getCascadedVideoInfo` excluding `lengthSeconds` from critical fields when `res.isLive` is `true`, since livestreams inherently have unknown/0/null/Infinity duration.
- **`dedupeByKey` memory leak in SessionOrchestrator**: Replaced unbounded `Map` with FIFO-bounded eviction (max 500 entries): expired entries (>450ms) are deleted on access, and the oldest insertion is evicted when the limit is reached.
- **Notification flicker in playback bar**: Fixed a race condition where the 2.5s "loading state cleanup" timeout (designed to clear the loading spinner) would prematurely remove the real progress notification, causing it to disappear for ~1s until the next save tick re-showed it. The timeout now skips clearing if at least one successful save has already occurred, preventing the visual flicker.

### Added

- **`delay(ms)` utility function**: Replaced 7 instances of `await new Promise(r => setTimeout(r, N))` with named `delay(N)` calls for readability.
- **Toast `onDismiss` Lifecycle Hook**: Extended `showFloatingToast` and `fadeAndRemoveToast` with an optional `onDismiss` callback that fires exactly once when a toast is removed by any mechanism (X button, timeout, action click, or programmatic removal). Used to guarantee cleanup of transient state like undo snapshots and auto-cleanup backups.

### Changed

- **Magic numbers → `THRESHOLDS`**: Replaced raw numeric constants in `isFinished` guard, shield threshold, watchdog interval, persistence rescue, loading cleanup delay, preview fast-path tempo, and session fallback retry delay.
- **Miniplayer observer split into two single-responsibility observers**: Separated the overloaded miniplayer MutationObserver (which observed both `ytd-miniplayer` and `ytd-app` with different configs in the same callback) into `observers.miniplayerState` (only `ytd-app` + `miniplayer-is-active` attribute, ultra-light 3-line callback) and `observers.miniplayer` (only `ytd-miniplayer` + `[src, childList]`, no mixed concerns). Eliminates redundant callback invocations: `miniplayerState` only fires when `miniplayer-is-active` changes on `ytd-app`, `miniplayer` only fires for actual DOM changes in `ytd-miniplayer`. Multi-signal fallback (`DOMHelpers.getMiniplayerElementActive()`) remains as race-condition cover in the video observer.
- **MutationObserver consolidation: extracted 2 shared helpers from 4 observers**: Extracted `resetSessionAndEnqueue(videoEl, type)` and `processMutationsForVideo(mutations, matchFn, enqueueType)` from the Watch, Shorts, Miniplayer, and Preview MutationObservers. Each observer's childList traversal is now a single `processMutationsForVideo` call (~1 line, from ~30 lines of nested forEach). The src-change fast path uses `resetSessionAndEnqueue` instead of repeating the 4-line cleanup pattern. Only Preview observer retained its full complexity due to unique dedup/filtering logic. Total reduction: ~180 lines.
- **Storage migration: replaced 4 direct GM_* calls with `Storage.get/set/del`**: Migrated `loadTranslations` cache (read/write/delete via GM_getValue/GM_setValue/GM_deleteValue), GitHub settings modal (read/write via GM_getValue/GM_setValue), and cleanup init (`GM_deleteValue`) to use the existing `Storage` abstraction. Also hardened `Storage.get` with a `typeof GM_getValue === 'function'` guard to prevent crashes in environments without GM_* APIs.
- **IndexedDB enqueue error resilience**: Removed the `__idbEnqueueLogged` custom property hack from the `enqueue()` operation queue. Simplified to `.catch(() => {}).then(() => operation())` pattern that swallows prior queue rejections without marking them, keeping the queue alive. Errors from the actual operation are still logged and propagated.
- **Reduced `handleNavigation` session iteration from O(3n) to O(n)**: Replaced 3 separate `Array.from(activeProcessingSessions.values()).some(...)` calls (each iterating all sessions) with a single `for...of` loop that tracks all 3 flags (`hasActiveSession`, `hasActiveMiniplayerSession`, `hasActivePreviewSession`) in one pass, with early-exit when all flags are found.
- **Hoisted `fetchShortsViews` and `fetchPlaylistTitle` out of `getCascadedVideoInfo`**: Moved two inline async function definitions to standalone functions above `getCascadedVideoInfo`, preventing function object recreation on every metadata waterfall call. Functions now accept parameters (`videoId`, `playlistId`) instead of capturing closure variables.
- **Extracted `pickVideoInfoFields` helper in save hot path**: Replaced duplicated `Object.fromEntries(Object.entries(videoInfo).filter(...))` chain (appearing twice in `internalSaveVideoGeneric`, every 1-2s) with a simple `for...of` loop helper that avoids creating intermediate arrays/objects.
- **Replaced `setTimeout(0)` with `queueMicrotask` in `processBatch`**: Changed from macrotask-based batching to microtask, allowing the batch to drain before the next render frame.
- **DOM Query Caching: Migrated ~18 direct `document.querySelector(All)` calls to `DOMHelpers.get()`**: Replaced high-frequency uncached DOM queries across PlaybackDisplayManager (shorts meta panels, overlay root, time displays, miniplayer controls), Toast system, VirtualScroller (stats bar, skeleton container), Management Mode (checkboxes, footer), progress bar CSS injection, and playlist creation mode. Each call now uses a TTL-bounded cache key that automatically invalidates on DOM disconnection. Also removed unused `$`/`$$` querySelector shorthands that bypassed the caching system.
- **`updateManagementFooterState` Cache Optimization**: Replaced 5 `getElementById` calls per invocation with a single destructured `cachedMgmtButtons` object. The references are captured once when the management footer is created in `updateFooterButtons`, eliminating repeated DOM lookups on every checkbox interaction. Removed the fragile fallback code path (`.ypp-management-footer-item strong`) that assumed a specific DOM structure for recovery.
- **Type Config Centralization: Unified 3 separate type→setting maps into `TYPE_CONFIG`**: Replaced `TYPE_SAVE_KEY` (startProcessingSession), `TYPE_SAVE_SETTING` (PlaybackController.saveStatus), and `logContextMap` (PlaybackController.saveStatus) with a single Object.freeze'd lookup at module level. Each type (`watch`, `shorts`, `miniplayer`, `preview`, `live`) now has one canonical entry with `{ saveSetting, logLabel }`, eliminating the duplication and drift risk between the three maps.
- **Fixed livestream save blocked by type-specific setting guard**: Removed the pre-emptive `isAutoSaveEnabled` guard in `startProcessingSession` that evaluated `sessionRef.videoInfo.isLive` before `getCascadedVideoInfo` had resolved (always `false` at that point), preventing livestreams from being saved when the parent type's setting (e.g. `saveRegularVideos: false`) was disabled but `saveLiveStreams: true`. The guard was redundant - `PlaybackController.saveStatus` already handles the `finalType='live'` → `saveLiveStreams` check correctly via `TYPE_CONFIG`.
- **Eliminated `getSavedVideoData` call on every save tick**: `internalSaveVideoGeneric` now reads `options.cachedSavedData` (passed from `session.savedData`) before falling back to `getSavedVideoData`, eliminating 1–4 IndexedDB reads per second per active session. The `session.savedData` reference is updated after each successful save, staying in sync across all 3 save paths (main interval, preview fast-path, and manual save). Peak I/O reduced from `4 reads + 1 write` per tick to `0 reads + 1 write`.
- **Eliminated perpetual `_adDetectorTick` rAF loop**: Replaced the frame-counter memoization in `AdDetector.findVisibleAdUi` with a TTL-based cache (50ms). The old pattern ran an uncancellable `requestAnimationFrame` loop for the entire page lifetime purely to power a frame ID counter.
- **Native lazy argument evaluation in logger**: Modified `resolveArgs()` in the logger system (`build`, `log`, `warn`, `error`) to resolve function arguments lazily - if any argument is a function, it's called only when the log level check passes. This enables all call sites to pass expensive payloads as `() => ({ ... })` without garbage overhead when logging is suppressed. Migrated the two heaviest debug log calls in `internalSaveVideoGeneric` to pass a factory function instead of an eagerly-evaluated object.
- **Unified Saving Engine**: Refactored the core saving module by consolidating six specialized, redundant functions (`internalSaveRegularVideo`, `saveRegularVideo`, `saveMiniplayer`, `saveShortsVideo`, `savePreview`, `saveLivestream`) into a single, highly flexible `internalSaveVideoGeneric` function.
- **Code Quality Improvements**:
  - Refactored `getDisplayContextVideo` and `getDisplayContextPlayer` to use lookup tables instead of if-else chains, reducing code duplication.
  - Refactored `getDisplay` to use lookup table pattern for better maintainability.
  - Refactored `getContextRoot` to use lookup table instead of if-else chains.
- **Data-Driven Settings UI**: Centralized settings field generation with a declarative `SETTINGS_FIELDS_SCHEMA` and generic `createFormField` renderer. Replaced 5 repetitive render functions (~275 lines of HTML strings) with schema-driven rendering (~45 lines of field definitions + ~60 lines for `createFormField`). The save logic now iterates over the schema instead of manually reading each of the 18 fields, and numeric clamping + dependency toggles are wired from the same schema. New settings can be added by editing a single schema entry.
- **CSS Vendor Prefix Cleanup**: Removed ~340 lines of redundant `-webkit-`, `-ms-`, and `-o-` vendor prefixes where standard CSS properties were already present.
- **Type-Check Dispatch Maps**: Replaced 3 if/else-if/ternary chains with dispatch maps in `PlaybackController.saveStatus` (type→save setting lookup), `internalSaveVideoGeneric` (type→resolvedType mapping), and `startProcessingSession` (type→setting key lookup). Also converted a 4-branch null-assignment chain in `PlaybackDisplayManager.destroy` to a `switch` statement for readability.
- **Toolbar Function Decomposition**: Refactored `mountSavedVideosModalActionsToolbar` from 576 lines to ~330 lines by extracting 5 helper functions:
  - Extracted `createModeSelector` - generic mode selector builder that unified 5 near-duplicate scrollbar/opacity/style/visibility selectors into a single reusable helper (~80 lines eliminated).
  - Extracted `createViewModeSelector` - list/grid view toggle with grid-only options (always-expand, expansion mode).
  - Extracted `createOverflowToggle` - overflow (⋯) menu toggle button.
  - Promoted `makeToolbarGroup` and `makeDisplayToggle` to standalone IIFE-level functions with explicit parameter passing for `container` and `settings` instead of closure capture.
- **updateVideoList Decomposition**: Refactored `updateVideoList` from 540 lines to ~45 lines by extracting 10 focused helper functions:
  - Extracted `showLoadingState` - manages the skeleton loading overlay (initial/update paths).
  - Extracted `loadVideoItems` - data loading from storage with parallel batch assembly.
  - Extracted `resolvePlaylistTitles` - stable title resolution for Mix (RD) playlists using seed video titles.
  - Extracted `filterItems` - 3-stage filter pipeline (type → search → views/percent).
  - Promoted `getSortValue` from inline closure to standalone function.
  - Extracted `buildVirtualItems` - grid row chunking and virtual item assembly with playlist headers.
  - Extracted `showEmptyState` - empty-state UI with stats reset.
  - Extracted `updateVirtualScroller` - update path: stats bar, item update, scroll restoration.
  - Extracted `initVirtualScroller` - full VirtualScroller initialization with stats bar.
  - Extracted `connectResizeObserver` - grid column reflow on container width change.

## 0.0.10-1

### Added

- **Scrollbar Customization**: Added options in the Saved Videos toolbar to customize scrollbars. #34

### Changed

- **CSS Optimizations**:
  - Replaced `transition: all` with specific properties (background-color, color, transform, opacity) to prevent heavy animations and unnecessary GPU overhead.
  - Added `tabular-nums` (`font-variant-numeric: tabular-nums`) to components rendering numbers to prevent layout shifts.
  - Fixed advanced filters expansion animation jump by replacing `max-height: 90%` with a fixed pixel value.

## 0.0.10

### Added

- **Quick Access Markdown Export**: Added a new `"qa-markdown"` action button to Quick Access slots. This action formats and copies the specific video's metadata and progress to the clipboard as Obsidian-compatible Markdown.
- **Trusted Types Enforcement**: Hardened the script's Trusted Types policy by replacing the passthrough with a strict whitelist-based sanitizer for all dynamic HTML insertions.
- **XSS Prevention**:
  - Implemented automatic HTML escaping for translation parameters to prevent injection via dynamic metadata (titles, views, etc.).
  - Added `getSafeUrl` helper to validate and sanitize all dynamic `href` attributes, blocking `javascript:` and other dangerous schemes.
- **Input & Import Validation**:
  - Added regex-based sanitization for GitHub Gist and Repository IDs to prevent URL manipulation.
  - Implemented field whitelisting for FreeTube database imports to prevent malicious files from injecting internal script flags.
- **Privacy Protection**: Implemented a log scrubbing utility that automatically redacts GitHub tokens and sensitive IDs before copying logs to the clipboard.
- **Auto-cleanup**: Added auto-cleanup for old videos that reach past a configurable amount of days. The success notification includes "Download Backup" and "Undo" buttons allowing users to immediately backup or revert the cleanup. #44
- **Multi-Action Toasts**: Enhanced `showFloatingToast` to support multiple action buttons simultaneously.
- **Saved videos modal - display options toolbar**:
  - Added a toolbar under the searchbar with Quick access and Actions toggles, row-level opacity modes (full / dim until hover / hidden until hover), a per-row overflow menu (⋯) listing all actions available for that entry. #48
  - Added an alternate Grid View layout accessible via a toggle in the toolbar. In Grid View, videos are displayed as thumbnail cards in a responsive multi-column grid. Each card shows a thumbnail with a chevron trigger at the bottom, clicking it opens a metadata dropdown with title, views, stats, and action buttons for that video.
  - Added an option to dim the coloured percentage labels in the list. #48
  - Added toggles to independently show/hide: thumbnails, view counts, progress stats, and the action buttons area.
- **Manual Save Hybrid Mode**: Added a new sub-option to "Manual Save Mode" that allows automatic saving to resume after a video is manually saved or if it was previously saved in the database. #49
- **Time Display Refactor**: Modularized the playback notification system by separating message construction, notification kind determination, and visual surface resolution into semantic helpers. This ensures consistent UI behavior across Watch, Shorts, Miniplayer, and Inline Previews regardless of media type.

### Fixed

- **Double-Escaping Prevention**: Fixed HTML entity double-escaping for titles, authors, and playlists in the saved videos modal. The script now transparently decodes pre-escaped YouTube data before applying safe single-escaping, resolving entity display bugs like `&amp;` or `&#39;` while maintaining maximum XSS protection.
- **Mobile Layout & Sizing**: Implemented a responsive layout for the "Saved Videos" modal on small screens and mobile devices (max-width: 600px). #47
- **Initialization Race Condition**: Fixed a bug where `handleNavigation` was triggered by `yt-helper-api-ready` before `initializeGlobal` finished loading user settings. This caused video sessions (like Shorts) to start with auto-save disabled (`isAutoSaveEnabled = false`), preventing playback from being tracked and the UI from being injected.
- **Persistence Rescue Confusion**: Fixed a bug where returning to a completed video would incorrectly display "Fixed Start Time" icons and text. The script now correctly distinguishes between technical re-seeks and user-defined fixed start times.
- **DisposableStore Lifecycle**: Resolved a memory leak issue by splitting `DisposableStore` into `clear()` (for resource reset without disposal) and `dispose()` (final cleanup).
- **ytcfg Runtime Safety**: Added guard clauses for the global `ytcfg` variable to prevent `ReferenceError` crashes during rapid YouTube SPA transitions.
- **CSS Standard Compatibility**: Replaced non-standard `GM_addStyle` tagged template usage with standard function calls for improved cross-manager compatibility.
- **Playlist Title Loss**: Resolved an issue where `playlistTitle` was being saved as `null` when a `lastViewedPlaylistId` was present. The fix involves (1) hardening metadata resolution to prevent `undefined` leakage, (2) upgrading the metadata cache to allow "context upgrades" when a video moves from preview to watch, (3) expanding title fetch logic to include the `preview` context, and (4) protecting session metadata from `null` overwrites during asynchronous merging.
- **Ad Detection False Positives**: Fixed a loop where the script incorrectly identified videos as being inside an ad container (`within_ad_container`). This was caused by overly broad masthead selectors and a generic container check (`.ytp-ad-module`, `.video-ads`) that only looked for children presence without verifying their visibility. The script now removes broad wildcard selectors and verifies that at least one child is actually visible before flagging an ad container.
- **Miniplayer Transition Failure**: Fixed a race condition during SPA navigation where the miniplayer failed to initialize when transitioning from a video page. The `bootstrap` logic was skipping miniplayer detection if the page type was still reported as `watch` by YouTube's internal state. Miniplayer detection now runs independently of the reported page type to ensure immediate session handover.
- **Navigation Session Deadlock**: Resolved a loop where stale `watch` sessions would keep running after navigation to a non-watch page, preventing new `miniplayer` sessions from starting due to context stickiness. Implemented session self-termination upon context mismatch in `startProcessingSession` and refined `handleNavigation` to ensure proper cleanup when leaving the `watch` context.
- **Livestream Channel URLs**: Fixed bug where livestreams accessed via channel URLs like `https://www.youtube.com/@CHANNEL/live` would not save playback progress. The issue was caused by ID mismatch validation failing because these URLs don't contain video IDs. Updated `parseYouTubeResource()` to recognize `/@handle/live` and `/channel/*/live` patterns, and modified the watch context resolver to trust the player's video ID when the URL doesn't contain one.

### Changed

- **Selector Infrastructure Refactor**: Replaced scattered selector constants (`ELEMENTS`, `CLASSES`, `IDs`, `ATTRIBUTES`) with a centralized `SELECTOR_DEFINITIONS` architecture and automatic selector compilation system.
  - **Semantic Selector API**: Added hierarchical selector accessors such as `SELECTORS.player.movie` and `SELECTORS.shorts.container` to improve readability and reduce direct dependency on raw selector groups.
  - **Automatic Selector Compilation**: Implemented automatic generation of CSS selectors for classes (`.`), IDs (`#`), attributes (`[]`), and player state classes from raw definitions.
  - **Raw vs Compiled Selector Separation**: Added explicit `RAW` selector access to safely distinguish between CSS selector APIs and raw DOM APIs (`MutationObserver`, `hasAttribute`, `getAttribute`, etc.).
  - **Immutable Selector System**: Added robust recursive `deepFreeze()` protection to prevent accidental runtime mutation of selector infrastructure.
  - **Selector Utilities**: Added reusable selector composition helpers (`join`, `within`) and dynamic selector generators (`byData`, `attrEquals`, `hasClass`).
  - **DOM Attribute Helpers**: Added DOM-aware attribute utilities (`hasAttr`, `getAttr`, `setAttr`, `removeAttr`) using raw attribute definitions internally.
  - **Player State Separation**: Moved inline player state classes (`playing-mode`, `buffering-mode`, `unstarted-mode`) into dedicated `playerStates` definitions for improved conceptual separation.
  - **Selector Query Helpers**: Added lightweight DOM query utilities (`$`, `$$`) for consistent selector usage across the codebase.
  - **Naming Standardization**: Standardized selector naming conventions and semantic grouping across Shorts, Miniplayer, Inline Preview, and main player systems.
  - **Ad Detection Selectors**: Refined ad-detection selectors to reduce false positives.
- **High-Frequency Caching (LRU)**: Replaced standard `Map` caches with `SimpleLRUCache` for metadata, ad detection, and playlist resolution to ensure bounded memory usage.
- **Bundle Optimization**: Pruned `FALLBACK_TRANSLATIONS` to focus exclusively on `en-US` base to reduce script weight.
- **Video Processing Router**: Consolidated the duplicated Watch, Shorts, Miniplayer, and Inline Preview processing entry points into `processMediaVideo()` with per-context configuration hooks. This keeps the shared session-start pipeline in one place while preserving context-specific safeguards for SPA ID mismatches, miniplayer priority, preview debounce, and ad blocking.
- **Operation Flow**: Added `docs/operation-flow.md` documenting the runtime path from YouTube page load/navigation through video observation, context resolution, session orchestration, resume, interval checks, and final playback progress persistence.
- **Playback Display Manager**: Centralized player button group state, playback notifications, fixed-time UI sync, manual-save button targeting, display timeouts, and play-listener cleanup behind `PlaybackDisplayManager`, and removed legacy per-context message wrappers so new paths call the manager directly.
- **Playback Display Encapsulation**: Refactored DOM injection for time displays (watch, shorts, miniplayer, preview) by moving `initTimeDisplay` logic directly inside `PlaybackDisplayManager.ensure()`, encapsulating global UI references to avoid cluttering the script and improve efficiency.
- **Language Detection System**: Upgraded `detectBrowserLanguage` with a two-pass matching strategy (exact match then prefix match) and performance optimizations. The new implementation uses a `Map` for O(1) exact-match lookups and pre-calculates normalized keys to reduce overhead during prefix scanning, ensuring robust and efficient detection of the user's preferred language across different browser implementations.
- **Storage Architecture Refactor**: Eliminated redundant storage access patterns by refactoring `Settings` and `Filters` objects to use the centralized `Storage` API instead of direct GM_getValue/GM_setValue calls. This removes duplicate logic for key prefixing, error handling, and storage backend routing, centralizing all persistence operations through the unified Storage abstraction layer.
- **Lifecycle Memory Management (`DisposableStore`)**: Implemented a centralized `DisposableStore` class with two instances: `GlobalDisposables` (script-wide, cleared on unload) and `ModalDisposables` (cleared every time the Saved Videos modal closes). Replaced all manual `addEventListener`/`removeEventListener` tracking arrays (`globalNavigationListeners`, `floatingButtonListeners`, `modalVisibilityListeners`, `YTHelperListener`) with a unified `addDisposableListener(target, event, handler, options, store)` helper that automatically registers cleanup in the appropriate store. Migrated all modal toolbar interactions (drag-and-drop reordering, visibility toggles, opacity modes, overflow menu, event delegation) and all script-wide listeners (navigation, YTHelper, floating button) to this system. `cleanupGlobalListeners` and `closeModalVideos` now call `.dispose()` on their respective stores, with `ModalDisposables` auto-resetting after disposal so it can be reused across repeated open/close cycles. `createElement`'s `onClickEvent` option now also accepts a `store` parameter for automatic registration.
- **Translation Utility Logs**: Upgraded the `apply_translations.mjs` script output to include a detailed, styled execution summary showing exactly which languages had translations added or updated, and listing all unmodified languages in the console.

## 0.0.9-15

### Fixed

- **old-youtube-player**: Implemented a fallback style if a user has userscripts that remove Delhi classes, restoring the pill button group visibility in the progress bar. https://github.com/Alplox/Youtube-Playback-Plox/issues/46#issuecomment-4366541757
- **Observer Duplication**: Removed duplicate MutationObserver from `waitForWatchPlayerReactive` function that was causing race conditions and duplicate video processing. The function now uses only polling and timeout mechanisms, while DOM mutation detection is handled exclusively by the main observer system in `initObservers`.
- **Infinite Recursion in setLanguage**: Fixed "too much recursion" error by implementing fallback to direct storage access when Settings.get() causes recursion during initialization.

## 0.0.9-14

### Fixed

- **Watch Player Detection - Reactive Observer**: Replaced polling-based detection with a hybrid MutationObserver approach for Watch player bootstrap. When `#movie_player` is not found on a watch page, the script now uses a reactive MutationObserver to detect the player immediately when it appears, plus a 4-second safety timeout. #46

### Changed

- **YouTube Helper API**: Re-added support for YouTube Helper API, using a more unified method to detect the presence of the API. (The API may spit out some minor errors, but they are not a problem as they don't/shouldn't break the script)

### Added

- **Spotify Quick Access**: Added a new button to open/search for a saved video in Spotify. (This was a personal userscript that I decided to share here so I can deprecate it.)

## 0.0.9-13

### Fixed

- **instanceof Element**: Added verification instanceof Element to prevent DOM errors
- **Shorts Ad Detection Fix**: Fixed a bug where ads in Shorts were not being detected and were saved as regular shorts. The root cause was a 250ms cache in `AdDetector.isNodeWithinAdContainer` that stored the result of the initial check (which only verified in-feed ad containers). When the `ad-created` class appeared dynamically on the Shorts player AFTER the first check but WITHIN the 250ms cache window, subsequent calls would return the cached `false` result, allowing ads to bypass detection. Fixed by moving all player class checks (`ad-created`, `ad-showing`, `ad-interrupting`) to execute BEFORE the cache lookup, ensuring these dynamic classes are always checked fresh without cache interference.
- **GitHub Token Validation**: Added token validation for GitHub backups before saving. Invalid tokens are now rejected.
- **Gist ID preservation**: Fixed a issue where script was using `githubSettings.gistId` instead of `githubSettings.gist.id` completly ignoring Gist ID enter by user. #43
- **Watch Observer Hardening**: Refactored the Watch observer initialization to use `DOMHelpers.getWatchPlayer()`. This ensures the observer only targets the legitimate main player and explicitly excludes `#movie_player` instances located within a miniplayer, preventing redundant triggers.
- **UI Robustness**: Added fallback selectors (`.ytp-left-controls`) for the progress bar.
- **Resume Robustness**: Implemented post-seek persistence verification (800ms) and anti-overwrite protection to prevent YouTube's native resume from overwriting YPP history for users logged in into their Youtube accounts.

### Changed

- **Logging System**: `logLog` now uses `console.log` instead of `console.debug` for better visibility in environments where `debug` output is filtered. Added grouping methods (`logGroup`, `logGroupEnd`) to improve log organization in the console.
- **GitHub Backup Optimization**: Added pre-check before scheduling backup intervals to avoid unnecessary 5-minute polling when autoBackup is disabled or no valid token is configured. The script now verifies `autoBackup + token` presence for both Gist and Repository before creating any intervals.
- **Youtube Helper API**: Removed library `Youtube-Helper-API` upon facing errors `Error in _handlePlayerUpdate: TypeError: appState.player.playerObject.querySelector is not a function` that were causing the script to break. Reported findings to developer. #42

## 0.0.9-12

### Fixed

- **Initial Load Race Condition in `handleNavigation`**: Fixed a redundant session teardown cycle that occurred on every hard page load. The `handleNavigation` guard was checking `newPageType === lastHandledPageType` to skip unnecessary reinitializations, but `lastHandledPageType` starts as `null` on first load, so the check always fails and the bootstrap session was torn down and re-created. The fix introduces `isSamePageContext` which also evaluates to `true` when `lastHandledPageType === null` (first load), allowing an already-active session for the same video to be preserved without a redundant observer teardown cycle.

## 0.0.9-11

### Fixed

- **Delay of 5 seconds on Sequential Videos (Shorts)**: Fixed a bug where watching sequential videos or swiping to the next Short would cause the auto-save interval to stall for exactly 5 seconds. This was caused by the YouTube video element retaining the `lastSavedTime` of the previous video in the DOM dataset, triggering the "backward jump protection" false-positive. The fix ensures `lastSavedTime` and `lastResumedTime` dataset attributes are wiped immediately upon creating a new tracking session.
- **Phantom 00:00 Saves & Fast-Path Race Condition**: Resolved a critical race condition where navigating via SPA could overwrite saved progress with `00:00`. Applied a strict `isResumePending` lock to block automatic `saveStatus` ticks while the asynchronous `resume()` logic awaits the player to become ready. Added specific protection to the inline preview fast-path (220ms timer) which previously bypassed initialization locks.
- **Player Readiness Delay Hardening**: Fixed a bug where `isReady()` in `PlaybackController.resume` would attempt seeks too early by enforcing a strict `readyState >= 1` requirement for Watch and Shorts contexts, preventing YouTube from forcefully resetting playback to 0 during its internal load cycle.
- **Zombie Interval Termination**: Resolved an issue where "Deteniendo sesión [miniplayer]" logs would repeat indefinitely after navigating away from a miniplayer. This was caused by a race condition where a session could start its interval even if it had been finalized during an asynchronous operation (like fetching metadata). Added three-point protection: (1) post-fetch validity check to abort stale sessions, (2) interval self-destruct check that clears the timer if the session is no longer active, and (3) immediate `intervalId` registration so `finalizeSession` can always clear it even during early setup.
- **Quality Change Progress Loss**: Fixed a bug where changing video quality would cause the script to re-apply the seek to the last saved point, losing unsaved progress. The script now detects quality changes by comparing the videoId before and after src changes in the Watch observer. When the videoId remains the same (quality change), the session is marked with `isPlayerSettingsChange` flag and the initial seek is skipped, preserving the user's current playback position. Only real video changes (different videoId) trigger a full session restart with seek re-application.
- **Memory Leak Prevention - AbortController**: Added AbortController to each session for automatic cleanup of event listeners. The AbortController is created in `startProcessingSession` and aborted in `finalizeSession`, ensuring that any listeners added during the session are properly cleaned up when the session ends, preventing memory leaks.
- **File Size Validation for Exports**: Added file size validation before exporting data to prevent GitHub API errors. Exports are now validated against GitHub's limits: 50MB for repository files (conservative limit to avoid Git warnings) and 10MB for Gists. Users receive a clear warning message if their data exceeds these limits.
- **Manual Save Notification Fix**: Fixed an issue where manual save notifications would not display when the video was paused with a seek message. The play event listener now cleans up properly when a manual save occurs, the seek dataset is cleared, the message element's innerHTML is completely cleared to ensure the seek SVG is removed, and the immediate clear condition in `updateWatchPlaybackBarMessage` now excludes manual saves to prevent the notification from being cleared immediately after being shown.
- **RouteContextResolver + ContextLock Unificado**: Added a centralized route resolver with active-node scoring and anti-flip hysteresis to arbitrate `watch/shorts/miniplayer/preview` ownership per `<video>`. Session start/save now requires a strict context lock, preventing cross-player contamination and accidental saves under the wrong context.
- **Session Orchestrator + Session State Machine**: Refactored session lifecycle control into a single orchestrator with explicit states (`starting/active/transitioning/stopping/finalized`), strong finalization, identity-key + transition-token dedupe, and invariant tracking. This removes scattered start/stop paths and reduces duplicate session churn during SPA transitions.
- **Explicit Handoff for Valid ID/src Transitions**: Replaced blind kill-on-`hasIdChanged` behavior in preview/miniplayer valid transitions with explicit `intraNodeHandoff` logic. Legitimate src/video transitions now hand off session ownership instead of terminating processing.
- **Session-Scoped Fallback Manager**: Moved retry/watchdog behavior to a token-validated `SessionFallbackManager` bound to active sessions. Fallback callbacks now abort immediately on stale/finalized sessions to avoid zombie retries and cross-session interference.
- **Anti Re-Seek Cooldown for Miniplayer**: Added a guarded resume policy for miniplayer sessions. Resume is now skipped when playback is already active near the saved progress or when the same miniplayer/video already received a resume attempt in the last 5 seconds, preventing repeated seeks after SPA navigation churn.
- **Preview Bootstrap Guard While Miniplayer Active**: Fixed a preview bootstrap condition that was effectively always true, causing preview sessions to be enqueued during miniplayer playback. Preview processing is now suppressed while miniplayer is active to prevent competing seek/session churn.
- **Miniplayer Transition Handoff**: Added explicit handoff logic for miniplayer `src`/ID transitions. When a new video takes over the same miniplayer `<video>` element, the old session now re-queues the element instead of stopping permanently on `ID cambiado` log, preventing false dead-stops on legitimate next-video changes.
- **Inline Preview Watchdog**: Added a lightweight watchdog loop for active inline previews to re-enqueue preview sessions when YouTube reuses the same player without emitting reliable `src` mutations. This fixes delayed/missed preview saving starts in edge cases.
- **Preview First-Save Fast Path**: Added an immediate preview save attempt (~220ms after session start) instead of waiting for the first periodic tick. This improves short-hover reliability where users leave before the default 1s interval.
- **Structured Session Telemetry + Fail-Safe Mode**: Added structured telemetry (`decision`, `reason`, `context`, `sessionId`, `transitionToken`) across routing and save decisions. Introduced auto-activated safe mode (`FailSafeManager`) that degrades complex handoffs to simple restart paths under repeated invariant/transition failures.
- **Responsive Ad Detection**: Added a 250ms `WeakMap` cache to `AdDetector.isNodeWithinAdContainer`, eliminating performance bottlenecks during high-frequency hover events.
- **Modern Selector Support**: Updated `AdSelectors` to include modern YouTube view-model markers and expanded the `playerAdClasses` to consistently cover all player types (Watch, Shorts, Preview). #37
- **Critical False Positive Fix in `AdDetector`**: The first check in `isNodeWithinAdContainer` was using `inAnyAdContainers`, which includes `inPlayerAdContainers` selectors (`.ytp-ad-module`, `.video-ads`, `#player-ads`). These are **permanent nodes** that YouTube keeps in the `#movie_player` DOM at all times - even when no ad is playing. This caused any `<video>` element inside the player to always return `true`, blocking legitimate video sessions. Step 1 now only checks `inFeedAdContainers` (elements that are definitively ad-specific). Player-internal detection is handled exclusively in Step 2 via class checks, `adPlacements` API signal, and `findVisibleAdUi`.
- **Dead Code Removal**: Deleted `hasShortDurationAdUi` and `classifyClickedLink` from `AdDetector` - both had zero call sites in the entire script. Also removed the orphaned `inAnyAdContainers` and `shortDurationAdUi` keys from `AdSelectorText` and the `ytd-in-feed-ad-layout-renderer` entry from `activeAdUi` (a page-level element that can never appear inside a player root).
- **Session Resume After Ad**: Fixed a bug where sessions terminated by ad detection (mid-interval) would never restart after the ad ended. The session now calls `enqueueVideo` when stopping due to an ad, which registers the video in `activeAdWaiters`. Once the `<video>` element stops reporting as an ad, `activeAdWaiters` automatically triggers a new session. `videoTypeCache` is also cleared to unblock the deduplication guard.
- **Memory Leak Prevention in Caches**: Implemented LRU (Least Recently Used) eviction with size limits for `AdDetector` caches to prevent unbounded memory growth during long sessions. `_videoMetadataCache` now limits to 100 entries and `_adIdCache` to 50 entries, with automatic eviction of oldest entries when limits are reached. `_adIdCache` also promotes entries on access to maintain LRU ordering.
- **Improved Preview Ad Blocking**: Refined the "Link Association" strategy to correctly identify ads in the Home feed grid by associating isolated previews with their source thumbnails and "Sponsored" badges.
- **False Positive Ad Recovery Hardening**: Improved ad-recovery flow by centralizing waiter registration and adding a periodic fallback check (2s). This guarantees automatic session re-enqueue even when `timeupdate`/`play` events do not fire after a temporary false ad detection.
- **Optimized Metadata Resolution**: Implemented a global `_videoMetadataCache` (Map) with a 5-minute TTL to drastically reduce redundant DOM lookups and API calls.
- **Throttled Session Starts**: Introduced a 150ms debounce for Preview sessions to prevent CPU spikes when scrolling through the Home feed.
- **Ghost Cleanup (Preview & Miniplayer)**: Resolved a "memory leak" where hidden preview and miniplayer elements continued triggering background logs; sessions are now terminated immediately if the player is hidden (0 width/height).
- **Navigation Robustness**: Fixed a race condition where the Player API reported stale IDs during SPA transitions; implemented Video ID validation against URL and a session-aware navigation guard.
- **Preview ID Validation**: Added context-based ID check for inline previews to prevent stale IDs from previous hover sessions from being processed.
- **Manual Save Stability**: Fixed a `TypeError` in manual save mode by adding null guards for video metadata and bypassing the refresh cooldown when info is missing.
- **Seek Message Cleanup on Play**: Fixed an issue where the "Resumed at" message would persist indefinitely when a video was paused after a seek and then began playing. Added play event listeners with WeakMap tracking to automatically clear seek messages when playback resumes across all video types (Watch, Shorts, Miniplayer, Preview).
- **Memory Leak Preventions - Event Listeners**: Fixed memory leaks where event listeners were added multiple times but never removed.
- **False Completion Count Guard on End-Resume**: Added a session-level guard that marks completion as already accounted for when a resume seek starts directly in the completion zone (end threshold). This prevents phantom "completed view" increments on reload while still allowing a new completion count after a real replay cycle. #38
- **Miniplayer Preservation During SPA Navigation**: Prevented forced observer/bootstrap reinitialization when a preserved miniplayer session is already active on non-watch navigation. This avoids unnecessary session restarts and redundant seek re-application during normal miniplayer playback continuity.
- **Theater Mode Navigation Guard**: Prevented an unnecessary playback re-seek when toggling Theater Mode. The script now verifies both the video ID and the page type during navigation events; if both remain identical (as they do during layout-only shifts), the aggressive teardown and re-initialization of the session is bypassed. This ensures uninterrupted playback while still correctly handling transitions between different player contexts (e.g., Miniplayer to Watch). #36
- **Memory Leak Prevention (SPA Safety)**: Fortified the script to ensure stable memory footprint during extended YouTube SPA navigation sessions:
  - **Namespace Validation**: Replaced local IIFE flags with a global `window.__YPP__` namespace initialization guard, preventing duplicate script injection collisions across userscripts managers and dynamic iframes.
  - **Full Teardown Cleanup**: Implemented an aggressive teardown strategy when navigating away from video objects. The script now proactively cancels display timers, and neutralizes nested closures instead of silently waiting for garbage collection.

### Changed

- **URL Video ID Extraction**: Refactored the `extractOrNormalizeVideoId` function to use a more robust method for extracting the video ID from the URL. Renamed to `parseYouTubeResource` to better reflect its purpose.
- **Text Colors**: Changed text colors to be less bright and more eye-friendly on dark background. https://github.com/Alplox/Youtube-Playback-Plox/discussions/29?sort=new#discussioncomment-16719359
- **VirtualScroller Performance Optimization**: Replaced `debounce` with `requestAnimationFrame` for scroll event handling, maintaining DOM state synchronization without accumulating intermediate events. This prevents complete UI rendering lockups ("white voids") during continuous scrolling, ensuring the virtual list updates fluidly.
- **AdDetector Subsystem Overhaul**: Re-architected entire Ad Detection module to drastically reduce layout thrashing on the main thread:
  - **Memory Cleanup**: Pruned massive dead-code arrays from `AdSelectors` to save load-time and memory parsing overhead.
  - **Reduced NodeList Allocations**: `findVisibleAdUi` now uses hybrid grouped queries (`querySelectorAll` evaluating dynamically against layout conditions) alongside an explicit frame-tick memoization (`requestAnimationFrame` tracker), entirely preventing cascade DOM queries.
  - **R-Search (`isVideoIdAnAd`)**: Replaced slow O(N) entire-document `href` string-search iterations with constrained O(K) reverse-search bounds limited exclusively to visible ad-container grids.
  - **Shorts Module**: Eliminated legacy `debounce` block logic inside `shortsPanelObserver` in favor of asynchronous `ticking` explicitly tied to the CPU render pipeline.
  - **Preview Ad Detection Bug**: Reactivated `isVideoIdAnAd` validation inside `processPreviewVideo`. It had been commented-out historically due to performance penalties, but thanks to the new O(K) constraints it now reliably blocks initial phantom 0-second saves caused by asynchronous DOM lazy-hydration on feed ads.
- **getPlayerVideoId Robustness Improvements**: Added try-catch protection around `player.getPlayerResponse()` to prevent crashes from rare YouTube player exceptions. Added URL validation (`v=` parameter) for watch pages only before falling back to URL extraction to avoid false positives. Shorts URLs use `/shorts/ID` format and are handled separately. Optimized timestamp handling with a single `Date.now()` call for consistency.
- **Enhanced Storage Usage Indicator**: Added detailed storage usage indicator in the saved videos modal showing three values with tooltips: space used by saved videos, total IndexedDB usage, and available IndexedDB space. Includes a manual recalculate button with debounce protection and memory-safe cleanup. Uses optimized calculation via storageCache for instant results.
- Refactor/Fix: `getWatchPlayer` now uses `querySelectorAll` with filtering to support multiple `#movie_player` instances and exclude the one belonging to the active miniplayer.
- **README.md**: Updated the README.md files to a new and more "modern" style.

### Added

- **FreeTube Quick Access** - Added support for opening saved videos directly to FreeTube. #39
- **resumeCompletedFromStart**: Added a new setting: "Resume completed videos from the start". When enabled, videos that were previously completed will no longer resume at the final timestamp. Instead, they will start from 00:00. This prevents the player from seeking to the end on load, which would immediately trigger autoplay to the next video, and gives users a chance to watch the video again without it being skipped.
- **AGENTS.md** - Documentation for LLM's Agents that help maintain and improve the script.
  - **Gotchas.md** - Documentation about the particular issues and gotchas when maintaining and improving the script.
- **Functionality Scripts** - Scripts tools to make life easier.
  - `generate-structure.mjs` - Scans the main userscript file `youtube-playback-plox.user.js` for MARK comments, functions, classes, and modules to generate a technical map of the code.
  - `sort-translations.mjs` - Sorts the translations in `translations.json` to a standardized order.
  - `validate-translations.mjs` - Checks `translations.json` for consistency across all locales.
  - `apply_translations.mjs` - Helper script to add new translations to the translations file `translations.json`.

## 0.0.9-10

### Added

- **Persistent Storage**: Implemented `navigator.storage.persist()` during initialization. This protects the IndexedDB video progress database from being automatically deleted by the browser when the device runs out of disk space, ensuring a much more reliable storage and preventing unexpected data loss. (Have to be accepted by the user, depending on the browser)

## 0.0.9-9

### Fixed

- **Completion History Daily Regeneration**: Fixed a bug where the `daily` object in `completionHistory` remained empty after migration from legacy array format. Added logic in `normalizeVideoData` to regenerate `daily` counts from existing `events` when `daily` is empty but events are present.
- **Robust Loop Tracking**: Fixed a bug where automated replays (especially in auto-looping Shorts) failed to accurately record multiple views in the same session due to narrow time reset thresholds. Implementing relative delta tracking and hybrid finish calculations now ensures seamless loop counting for shorts and normal videos of any duration.
- **Completion History Memory Safety**: Hardened the video data processing architecture by enforcing immutable array cloning for `completionHistory` across all save operations (preventing accidental context mutations) and introducing a strict 50-entry timeline cap with 2-second timestamp deduplication in `normalizeVideoData` to restrict unbounded IndexedDB storage growth.
- **Fixed Time Completion**: Resolved a bug where video completion was not registered in the watch history when a video had a fixed start time. Additionally, fixed an issue where clicking "Replay" would reset the video to 0:00 instead of the fixed start time; the script now correctly detects replays and re-applies the saved fixed position. #32
- **Fixed Time ReferenceError**: Fixed a `ReferenceError ('alertStyles' is not defined)` in `syncFixedTimeUI` that occurred when assigning a new fixed start time, migrating the alert style purely to dynamic configurations.
- **Range Input Synchronization**: Improved the behavior of Views and Percentage range filters.
  - **Sanitization**: Fixed a bug where non-numeric characters (like "e", ".", or "-") were allowed by switching inputs to `type="text"` with `inputmode="numeric"`.
  - **Auto-Preset Detection**: Added real-time synchronization so that if manual inputs match a standard preset (e.g., 0-0 for All, or 1M+), the dropdown automatically selects that preset instead of remaining as "Custom".
  - **Dynamic Icons**: The percentage range filter now updates its icon (0%, 33%, 66%, 100%) in real-time based on the minimum value selected, consistent with the video list design.
- **Seek Message Persistence**: Fixed an issue where the "Resumed at X:XX" (seek) message would disappear even if the video remained paused. Now, the message persists while the video is paused and only clears after playback begins.
- **Redundant Cleanup Loop**: Fixed an issue where `loadTranslations` would re-add the translation cache to `localStorage` on every load, causing `cleanupNonVideoData` to repeatedly perform migration logic and logs.
- **Management Mode Selection Reset**: Fixed an issue where the selected videos count and button states remained active after deleting selected videos in Management Mode. Now calls `updateManagementFooterState()` after clearing selection to properly reset the UI state.
- **Progress Color at 0%**: Fixed an issue where `getProgressColor()` returned an object instead of an RGB string when percent is 0, causing the inline style to render as `color: [object Object]`. Now correctly returns `rgb(221, 68, 68)` for 0% progress.
- **Deprecated unescape Replacement**: Replaced deprecated `unescape()` function with modern `TextEncoder` for UTF-8 to base64 encoding in GitHub repository backup, eliminating TypeScript deprecation warnings.
- **CSP Violation in Settings Modal**: Fixed Content-Security-Policy violation when opening the Settings modal by removing inline `oninput` handler from interval inputs and replacing with programmatic `addEventListener` calls. Also added validation to enforce minimum value of 1 for interval inputs.
- **Code Style Improvements**: Replaced loose equality operators (`==`, `!=`) with strict equality operators (`===`, `!==`) in 14 null comparisons throughout the codebase to follow ES2025 best practices.
- **Dropdown Overlap**: Fixed a bug where multiple custom dropdowns (Sort, Filter by type, etc.) in the advanced filters panel could remain open simultaneously. Removed `e.stopPropagation()` from triggers to allow the global outside-click listener to correctly close other open dropdowns when a new one is clicked.
- **Improved Error Logging**: Added `logError` calls to critical silent catch blocks in `loadTranslations`, `getPlaylistName`, and `cleanupNonVideoData` to improve troubleshooting for failed network requests and corrupted metadata migration.
- **Theme Detection**: Added `applyTheme()` function to set the attribute `[data-theme="dark"]` during initialization and `observeThemeChanges()` with MutationObserver to automatically update when YouTube toggles between light/dark modes.

### Added

- **Playlist Clear Selection**: Added a "Clear selection" button in Playlist Creation Mode.
- **ISO 3166**: Added `ISO_3166` to `LANGUAGE_FLAGS` values. This eliminates the use of emojis and increases compatibility with browsers that did not support them before.
- **SVG Icon Dropdowns**: Replaced natives `<select>` elements in the Saved Videos modal (filter by type and sort) with a custom `div`-based dropdown component (`createCustomDropdown`) and in the Settings modal for the language. This allows displaying SVG icons next to each option, something the browser's native `<option>` element does not support.
- **YouTube Helper API Integration**: Added a persistent listener for `yt-helper-api-ready` to handle "silent" video updates in Single Page Application (SPA) mode (e.g. Playlists and Shorts). This ensures that progress is correctly saved and resumed even when YouTube navigates between videos without a full page reload or a visible player change.
- **Hide Timestamp Option**: Added a specific toggle in the 'Notifications' settings block to completely hide timestamps (`[12:34]`) from video alerts, giving users more flexibility for a cleaner UI even if keeping text or icon displays.
- **Changelog.md**: Added a changelog to keep track of the changes made to the script.
- **Granular Alert System**: Replaced the previous fixed alert styles with a granular system. Users can now independently toggle icons, messages, and timestamps for video alerts.
- **Live Alert Preview**: Added a real-time preview in the Settings modal that shows exactly how alerts will look based on the selected configuration.
- **History Button Toggle**: Added a new setting to show or hide the "Saved Videos" history button in the playback bar.
- **Button System Refactor**: Refactored the button CSS system to use CSS custom properties (`--btn-bg`, `--btn-bg-hover`, `--btn-bg-active`, `--btn-color`) for each variant.
- **Playlist Color Refactor**: Refactored `generatePlaylistColor()` and `generatePlaylistBorderColor()` to use CSS variables from the button system (`--ypp-primary`, `--ypp-info`, `--ypp-success`, `--ypp-warning`) instead of HSL color generation. This ensures AAA contrast compliance with the new button and text color system. Background colors use `color-mix()` with 15% opacity for a soft appearance, while borders use full color for visibility.

### Changed

- **Refactor**: Migrate `completionHistory` to structured CQRS object (events/daily/total) enabling unbounded analytical metrics and O(1) sorting performance, decoupled from strict normalization processes.
- **Asynchronous Thumbnail Skeletons**: Improved the Saved Videos modal UX by rendering video list items instantly with a skeleton layout for the thumbnail while the valid image URL loads asynchronously, preventing layout blocks and empty gaps during fast scrolling.
- **Motion & Spring UI**: Implemented cascading staggered entry animations for modal windows and applied organic spring physics interpolation (`cubic-bezier`) to Toast notifications and expanding filter panels for a fluid feel.
- **Skeleton Loaders**: Replaced loading spinner with fully composed Skeleton UI cards reflecting layout structures.
- **Alert Logic Refactor**: Completely refactored the internal alert construction logic to support dynamic combinations of icon, text, and time components.
- **Settings UI Optimization**: Modernized the Notifications section of the settings modal for better clarity and usability.
- **Metadata Synchronization**: Improved metadata extraction by leveraging the latest API refiring capabilities for better accuracy during seamless transitions.
- **Import Limit Increase**: Increased the maximum file size for FreeTube imports from 10MB to 50MB to support larger watch histories.
- **Language Management Optimization**: Refactored `setLanguage` to avoid redundant storage writes and improved the fallback detection logic using ES2025 features.
- **Translation System Overhaul**: Replaced the expensive pre-init deep merging of translations with a dynamic "waterfall" fallback in the `t()` function. Refactored `loadTranslations` to avoid redundant caching of local constants, ensuring the script only uses external data when truly available.
- **Legacy Storage Removal**: Eliminated `isOldFormat` logic and `playlistKey` dependencies from video action handlers. The script now exclusively uses the modern standalone IndexedDB format for all video entries, simplifying the codebase and improving reliability.
- **Import/Export Footer UX**: Unified the Saved Videos modal footer into two primary buttons (`Import` and `Export`) and added compact upward dropdown menus to choose JSON or FreeTube format on click.
- **Management Mode UX**: Moved Import/Export actions into Management Mode and unified export actions for both "All" and "Selected" under the same dropdown design to reduce redundancy.
- **Management Footer Visual Hierarchy**: Reorganized management actions into grouped sections (selection/data/destructive/session), applied semantic button variants, and added dynamic disabled/count states for selected-only actions to improve clarity and prevent accidental clicks.
- **Hidden Selection Recovery**: Fixed an edge case where selected videos could become hidden after applying filters with no clear way to deselect them. The management footer now indicates hidden selected count and allows clearing all selections directly from the selection toggle flow.
- **Dedicated Selection Reset**: Added a dedicated `Clear selection` action in Management Mode and new fallback-only translation keys to explicitly indicate hidden selected items in current results.
- **Advanced Filters UI Redesign**: Compacted the advanced filters panel from a 2-row layout into a single unified 4-column grid. Sort, Type, Views, and Percent filters now share the same row. Each filter column shows a chip-label (icon + name) above its control for clarity. Range filters (Views/Percent) are now fully inline: preset dropdown and Min–Max inputs share a single horizontal row. Removed the old external text labels in favor of consistent chip-labels across all filter columns.

### Removed

- **Legacy Settings**: Removed the obsolete `alertStyle` and `hideTimestamp` settings in favor of the new granular flags.

## 0.0.9-8

### Fixed

- **GitHub Settings Undefined**: Fixed a `TypeError` ("can't access property 'lastSync', s is undefined") that occurred during Settings UI rendering when a legacy or partial GitHub Backup configuration lacked `gist` or `repo` properties. Now it uses a secure fallback to `CONFIG.defaultGithubSettings[type]`.

## 0.0.9-7

### Added

- **Pre-Migration JSON Backup**: Added an automated prompt that recommends downloading a JSON backup of saved videos before executing any data structure migrations on `IndexedDB`. #22
- **Protected Videos Feature**: Added a "Protect" option to saved videos to prevent accidental deletion. Protected videos cannot be removed through individual, bulk, or "Clear All" actions until manually unprotected. #17
- **Visual Protection Indicators**: Protected videos are highlighted in the saved videos list with a golden border and a locked icon for easy identification. Deletion logic automatically skips protected items and provides feedback on how many items were preserved.
- **Filter Redesign**: Implemented a collapsible "Advanced Filters" section in the Saved Videos modal to maximize vertical space.
- **Active Filter Indicator**: Added a dynamic badge to the "Advanced Filters" toggle that displays the number of active hidden filters, providing clear feedback when results are being narrowed.
- **Categorized Sort UI**: Reorganized the sorting dropdown into logical groups using `<optgroup>` for better usability.
- **Advanced Bidirectional Sorting**: Implemented 14 sorting options including Date, Title, Author, Duration, Watch Count (Favorites), YouTube Views, and Watch Progress, all supporting both ascending and descending orders.
- **Hybrid Filtering**: Combined preset dropdowns (1M+, 50%+, etc.) with custom Min/Max range inputs for Views and Watch Percentage.
- **Responsive Layout Optimization**: Refactored the filter grid to use `auto-fit` and `minmax` for better adaptation across various screen sizes.
- **Independent Management Mode**: A new "Manage Videos" toggle enables selection for bulk removal/export.
- **Completed Filter**: Added a new "Completed at least once" filter to the Saved Videos modal.
- **Data Preservation during Import**: Updated `normalizeVideoData` to ensure the `isProtected` flag is preserved when importing JSON backups.

### Fixed

- **Storage Quota Error Propagation**: Fixed a bug where `IndexedDBAdapter.enqueue()` silently swallowed all IndexedDB errors (including `QuotaExceededError`) by calling `.catch()` without re-throwing. This caused quota failures to never reach `Storage.set`, so the `storage_full` alert was never triggered. The fix makes `enqueue` re-throw errors so they bubble correctly to callers. Additionally, broadened quota detection in `Storage.set` to also check `err.code === 22` (the `QUOTA_EXCEEDED_ERR` numeric DOMException code) and the error message string, for cross-browser compatibility.
- **Smart Filter Presets**: Added a "Custom" (Personalizado) state to range dropdowns that activates when manual values are entered. Also added specific tooltips (Min views, Max %, etc.) to input fields.
- **Virtual Scroller**: When deleting a video, the virtual scroller now preserves its state, so it doesn’t automatically scroll back to the top. #26

### Changed

- **Filter Persistence Architecture**: Replaced redundant `saveFilters` and `getSavedFilters` functions with a consolidated `Filters` object. This follows the same robust pattern as the `Settings` object, ensuring consistent error handling and cross-tab synchronization.
- **Completion History Migration (0.0.9-6 → 0.0.9-7)**: `normalizeVideoData` now automatically backfills a single `completionHistory` entry (using `timeWatched` as the legacy timestamp) for any video that was already marked as `isCompleted = true` before history tracking was introduced. This makes the "Watched X times" counter show **1** instead of blank for pre-existing completed videos, and is idempotent (runs only once per record, on the first read/write cycle post-upgrade).
- **Storage Cleanup & Migration Consolidation**: Simplified the script's initialization flow. The redundant `migrateToFreeTubeFormat` function has been eliminated and its structural normalization logic (desanitizing playlists, enforcing new schema) is now integrated into `cleanupNonVideoData`.
- **Deep Orphan Sweeping & GM_setValue Sanitation**: Expanded the storage cleanup routine to perform a deep sweep of `localStorage` and `GM_setValue`. It now securely migrates legacy configuration flags and gracefully rescues any orphaned video entries left behind by older versions, ensuring a completely clean and unified `IndexedDB` exclusively dedicated to video data.
- **Performance**: Cached `isShortsPreview` in `videoEl.dataset` to avoid repeated `querySelector` calls on each save tick.

## 0.0.9-6

### Added

- **Completion History Tracking**: Videos now record a timestamped history of every time they are watched to completion. This allows tracking repeat views and seeing exactly when a video was finished.
- **Completion Session Toggle**: Added a "Count only once per session" toggle in Settings. If enabled, auto-looping or re-watching a video without navigating away will only count as a single completion, preventing "noise" in history for unattended PCs.
- **Watched Count Indicator**: Added a "Watched X times" badge to video entries in the saved list. Hovering over the badge shows the full history of completion dates, now truncated to the 10 most recent entries with a `(+N more)` indicator for better UI performance.
- **Enhanced Local Translations**: Restored and expanded local `FALLBACK_TRANSLATIONS` within the script (including `es-419` and `fr`) to ensure all new interface elements are correctly localized even if remote translation files fail to load.
- **Support & Error Logs UI**: Added a dedicated sub-section inside the Settings modal to display an ongoing registry of internal script errors dynamically intercepted from `MyScriptLogger.error`. Facilitates robust bug reporting on GitHub Issues by including a "Copy Logs" button that automatically parses the errors with environment data (User Agent, URL, Version) and leverages the native `showFloatingToast` for immediate click feedback.
- **Asynchronous Thumbnail Validation**: Implemented a pre-rendering validation system for video thumbnails in the Saved Videos modal. It sequentially checks for the best quality available (WebP MaxRes, JPG MaxRes, HQ720, HQ) and filters out YouTube's low-quality placeholders before rendering, utilizing an in-memory cache to ensure zero performance impact during scrolling.
- **Obsidian Conversion Tool**: Created a new standalone tool (`tools/playback-to-obsidian.html`) that allows users to convert their JSON or FreeTube backups into Markdown. It features a specialized **ZIP mode** that generates individual `.md` files for each video, compatible with **Obsidian Bases** database view.
- **Dependency-free ZIP Builder**: Replaced external JSZip CDN with a custom, pure-JS inline ZIP generator (MiniZip) to ensure the conversion tool works perfectly when opened as a local file (`file://`), bypassing CORS and network restrictions.
- **CSS Cleanup**: Added vendor prefixes and removed redundant code.
- **Updated video existence indicator behavior**: instead of changing the icon, it now changes color on hover when the video exists in the database. (#23)

### Fixed

- **Completion Tooltip Overflow**: Fixed an issue where the completion history tooltip could overflow the screen for frequently watched videos by implementing a truncation system (limit to 10 entries + overflow count).
- **Filter Overflow Fix**: Added `min-width: 0` to video filter grid cells and selectors to prevent layout horizontal overflow on narrow windows.
- **Alert Settings Simplification**: Merged the redundant `showNotifications` checkbox and `alertStyle` dropdown into a single unified setting. The `alertStyle: 'Hidden'` option now handles all notification disabling, streamlining the Settings Modal and reducing configuration complexity.
- **Improved Settings Modal Layout**: Refactored the internal rendering logic of the Settings Modal into modular sub-sections (`General`, `Manual/Automatic Saving`, `Notifications`) for better maintainability and visual organization.
- **New History Icon**: Replaced the previous folder-style icon with a more intuitive `clockRotateLeft` (history) icon for the saved videos list across all playback bar displays.
- **Manual Save UI Accuracy & Performance**: Fixed a bug where the manual save button would erroneously appear on disabled video types (e.g., when the user has `saveLiveStreams` set to false, but manual save mode on). The button's visibility is now dynamically toggled purely via CSS using a `toggleManualSaveVisibility` helper. (#24)
- **Manual Save UI Flicker**: Eliminated UI layout shifting (flickering) by initializing the manual save button in a hidden state (`ypp-d-none`) by default, and removed recurring overhead from `restoreDisplayButtons` that was attempting to incorrectly force visibility every second.
- **Manual Save Notification**: Fixed a bug where the manual save notification was immediately cleared if the user pressed the manual save button while the video was paused.
- **Navigation UI Persistence**: Resolved an issue where "Always start from here" (Fixed Time) messages and other notification artifacts would persist when navigating between videos in Single Page Application (SPA) mode, particularly affecting users in Manual Save Mode. Implemented a proactive `clearAllPlaybackMessages` reset at the start of every new video session.
- **Race Condition Fix**: Resolved a critical "zombie" resume bug where seek operations from previous video sessions were leaking into new video loads during history navigation.
- **Real-time Fixed-Time Updates**: Refactored `syncFixedTimeUI` and modal logic to instantly update the playback bar message and hide/show buttons when a fixed time is assigned from the settings modal.
- **Backup ReferenceError**: Fixed a `ReferenceError` in `performRemoteBackup` where `backupType` was used instead of the local `type` parameter.
- **Last Sync UI**: Fixed `Last Sync` always showing "unknown" after backup. Settings are now re-read from GM storage after a successful backup so the UI reflects the real updated timestamp.
- **Token Not Cleared from UI**: Fixed token input not being cleared from the UI modal after auto-delete in repo mode. The selector now uses the type-specific input name (`gist_token` / `repo_token`), as opposed to the non-existent `githubToken`.
- **ResizeObserver loop logs**: Silenced benign `ResizeObserver loop completed with undelivered notifications` error from being intercepted and logged. This common browser-level warning is now ignored to keep the internal error logs clean and focused on actionable script issues.

## 0.0.9-5

### Added

- **Manual save option**: Users can now toggle between automatic periodic saving of progress (enabled by default) and manual saving via a new save button. (#20)
- **Navigation blocking on Previews**: Prevented YouTube from navigating to the video page when clicking on the custom buttons (modal or manual save) placed over video previews. Added `preventDefault()` to button click handlers and a dedicated click listener to the preview UI container to ensure clicks within our UI area are captured and not bubbled up to the underlying video link.
- **GitHub Backup System**: Automated and manual backup of video progress and metadata to a private GitHub Gist or **Private Repository**, stored independently via `githubSettings`. Added informative UI messages regarding Gist privacy and the inherent behavior of secret Gists.
- **Enhanced Privacy & Repository Support**: Added support for absolute privacy using private GitHub repositories. Implemented specialized logic to verify repository privacy before any data transfer.
- **Token Auto-Destruction**: Added a security feature to automatically delete GitHub Personal Access Tokens from local storage immediately after a manual backup, minimizing credential exposure.
- **Backup Parity & Metadata**: Backup files now include internal metadata (script version, timestamp, total entries) within an internal `__metadata__` key, maintaining parity with manual JSON exports.
- **Embedded Help & Cleanup Guide**: Expanded the integrated help guide with a step-by-step backup cleanup guide (Gist/Repo deletion) and updated security warnings.
- **Security & Privacy Safeguards**: Implemented `password` style inputs for IDs and tokens, added UI warnings against sharing credentials, and truncated IDs in console logs for privacy.
- **UI Refinement**: Optimized the settings modal with tab-specific help guides and security warnings that dynamically update based on the active configuration tab.

### Fixed

- **Playlist Detection on Navigation**: Fixed a bug where the playlist ID was occasionally lost (saved as `null`) during YouTube's internal navigation ("change src" events). Added a URL-based fallback to `getCascadedVideoInfo` to ensure the playlist ID is correctly extracted from the address bar if the player state is temporarily unavailable.

### Changed

- **Update script images**: New images for README files to ilustrate current version.
- **Manual Save Mode Logic**: Refactored save functions to honor `manualSaveMode` behavior across all contexts, allowing the script to skip automatic updates when manual save is active.
- **Improved Export & Sync Logic**: Refactored the core data logic into a reusable `getSyncData` helper to support both local file export and remote synchronization.
- **DOM Helpers & Performance**: Refactored miniplayer queries and general DOM helpers for better reliability and performance.
- **Buttons opacity**: Refactored style for button pill inserted in the progress bar for better contrast and segregation of actions. (#23)

## 0.0.9-4

### Fixed

- **Playback Bar Button Visibility**: Fixed an issue (#21) where the script's button in the playback bar disappeared when the "ProgressBar Gradient" option was disabled. Essential layout CSS for the modern YouTube UI (Delhi) was incorrectly bundled inside the conditional gradient function; these styles are now correctly separated and always injected.

## 0.0.9-3

### Added

- **Trusted Types Security Bypass**: Implemented a privileged bypass for DOM injection. Shifted from unsafe `innerHTML` to a combination of `getTrustedTypesPolicy()` and a fail-safe `GM_addElement` strategy.

### Fixed

- **Livestream Progress Saving & UI Updates**: Fixed a bug in `saveStatus` where livestreams were skipped entirely failing an `!isFinite` HTML5 `<video>` duration check (livestreams have `Infinity` duration). Replaced the check with `isNaN()`. Additionally, resolved a logic bug where `saveStatus` requested UI updates using an artificial `videoType` of `'live'` instead of the layout's `actualType` (`'watch'`, `'preview'`, etc.), causing the progress button and toast notifications to silently fail for all livestreams.
- **Miniplayer Session Lifecycle**: Fixed an issue where navigating to Shorts or another page (except Watch) would aggressively destroy the active miniplayer session, forcing it to reload from storage and blindly apply a `seek` that interrupted playback. The miniplayer's session is now safely preserved across non-destructive navigation events.
- **Miniplayer Button Initialization**: Fixed a bug where transitioning from the main Watch player to the Miniplayer would fail to display the script's UI controls. Refactored `DOMHelpers.getMiniplayerActive` to use modern `.matches()` and `hasAttribute` CSS selections, ensuring the miniplayer is correctly detected and enqueued during the navigation bootstrap phase.
- **Miniplayer Activation Detection**: Fixed a bug where `isMiniplayerActive` was never updated when the miniplayer activated, because the `MutationObserver` was incorrectly listening for `class` attribute changes on `html/body` instead of the `miniplayer-is-active` attribute on `ytd-app`. The observer now correctly watches `ytd-app`, updates the internal flag on activation, and proactively re-enqueues the miniplayer video.
- **Miniplayer Button Container Fallbacks**: Restored commented-out container fallback selectors in `initMiniplayerTimeDisplay` (`.ytp-chrome-controls`, `.ytp-miniplayer-ui`, etc.) to ensure the button has a parent to attach to even when `.ytp-time-display` is absent in certain YouTube layouts.
- **Miniplayer UI Visibility**: Resolved a regression where the time display badge failed to appear in the miniplayer. Expanded control container selectors to include `.ytp-miniplayer-ui` and `.ytp-chrome-bottom` to ensure compatibility with different YouTube layouts and experiments (including Mixes).
- **Miniplayer Lifecycle Management**: Improved `MutationObserver` and `destroyMiniplayerTimeDisplay` to ensure clean DOM removal when the miniplayer is closed or transitioned, preventing "ghost" elements and memory leaks.
- **Inline Preview UI Position**: Fixed an issue where the script control button on inline previews (video thumbnails on Home) was rendered off-screen or behind the red progress bar. Injected positional CSS rules (`.ypp-inline-preview-display`) with a safe `bottom` offset to ensure visibility and clickability during hover states.

### Changed

- **saveStatus & Metadata Optimization**: Eliminated redundant `videoId` assignment and harmonized `lengthSeconds` to rounded integers (using `Math.round`) across the entire save pipeline. This ensures 100% compatibility with FreeTube's data format while eliminating redundant storage updates caused by Float/Int precision discrepancies.

## 0.0.9-2

### Fixed

- **Time Restoration Regression**: Fixed an issue where the script would occasionally save a "stale" early timestamp (e.g., 00:09) shortly after successfully resuming a video at a much later point (e.g., 20:51). This was caused by YouTube's player initialization resetting the `currentTime` during load. Introduced a 3-second grace period and "backwards jump" validation to prevent these premature saves.

## 0.0.9-1

### Added

- **Toast Manual Close**: Added a manual close (X) button to toasts with the `keep: true` option, allowing users to dismiss non-auto-removing notifications easily.
- Unified `TRANSLATIONS_EXPECTED_VERSION` and `SCRIPT_VERSION` in the script logic.

### Fixed

- **Export & Clear Validation**: Added checks to `exportDataToFile`, `exportToFreeTube`, and `clearAllData` to prevent operations on empty data. A warning toast is now shown if no relevant videos are found.
- **Toast Robustness**: Improved `showFloatingToast` to handle cases where the options object is passed as the second argument, preventing display failures when duration is omitted.
- **Playlist Selection State Reset**: Resolved a bug where the video selection UI persisted when closing and reopening the modal during playlist creation mode. Now, `isSelectionMode` and `selectedVideos` are properly reset when the modal is closed.

## 0.0.9

### Added

- **Playlist Title Fetch Fallback**: Added a last-resort fetch via Innertube `/next` endpoint to retrieve `playlistTitle` if DOM and cache methods fail. Only triggers on `watch`/`miniplayer` contexts when a `playlistId` is known but title is still missing.
- Allow auto-closing of persistent toasts when explicit duration is provided and added shrinking life progress bar to floating toasts
- Integrated `escapeHTML()` in the Settings UI refactor to ensure safe rendering of translated labels and user data.
- **\_id Persistence**: Standardized all save paths and the FreeTube export format to preserve the optional `_id` field. Enforced `normalizeVideoType` on every write to IndexedDB, preventing format drift and data loss.
- **DOM Helpers Optimization**: Created centralized DOM helper functions to eliminate repetitive element lookups throughout the codebase, improving maintainability and consistency.
- **Extended Context Isolation**: Added specific helper contexts to eliminate repetitive queries for shorts and miniplayer elements.
- **Centralized AdSelectors**: Updated AdSelectors to use centralized constants, eliminating string literals and improving maintainability across ad detection logic.

### Changed

- **Performance Impact**: Reduction in CPU usage during active YouTube navigation with improved memory management, enhanced robustness, and better responsiveness.
- Separated blocking operations from non-critical background tasks.
- Moved critical UI initialization to the beginning of the initialization sequence.
- Implemented immediate button creation for watch/embed pages.
- Added temporal caching for settings to enable early UI initialization.
- **Centralized ad selectors/detector**: Consolidated repeated ad-related selectors into a single `AdSelectors` map with a small TTL-based DOM query cache. This reduces duplicated selector strings, improves maintainability when YouTube changes DOM, and avoids repeated `querySelector` calls across modules. Included homepage masthead selectors to prevent saving masthead ads.
- **Specialized Observers**: Replaced monolithic video processing with context-specific observers for Watch, Shorts, Miniplayer, and Previews. This eliminates cross-player data contamination and prevents blocking playback during background processing.
- **Session Management**: Implemented mapping to correlate video elements with their specific processing intervals, enabling precise cleanup and preventing duplicate save loops.
- **Decentralized Navigation**: Refactored navigation handlers to trigger the new observer system, ensuring consistent behavior across YouTube's complex navigation events.
- **Improved Resume Reliability**: Enhanced the resume function to fetch video duration directly from fast internal YouTube APIs rather than waiting on the slower DOM element. This prevents edge cases where the script stalls unexpectedly on `isReady`.
- **Enhanced Metadata Extraction**: Refactored information cascading to extract and consolidate `playlistTitle` directly within the video object. Every saved video now carries its playlist context independently of legacy metadata keys.
- **Improved Modal Performance**: Refactored the Saved Videos modal to utilize parallel batch loading for all entries, eliminating a sequential storage bottleneck.
- **Video Metadata Caching**: Optimized save workflows to fetch complete video metadata only ONCE per session. This prevents redundant YouTube internal API queries every second while tracking playtime progress.
- **CSP & Trusted Types Fix**: Refactored the YouTube Helper API fallback mechanism. This resolves the `Sink type mismatch` error caused by strict CSP policies.
- In `/watch` pages, miniplayer detection is now skipped entirely during navigation, eliminating unnecessary overhead.
- Replaced generic DOM scans on unknown contexts with explicit container lookups, reducing DOM traversal cost.
- Refactored seek handling to be container-isolated with AbortController cancellation, preventing cross-player seek contamination during coexistence.
- **Configurable Save Intervals**: Replaced the hardcoded save interval with the user-configurable settings.
- **Math Operations Optimization**: Implemented pre-computed caches to reduce Math and RGB calculations during progress bar updates.
- **Regex Cache Optimization**: Added compiled regex cache for view parsing.
- **Performance**: Throttled the main time update video event handlers to reduce CPU usage and UI lag.
- **Parallel background tasks**: Storage initialization, storage normalization, and data migration now run in parallel using `Promise.all()`.
- **Major initialization improvement**: Reduced button initialization delay by optimizing the sequence.
- **Theme Detection Optimization**: Replaced simple class-based theme detection with robust integration.
- **DOM Query Optimization**: Implemented intelligent caching for video element querying with a strict duration.
- **Timeout Optimization**: Reduced cleanup timeouts for quicker memory and resource release.
- **Video Modal Event Delegation**: Completely refactored the saved videos modal to use Event Delegation and explicit Template formatting to improve response times for large lists. Supported underlying virtualized rendering for seamless integration.

### Fixed

- **Modal Async Race Condition**: Fixed a critical race condition that threw a `TypeError` (can't access property `appendChild`, `listContainer` is null) if the saved videos modal was closed while loading data from storage.
- Correct meta-key filtering logic to ensure metadata is stripped properly during storage initialization.
- **Data Migration & FreeTube Integration**: Resolved legacy fields leaking into IndexedDB causing format inconsistencies.
- **Metadata Extraction (Shorts/Previews)**: Resolved an issue where view counts were overwritten incorrectly due to cascade priority logic.
- **Playlist Selection State Reset**: Resolved a bug where the video selection UI persisted when closing and reopening the modal during playlist creation mode. Now, `isSelectionMode` and `selectedVideos` are properly reset when the modal is closed.
- **ProgressBar Gradient**: Activated the custom color gradient feature for the playback progress bar.
- **Language Selection Persistence**: Resolved an issue where saving the custom language in the settings modal was ignored upon reload.
- **Discrepancy in video statistics**: Resolved the "Videos" count and "Renderizados" mismatch.
- **Shorts Panel Detection**: Resolved an issue where panels were not detected due to outdated DOM selectors in the Shorts interface.
- **Stale Visit Count on Shorts**: Fixed a delay where the view count displayed stale data from the previous Short.
- **Incorrect Ad Detection for Grid Ads**: Fixed a logic error where grid-based ads were processed incorrectly.
- **Miniplayer Context Race Condition**: Resolved a massive SPA race condition where videos played via miniplayer auto-advance loaded too fast for YouTube APIs to populate IDs.
- **Storage usage display**: Resolved a race condition where the used/total space indicator would fail to appear.
- **Shorts Resume Stalling**: Fixed a bug where Shorts videos failed to resume saved playback points.
- **Homepage/Grid Ads Saved as Regular Videos**: Fixed a bug where auto-played masthead ads were inaccurately saved as legitimate.
- **Coexistence Ad Blocking Bug**: Fixed critical race condition where ads in Shorts would prevent miniplayer from saving, and vice versa.
- **Fixed zombie loop after navigation**: Prevented an infinite seek retry loop when navigating from watch to home.
- **Theme Detection**: Fixed `ReferenceError: isLightTheme is not defined`.

### Removed

- **Removed Dead Code**: Deleted the legacy `processVideo` and `determineVideoContext` functions, significantly reducing script complexity (~5000 lines).
- **Removed Dead Navigation Handlers**: Removed unused preparation functions and dead variables.
- **Deprecated Legacy Metadata Logic**: Removed obsolete playlist metadata polling paths.
- **Refining Polling Logic**: Eliminated hundreds of lines of redundant DOM polling intervals, moving purely to event-driven updates.

## 0.0.8

### Fixed

- Fixed inline preview (sticky reflow) saves being misclassified as `video` instead of `preview_*`, which caused the Saved Videos modal `preview` filter to show no results for those entries.
- Fixed `preview_*` saves downgrading already-classified entries: if a video was already saved as `video`/`shorts`/`live`, hovering it again in homepage inline preview no longer changes its `videoType` back to `preview_*`.
- Fixed stale `preview_*` type leaking into dedicated pages: navigating from homepage preview to `/watch` or `/shorts` no longer keeps saving as `preview_*` due to a sticky `currentType`.
- Fixed FreeTube export short detection/counting to use internal types (`shorts`, `preview_shorts`) instead of the non-existent legacy `short` type.

- **Live Badge Hidding Button**: #12
  - Fixed YouTube "En vivo" (Live) badge being forced visible on non-live videos in the Delhi UI by restricting layout rules to the real livehead badge (`.ytp-live-badge-is-livehead`).
  - Fixed script time button styling/regression in Delhi UI (pill shape + overflow) by preventing flex stretching and enforcing consistent pill dimensions.
  - Fixed live/DVR mode detection for UI adjustments by using script-side detection (adds `ypp-is-livestream` when `.ytp-live-badge-is-livehead` is present), avoiding unreliable `.ytp-live`.

- **Fixed & Improved Data Migration System**:
  - Validated and normalized `videoType` during migration: Legacy types ('watch', 'regular', 'normal') are now correctly converted to 'video' or 'shorts'.
  - Fixed issue where data migrated from older versions would default to 'regular' type (invalid), making them invisible in filters.
  - Optimized migration performance by removing redundant `localStorage` reads when data is already in IndexedDB.
  - Implemented prefix stripping for migrated keys to ensure consistency with the new Storage system (keys no longer have double prefixes).
  - Added a "rescue" phase to `migrateToFreeTubeFormat` to recover any legacy data that might have been missed by the initial `StorageAsync` migration.
  - Updated `fromFreeTubeFormat` to correctly normalize imported video types.

- **Fixed Shorts author displaying as "Desconocido" (Unknown) in saved videos modal**:
  - `getVideoAuthor` now uses `extractShortsMetadata().author` as primary source for Shorts (consolidated metapanel search)
  - Added new DOM selectors for YouTube's updated Shorts channel name layout (`ytd-channel-name`, `yt-formatted-string`)
  - `getVideoInfo` now enriches author/authorId from `fetchWatchMeta` when DOM selectors fail for Shorts
  - Expanded Shorts authorId block to also fetch author and authorId from watch page JSON, not just views

- **Fixed infinite loading state in Saved Videos modal on Chrome/Edge**:
  - Solved cross-browser issue with `IDBRequest.result` access timing in `IndexedDBAdapter`.
  - Fixed `StorageAsync.get()` cache-miss fallback using incorrect property path (`entry?.value`).
  - Added missing `await` for `GM_listValues`/`GM_getValue` in migration logic for Tampermonkey.
  - Fixed `ReferenceError: modalVideoTitleById is not defined` preventing video list rendering.
  - Fixed data migration issue where legacy keys retained `YT_PLAYBACK_PLOX_` prefix, causing imported data to be invisible to the new version. Existing corrupted migrations will be auto-corrected.

- **Fixed legacy playlist metadata keys (`YT_PLAYBACK_PLOX_playlist_meta_*`) not being migrated/cleaned up**:
  - Legacy playlist metadata is now merged into new `playlist_meta_*` entries when present.
  - Old `localStorage`/GM keys are removed after migration to prevent leftovers.

- Fixed legacy key cleanup in Violentmonkey leaving `null` entries by using `GM_deleteValue` when available instead of `GM_setValue(key, null)`.
- Fixed Saved Videos modal crash when corrupted storage entries (non-object values) existed by hardening `fixThumbnailsInStorage()`.
- Fixed thumbnail normalization mistakenly treating `ypp_*` migration/meta keys as corrupt entries (they may be numeric) by excluding them from `fixThumbnailsInStorage()`.
- Fixed `ypp_*` migration/meta keys appearing as fake "Unknown" videos in the Saved Videos modal by excluding them from Storage key enumeration.
- Fixed settings not loading correctly in some userscript managers where `GM_getValue` may return an object (not a JSON string), which caused toggles like inline previews to appear unchecked.
- Fixed browser language auto-detection (option B): it now applies only when the user never explicitly set a language, instead of being blocked by merged defaults.
- Fixed `[object Object]` notification during data migration by correcting `showFloatingToast` calls and updating translation helper `t()` to support default fallback text.
- Fixed language selection inconsistency where the modal showed English as selected despite the interface being in Spanish. The issue occurred when `hadLanguageInStorage` was true but the stored language didn't match the browser's detected language. Now `cachedSettings.language` is always updated with the detected language and saved when different.
- Fixed miniplayer/home playlist association by validating playlist anchors against the current video ID before persisting a playlist.
- Fixed Mix (RD...) playlist headers in the saved videos modal to display `Mix - {video title}` when the title is missing.
- Fixed Mix (RD...) playlist headers/titles in the saved videos modal to remain stable by using the Mix seed video (RD{videoId}) title when available.
- Throttled playlist title HTTP fetches when titles are generic to reduce repeated network requests and improve load performance.

- **QuotaExceededError prevention**:
  - No more automatic data deletions
  - IndexedDB provides orders of magnitude more storage than localStorage
  - Existing user data is preserved during migration
  - Eliminates storage-full errors that caused data loss

- Fixed missing brace in `getProgressColor` that caused a syntax error and prevented the script from loading
- Fixed `TypeError: allKeys is not iterable` during StorageAsync initialization by properly awaiting `Storage.keys()` and `Storage.get()` calls
- Fixed `TypeError: (intermediate value).filter is not a function` in `fixThumbnailsInStorage` by making it async and awaiting Storage operations
- Fixed infinite recursion during StorageAsync initialization by using direct GM_listValues/localStorage access during migration instead of the Storage API
- Fixed `TypeError: can't access property Symbol.iterator, allKeys is undefined` by ensuring allKeys defaults to an empty array when GM_listValues/localStorage are not available

- Fixed all remaining synchronous calls to async Storage API methods:
  - Made `getSavedVideoData`, `updateVideoList`, and `createVideoEntry` functions async
  - Added `await` to all `Storage.get()`, `Storage.set()`, `Storage.keys()`, and `Storage.del()` calls
  - Updated all callers of async functions to properly await them

- Improved miniplayer/shorts coexistence handling
  - Context validation ensures correct type assignment
  - Prevents saving shorts data with miniplayer context and vice versa

- Fixed duplicate `processVideo` calls when changing videos
  - Moved `currentlyProcessingVideos` Set to module level (was being recreated on each call)
  - Added `isProcessingVideoChange` flag to prevent multiple handler triggers
  - Added cleanup of processing state in `finally` block to allow Shorts navigation
  - Progress saving now correctly resumes after video navigation

- Fixed FreeTube export format #15
  - Now uses `type: "video"` for ALL formats (Videos & Shorts), matching standard FreeTube database format

- Added storage error handling for quota exceeded errors:
  - Storage.set() now returns success/failure status
  - All save functions check for storage errors and propagate them
  - User sees "Storage full" notification when save fails due to quota
  - Prevents false "Progress saved" notifications when storage is full

- Improved Shorts/Preview detection at start
  - Lowered minimum save time from 1s to 0.1s for Shorts/Previews to prevent "invalid_data" errors on load
  - Adjusted handler threshold for previews to 0.5s (was 1s)
  - Fixed 5s delay on initial Short load by optimizing navigation handler
  - Resolved race condition where settings weren't loaded before processing initial video
  - Reduced console log verbosity and removed debugging artifacts
  - Fixed issue where some Watch videos were incorrectly saved as "preview" (missing view counts) due to aggressive inline detection
  - Fixed "N/A" view counts by preventing stale inline preview handlers from persisting on Watch pages

- Fixed critical video detection bug where playing videos were misclassified as previews
  - Reordered detection priorities in `detectContentType()`: miniplayer and watch page now have higher priority than preview detection
  - Added strict validation for preview classification: requires actual preview DOM context, not just `currentType` metadata
  - Videos in watch page or miniplayer are now correctly identified as regular videos and save properly
  - Prevents "preview_disabled_by_settings" error for actively playing videos

- Fixed erroneous playlist assignment by strictly requiring that detected video links originate from within a valid player container (e.g., `#movie_player`), effectively ignoring all external links such as sidebar recommendations.
- Fixed issue where playlists linked in the video description or info panels (#anchored-panel) were incorrectly assigned to the video, specifically blocking this aggressive scraping on standard Watch pages.
- Fixed "zombie" playlist persistence: The script now actively clears old playlist associations from storage if the current video is opened in a clean Watch page (no playlist in URL), preventing the recurrence of incorrect playlist assignments from past sessions.
- Implemented strict "First Level Validation": The script now strictly bypasses all playlist detection logic if the current page is a standard Watch page (`/watch`) and the URL lacks a playlist parameter. This effectively eliminates incorrectly assigned playlists from miniplayers or sidebars.
- Fixed erroneous playlist assignment by enforcing strict player container validation in all detection routines (init & save), completely blocking sidebar Mix recommendations.
- Fixed "Videos" filter missing items captured from Home/Search/Channel contexts.
- Fixed the "Videos" and "Previews" filters in the saved videos list not showing all relevant entries. Improved filtering logic to correctly handle legacy data (missing video type) and variations like embedded videos.
- Fixed critical bug where the script would erroneous assign random playlists found in the DOM (e.g. from side panels or previous sessions) to the current video. Now strictly validates that any scraped playlist link matches the current video ID.
- Fixed issue where new videos opened from Home would incorrectly inherit the playlist ID of the previous video or miniplayer session.
- Fixed issue where Shorts and videos would sometimes not save progress because the `isResuming` flag got stuck in a `true` state during rapid transitions or miniplayer usage.
- Fixed a potential deadlock in video processing by ensuring `currentlyProcessingVideos` set is properly cleaned up when handlers are removed.
- Fixed Shorts and videos not saving due to processing deadlock
  - Added cleanup of `currentlyProcessingVideos` Set in all early return paths in `processVideo()`
  - Prevents videos from being permanently blocked when they return early (disabled types, live streams, previews)
  - Videos can now be reprocessed after configuration changes or page navigation

- Fixed a concurrency issue where a video handler could try to re-process a video that was already being processed by a new navigation event
  - Prevents "video already being processed" deadlock loops in logs
  - Improves stability when switching videos rapidly in playlists or homescreen

- Fixed playlist ID not saving for regular videos (non-Mix playlists) by correctly tracking playlist source in `updateStatus`.
  - Ensured playlist detection from URL and page anchors is correctly prioritized and persisted. #11
- Fixed a critical bug where user-created playlists were displaying IDs instead of Titles in the saved videos modal.
  - Added missing `await` in `updateStatus` ensure playlist metadata is updated during video saves.
  - Removed "Mix-only" restriction when fetching playlist names; now all playlist types are processed.
  - Added request deduplication in `getPlaylistName` to prevent redundant network calls.
  - Implemented a proactive metadata refresher in the modal that fetches missing titles for previously saved videos.
  - Further refined `getPlaylistName` with more robust DOM selectors and better YouTube JSON structure parsing.

### Added

- Added storage usage indicator to the Saved Videos modal using `navigator.storage.estimate()` to show current usage vs quota (includes IndexedDB). #16

- **Miniplayer saving toggle**: New setting to control saving when videos are in miniplayer
  - Default enabled to preserve existing behavior
  - Miniplayer saves are now treated as regular watch videos when enabled

- **Virtual DOM Scrolling for Saved Videos Modal**: Major performance optimization for users with thousands of saved videos
  - New `VirtualScroller` class that renders only visible items (~20-30) instead of all items at once
  - Batch loading of storage data in parallel chunks (50 items per batch) to prevent UI freezing
  - Dynamic stats bar showing total videos count and currently rendered items
  - Loading indicator during initial data fetch
  - Proper cleanup of virtual scroller resources when modal closes
  - Buffer system renders extra items above/below viewport for smooth scrolling
  - CSS updates for fixed-height video items (120px) to enable precise positioning

- **IndexedDB Storage Backend**: New storage layer to eliminate quota errors #16
  - Primary backend: IndexedDB with significantly larger storage capacity
  - In-memory cache for synchronous access and performance
  - Automatic migration from localStorage/GM on first run (preserves existing data)
  - Fallback support for environments without IndexedDB
  - Migration flag (`idb_migrated`) prevents repeated migrations
  - Diagnostic API (`Storage.getBackendInfo()`) for troubleshooting

- **VideoTypeHandler module**: Strategy pattern for video type handling
  - Centralizes configuration validation (saveShorts, saveRegularVideos, etc.)
  - Provides context validation to prevent miniplayer/shorts data contamination
  - Supports VIDEO, SHORTS, PREVIEW, and LIVE content types
- **VideoInfoFacade module**: Unified interface for video metadata extraction
  - Automatic context detection (shorts, miniplayer, watch, preview)
  - Context-aware extraction strategies to prevent data contamination
  - Consistent return structure with title, author, duration, thumbnail, etc.

- Added option to remove playlist association from a saved video in the list view #13
  - Allows decoupling a video from a playlist while keeping individual progress
  - New button with folder/unlink icon in the video entry card

- New translations to all language sections in translations.json

### Changed

- **Storage API**: Now fully asynchronous to support IndexedDB
  - `Storage.set/get/del/keys()` now return Promises
  - Legacy synchronous calls updated throughout the codebase
  - Internal caching maintains responsiveness for frequent reads
  - Import/export and progress saving now use IndexedDB

- Refactored `saveVideoDataByType()` to delegate to VideoTypeHandler
  - Eliminated duplicated validation logic

- Updated `isAdBlockedFor` calls to use 'video' instead of 'watch' for better semantic consistency.
- Youtube Helper API to version 0.9.4

## 0.0.7-2

perf: reduce verbose debug logging in progress and status handlers

## 0.0.7-1

### Added

- SVG for "unlocked."
- The alert during fixed time setup now shows the minimum and maximum time available.
- Translations for "live".
- Clamp of the fixed time (`forceResumeTime`) when resuming playback if the value exceeds the actual duration of the video/short.
- Validation of the fixed time entered from the saved video list so that, if it exceeds the actual duration of the video/short, an error message is displayed and the value is not saved.

### Changed

- Bumped version of "YouTube Helper API" backup 0.7.2 to 0.7.5
- The external translation system now invalidates the cache not only by TTL (6 hours) but also when the `VERSION` of the `translations.json` does not match the constant `TRANSLATIONS_EXPECTED_VERSION` in the userscript.

### Fixed

- If the time used for "fixed time" exceeded the duration of the video, the script would no longer save after loading.
- Livestreams were being wrongly tagged as "watch."

## 0.0.7

### Added

- Option to set a percentage to consider a video as "completed".
- Compatibility with FreeTube history importing and exporting.
- Migration function for the new format and compatibility with FreeTube from now on.
- Filter for videos with a fixed playback time.
- Fallbacks and validations for thumbnail loading.
- Dark mode theme.
- Support for saving while the miniplayer is playing on the homepage.
- Progress bar color now matches the percentage viewed (can be disabled).
- Function to generate a unique playlist color based on a name hash.
- Option to share public playlists from saved videos.
- YouTube Helper API: https://greasyfork.org/es/scripts/549881-youtube-helper-api
- Translations for new items/menus.
- More logs and comments.
- New user setting `saveInlinePreviews` (default: off).

### Changed

- The message that displays the saving status on the player progress bar now also serves as a button to open a modal showing saved videos - in both regular and Shorts modes.
- Emojis have been replaced with SVGs in the UI.
- Saving progress in Shorts is now displayed below the video information, so when comments are toggled, it remains inside the player itself.
- Complete UI redesign for a more “YouTube-like” look and feel.
- Improved ad detection.
- Message for saving progress now doubles as a button to open the config modal.

### Deprecated

- `createAdMonitor`
- `observerTasks`
- `ObservePlayer`
- `ObserveShorts`
- `exportDataToFile`
- `importDataFromFile`
- `showInitRetryToast`

### Removed

- “Locked” emoji on translations, now replaced with an SVG.
- Emojis from the UI (in most places) to use SVGs.

### Fixed

- Livestream detection. Lives with URLs of the type `/watch` now correctly get flagged as "live" using the YouTube Helper API or by detecting its metadata to determine whether the content is a regular video or a live stream.
- If an ad was playing during miniplayer viewing, it could stop saving

## 0.0.6-6

Will the translated metadata work this time?

## 0.0.6-5

Refactor metadata for greasyfork translations compatibility - Part II

## 0.0.6-4

Refactor metadata for greasyfork translations compatibility

## 0.0.6-3

Removed blank lines on metadata
Supposedly greasyfork cannot read and translate with the blank spaces there...

## 0.0.6-2

### Added

- Translations for:
  - en-US
  - es-419
  - zh-TW
  - zh-HK

### Change

- Improve language detection for format ISO 639-1 + ISO 3166
- Ensure initialization logic uses saved language if valid, otherwise fallback to detected browser language or default.
- Order of @name and @description tag in metadata to match order in translations.json

### Remove

- Unused updatePlaylistVideo function

## 0.0.6-1

fix: missing country codes in metadata

## 0.0.6

### Code Optimization & Refactoring

- Add helper functions to eliminate code redundancy:
  - [getSavedVideoData()]: unified video data retrieval (playlist/individual)
  - [updatePlaylistVideo()]: centralized playlist video updates
  - [callResumeWithDelay()]: consistent resume handling for shorts/regular videos
- Reduce duplicated code across multiple functions
- Bumped version to 0.0.6 in metadata files.

### Bug Fixes

- **Force time persistence**: Videos with `forceResumeTime` now retain their fixed start time even after completion
- Fixed issue where fixed time configuration was deleted when video reached the end
- Modal now displays both "fixed time" and "completed" states simultaneously with gradient styling

### Playlist Improvements

- Playlist headers in modal now link to last watched video instead of playlist page
- Fixes broken links for Mix playlists (e.g., RDTAECb8D3EjE)
- Pass `lastWatchedVideoId` to playlist items for proper URL construction

### Completed Videos Filter

- Add "Completed" filter option in modal to view only finished videos
- Allows users to quickly access their watch history of completed content
- Complements existing "All", "Videos", and "Playlist" filters

### New Feature: Clear All

- Add "Clear All" button to modal footer with danger styling
- Includes confirmation dialog before deletion
- 10-second undo toast notification with action button
- Backup all data before clearing to enable restoration
- Preserve user settings during clear operation

### Translations

- Add translations for clear all feature in 48 languages:
  - `clearAll`, `clearAllConfirm`, `allItemsCleared`, `undoClearAll`
- Update translations.json metadata (version, author, links)

### Styling

- Add `.ypp-btn-danger` CSS class for destructive actions
- Add `.ypp-timestamp.forced.completed` gradient style for dual-state videos
- Improve visual hierarchy with hover effects on danger buttons

## 0.0.5

Add logging system and improve player detection

Added a global logging system for improved debugging and error reporting.

Updated translations.json to remove unnecessary punctuation and ensure consistency.

Refactored notification and toast logic, enhanced UI element creation, and updated default minimum save interval.

Added ad detection before execution.

Ensured progress is saved by vid even when plId exists, preserving playback position in dynamic Mix playlists (RD…).

Bumped version to 0.0.5 in metadata files.

Fixed an issue where videos in dynamic Mix playlists did not resume at the saved timestamp.

Resolved https://greasyfork.org/es/scripts/553387-youtube-playback-plox/discussions/313165

## 0.0.4

Added compatibility with TrustedHTML

change translations to json

## 0.0.3

Added translations + visual options
https://greasyfork.org/es/scripts/553387-youtube-playback-plox/discussions/313059

## 0.0.2

Enhanced the README with new features, installation links, and screenshots. Added four example images to the repository. Updated Todo.md to reflect completed tasks. Improved youtube-playback-plox.user.js with multi-language metadata, playlist name caching, UI/UX improvements, and new settings for video types. Updated CSS for modal and video list enhancements. Bumped script version to 0.0.2 and added GM_xmlhttpRequest grant. Minor code refactoring.

## 0.0.1

Initial commit
