# Userscript Structure
> Auto-generated from `youtube-playback-plox.user.js` · version 0.0.13-1
> **DO NOT EDIT MANUALLY** - regenerate with `node ./scripts/generate-structure.mjs`

---

## Sections index

1. [🔍 Logger System](#logger-system) - [line 141](../youtube-playback-plox.user.js#L141)
2. [🛡️ Initialization Guard (SPA Safety)](#initialization-guard-spa-safety) - [line 269](../youtube-playback-plox.user.js#L269)
3. [📦 Config](#config) - [line 412](../youtube-playback-plox.user.js#L412)
4. [📊 Global Constants](#global-constants) - [line 541](../youtube-playback-plox.user.js#L541)
5. [📊 Global Variables](#global-variables) - [line 604](../youtube-playback-plox.user.js#L604)
6. [🌐 Translations](#translations) - [line 642](../youtube-playback-plox.user.js#L642)
7. [🔧 Utils](#utils) - [line 1105](../youtube-playback-plox.user.js#L1105)
8. [🔧 Sanitize HTML](#sanitize-html) - [line 1108](../youtube-playback-plox.user.js#L1108)
9. [🔧 Is Visibly Displayed](#is-visibly-displayed) - [line 1194](../youtube-playback-plox.user.js#L1194)
10. [🔒 Focus containment](#focus-containment) - [line 1238](../youtube-playback-plox.user.js#L1238)
11. [🔧 queryFirst](#queryfirst) - [line 1275](../youtube-playback-plox.user.js#L1275)
12. [🔧 Format Time](#format-time) - [line 1293](../youtube-playback-plox.user.js#L1293)
13. [🔧 parseTimeToSeconds](#parsetimetoseconds) - [line 1337](../youtube-playback-plox.user.js#L1337)
14. [🔧 normalizeSeconds](#normalizeseconds) - [line 1385](../youtube-playback-plox.user.js#L1385)
15. [🔧 getUrlTimeParamSeconds](#geturltimeparamseconds) - [line 1411](../youtube-playback-plox.user.js#L1411)
16. [⏳ delay](#delay) - [line 1440](../youtube-playback-plox.user.js#L1440)
17. [🔧 setInnerHTML](#setinnerhtml) - [line 1580](../youtube-playback-plox.user.js#L1580)
18. [🔧 Create Element](#create-element) - [line 1655](../youtube-playback-plox.user.js#L1655)
19. [🔧 Debounce](#debounce) - [line 1792](../youtube-playback-plox.user.js#L1792)
20. [🔧 downloadBlobMobileSafe](#downloadblobmobilesafe) - [line 1827](../youtube-playback-plox.user.js#L1827)
21. [🗄️ Event Handlers store](#event-handlers-store) - [line 1897](../youtube-playback-plox.user.js#L1897)
22. [📝 Selector System](#selector-system) - [line 2013](../youtube-playback-plox.user.js#L2013)
23. [💾 Simple LRU Cache](#simple-lru-cache) - [line 2306](../youtube-playback-plox.user.js#L2306)
24. [⚙️ DOM Cache System](#dom-cache-system) - [line 2387](../youtube-playback-plox.user.js#L2387)
25. [🌐 Translation Functions](#translation-functions) - [line 2763](../youtube-playback-plox.user.js#L2763)
26. [🎨 Styles](#styles) - [line 2974](../youtube-playback-plox.user.js#L2974)
27. [🎨 Theme](#theme) - [line 5727](../youtube-playback-plox.user.js#L5727)
28. [🎨 SVG Icons](#svg-icons) - [line 5830](../youtube-playback-plox.user.js#L5830)
29. [🎨 Progress Bar Style](#progress-bar-style) - [line 5992](../youtube-playback-plox.user.js#L5992)
30. [💾 Storage + Settings](#storage-settings) - [line 6544](../youtube-playback-plox.user.js#L6544)
31. [📢 Ad Caches](#ad-caches) - [line 9544](../youtube-playback-plox.user.js#L9544)
32. [📢 Ad Detector](#ad-detector) - [line 9572](../youtube-playback-plox.user.js#L9572)
33. [🎯 VirtualScroller](#virtualscroller) - [line 9769](../youtube-playback-plox.user.js#L9769)
34. [📤 Import/Export JSON](#importexport-json) - [line 10275](../youtube-playback-plox.user.js#L10275)
35. [☁️ GitHub Backup](#github-backup) - [line 10893](../youtube-playback-plox.user.js#L10893)
36. [📤 Import/Export FreeTube options](#importexport-freetube-options) - [line 11436](../youtube-playback-plox.user.js#L11436)
37. [🔄 Normalize Video Data](#normalize-video-data) - [line 11618](../youtube-playback-plox.user.js#L11618)
38. [🔄 Convert To FreeTube](#convert-to-freetube) - [line 11720](../youtube-playback-plox.user.js#L11720)
39. [Parse FreeTube DB](#parse-freetube-db) - [line 11811](../youtube-playback-plox.user.js#L11811)
40. [🔄 Convert From FreeTube](#convert-from-freetube) - [line 11904](../youtube-playback-plox.user.js#L11904)
41. [⬆ Export To FreeTube](#export-to-freetube) - [line 11934](../youtube-playback-plox.user.js#L11934)
42. [⬇ Import From FreeTube](#import-from-freetube) - [line 11978](../youtube-playback-plox.user.js#L11978)
43. [🔄 Insert Completion Event](#insert-completion-event) - [line 12044](../youtube-playback-plox.user.js#L12044)
44. [💾 Save Video Generic](#save-video-generic) - [line 12091](../youtube-playback-plox.user.js#L12091)
45. [📺 Helpers](#helpers) - [line 12358](../youtube-playback-plox.user.js#L12358)
46. [📺 Gets saved video data](#gets-saved-video-data) - [line 12361](../youtube-playback-plox.user.js#L12361)
47. [📺 Get Player Video ID](#get-player-video-id) - [line 12418](../youtube-playback-plox.user.js#L12418)
48. [📺 Get YouTube Page Type](#get-youtube-page-type) - [line 12508](../youtube-playback-plox.user.js#L12508)
49. [YouTube Resource URL Parser](#youtube-resource-url-parser) - [line 12713](../youtube-playback-plox.user.js#L12713)
50. [📺 Get YouTube Video ID from URL](#get-youtube-video-id-from-url) - [line 12930](../youtube-playback-plox.user.js#L12930)
51. [📺 Get YouTube Video Context from URL](#get-youtube-video-context-from-url) - [line 12952](../youtube-playback-plox.user.js#L12952)
52. [📺 Get YouTube Playlist ID from URL](#get-youtube-playlist-id-from-url) - [line 12980](../youtube-playback-plox.user.js#L12980)
53. [📺 get Playlist Name](#get-playlist-name) - [line 13025](../youtube-playback-plox.user.js#L13025)
54. [🕒 Time Display](#time-display) - [line 13325](../youtube-playback-plox.user.js#L13325)
55. [🖼️ Display Button Helpers](#display-button-helpers) - [line 13371](../youtube-playback-plox.user.js#L13371)
56. [🍞 Toasts](#toasts) - [line 14304](../youtube-playback-plox.user.js#L14304)
57. [⚙️ Settings UI Rendering Helpers](#settings-ui-rendering-helpers) - [line 14621](../youtube-playback-plox.user.js#L14621)
58. [🗂️ Settings Schema - Data-Driven UI](#settings-schema---data-driven-ui) - [line 14668](../youtube-playback-plox.user.js#L14668)
59. [⚙️ Settings UI](#settings-ui) - [line 14986](../youtube-playback-plox.user.js#L14986)
60. [📢 Notify Seek or Progress](#notify-seek-or-progress) - [line 15497](../youtube-playback-plox.user.js#L15497)
61. [🎵 Video Selection](#video-selection) - [line 15555](../youtube-playback-plox.user.js#L15555)
62. [📺 Video Observer & Processing Manager](#video-observer-processing-manager) - [line 16547](../youtube-playback-plox.user.js#L16547)
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16857](../youtube-playback-plox.user.js#L16857)
64. [Processing Functions](#processing-functions) - [line 17740](../youtube-playback-plox.user.js#L17740)
65. [PlaybackController](#playbackcontroller) - [line 19230](../youtube-playback-plox.user.js#L19230)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 19928](../youtube-playback-plox.user.js#L19928)
67. [📂 Sort UI](#sort-ui) - [line 20477](../youtube-playback-plox.user.js#L20477)
68. [📂 Filters UI](#filters-ui) - [line 20679](../youtube-playback-plox.user.js#L20679)
69. [📂 Video List UI](#video-list-ui) - [line 20967](../youtube-playback-plox.user.js#L20967)
70. [📁 Update Video List](#update-video-list) - [line 21145](../youtube-playback-plox.user.js#L21145)
71. [🔘 Floating Button](#floating-button) - [line 22053](../youtube-playback-plox.user.js#L22053)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22082](../youtube-playback-plox.user.js#L22082)
73. [📂 Video Entry](#video-entry) - [line 22343](../youtube-playback-plox.user.js#L22343)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24364](../youtube-playback-plox.user.js#L24364)
75. [⚙️ Menu Commands](#menu-commands) - [line 24716](../youtube-playback-plox.user.js#L24716)
76. [🔄 Data Migration](#data-migration) - [line 24774](../youtube-playback-plox.user.js#L24774)
77. [🚀 Init](#init) - [line 25277](../youtube-playback-plox.user.js#L25277)

---

## [🔍 Logger System](../youtube-playback-plox.user.js#L141)
> [Line 141](../youtube-playback-plox.user.js#L141)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resolveArgs`](../youtube-playback-plox.user.js#L153) | [153](../youtube-playback-plox.user.js#L153) |
| `fn` | [`build`](../youtube-playback-plox.user.js#L155) | [155](../youtube-playback-plox.user.js#L155) |
| `fn` | [`consumeErrorLogBudget`](../youtube-playback-plox.user.js#L211) | [211](../youtube-playback-plox.user.js#L211) |
| `fn` | [`occurrences`](../youtube-playback-plox.user.js#L217) | [217](../youtube-playback-plox.user.js#L217) |
| `fn` | [`isOwnErrorEvent`](../youtube-playback-plox.user.js#L229) | [229](../youtube-playback-plox.user.js#L229) |
| `fn` | [`message`](../youtube-playback-plox.user.js#L237) | [237](../youtube-playback-plox.user.js#L237) |

## [🛡️ Initialization Guard (SPA Safety)](../youtube-playback-plox.user.js#L269)
> [Line 269](../youtube-playback-plox.user.js#L269)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isInstanceActive`](../youtube-playback-plox.user.js#L322) | [322](../youtube-playback-plox.user.js#L322) |
| `fn` | [`destroyToasts`](../youtube-playback-plox.user.js#L331) | [331](../youtube-playback-plox.user.js#L331) |
| `fn` | [`assertActiveInstance`](../youtube-playback-plox.user.js#L404) | [404](../youtube-playback-plox.user.js#L404) |

## [📦 Config](../youtube-playback-plox.user.js#L412)
> [Line 412](../youtube-playback-plox.user.js#L412)

_No relevant functions or constants detected._

## [📊 Global Constants](../youtube-playback-plox.user.js#L541)
> [Line 541](../youtube-playback-plox.user.js#L541)

| Type | Name | Line |
|---|---|---|
| `module` | [`TYPE_CONFIG`](../youtube-playback-plox.user.js#L559) | [559](../youtube-playback-plox.user.js#L559) |

## [📊 Global Variables](../youtube-playback-plox.user.js#L604)
> [Line 604](../youtube-playback-plox.user.js#L604)

_No relevant functions or constants detected._

## [🌐 Translations](../youtube-playback-plox.user.js#L642)
> [Line 642](../youtube-playback-plox.user.js#L642)

| Type | Name | Line |
|---|---|---|
| `fn` | [`loadTranslations`](../youtube-playback-plox.user.js#L972) | [972](../youtube-playback-plox.user.js#L972) |
| `fn` | [`fetchUrl`](../youtube-playback-plox.user.js#L1011) | [1011](../youtube-playback-plox.user.js#L1011) |

## [🔧 Utils](../youtube-playback-plox.user.js#L1105)
> [Line 1105](../youtube-playback-plox.user.js#L1105)

_No relevant functions or constants detected._

## [🔧 Sanitize HTML](../youtube-playback-plox.user.js#L1108)
> [Line 1108](../youtube-playback-plox.user.js#L1108)

| Type | Name | Line |
|---|---|---|
| `fn` | [`sanitizeHTML`](../youtube-playback-plox.user.js#L1118) | [1118](../youtube-playback-plox.user.js#L1118) |
| `module` | [`sanitizeHTML`](../youtube-playback-plox.user.js#L1118) | [1118](../youtube-playback-plox.user.js#L1118) |
| `fn` | [`getSafeUrl`](../youtube-playback-plox.user.js#L1142) | [1142](../youtube-playback-plox.user.js#L1142) |
| `fn` | [`getPlayerApi`](../youtube-playback-plox.user.js#L1167) | [1167](../youtube-playback-plox.user.js#L1167) |
| `fn` | [`scrubSensitiveData`](../youtube-playback-plox.user.js#L1182) | [1182](../youtube-playback-plox.user.js#L1182) |

## [🔧 Is Visibly Displayed](../youtube-playback-plox.user.js#L1194)
> [Line 1194](../youtube-playback-plox.user.js#L1194)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isVisiblyDisplayed`](../youtube-playback-plox.user.js#L1216) | [1216](../youtube-playback-plox.user.js#L1216) |

## [🔒 Focus containment](../youtube-playback-plox.user.js#L1238)
> [Line 1238](../youtube-playback-plox.user.js#L1238)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getFocusableElements`](../youtube-playback-plox.user.js#L1247) | [1247](../youtube-playback-plox.user.js#L1247) |
| `fn` | [`trapTabFocus`](../youtube-playback-plox.user.js#L1260) | [1260](../youtube-playback-plox.user.js#L1260) |

## [🔧 queryFirst](../youtube-playback-plox.user.js#L1275)
> [Line 1275](../youtube-playback-plox.user.js#L1275)

| Type | Name | Line |
|---|---|---|
| `fn` | [`queryFirst`](../youtube-playback-plox.user.js#L1284) | [1284](../youtube-playback-plox.user.js#L1284) |

## [🔧 Format Time](../youtube-playback-plox.user.js#L1293)
> [Line 1293](../youtube-playback-plox.user.js#L1293)

| Type | Name | Line |
|---|---|---|
| `fn` | [`formatTime`](../youtube-playback-plox.user.js#L1315) | [1315](../youtube-playback-plox.user.js#L1315) |

## [🔧 parseTimeToSeconds](../youtube-playback-plox.user.js#L1337)
> [Line 1337](../youtube-playback-plox.user.js#L1337)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseTimeToSeconds`](../youtube-playback-plox.user.js#L1360) | [1360](../youtube-playback-plox.user.js#L1360) |

## [🔧 normalizeSeconds](../youtube-playback-plox.user.js#L1385)
> [Line 1385](../youtube-playback-plox.user.js#L1385)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeSeconds`](../youtube-playback-plox.user.js#L1404) | [1404](../youtube-playback-plox.user.js#L1404) |

## [🔧 getUrlTimeParamSeconds](../youtube-playback-plox.user.js#L1411)
> [Line 1411](../youtube-playback-plox.user.js#L1411)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getUrlTimeParamSeconds`](../youtube-playback-plox.user.js#L1419) | [1419](../youtube-playback-plox.user.js#L1419) |

## [⏳ delay](../youtube-playback-plox.user.js#L1440)
> [Line 1440](../youtube-playback-plox.user.js#L1440)

| Type | Name | Line |
|---|---|---|
| `fn` | [`delay`](../youtube-playback-plox.user.js#L1446) | [1446](../youtube-playback-plox.user.js#L1446) |
| `fn` | [`withStorageTimeout`](../youtube-playback-plox.user.js#L1460) | [1460](../youtube-playback-plox.user.js#L1460) |
| `fn` | [`runGMMutation`](../youtube-playback-plox.user.js#L1487) | [1487](../youtube-playback-plox.user.js#L1487) |
| `fn` | [`gmGetValue`](../youtube-playback-plox.user.js#L1530) | [1530](../youtube-playback-plox.user.js#L1530) |
| `fn` | [`gmSetValue`](../youtube-playback-plox.user.js#L1548) | [1548](../youtube-playback-plox.user.js#L1548) |
| `fn` | [`gmDeleteValue`](../youtube-playback-plox.user.js#L1560) | [1560](../youtube-playback-plox.user.js#L1560) |
| `fn` | [`gmListValues`](../youtube-playback-plox.user.js#L1571) | [1571](../youtube-playback-plox.user.js#L1571) |

## [🔧 setInnerHTML](../youtube-playback-plox.user.js#L1580)
> [Line 1580](../youtube-playback-plox.user.js#L1580)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTrustedTypesPolicy`](../youtube-playback-plox.user.js#L1590) | [1590](../youtube-playback-plox.user.js#L1590) |
| `fn` | [`setInnerHTML`](../youtube-playback-plox.user.js#L1615) | [1615](../youtube-playback-plox.user.js#L1615) |

## [🔧 Create Element](../youtube-playback-plox.user.js#L1655)
> [Line 1655](../youtube-playback-plox.user.js#L1655)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createElement`](../youtube-playback-plox.user.js#L1673) | [1673](../youtube-playback-plox.user.js#L1673) |
| `fn` | [`append`](../youtube-playback-plox.user.js#L1735) | [1735](../youtube-playback-plox.user.js#L1735) |
| `fn` | [`applyNumericClamping`](../youtube-playback-plox.user.js#L1762) | [1762](../youtube-playback-plox.user.js#L1762) |
| `fn` | [`clamp`](../youtube-playback-plox.user.js#L1765) | [1765](../youtube-playback-plox.user.js#L1765) |

## [🔧 Debounce](../youtube-playback-plox.user.js#L1792)
> [Line 1792](../youtube-playback-plox.user.js#L1792)

| Type | Name | Line |
|---|---|---|
| `fn` | [`debounce`](../youtube-playback-plox.user.js#L1801) | [1801](../youtube-playback-plox.user.js#L1801) |
| `fn` | [`debounced`](../youtube-playback-plox.user.js#L1804) | [1804](../youtube-playback-plox.user.js#L1804) |

## [🔧 downloadBlobMobileSafe](../youtube-playback-plox.user.js#L1827)
> [Line 1827](../youtube-playback-plox.user.js#L1827)

| Type | Name | Line |
|---|---|---|
| `fn` | [`downloadBlobMobileSafe`](../youtube-playback-plox.user.js#L1835) | [1835](../youtube-playback-plox.user.js#L1835) |

## [🗄️ Event Handlers store](../youtube-playback-plox.user.js#L1897)
> [Line 1897](../youtube-playback-plox.user.js#L1897)

| Type | Name | Line |
|---|---|---|
| `class` | [`DisposableStore`](../youtube-playback-plox.user.js#L1903) | [1903](../youtube-playback-plox.user.js#L1903) |
| `fn` | [`addDisposableListener`](../youtube-playback-plox.user.js#L1989) | [1989](../youtube-playback-plox.user.js#L1989) |
| `fn` | [`removeListener`](../youtube-playback-plox.user.js#L1997) | [1997](../youtube-playback-plox.user.js#L1997) |
| `fn` | [`selfRetiringDispose`](../youtube-playback-plox.user.js#L2000) | [2000](../youtube-playback-plox.user.js#L2000) |

## [📝 Selector System](../youtube-playback-plox.user.js#L2013)
> [Line 2013](../youtube-playback-plox.user.js#L2013)

| Type | Name | Line |
|---|---|---|
| `module` | [`PREFIX`](../youtube-playback-plox.user.js#L2104) | [2104](../youtube-playback-plox.user.js#L2104) |
| `fn` | [`createSelectorSystem`](../youtube-playback-plox.user.js#L2129) | [2129](../youtube-playback-plox.user.js#L2129) |

## [💾 Simple LRU Cache](../youtube-playback-plox.user.js#L2306)
> [Line 2306](../youtube-playback-plox.user.js#L2306)

| Type | Name | Line |
|---|---|---|
| `class` | [`SimpleLRUCache`](../youtube-playback-plox.user.js#L2311) | [2311](../youtube-playback-plox.user.js#L2311) |

## [⚙️ DOM Cache System](../youtube-playback-plox.user.js#L2387)
> [Line 2387](../youtube-playback-plox.user.js#L2387)

| Type | Name | Line |
|---|---|---|
| `fn` | [`DOMHelpers`](../youtube-playback-plox.user.js#L2404) | [2404](../youtube-playback-plox.user.js#L2404) |
| `module` | [`DOMHelpers`](../youtube-playback-plox.user.js#L2404) | [2404](../youtube-playback-plox.user.js#L2404) |
| `fn` | [`get`](../youtube-playback-plox.user.js#L2436) | [2436](../youtube-playback-plox.user.js#L2436) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L2474) | [2474](../youtube-playback-plox.user.js#L2474) |

## [🌐 Translation Functions](../youtube-playback-plox.user.js#L2763)
> [Line 2763](../youtube-playback-plox.user.js#L2763)

| Type | Name | Line |
|---|---|---|
| `fn` | [`hasLanguage`](../youtube-playback-plox.user.js#L2777) | [2777](../youtube-playback-plox.user.js#L2777) |
| `fn` | [`resolveStartupLanguage`](../youtube-playback-plox.user.js#L2806) | [2806](../youtube-playback-plox.user.js#L2806) |
| `fn` | [`t`](../youtube-playback-plox.user.js#L2824) | [2824](../youtube-playback-plox.user.js#L2824) |
| `fn` | [`normParams`](../youtube-playback-plox.user.js#L2834) | [2834](../youtube-playback-plox.user.js#L2834) |
| `fn` | [`replaceParams`](../youtube-playback-plox.user.js#L2851) | [2851](../youtube-playback-plox.user.js#L2851) |
| `fn` | [`setLanguage`](../youtube-playback-plox.user.js#L2867) | [2867](../youtube-playback-plox.user.js#L2867) |
| `fn` | [`detectBrowserLanguage`](../youtube-playback-plox.user.js#L2929) | [2929](../youtube-playback-plox.user.js#L2929) |
| `fn` | [`candidates`](../youtube-playback-plox.user.js#L2931) | [2931](../youtube-playback-plox.user.js#L2931) |
| `fn` | [`normalized`](../youtube-playback-plox.user.js#L2950) | [2950](../youtube-playback-plox.user.js#L2950) |

## [🎨 Styles](../youtube-playback-plox.user.js#L2974)
> [Line 2974](../youtube-playback-plox.user.js#L2974)

_No relevant functions or constants detected._

## [🎨 Theme](../youtube-playback-plox.user.js#L5727)
> [Line 5727](../youtube-playback-plox.user.js#L5727)

| Type | Name | Line |
|---|---|---|
| `fn` | [`computeYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5742) | [5742](../youtube-playback-plox.user.js#L5742) |
| `fn` | [`isYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5760) | [5760](../youtube-playback-plox.user.js#L5760) |
| `fn` | [`applyTheme`](../youtube-playback-plox.user.js#L5774) | [5774](../youtube-playback-plox.user.js#L5774) |
| `fn` | [`observeThemeChanges`](../youtube-playback-plox.user.js#L5790) | [5790](../youtube-playback-plox.user.js#L5790) |
| `fn` | [`cleanupThemeObserver`](../youtube-playback-plox.user.js#L5813) | [5813](../youtube-playback-plox.user.js#L5813) |
| `fn` | [`cleanupGlobalListeners`](../youtube-playback-plox.user.js#L5824) | [5824](../youtube-playback-plox.user.js#L5824) |

## [🎨 SVG Icons](../youtube-playback-plox.user.js#L5830)
> [Line 5830](../youtube-playback-plox.user.js#L5830)

_No relevant functions or constants detected._

## [🎨 Progress Bar Style](../youtube-playback-plox.user.js#L5992)
> [Line 5992](../youtube-playback-plox.user.js#L5992)

| Type | Name | Line |
|---|---|---|
| `fn` | [`clearAllProgressGradientState`](../youtube-playback-plox.user.js#L6004) | [6004](../youtube-playback-plox.user.js#L6004) |
| `fn` | [`syncProgressGradientStateForContainer`](../youtube-playback-plox.user.js#L6020) | [6020](../youtube-playback-plox.user.js#L6020) |
| `fn` | [`resolvePlayerRootForGradient`](../youtube-playback-plox.user.js#L6043) | [6043](../youtube-playback-plox.user.js#L6043) |
| `fn` | [`clearProgressColorFromPlayerRoot`](../youtube-playback-plox.user.js#L6054) | [6054](../youtube-playback-plox.user.js#L6054) |
| `fn` | [`applyProgressColorToPlayerRoot`](../youtube-playback-plox.user.js#L6074) | [6074](../youtube-playback-plox.user.js#L6074) |
| `fn` | [`applyProgressColorToShortsSurfaces`](../youtube-playback-plox.user.js#L6098) | [6098](../youtube-playback-plox.user.js#L6098) |
| `fn` | [`repaintWatchProgressBarFromActivePlayer`](../youtube-playback-plox.user.js#L6118) | [6118](../youtube-playback-plox.user.js#L6118) |
| `fn` | [`scheduleProgressBarGradientRepaint`](../youtube-playback-plox.user.js#L6140) | [6140](../youtube-playback-plox.user.js#L6140) |
| `fn` | [`isCurrentSession`](../youtube-playback-plox.user.js#L6142) | [6142](../youtube-playback-plox.user.js#L6142) |
| `fn` | [`paint`](../youtube-playback-plox.user.js#L6149) | [6149](../youtube-playback-plox.user.js#L6149) |
| `fn` | [`isLivePlaybackForGradient`](../youtube-playback-plox.user.js#L6182) | [6182](../youtube-playback-plox.user.js#L6182) |
| `fn` | [`updateProgressBarGradient`](../youtube-playback-plox.user.js#L6219) | [6219](../youtube-playback-plox.user.js#L6219) |
| `fn` | [`refreshProgressBarGradientForSession`](../youtube-playback-plox.user.js#L6306) | [6306](../youtube-playback-plox.user.js#L6306) |
| `fn` | [`resetProgressBarGradient`](../youtube-playback-plox.user.js#L6331) | [6331](../youtube-playback-plox.user.js#L6331) |
| `fn` | [`injectProgressBarCSS`](../youtube-playback-plox.user.js#L6363) | [6363](../youtube-playback-plox.user.js#L6363) |
| `fn` | [`getProgressColor`](../youtube-playback-plox.user.js#L6493) | [6493](../youtube-playback-plox.user.js#L6493) |
| `fn` | [`ratio`](../youtube-playback-plox.user.js#L6521) | [6521](../youtube-playback-plox.user.js#L6521) |
| `fn` | [`getProgressColorForText`](../youtube-playback-plox.user.js#L6530) | [6530](../youtube-playback-plox.user.js#L6530) |

## [💾 Storage + Settings](../youtube-playback-plox.user.js#L6544)
> [Line 6544](../youtube-playback-plox.user.js#L6544)

| Type | Name | Line |
|---|---|---|
| `fn` | [`boundedSetAdd`](../youtube-playback-plox.user.js#L6585) | [6585](../youtube-playback-plox.user.js#L6585) |
| `fn` | [`markLocalDeletion`](../youtube-playback-plox.user.js#L6598) | [6598](../youtube-playback-plox.user.js#L6598) |
| `fn` | [`rememberGMFallbackKey`](../youtube-playback-plox.user.js#L6609) | [6609](../youtube-playback-plox.user.js#L6609) |
| `fn` | [`rememberGMTombstone`](../youtube-playback-plox.user.js#L6620) | [6620](../youtube-playback-plox.user.js#L6620) |
| `fn` | [`bumpStorageKeyRevision`](../youtube-playback-plox.user.js#L6635) | [6635](../youtube-playback-plox.user.js#L6635) |
| `fn` | [`getStorageRevisionSnapshot`](../youtube-playback-plox.user.js#L6648) | [6648](../youtube-playback-plox.user.js#L6648) |
| `fn` | [`storageRevisionChanged`](../youtube-playback-plox.user.js#L6661) | [6661](../youtube-playback-plox.user.js#L6661) |
| `fn` | [`storageRevisionRetryNeeded`](../youtube-playback-plox.user.js#L6676) | [6676](../youtube-playback-plox.user.js#L6676) |
| `fn` | [`invalidateSessionSavedData`](../youtube-playback-plox.user.js#L6756) | [6756](../youtube-playback-plox.user.js#L6756) |
| `fn` | [`broadcastStorageChange`](../youtube-playback-plox.user.js#L6776) | [6776](../youtube-playback-plox.user.js#L6776) |
| `fn` | [`StorageAsync`](../youtube-playback-plox.user.js#L6799) | [6799](../youtube-playback-plox.user.js#L6799) |
| `module` | [`StorageAsync`](../youtube-playback-plox.user.js#L6799) | [6799](../youtube-playback-plox.user.js#L6799) |
| `fn` | [`enqueueDurableOperation`](../youtube-playback-plox.user.js#L6829) | [6829](../youtube-playback-plox.user.js#L6829) |
| `fn` | [`hasDurableGMStorage`](../youtube-playback-plox.user.js#L6842) | [6842](../youtube-playback-plox.user.js#L6842) |
| `fn` | [`hasAnyGMStorageApi`](../youtube-playback-plox.user.js#L6852) | [6852](../youtube-playback-plox.user.js#L6852) |
| `fn` | [`waitForDurableMutations`](../youtube-playback-plox.user.js#L6865) | [6865](../youtube-playback-plox.user.js#L6865) |
| `fn` | [`canUseIDB`](../youtube-playback-plox.user.js#L6870) | [6870](../youtube-playback-plox.user.js#L6870) |
| `fn` | [`isStorageRecordError`](../youtube-playback-plox.user.js#L6877) | [6877](../youtube-playback-plox.user.js#L6877) |
| `fn` | [`isStorageProviderError`](../youtube-playback-plox.user.js#L6887) | [6887](../youtube-playback-plox.user.js#L6887) |
| `fn` | [`scheduleQuarantineNotice`](../youtube-playback-plox.user.js#L6897) | [6897](../youtube-playback-plox.user.js#L6897) |
| `fn` | [`registerQuarantinedRecord`](../youtube-playback-plox.user.js#L6935) | [6935](../youtube-playback-plox.user.js#L6935) |
| `fn` | [`quarantineRecordError`](../youtube-playback-plox.user.js#L6957) | [6957](../youtube-playback-plox.user.js#L6957) |
| `fn` | [`getQuarantinedRecords`](../youtube-playback-plox.user.js#L6966) | [6966](../youtube-playback-plox.user.js#L6966) |
| `fn` | [`persistRepairedRows`](../youtube-playback-plox.user.js#L6977) | [6977](../youtube-playback-plox.user.js#L6977) |
| `fn` | [`buildStorageDamageReport`](../youtube-playback-plox.user.js#L7005) | [7005](../youtube-playback-plox.user.js#L7005) |
| `fn` | [`markIDBUnavailable`](../youtube-playback-plox.user.js#L7031) | [7031](../youtube-playback-plox.user.js#L7031) |
| `fn` | [`markIDBAvailable`](../youtube-playback-plox.user.js#L7036) | [7036](../youtube-playback-plox.user.js#L7036) |
| `fn` | [`pickNewerDurableRecord`](../youtube-playback-plox.user.js#L7047) | [7047](../youtube-playback-plox.user.js#L7047) |
| `fn` | [`getGMFallback`](../youtube-playback-plox.user.js#L7061) | [7061](../youtube-playback-plox.user.js#L7061) |
| `fn` | [`parseStoredRecord`](../youtube-playback-plox.user.js#L7090) | [7090](../youtube-playback-plox.user.js#L7090) |
| `fn` | [`setGMFallback`](../youtube-playback-plox.user.js#L7117) | [7117](../youtube-playback-plox.user.js#L7117) |
| `fn` | [`setGMFallbackNewestWins`](../youtube-playback-plox.user.js#L7131) | [7131](../youtube-playback-plox.user.js#L7131) |
| `fn` | [`deleteGMFallback`](../youtube-playback-plox.user.js#L7154) | [7154](../youtube-playback-plox.user.js#L7154) |
| `fn` | [`reconcileGMFallbackAfterIDB`](../youtube-playback-plox.user.js#L7191) | [7191](../youtube-playback-plox.user.js#L7191) |
| `fn` | [`reconcileGMFallbacksAfterIDB`](../youtube-playback-plox.user.js#L7282) | [7282](../youtube-playback-plox.user.js#L7282) |
| `fn` | [`initialize`](../youtube-playback-plox.user.js#L7366) | [7366](../youtube-playback-plox.user.js#L7366) |
| `fn` | [`get`](../youtube-playback-plox.user.js#L7431) | [7431](../youtube-playback-plox.user.js#L7431) |
| `fn` | [`set`](../youtube-playback-plox.user.js#L7636) | [7636](../youtube-playback-plox.user.js#L7636) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7640) | [7640](../youtube-playback-plox.user.js#L7640) |
| `fn` | [`setMany`](../youtube-playback-plox.user.js#L7733) | [7733](../youtube-playback-plox.user.js#L7733) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7744) | [7744](../youtube-playback-plox.user.js#L7744) |
| `fn` | [`deleteGMFallbackIfUnchanged`](../youtube-playback-plox.user.js#L7907) | [7907](../youtube-playback-plox.user.js#L7907) |
| `fn` | [`del`](../youtube-playback-plox.user.js#L7930) | [7930](../youtube-playback-plox.user.js#L7930) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7933) | [7933](../youtube-playback-plox.user.js#L7933) |
| `fn` | [`repairQuarantinedRecords`](../youtube-playback-plox.user.js#L8075) | [8075](../youtube-playback-plox.user.js#L8075) |
| `fn` | [`purgeQuarantinedRecords`](../youtube-playback-plox.user.js#L8128) | [8128](../youtube-playback-plox.user.js#L8128) |
| `fn` | [`keys`](../youtube-playback-plox.user.js#L8198) | [8198](../youtube-playback-plox.user.js#L8198) |
| `fn` | [`rawKeys`](../youtube-playback-plox.user.js#L8262) | [8262](../youtube-playback-plox.user.js#L8262) |
| `fn` | [`getCompleteVideoSnapshot`](../youtube-playback-plox.user.js#L8328) | [8328](../youtube-playback-plox.user.js#L8328) |
| `fn` | [`getBackendInfo`](../youtube-playback-plox.user.js#L8505) | [8505](../youtube-playback-plox.user.js#L8505) |
| `fn` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8534) | [8534](../youtube-playback-plox.user.js#L8534) |
| `module` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8534) | [8534](../youtube-playback-plox.user.js#L8534) |
| `fn` | [`openDatabase`](../youtube-playback-plox.user.js#L8542) | [8542](../youtube-playback-plox.user.js#L8542) |
| `fn` | [`failOpen`](../youtube-playback-plox.user.js#L8548) | [8548](../youtube-playback-plox.user.js#L8548) |
| `fn` | [`runInStore`](../youtube-playback-plox.user.js#L8609) | [8609](../youtube-playback-plox.user.js#L8609) |
| `fn` | [`enqueue`](../youtube-playback-plox.user.js#L8634) | [8634](../youtube-playback-plox.user.js#L8634) |
| `fn` | [`describeStoredValueType`](../youtube-playback-plox.user.js#L8650) | [8650](../youtube-playback-plox.user.js#L8650) |
| `fn` | [`isEmptyStoredValue`](../youtube-playback-plox.user.js#L8664) | [8664](../youtube-playback-plox.user.js#L8664) |
| `fn` | [`sanitizeToJsonSafe`](../youtube-playback-plox.user.js#L8685) | [8685](../youtube-playback-plox.user.js#L8685) |
| `fn` | [`attemptStoredValueRepair`](../youtube-playback-plox.user.js#L8732) | [8732](../youtube-playback-plox.user.js#L8732) |
| `fn` | [`sanitizeEntries`](../youtube-playback-plox.user.js#L8801) | [8801](../youtube-playback-plox.user.js#L8801) |
| `fn` | [`pushEntry`](../youtube-playback-plox.user.js#L8814) | [8814](../youtube-playback-plox.user.js#L8814) |
| `fn` | [`getAllEntries`](../youtube-playback-plox.user.js#L8919) | [8919](../youtube-playback-plox.user.js#L8919) |
| `fn` | [`repairEntries`](../youtube-playback-plox.user.js#L8931) | [8931](../youtube-playback-plox.user.js#L8931) |
| `fn` | [`putEntry`](../youtube-playback-plox.user.js#L8965) | [8965](../youtube-playback-plox.user.js#L8965) |
| `fn` | [`deleteEntry`](../youtube-playback-plox.user.js#L8969) | [8969](../youtube-playback-plox.user.js#L8969) |
| `fn` | [`bulkDelete`](../youtube-playback-plox.user.js#L8978) | [8978](../youtube-playback-plox.user.js#L8978) |
| `fn` | [`bulkPut`](../youtube-playback-plox.user.js#L8997) | [8997](../youtube-playback-plox.user.js#L8997) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L9024) | [9024](../youtube-playback-plox.user.js#L9024) |
| `fn` | [`diagnose`](../youtube-playback-plox.user.js#L9047) | [9047](../youtube-playback-plox.user.js#L9047) |
| `fn` | [`isNonVideoStorageKey`](../youtube-playback-plox.user.js#L9103) | [9103](../youtube-playback-plox.user.js#L9103) |
| `fn` | [`prefixKey`](../youtube-playback-plox.user.js#L9112) | [9112](../youtube-playback-plox.user.js#L9112) |
| `fn` | [`stripPrefix`](../youtube-playback-plox.user.js#L9113) | [9113](../youtube-playback-plox.user.js#L9113) |
| `fn` | [`hasPrefix`](../youtube-playback-plox.user.js#L9114) | [9114](../youtube-playback-plox.user.js#L9114) |
| `fn` | [`parseStoredObject`](../youtube-playback-plox.user.js#L9368) | [9368](../youtube-playback-plox.user.js#L9368) |
| `fn` | [`getSettings`](../youtube-playback-plox.user.js#L9378) | [9378](../youtube-playback-plox.user.js#L9378) |
| `fn` | [`getSettingsWithMeta`](../youtube-playback-plox.user.js#L9388) | [9388](../youtube-playback-plox.user.js#L9388) |
| `fn` | [`setSettings`](../youtube-playback-plox.user.js#L9406) | [9406](../youtube-playback-plox.user.js#L9406) |
| `fn` | [`normalizeSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9422) | [9422](../youtube-playback-plox.user.js#L9422) |
| `fn` | [`getSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9485) | [9485](../youtube-playback-plox.user.js#L9485) |
| `fn` | [`setSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9503) | [9503](../youtube-playback-plox.user.js#L9503) |
| `fn` | [`getFilters`](../youtube-playback-plox.user.js#L9511) | [9511](../youtube-playback-plox.user.js#L9511) |
| `fn` | [`setFilters`](../youtube-playback-plox.user.js#L9528) | [9528](../youtube-playback-plox.user.js#L9528) |

## [📢 Ad Caches](../youtube-playback-plox.user.js#L9544)
> [Line 9544](../youtube-playback-plox.user.js#L9544)

_No relevant functions or constants detected._

## [📢 Ad Detector](../youtube-playback-plox.user.js#L9572)
> [Line 9572](../youtube-playback-plox.user.js#L9572)

| Type | Name | Line |
|---|---|---|
| `module` | [`AdDetector`](../youtube-playback-plox.user.js#L9574) | [9574](../youtube-playback-plox.user.js#L9574) |
| `fn` | [`check`](../youtube-playback-plox.user.js#L9625) | [9625](../youtube-playback-plox.user.js#L9625) |

## [🎯 VirtualScroller](../youtube-playback-plox.user.js#L9769)
> [Line 9769](../youtube-playback-plox.user.js#L9769)

| Type | Name | Line |
|---|---|---|
| `class` | [`VirtualScroller`](../youtube-playback-plox.user.js#L9786) | [9786](../youtube-playback-plox.user.js#L9786) |

## [📤 Import/Export JSON](../youtube-playback-plox.user.js#L10275)
> [Line 10275](../youtube-playback-plox.user.js#L10275)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSyncData`](../youtube-playback-plox.user.js#L10284) | [10284](../youtube-playback-plox.user.js#L10284) |
| `fn` | [`exportDataToFile`](../youtube-playback-plox.user.js#L10315) | [10315](../youtube-playback-plox.user.js#L10315) |
| `fn` | [`exportStorageDamageReport`](../youtube-playback-plox.user.js#L10368) | [10368](../youtube-playback-plox.user.js#L10368) |
| `fn` | [`runStorageRepairFlow`](../youtube-playback-plox.user.js#L10407) | [10407](../youtube-playback-plox.user.js#L10407) |
| `fn` | [`renderStorageDamageNotice`](../youtube-playback-plox.user.js#L10474) | [10474](../youtube-playback-plox.user.js#L10474) |
| `fn` | [`copyExportDataToClipboard`](../youtube-playback-plox.user.js#L10535) | [10535](../youtube-playback-plox.user.js#L10535) |
| `fn` | [`mergeImportedVideoData`](../youtube-playback-plox.user.js#L10590) | [10590](../youtube-playback-plox.user.js#L10590) |
| `fn` | [`detectImportFormat`](../youtube-playback-plox.user.js#L10651) | [10651](../youtube-playback-plox.user.js#L10651) |
| `fn` | [`hasImportableRecords`](../youtube-playback-plox.user.js#L10665) | [10665](../youtube-playback-plox.user.js#L10665) |
| `fn` | [`looksLikeFreeTubeExport`](../youtube-playback-plox.user.js#L10682) | [10682](../youtube-playback-plox.user.js#L10682) |
| `fn` | [`parseImportPayload`](../youtube-playback-plox.user.js#L10695) | [10695](../youtube-playback-plox.user.js#L10695) |
| `fn` | [`createImportCommitGuard`](../youtube-playback-plox.user.js#L10734) | [10734](../youtube-playback-plox.user.js#L10734) |
| `fn` | [`commitImportedEntries`](../youtube-playback-plox.user.js#L10752) | [10752](../youtube-playback-plox.user.js#L10752) |
| `fn` | [`importDataFromFile`](../youtube-playback-plox.user.js#L10799) | [10799](../youtube-playback-plox.user.js#L10799) |

## [☁️ GitHub Backup](../youtube-playback-plox.user.js#L10893)
> [Line 10893](../youtube-playback-plox.user.js#L10893)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getGitHubErrorMsg`](../youtube-playback-plox.user.js#L10896) | [10896](../youtube-playback-plox.user.js#L10896) |
| `fn` | [`backupToGitHubGist`](../youtube-playback-plox.user.js#L10908) | [10908](../youtube-playback-plox.user.js#L10908) |
| `fn` | [`gistId`](../youtube-playback-plox.user.js#L10938) | [10938](../youtube-playback-plox.user.js#L10938) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L10939) | [10939](../youtube-playback-plox.user.js#L10939) |
| `fn` | [`sendGistRequest`](../youtube-playback-plox.user.js#L10961) | [10961](../youtube-playback-plox.user.js#L10961) |
| `fn` | [`backupToGithubRepository`](../youtube-playback-plox.user.js#L11057) | [11057](../youtube-playback-plox.user.js#L11057) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L11067) | [11067](../youtube-playback-plox.user.js#L11067) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11081) | [11081](../youtube-playback-plox.user.js#L11081) |
| `fn` | [`performRemoteBackup`](../youtube-playback-plox.user.js#L11267) | [11267](../youtube-playback-plox.user.js#L11267) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11288) | [11288](../youtube-playback-plox.user.js#L11288) |
| `fn` | [`checkGitHubBackup`](../youtube-playback-plox.user.js#L11367) | [11367](../youtube-playback-plox.user.js#L11367) |
| `fn` | [`intervalMs`](../youtube-playback-plox.user.js#L11403) | [11403](../youtube-playback-plox.user.js#L11403) |

## [📤 Import/Export FreeTube options](../youtube-playback-plox.user.js#L11436)
> [Line 11436](../youtube-playback-plox.user.js#L11436)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTube`](../youtube-playback-plox.user.js#L11437) | [11437](../youtube-playback-plox.user.js#L11437) |
| `fn` | [`importFromFreeTube`](../youtube-playback-plox.user.js#L11476) | [11476](../youtube-playback-plox.user.js#L11476) |

## [🔄 Normalize Video Data](../youtube-playback-plox.user.js#L11618)
> [Line 11618](../youtube-playback-plox.user.js#L11618)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeCompletionHistory`](../youtube-playback-plox.user.js#L11626) | [11626](../youtube-playback-plox.user.js#L11626) |
| `fn` | [`normalizeVideoData`](../youtube-playback-plox.user.js#L11654) | [11654](../youtube-playback-plox.user.js#L11654) |
| `fn` | [`safeText`](../youtube-playback-plox.user.js#L11657) | [11657](../youtube-playback-plox.user.js#L11657) |
| `fn` | [`safeNumber`](../youtube-playback-plox.user.js#L11662) | [11662](../youtube-playback-plox.user.js#L11662) |
| `fn` | [`safeNullableText`](../youtube-playback-plox.user.js#L11666) | [11666](../youtube-playback-plox.user.js#L11666) |

## [🔄 Convert To FreeTube](../youtube-playback-plox.user.js#L11720)
> [Line 11720](../youtube-playback-plox.user.js#L11720)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toFreeTubeFormat`](../youtube-playback-plox.user.js#L11726) | [11726](../youtube-playback-plox.user.js#L11726) |

## [Parse FreeTube DB](../youtube-playback-plox.user.js#L11811)
> [Line 11811](../youtube-playback-plox.user.js#L11811)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseFreeTubeDB`](../youtube-playback-plox.user.js#L11817) | [11817](../youtube-playback-plox.user.js#L11817) |

## [🔄 Convert From FreeTube](../youtube-playback-plox.user.js#L11904)
> [Line 11904](../youtube-playback-plox.user.js#L11904)

| Type | Name | Line |
|---|---|---|
| `fn` | [`fromFreeTubeFormat`](../youtube-playback-plox.user.js#L11910) | [11910](../youtube-playback-plox.user.js#L11910) |
| `fn` | [`progressPercent`](../youtube-playback-plox.user.js#L11919) | [11919](../youtube-playback-plox.user.js#L11919) |

## [⬆ Export To FreeTube](../youtube-playback-plox.user.js#L11934)
> [Line 11934](../youtube-playback-plox.user.js#L11934)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTubeFormat`](../youtube-playback-plox.user.js#L11939) | [11939](../youtube-playback-plox.user.js#L11939) |

## [⬇ Import From FreeTube](../youtube-playback-plox.user.js#L11978)
> [Line 11978](../youtube-playback-plox.user.js#L11978)

| Type | Name | Line |
|---|---|---|
| `fn` | [`importFromFreeTubeFormat`](../youtube-playback-plox.user.js#L11984) | [11984](../youtube-playback-plox.user.js#L11984) |

## [🔄 Insert Completion Event](../youtube-playback-plox.user.js#L12044)
> [Line 12044](../youtube-playback-plox.user.js#L12044)

| Type | Name | Line |
|---|---|---|
| `fn` | [`insertCompletionEvent`](../youtube-playback-plox.user.js#L12052) | [12052](../youtube-playback-plox.user.js#L12052) |
| `fn` | [`pickVideoInfoFields`](../youtube-playback-plox.user.js#L12080) | [12080](../youtube-playback-plox.user.js#L12080) |

## [💾 Save Video Generic](../youtube-playback-plox.user.js#L12091)
> [Line 12091](../youtube-playback-plox.user.js#L12091)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resetCompletionOnLoop`](../youtube-playback-plox.user.js#L12101) | [12101](../youtube-playback-plox.user.js#L12101) |
| `fn` | [`internalSaveVideoGeneric`](../youtube-playback-plox.user.js#L12119) | [12119](../youtube-playback-plox.user.js#L12119) |
| `fn` | [`isExpectedSessionCurrent`](../youtube-playback-plox.user.js#L12129) | [12129](../youtube-playback-plox.user.js#L12129) |
| `fn` | [`isDestructiveEpochCurrent`](../youtube-playback-plox.user.js#L12135) | [12135](../youtube-playback-plox.user.js#L12135) |
| `fn` | [`commitGuard`](../youtube-playback-plox.user.js#L12138) | [12138](../youtube-playback-plox.user.js#L12138) |
| `fn` | [`defaultPercent`](../youtube-playback-plox.user.js#L12226) | [12226](../youtube-playback-plox.user.js#L12226) |

## [📺 Helpers](../youtube-playback-plox.user.js#L12358)
> [Line 12358](../youtube-playback-plox.user.js#L12358)

_No relevant functions or constants detected._

## [📺 Gets saved video data](../youtube-playback-plox.user.js#L12361)
> [Line 12361](../youtube-playback-plox.user.js#L12361)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSavedVideoData`](../youtube-playback-plox.user.js#L12370) | [12370](../youtube-playback-plox.user.js#L12370) |

## [📺 Get Player Video ID](../youtube-playback-plox.user.js#L12418)
> [Line 12418](../youtube-playback-plox.user.js#L12418)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getPlayerVideoId`](../youtube-playback-plox.user.js#L12454) | [12454](../youtube-playback-plox.user.js#L12454) |
| `fn` | [`invalidatePlayerVideoIdCache`](../youtube-playback-plox.user.js#L12504) | [12504](../youtube-playback-plox.user.js#L12504) |

## [📺 Get YouTube Page Type](../youtube-playback-plox.user.js#L12508)
> [Line 12508](../youtube-playback-plox.user.js#L12508)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTypeFromPageManager`](../youtube-playback-plox.user.js#L12531) | [12531](../youtube-playback-plox.user.js#L12531) |
| `fn` | [`getTypeFromYtApp`](../youtube-playback-plox.user.js#L12571) | [12571](../youtube-playback-plox.user.js#L12571) |
| `fn` | [`detectFromURL`](../youtube-playback-plox.user.js#L12597) | [12597](../youtube-playback-plox.user.js#L12597) |
| `fn` | [`cachePageType`](../youtube-playback-plox.user.js#L12669) | [12669](../youtube-playback-plox.user.js#L12669) |
| `fn` | [`getYouTubePageType`](../youtube-playback-plox.user.js#L12688) | [12688](../youtube-playback-plox.user.js#L12688) |

## [YouTube Resource URL Parser](../youtube-playback-plox.user.js#L12713)
> [Line 12713](../youtube-playback-plox.user.js#L12713)

| Type | Name | Line |
|---|---|---|
| `fn` | [`_parseYouTubeResourceImpl`](../youtube-playback-plox.user.js#L12773) | [12773](../youtube-playback-plox.user.js#L12773) |
| `fn` | [`buildContext`](../youtube-playback-plox.user.js#L12809) | [12809](../youtube-playback-plox.user.js#L12809) |
| `fn` | [`parseYouTubeResource`](../youtube-playback-plox.user.js#L12920) | [12920](../youtube-playback-plox.user.js#L12920) |

## [📺 Get YouTube Video ID from URL](../youtube-playback-plox.user.js#L12930)
> [Line 12930](../youtube-playback-plox.user.js#L12930)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubeVideoIdFromUrl`](../youtube-playback-plox.user.js#L12940) | [12940](../youtube-playback-plox.user.js#L12940) |

## [📺 Get YouTube Video Context from URL](../youtube-playback-plox.user.js#L12952)
> [Line 12952](../youtube-playback-plox.user.js#L12952)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getYouTubeVideoContextFromUrl`](../youtube-playback-plox.user.js#L12964) | [12964](../youtube-playback-plox.user.js#L12964) |

## [📺 Get YouTube Playlist ID from URL](../youtube-playback-plox.user.js#L12980)
> [Line 12980](../youtube-playback-plox.user.js#L12980)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubePlaylistIdFromUrl`](../youtube-playback-plox.user.js#L12988) | [12988](../youtube-playback-plox.user.js#L12988) |
| `fn` | [`classifyPlaylist`](../youtube-playback-plox.user.js#L13012) | [13012](../youtube-playback-plox.user.js#L13012) |

## [📺 get Playlist Name](../youtube-playback-plox.user.js#L13025)
> [Line 13025](../youtube-playback-plox.user.js#L13025)

| Type | Name | Line |
|---|---|---|
| `fn` | [`shouldThrottlePlaylistNameFetch`](../youtube-playback-plox.user.js#L13046) | [13046](../youtube-playback-plox.user.js#L13046) |
| `fn` | [`extractYtInitialData`](../youtube-playback-plox.user.js#L13083) | [13083](../youtube-playback-plox.user.js#L13083) |
| `fn` | [`getPlaylistName`](../youtube-playback-plox.user.js#L13189) | [13189](../youtube-playback-plox.user.js#L13189) |
| `fn` | [`requestPromise`](../youtube-playback-plox.user.js#L13205) | [13205](../youtube-playback-plox.user.js#L13205) |
| `fn` | [`resolved`](../youtube-playback-plox.user.js#L13298) | [13298](../youtube-playback-plox.user.js#L13298) |

## [🕒 Time Display](../youtube-playback-plox.user.js#L13325)
> [Line 13325](../youtube-playback-plox.user.js#L13325)

| Type | Name | Line |
|---|---|---|
| `fn` | [`cancelPendingDisplayClear`](../youtube-playback-plox.user.js#L13349) | [13349](../youtube-playback-plox.user.js#L13349) |
| `fn` | [`scheduleDisplayClear`](../youtube-playback-plox.user.js#L13362) | [13362](../youtube-playback-plox.user.js#L13362) |

## [🖼️ Display Button Helpers](../youtube-playback-plox.user.js#L13371)
> [Line 13371](../youtube-playback-plox.user.js#L13371)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTimeDisplayMessage`](../youtube-playback-plox.user.js#L13379) | [13379](../youtube-playback-plox.user.js#L13379) |
| `fn` | [`hasTimeDisplayMessage`](../youtube-playback-plox.user.js#L13388) | [13388](../youtube-playback-plox.user.js#L13388) |
| `fn` | [`showDisplayMessage`](../youtube-playback-plox.user.js#L13398) | [13398](../youtube-playback-plox.user.js#L13398) |
| `fn` | [`restoreDisplayButtons`](../youtube-playback-plox.user.js#L13416) | [13416](../youtube-playback-plox.user.js#L13416) |
| `fn` | [`createSplitButtonGroup`](../youtube-playback-plox.user.js#L13447) | [13447](../youtube-playback-plox.user.js#L13447) |
| `fn` | [`getDisplayContextVideo`](../youtube-playback-plox.user.js#L13472) | [13472](../youtube-playback-plox.user.js#L13472) |
| `fn` | [`getDisplayContextPlayer`](../youtube-playback-plox.user.js#L13487) | [13487](../youtube-playback-plox.user.js#L13487) |
| `fn` | [`getPlaybackNotificationKind`](../youtube-playback-plox.user.js#L13502) | [13502](../youtube-playback-plox.user.js#L13502) |
| `fn` | [`buildPlaybackNotificationMessage`](../youtube-playback-plox.user.js#L13519) | [13519](../youtube-playback-plox.user.js#L13519) |
| `fn` | [`setupManualSaveButton`](../youtube-playback-plox.user.js#L13557) | [13557](../youtube-playback-plox.user.js#L13557) |
| `fn` | [`getActiveShortsControlsContainer`](../youtube-playback-plox.user.js#L13617) | [13617](../youtube-playback-plox.user.js#L13617) |
| `fn` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13662) | [13662](../youtube-playback-plox.user.js#L13662) |
| `module` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13662) | [13662](../youtube-playback-plox.user.js#L13662) |
| `fn` | [`getDisplayDisposables`](../youtube-playback-plox.user.js#L13684) | [13684](../youtube-playback-plox.user.js#L13684) |
| `fn` | [`disposeDisplayNode`](../youtube-playback-plox.user.js#L13697) | [13697](../youtube-playback-plox.user.js#L13697) |
| `fn` | [`getDisplay`](../youtube-playback-plox.user.js#L13704) | [13704](../youtube-playback-plox.user.js#L13704) |
| `fn` | [`matchesIdentity`](../youtube-playback-plox.user.js#L13714) | [13714](../youtube-playback-plox.user.js#L13714) |
| `fn` | [`getContextFromVideo`](../youtube-playback-plox.user.js#L13722) | [13722](../youtube-playback-plox.user.js#L13722) |
| `fn` | [`getFixedTimeMessage`](../youtube-playback-plox.user.js#L13730) | [13730](../youtube-playback-plox.user.js#L13730) |
| `fn` | [`releasePlayListener`](../youtube-playback-plox.user.js#L13753) | [13753](../youtube-playback-plox.user.js#L13753) |
| `fn` | [`addPlayClearListener`](../youtube-playback-plox.user.js#L13765) | [13765](../youtube-playback-plox.user.js#L13765) |
| `fn` | [`handlePlay`](../youtube-playback-plox.user.js#L13768) | [13768](../youtube-playback-plox.user.js#L13768) |
| `fn` | [`clearMessageContent`](../youtube-playback-plox.user.js#L13778) | [13778](../youtube-playback-plox.user.js#L13778) |
| `fn` | [`applySavedStateToDisplay`](../youtube-playback-plox.user.js#L13783) | [13783](../youtube-playback-plox.user.js#L13783) |
| `fn` | [`applyFixedStateToDisplay`](../youtube-playback-plox.user.js#L13806) | [13806](../youtube-playback-plox.user.js#L13806) |
| `fn` | [`scheduleShortsFrame`](../youtube-playback-plox.user.js#L13826) | [13826](../youtube-playback-plox.user.js#L13826) |
| `fn` | [`reanchorShortsDisplay`](../youtube-playback-plox.user.js#L13835) | [13835](../youtube-playback-plox.user.js#L13835) |
| `fn` | [`reattach`](../youtube-playback-plox.user.js#L13844) | [13844](../youtube-playback-plox.user.js#L13844) |
| `fn` | [`isMobileWatchDisplayFallback`](../youtube-playback-plox.user.js#L13892) | [13892](../youtube-playback-plox.user.js#L13892) |
| `fn` | [`ensure`](../youtube-playback-plox.user.js#L13906) | [13906](../youtube-playback-plox.user.js#L13906) |
| `fn` | [`target`](../youtube-playback-plox.user.js#L14019) | [14019](../youtube-playback-plox.user.js#L14019) |
| `fn` | [`show`](../youtube-playback-plox.user.js#L14079) | [14079](../youtube-playback-plox.user.js#L14079) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L14150) | [14150](../youtube-playback-plox.user.js#L14150) |
| `fn` | [`destroy`](../youtube-playback-plox.user.js#L14172) | [14172](../youtube-playback-plox.user.js#L14172) |
| `fn` | [`bind`](../youtube-playback-plox.user.js#L14186) | [14186](../youtube-playback-plox.user.js#L14186) |
| `fn` | [`release`](../youtube-playback-plox.user.js#L14190) | [14190](../youtube-playback-plox.user.js#L14190) |
| `fn` | [`syncFixedTime`](../youtube-playback-plox.user.js#L14197) | [14197](../youtube-playback-plox.user.js#L14197) |
| `fn` | [`syncSavedState`](../youtube-playback-plox.user.js#L14215) | [14215](../youtube-playback-plox.user.js#L14215) |
| `fn` | [`startShortsPanelObserver`](../youtube-playback-plox.user.js#L14229) | [14229](../youtube-playback-plox.user.js#L14229) |
| `fn` | [`stopShortsPanelObserver`](../youtube-playback-plox.user.js#L14277) | [14277](../youtube-playback-plox.user.js#L14277) |

## [🍞 Toasts](../youtube-playback-plox.user.js#L14304)
> [Line 14304](../youtube-playback-plox.user.js#L14304)

| Type | Name | Line |
|---|---|---|
| `fn` | [`disposeToastRuntime`](../youtube-playback-plox.user.js#L14316) | [14316](../youtube-playback-plox.user.js#L14316) |
| `fn` | [`registerToastRuntime`](../youtube-playback-plox.user.js#L14344) | [14344](../youtube-playback-plox.user.js#L14344) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14345) | [14345](../youtube-playback-plox.user.js#L14345) |
| `fn` | [`createToastContainer`](../youtube-playback-plox.user.js#L14361) | [14361](../youtube-playback-plox.user.js#L14361) |
| `fn` | [`fadeAndRemoveToast`](../youtube-playback-plox.user.js#L14394) | [14394](../youtube-playback-plox.user.js#L14394) |
| `fn` | [`onTransitionEnd`](../youtube-playback-plox.user.js#L14415) | [14415](../youtube-playback-plox.user.js#L14415) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14439) | [14439](../youtube-playback-plox.user.js#L14439) |
| `fn` | [`showFloatingToast`](../youtube-playback-plox.user.js#L14463) | [14463](../youtube-playback-plox.user.js#L14463) |

## [⚙️ Settings UI Rendering Helpers](../youtube-playback-plox.user.js#L14621)
> [Line 14621](../youtube-playback-plox.user.js#L14621)

| Type | Name | Line |
|---|---|---|
| `fn` | [`renderLanguageSection`](../youtube-playback-plox.user.js#L14624) | [14624](../youtube-playback-plox.user.js#L14624) |

## [🗂️ Settings Schema - Data-Driven UI](../youtube-playback-plox.user.js#L14668)
> [Line 14668](../youtube-playback-plox.user.js#L14668)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSchemaField`](../youtube-playback-plox.user.js#L14708) | [14708](../youtube-playback-plox.user.js#L14708) |
| `fn` | [`getSchemaFieldsBySection`](../youtube-playback-plox.user.js#L14714) | [14714](../youtube-playback-plox.user.js#L14714) |
| `fn` | [`createFormField`](../youtube-playback-plox.user.js#L14722) | [14722](../youtube-playback-plox.user.js#L14722) |
| `fn` | [`renderFields`](../youtube-playback-plox.user.js#L14768) | [14768](../youtube-playback-plox.user.js#L14768) |
| `fn` | [`renderGeneralSettingSection`](../youtube-playback-plox.user.js#L14772) | [14772](../youtube-playback-plox.user.js#L14772) |
| `fn` | [`renderManualSavingOptionsSection`](../youtube-playback-plox.user.js#L14775) | [14775](../youtube-playback-plox.user.js#L14775) |
| `fn` | [`renderAutomaticSavingOptionsSection`](../youtube-playback-plox.user.js#L14791) | [14791](../youtube-playback-plox.user.js#L14791) |
| `fn` | [`renderNotificationSettingsSection`](../youtube-playback-plox.user.js#L14800) | [14800](../youtube-playback-plox.user.js#L14800) |
| `fn` | [`renderAutoCleanupSection`](../youtube-playback-plox.user.js#L14830) | [14830](../youtube-playback-plox.user.js#L14830) |
| `fn` | [`renderGitHubBackupSection`](../youtube-playback-plox.user.js#L14844) | [14844](../youtube-playback-plox.user.js#L14844) |
| `fn` | [`renderTabContent`](../youtube-playback-plox.user.js#L14848) | [14848](../youtube-playback-plox.user.js#L14848) |

## [⚙️ Settings UI](../youtube-playback-plox.user.js#L14986)
> [Line 14986](../youtube-playback-plox.user.js#L14986)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSettingsUI`](../youtube-playback-plox.user.js#L14989) | [14989](../youtube-playback-plox.user.js#L14989) |
| `fn` | [`closeModal`](../youtube-playback-plox.user.js#L15020) | [15020](../youtube-playback-plox.user.js#L15020) |
| `fn` | [`onSettingsKeyDown`](../youtube-playback-plox.user.js#L15042) | [15042](../youtube-playback-plox.user.js#L15042) |
| `fn` | [`updateAlertPreview`](../youtube-playback-plox.user.js#L15125) | [15125](../youtube-playback-plox.user.js#L15125) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15212) | [15212](../youtube-playback-plox.user.js#L15212) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15213) | [15213](../youtube-playback-plox.user.js#L15213) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15302) | [15302](../youtube-playback-plox.user.js#L15302) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15303) | [15303](../youtube-playback-plox.user.js#L15303) |
| `fn` | [`getInnerTubeClientVersion`](../youtube-playback-plox.user.js#L15335) | [15335](../youtube-playback-plox.user.js#L15335) |
| `fn` | [`idbDiag`](../youtube-playback-plox.user.js#L15364) | [15364](../youtube-playback-plox.user.js#L15364) |
| `fn` | [`safeModeActive`](../youtube-playback-plox.user.js#L15382) | [15382](../youtube-playback-plox.user.js#L15382) |
| `fn` | [`activeSessions`](../youtube-playback-plox.user.js#L15383) | [15383](../youtube-playback-plox.user.js#L15383) |

## [📢 Notify Seek or Progress](../youtube-playback-plox.user.js#L15497)
> [Line 15497](../youtube-playback-plox.user.js#L15497)

| Type | Name | Line |
|---|---|---|
| `fn` | [`notifySeekOrProgress`](../youtube-playback-plox.user.js#L15499) | [15499](../youtube-playback-plox.user.js#L15499) |

## [🎵 Video Selection](../youtube-playback-plox.user.js#L15555)
> [Line 15555](../youtube-playback-plox.user.js#L15555)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toggleManagementMode`](../youtube-playback-plox.user.js#L15570) | [15570](../youtube-playback-plox.user.js#L15570) |
| `fn` | [`buildSkipParts`](../youtube-playback-plox.user.js#L15589) | [15589](../youtube-playback-plox.user.js#L15589) |
| `fn` | [`updateFooterButtons`](../youtube-playback-plox.user.js#L15603) | [15603](../youtube-playback-plox.user.js#L15603) |
| `fn` | [`getCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15680) | [15680](../youtube-playback-plox.user.js#L15680) |
| `fn` | [`setCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15687) | [15687](../youtube-playback-plox.user.js#L15687) |
| `fn` | [`createFooterActionMenu`](../youtube-playback-plox.user.js#L15729) | [15729](../youtube-playback-plox.user.js#L15729) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L15759) | [15759](../youtube-playback-plox.user.js#L15759) |
| `fn` | [`closeMenu`](../youtube-playback-plox.user.js#L15763) | [15763](../youtube-playback-plox.user.js#L15763) |
| `fn` | [`openMenu`](../youtube-playback-plox.user.js#L15772) | [15772](../youtube-playback-plox.user.js#L15772) |
| `fn` | [`closeImportMenu`](../youtube-playback-plox.user.js#L15868) | [15868](../youtube-playback-plox.user.js#L15868) |
| `fn` | [`onImportOutsideClick`](../youtube-playback-plox.user.js#L15877) | [15877](../youtube-playback-plox.user.js#L15877) |
| `fn` | [`refreshPlaylistState`](../youtube-playback-plox.user.js#L16279) | [16279](../youtube-playback-plox.user.js#L16279) |
| `fn` | [`updateManagementFooterState`](../youtube-playback-plox.user.js#L16341) | [16341](../youtube-playback-plox.user.js#L16341) |
| `fn` | [`togglePlaylistCreationMode`](../youtube-playback-plox.user.js#L16371) | [16371](../youtube-playback-plox.user.js#L16371) |
| `fn` | [`copyToClipboard`](../youtube-playback-plox.user.js#L16390) | [16390](../youtube-playback-plox.user.js#L16390) |
| `fn` | [`showSuccess`](../youtube-playback-plox.user.js#L16403) | [16403](../youtube-playback-plox.user.js#L16403) |
| `fn` | [`syncSelectionCheckboxes`](../youtube-playback-plox.user.js#L16484) | [16484](../youtube-playback-plox.user.js#L16484) |
| `fn` | [`createClearSelectionButton`](../youtube-playback-plox.user.js#L16497) | [16497](../youtube-playback-plox.user.js#L16497) |
| `fn` | [`toggleVideoSelection`](../youtube-playback-plox.user.js#L16515) | [16515](../youtube-playback-plox.user.js#L16515) |

## [📺 Video Observer & Processing Manager](../youtube-playback-plox.user.js#L16547)
> [Line 16547](../youtube-playback-plox.user.js#L16547)

| Type | Name | Line |
|---|---|---|
| `fn` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16553) | [16553](../youtube-playback-plox.user.js#L16553) |
| `module` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16553) | [16553](../youtube-playback-plox.user.js#L16553) |
| `fn` | [`isMiniplayerBlockingPreview`](../youtube-playback-plox.user.js#L16554) | [16554](../youtube-playback-plox.user.js#L16554) |
| `module` | [`CONTEXTS`](../youtube-playback-plox.user.js#L16563) | [16563](../youtube-playback-plox.user.js#L16563) |
| `fn` | [`getContextRoot`](../youtube-playback-plox.user.js#L16578) | [16578](../youtube-playback-plox.user.js#L16578) |
| `fn` | [`computeContextScore`](../youtube-playback-plox.user.js#L16589) | [16589](../youtube-playback-plox.user.js#L16589) |
| `fn` | [`resolveContext`](../youtube-playback-plox.user.js#L16606) | [16606](../youtube-playback-plox.user.js#L16606) |
| `fn` | [`getIneligibilityReason`](../youtube-playback-plox.user.js#L16640) | [16640](../youtube-playback-plox.user.js#L16640) |
| `fn` | [`canProcessContext`](../youtube-playback-plox.user.js#L16665) | [16665](../youtube-playback-plox.user.js#L16665) |
| `fn` | [`isContextLocked`](../youtube-playback-plox.user.js#L16667) | [16667](../youtube-playback-plox.user.js#L16667) |
| `fn` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16691) | [16691](../youtube-playback-plox.user.js#L16691) |
| `module` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16691) | [16691](../youtube-playback-plox.user.js#L16691) |
| `fn` | [`emit`](../youtube-playback-plox.user.js#L16693) | [16693](../youtube-playback-plox.user.js#L16693) |
| `fn` | [`logRoutingDecision`](../youtube-playback-plox.user.js#L16716) | [16716](../youtube-playback-plox.user.js#L16716) |
| `fn` | [`shouldDropVideoEvent`](../youtube-playback-plox.user.js#L16725) | [16725](../youtube-playback-plox.user.js#L16725) |
| `fn` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16734) | [16734](../youtube-playback-plox.user.js#L16734) |
| `module` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16734) | [16734](../youtube-playback-plox.user.js#L16734) |
| `fn` | [`prune`](../youtube-playback-plox.user.js#L16745) | [16745](../youtube-playback-plox.user.js#L16745) |
| `fn` | [`getTotal`](../youtube-playback-plox.user.js#L16750) | [16750](../youtube-playback-plox.user.js#L16750) |
| `fn` | [`track`](../youtube-playback-plox.user.js#L16755) | [16755](../youtube-playback-plox.user.js#L16755) |
| `fn` | [`note`](../youtube-playback-plox.user.js#L16775) | [16775](../youtube-playback-plox.user.js#L16775) |
| `fn` | [`maybeExit`](../youtube-playback-plox.user.js#L16779) | [16779](../youtube-playback-plox.user.js#L16779) |
| `fn` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16797) | [16797](../youtube-playback-plox.user.js#L16797) |
| `module` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16797) | [16797](../youtube-playback-plox.user.js#L16797) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L16799) | [16799](../youtube-playback-plox.user.js#L16799) |
| `fn` | [`ensureForSession`](../youtube-playback-plox.user.js#L16807) | [16807](../youtube-playback-plox.user.js#L16807) |

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16857)
> [Line 16857](../youtube-playback-plox.user.js#L16857)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16870) | [16870](../youtube-playback-plox.user.js#L16870) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16870) | [16870](../youtube-playback-plox.user.js#L16870) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L16892) | [16892](../youtube-playback-plox.user.js#L16892) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L16912) | [16912](../youtube-playback-plox.user.js#L16912) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L16940) | [16940](../youtube-playback-plox.user.js#L16940) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L16987) | [16987](../youtube-playback-plox.user.js#L16987) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L17017) | [17017](../youtube-playback-plox.user.js#L17017) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L17039) | [17039](../youtube-playback-plox.user.js#L17039) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17059) | [17059](../youtube-playback-plox.user.js#L17059) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17115) | [17115](../youtube-playback-plox.user.js#L17115) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17183) | [17183](../youtube-playback-plox.user.js#L17183) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17193) | [17193](../youtube-playback-plox.user.js#L17193) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17204) | [17204](../youtube-playback-plox.user.js#L17204) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17236) | [17236](../youtube-playback-plox.user.js#L17236) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17284) | [17284](../youtube-playback-plox.user.js#L17284) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17295) | [17295](../youtube-playback-plox.user.js#L17295) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17319) | [17319](../youtube-playback-plox.user.js#L17319) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17445) | [17445](../youtube-playback-plox.user.js#L17445) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17669) | [17669](../youtube-playback-plox.user.js#L17669) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17710) | [17710](../youtube-playback-plox.user.js#L17710) |

## [Processing Functions](../youtube-playback-plox.user.js#L17740)
> [Line 17740](../youtube-playback-plox.user.js#L17740)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17757) | [17757](../youtube-playback-plox.user.js#L17757) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17783) | [17783](../youtube-playback-plox.user.js#L17783) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17827) | [17827](../youtube-playback-plox.user.js#L17827) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17854) | [17854](../youtube-playback-plox.user.js#L17854) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17864) | [17864](../youtube-playback-plox.user.js#L17864) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17864) | [17864](../youtube-playback-plox.user.js#L17864) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17884) | [17884](../youtube-playback-plox.user.js#L17884) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L17889) | [17889](../youtube-playback-plox.user.js#L17889) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L17894) | [17894](../youtube-playback-plox.user.js#L17894) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L17901) | [17901](../youtube-playback-plox.user.js#L17901) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L17907) | [17907](../youtube-playback-plox.user.js#L17907) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L17925) | [17925](../youtube-playback-plox.user.js#L17925) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L18023) | [18023](../youtube-playback-plox.user.js#L18023) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18087) | [18087](../youtube-playback-plox.user.js#L18087) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18133) | [18133](../youtube-playback-plox.user.js#L18133) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18165) | [18165](../youtube-playback-plox.user.js#L18165) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18184) | [18184](../youtube-playback-plox.user.js#L18184) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18188) | [18188](../youtube-playback-plox.user.js#L18188) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18201) | [18201](../youtube-playback-plox.user.js#L18201) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18218) | [18218](../youtube-playback-plox.user.js#L18218) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18229) | [18229](../youtube-playback-plox.user.js#L18229) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18241) | [18241](../youtube-playback-plox.user.js#L18241) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18274) | [18274](../youtube-playback-plox.user.js#L18274) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18288) | [18288](../youtube-playback-plox.user.js#L18288) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18363) | [18363](../youtube-playback-plox.user.js#L18363) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18388) | [18388](../youtube-playback-plox.user.js#L18388) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18397) | [18397](../youtube-playback-plox.user.js#L18397) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18428) | [18428](../youtube-playback-plox.user.js#L18428) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18438) | [18438](../youtube-playback-plox.user.js#L18438) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18577) | [18577](../youtube-playback-plox.user.js#L18577) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18602) | [18602](../youtube-playback-plox.user.js#L18602) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18736) | [18736](../youtube-playback-plox.user.js#L18736) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L18947) | [18947](../youtube-playback-plox.user.js#L18947) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L19060) | [19060](../youtube-playback-plox.user.js#L19060) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19175) | [19175](../youtube-playback-plox.user.js#L19175) |

## [PlaybackController](../youtube-playback-plox.user.js#L19230)
> [Line 19230](../youtube-playback-plox.user.js#L19230)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19245) | [19245](../youtube-playback-plox.user.js#L19245) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19271) | [19271](../youtube-playback-plox.user.js#L19271) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19326) | [19326](../youtube-playback-plox.user.js#L19326) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19343) | [19343](../youtube-playback-plox.user.js#L19343) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19367) | [19367](../youtube-playback-plox.user.js#L19367) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19368) | [19368](../youtube-playback-plox.user.js#L19368) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19369) | [19369](../youtube-playback-plox.user.js#L19369) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19370) | [19370](../youtube-playback-plox.user.js#L19370) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19376) | [19376](../youtube-playback-plox.user.js#L19376) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19380) | [19380](../youtube-playback-plox.user.js#L19380) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19389) | [19389](../youtube-playback-plox.user.js#L19389) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19607) | [19607](../youtube-playback-plox.user.js#L19607) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19622) | [19622](../youtube-playback-plox.user.js#L19622) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19777) | [19777](../youtube-playback-plox.user.js#L19777) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L19928)
> [Line 19928](../youtube-playback-plox.user.js#L19928)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L19965) | [19965](../youtube-playback-plox.user.js#L19965) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L19980) | [19980](../youtube-playback-plox.user.js#L19980) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L20020) | [20020](../youtube-playback-plox.user.js#L20020) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L20033) | [20033](../youtube-playback-plox.user.js#L20033) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L20043) | [20043](../youtube-playback-plox.user.js#L20043) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20088) | [20088](../youtube-playback-plox.user.js#L20088) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20477)
> [Line 20477](../youtube-playback-plox.user.js#L20477)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20495) | [20495](../youtube-playback-plox.user.js#L20495) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20506) | [20506](../youtube-playback-plox.user.js#L20506) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20582) | [20582](../youtube-playback-plox.user.js#L20582) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20598) | [20598](../youtube-playback-plox.user.js#L20598) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20606) | [20606](../youtube-playback-plox.user.js#L20606) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20623) | [20623](../youtube-playback-plox.user.js#L20623) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20626) | [20626](../youtube-playback-plox.user.js#L20626) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20679)
> [Line 20679](../youtube-playback-plox.user.js#L20679)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20688) | [20688](../youtube-playback-plox.user.js#L20688) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20691) | [20691](../youtube-playback-plox.user.js#L20691) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20736) | [20736](../youtube-playback-plox.user.js#L20736) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20739) | [20739](../youtube-playback-plox.user.js#L20739) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20745) | [20745](../youtube-playback-plox.user.js#L20745) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20766) | [20766](../youtube-playback-plox.user.js#L20766) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L20887) | [20887](../youtube-playback-plox.user.js#L20887) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L20942) | [20942](../youtube-playback-plox.user.js#L20942) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L20967)
> [Line 20967](../youtube-playback-plox.user.js#L20967)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L20995) | [20995](../youtube-playback-plox.user.js#L20995) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L21009) | [21009](../youtube-playback-plox.user.js#L21009) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21075) | [21075](../youtube-playback-plox.user.js#L21075) |
| `fn` | [`batchLoadStorageData`](../youtube-playback-plox.user.js#L21104) | [21104](../youtube-playback-plox.user.js#L21104) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21145)
> [Line 21145](../youtube-playback-plox.user.js#L21145)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21152) | [21152](../youtube-playback-plox.user.js#L21152) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21164) | [21164](../youtube-playback-plox.user.js#L21164) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21168) | [21168](../youtube-playback-plox.user.js#L21168) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21185) | [21185](../youtube-playback-plox.user.js#L21185) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21248) | [21248](../youtube-playback-plox.user.js#L21248) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21272) | [21272](../youtube-playback-plox.user.js#L21272) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21304) | [21304](../youtube-playback-plox.user.js#L21304) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21348) | [21348](../youtube-playback-plox.user.js#L21348) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21360) | [21360](../youtube-playback-plox.user.js#L21360) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21381) | [21381](../youtube-playback-plox.user.js#L21381) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21411) | [21411](../youtube-playback-plox.user.js#L21411) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21444) | [21444](../youtube-playback-plox.user.js#L21444) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21465) | [21465](../youtube-playback-plox.user.js#L21465) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21495) | [21495](../youtube-playback-plox.user.js#L21495) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21541) | [21541](../youtube-playback-plox.user.js#L21541) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21616) | [21616](../youtube-playback-plox.user.js#L21616) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21629) | [21629](../youtube-playback-plox.user.js#L21629) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21643) | [21643](../youtube-playback-plox.user.js#L21643) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21658) | [21658](../youtube-playback-plox.user.js#L21658) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21691) | [21691](../youtube-playback-plox.user.js#L21691) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21696) | [21696](../youtube-playback-plox.user.js#L21696) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21782) | [21782](../youtube-playback-plox.user.js#L21782) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21793) | [21793](../youtube-playback-plox.user.js#L21793) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21873) | [21873](../youtube-playback-plox.user.js#L21873) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21890) | [21890](../youtube-playback-plox.user.js#L21890) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L21918) | [21918](../youtube-playback-plox.user.js#L21918) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L22053)
> [Line 22053](../youtube-playback-plox.user.js#L22053)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L22056) | [22056](../youtube-playback-plox.user.js#L22056) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L22071) | [22071](../youtube-playback-plox.user.js#L22071) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22082)
> [Line 22082](../youtube-playback-plox.user.js#L22082)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22085) | [22085](../youtube-playback-plox.user.js#L22085) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22223) | [22223](../youtube-playback-plox.user.js#L22223) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22233) | [22233](../youtube-playback-plox.user.js#L22233) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22303) | [22303](../youtube-playback-plox.user.js#L22303) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22312) | [22312](../youtube-playback-plox.user.js#L22312) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22343)
> [Line 22343](../youtube-playback-plox.user.js#L22343)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22352) | [22352](../youtube-playback-plox.user.js#L22352) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22379) | [22379](../youtube-playback-plox.user.js#L22379) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22392) | [22392](../youtube-playback-plox.user.js#L22392) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22396) | [22396](../youtube-playback-plox.user.js#L22396) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22462) | [22462](../youtube-playback-plox.user.js#L22462) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22484) | [22484](../youtube-playback-plox.user.js#L22484) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22517) | [22517](../youtube-playback-plox.user.js#L22517) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22546) | [22546](../youtube-playback-plox.user.js#L22546) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22587) | [22587](../youtube-playback-plox.user.js#L22587) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22635) | [22635](../youtube-playback-plox.user.js#L22635) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22641) | [22641](../youtube-playback-plox.user.js#L22641) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22660) | [22660](../youtube-playback-plox.user.js#L22660) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22694) | [22694](../youtube-playback-plox.user.js#L22694) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22746) | [22746](../youtube-playback-plox.user.js#L22746) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22761) | [22761](../youtube-playback-plox.user.js#L22761) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22802) | [22802](../youtube-playback-plox.user.js#L22802) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22835) | [22835](../youtube-playback-plox.user.js#L22835) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22841) | [22841](../youtube-playback-plox.user.js#L22841) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22857) | [22857](../youtube-playback-plox.user.js#L22857) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22867) | [22867](../youtube-playback-plox.user.js#L22867) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22875) | [22875](../youtube-playback-plox.user.js#L22875) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22880) | [22880](../youtube-playback-plox.user.js#L22880) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22887) | [22887](../youtube-playback-plox.user.js#L22887) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22890) | [22890](../youtube-playback-plox.user.js#L22890) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22894) | [22894](../youtube-playback-plox.user.js#L22894) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L22940) | [22940](../youtube-playback-plox.user.js#L22940) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L22940) | [22940](../youtube-playback-plox.user.js#L22940) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L22954) | [22954](../youtube-playback-plox.user.js#L22954) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23228) | [23228](../youtube-playback-plox.user.js#L23228) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23229) | [23229](../youtube-playback-plox.user.js#L23229) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23261) | [23261](../youtube-playback-plox.user.js#L23261) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23278) | [23278](../youtube-playback-plox.user.js#L23278) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23279) | [23279](../youtube-playback-plox.user.js#L23279) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23295) | [23295](../youtube-playback-plox.user.js#L23295) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23296) | [23296](../youtube-playback-plox.user.js#L23296) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23345) | [23345](../youtube-playback-plox.user.js#L23345) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23376) | [23376](../youtube-playback-plox.user.js#L23376) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23415) | [23415](../youtube-playback-plox.user.js#L23415) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23437) | [23437](../youtube-playback-plox.user.js#L23437) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23471) | [23471](../youtube-playback-plox.user.js#L23471) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23494) | [23494](../youtube-playback-plox.user.js#L23494) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23508) | [23508](../youtube-playback-plox.user.js#L23508) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23654) | [23654](../youtube-playback-plox.user.js#L23654) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23804) | [23804](../youtube-playback-plox.user.js#L23804) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23860) | [23860](../youtube-playback-plox.user.js#L23860) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23869) | [23869](../youtube-playback-plox.user.js#L23869) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23870) | [23870](../youtube-playback-plox.user.js#L23870) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23876) | [23876](../youtube-playback-plox.user.js#L23876) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23891) | [23891](../youtube-playback-plox.user.js#L23891) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L23926) | [23926](../youtube-playback-plox.user.js#L23926) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L23943) | [23943](../youtube-playback-plox.user.js#L23943) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L23992) | [23992](../youtube-playback-plox.user.js#L23992) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L24039) | [24039](../youtube-playback-plox.user.js#L24039) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L24053) | [24053](../youtube-playback-plox.user.js#L24053) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24282) | [24282](../youtube-playback-plox.user.js#L24282) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24305) | [24305](../youtube-playback-plox.user.js#L24305) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24306) | [24306](../youtube-playback-plox.user.js#L24306) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24364)
> [Line 24364](../youtube-playback-plox.user.js#L24364)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24383) | [24383](../youtube-playback-plox.user.js#L24383) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24384) | [24384](../youtube-playback-plox.user.js#L24384) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24413) | [24413](../youtube-playback-plox.user.js#L24413) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24428) | [24428](../youtube-playback-plox.user.js#L24428) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24448) | [24448](../youtube-playback-plox.user.js#L24448) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24632) | [24632](../youtube-playback-plox.user.js#L24632) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24635) | [24635](../youtube-playback-plox.user.js#L24635) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24648) | [24648](../youtube-playback-plox.user.js#L24648) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24716)
> [Line 24716](../youtube-playback-plox.user.js#L24716)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24725) | [24725](../youtube-playback-plox.user.js#L24725) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24735) | [24735](../youtube-playback-plox.user.js#L24735) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24748) | [24748](../youtube-playback-plox.user.js#L24748) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24774)
> [Line 24774](../youtube-playback-plox.user.js#L24774)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24783) | [24783](../youtube-playback-plox.user.js#L24783) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24805) | [24805](../youtube-playback-plox.user.js#L24805) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24832) | [24832](../youtube-playback-plox.user.js#L24832) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L25053) | [25053](../youtube-playback-plox.user.js#L25053) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L25073) | [25073](../youtube-playback-plox.user.js#L25073) |

## [🚀 Init](../youtube-playback-plox.user.js#L25277)
> [Line 25277](../youtube-playback-plox.user.js#L25277)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25290) | [25290](../youtube-playback-plox.user.js#L25290) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25314) | [25314](../youtube-playback-plox.user.js#L25314) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25722) | [25722](../youtube-playback-plox.user.js#L25722) |

