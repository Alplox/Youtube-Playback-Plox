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
28. [🎨 SVG Icons](#svg-icons) - [line 5805](../youtube-playback-plox.user.js#L5805)
29. [🎨 Progress Bar Style](#progress-bar-style) - [line 5967](../youtube-playback-plox.user.js#L5967)
30. [💾 Storage + Settings](#storage-settings) - [line 6515](../youtube-playback-plox.user.js#L6515)
31. [📢 Ad Caches](#ad-caches) - [line 9515](../youtube-playback-plox.user.js#L9515)
32. [📢 Ad Detector](#ad-detector) - [line 9541](../youtube-playback-plox.user.js#L9541)
33. [🎯 VirtualScroller](#virtualscroller) - [line 9734](../youtube-playback-plox.user.js#L9734)
34. [📤 Import/Export JSON](#importexport-json) - [line 10240](../youtube-playback-plox.user.js#L10240)
35. [☁️ GitHub Backup](#github-backup) - [line 10858](../youtube-playback-plox.user.js#L10858)
36. [📤 Import/Export FreeTube options](#importexport-freetube-options) - [line 11401](../youtube-playback-plox.user.js#L11401)
37. [🔄 Normalize Video Data](#normalize-video-data) - [line 11583](../youtube-playback-plox.user.js#L11583)
38. [🔄 Convert To FreeTube](#convert-to-freetube) - [line 11685](../youtube-playback-plox.user.js#L11685)
39. [Parse FreeTube DB](#parse-freetube-db) - [line 11776](../youtube-playback-plox.user.js#L11776)
40. [🔄 Convert From FreeTube](#convert-from-freetube) - [line 11869](../youtube-playback-plox.user.js#L11869)
41. [⬆ Export To FreeTube](#export-to-freetube) - [line 11899](../youtube-playback-plox.user.js#L11899)
42. [⬇ Import From FreeTube](#import-from-freetube) - [line 11943](../youtube-playback-plox.user.js#L11943)
43. [🔄 Insert Completion Event](#insert-completion-event) - [line 12009](../youtube-playback-plox.user.js#L12009)
44. [💾 Save Video Generic](#save-video-generic) - [line 12056](../youtube-playback-plox.user.js#L12056)
45. [📺 Helpers](#helpers) - [line 12323](../youtube-playback-plox.user.js#L12323)
46. [📺 Gets saved video data](#gets-saved-video-data) - [line 12326](../youtube-playback-plox.user.js#L12326)
47. [📺 Get Player Video ID](#get-player-video-id) - [line 12383](../youtube-playback-plox.user.js#L12383)
48. [📺 Get YouTube Page Type](#get-youtube-page-type) - [line 12473](../youtube-playback-plox.user.js#L12473)
49. [YouTube Resource URL Parser](#youtube-resource-url-parser) - [line 12678](../youtube-playback-plox.user.js#L12678)
50. [📺 Get YouTube Video ID from URL](#get-youtube-video-id-from-url) - [line 12895](../youtube-playback-plox.user.js#L12895)
51. [📺 Get YouTube Video Context from URL](#get-youtube-video-context-from-url) - [line 12917](../youtube-playback-plox.user.js#L12917)
52. [📺 Get YouTube Playlist ID from URL](#get-youtube-playlist-id-from-url) - [line 12945](../youtube-playback-plox.user.js#L12945)
53. [📺 get Playlist Name](#get-playlist-name) - [line 12990](../youtube-playback-plox.user.js#L12990)
54. [🕒 Time Display](#time-display) - [line 13290](../youtube-playback-plox.user.js#L13290)
55. [🖼️ Display Button Helpers](#display-button-helpers) - [line 13336](../youtube-playback-plox.user.js#L13336)
56. [🍞 Toasts](#toasts) - [line 14260](../youtube-playback-plox.user.js#L14260)
57. [⚙️ Settings UI Rendering Helpers](#settings-ui-rendering-helpers) - [line 14577](../youtube-playback-plox.user.js#L14577)
58. [🗂️ Settings Schema - Data-Driven UI](#settings-schema---data-driven-ui) - [line 14624](../youtube-playback-plox.user.js#L14624)
59. [⚙️ Settings UI](#settings-ui) - [line 14942](../youtube-playback-plox.user.js#L14942)
60. [📢 Notify Seek or Progress](#notify-seek-or-progress) - [line 15453](../youtube-playback-plox.user.js#L15453)
61. [🎵 Video Selection](#video-selection) - [line 15511](../youtube-playback-plox.user.js#L15511)
62. [📺 Video Observer & Processing Manager](#video-observer-processing-manager) - [line 16503](../youtube-playback-plox.user.js#L16503)
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16806](../youtube-playback-plox.user.js#L16806)
64. [Processing Functions](#processing-functions) - [line 17685](../youtube-playback-plox.user.js#L17685)
65. [PlaybackController](#playbackcontroller) - [line 19159](../youtube-playback-plox.user.js#L19159)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 19853](../youtube-playback-plox.user.js#L19853)
67. [📂 Sort UI](#sort-ui) - [line 20402](../youtube-playback-plox.user.js#L20402)
68. [📂 Filters UI](#filters-ui) - [line 20604](../youtube-playback-plox.user.js#L20604)
69. [📂 Video List UI](#video-list-ui) - [line 20892](../youtube-playback-plox.user.js#L20892)
70. [📁 Update Video List](#update-video-list) - [line 21070](../youtube-playback-plox.user.js#L21070)
71. [🔘 Floating Button](#floating-button) - [line 21978](../youtube-playback-plox.user.js#L21978)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22007](../youtube-playback-plox.user.js#L22007)
73. [📂 Video Entry](#video-entry) - [line 22268](../youtube-playback-plox.user.js#L22268)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24289](../youtube-playback-plox.user.js#L24289)
75. [⚙️ Menu Commands](#menu-commands) - [line 24641](../youtube-playback-plox.user.js#L24641)
76. [🔄 Data Migration](#data-migration) - [line 24699](../youtube-playback-plox.user.js#L24699)
77. [🚀 Init](#init) - [line 25202](../youtube-playback-plox.user.js#L25202)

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
| `fn` | [`isYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5734) | [5734](../youtube-playback-plox.user.js#L5734) |
| `fn` | [`applyTheme`](../youtube-playback-plox.user.js#L5752) | [5752](../youtube-playback-plox.user.js#L5752) |
| `fn` | [`observeThemeChanges`](../youtube-playback-plox.user.js#L5765) | [5765](../youtube-playback-plox.user.js#L5765) |
| `fn` | [`cleanupThemeObserver`](../youtube-playback-plox.user.js#L5788) | [5788](../youtube-playback-plox.user.js#L5788) |
| `fn` | [`cleanupGlobalListeners`](../youtube-playback-plox.user.js#L5799) | [5799](../youtube-playback-plox.user.js#L5799) |

## [🎨 SVG Icons](../youtube-playback-plox.user.js#L5805)
> [Line 5805](../youtube-playback-plox.user.js#L5805)

_No relevant functions or constants detected._

## [🎨 Progress Bar Style](../youtube-playback-plox.user.js#L5967)
> [Line 5967](../youtube-playback-plox.user.js#L5967)

| Type | Name | Line |
|---|---|---|
| `fn` | [`clearAllProgressGradientState`](../youtube-playback-plox.user.js#L5979) | [5979](../youtube-playback-plox.user.js#L5979) |
| `fn` | [`syncProgressGradientStateForContainer`](../youtube-playback-plox.user.js#L5995) | [5995](../youtube-playback-plox.user.js#L5995) |
| `fn` | [`resolvePlayerRootForGradient`](../youtube-playback-plox.user.js#L6018) | [6018](../youtube-playback-plox.user.js#L6018) |
| `fn` | [`clearProgressColorFromPlayerRoot`](../youtube-playback-plox.user.js#L6029) | [6029](../youtube-playback-plox.user.js#L6029) |
| `fn` | [`applyProgressColorToPlayerRoot`](../youtube-playback-plox.user.js#L6049) | [6049](../youtube-playback-plox.user.js#L6049) |
| `fn` | [`applyProgressColorToShortsSurfaces`](../youtube-playback-plox.user.js#L6073) | [6073](../youtube-playback-plox.user.js#L6073) |
| `fn` | [`repaintWatchProgressBarFromActivePlayer`](../youtube-playback-plox.user.js#L6093) | [6093](../youtube-playback-plox.user.js#L6093) |
| `fn` | [`scheduleProgressBarGradientRepaint`](../youtube-playback-plox.user.js#L6115) | [6115](../youtube-playback-plox.user.js#L6115) |
| `fn` | [`isCurrentSession`](../youtube-playback-plox.user.js#L6117) | [6117](../youtube-playback-plox.user.js#L6117) |
| `fn` | [`paint`](../youtube-playback-plox.user.js#L6124) | [6124](../youtube-playback-plox.user.js#L6124) |
| `fn` | [`isLivePlaybackForGradient`](../youtube-playback-plox.user.js#L6157) | [6157](../youtube-playback-plox.user.js#L6157) |
| `fn` | [`updateProgressBarGradient`](../youtube-playback-plox.user.js#L6194) | [6194](../youtube-playback-plox.user.js#L6194) |
| `fn` | [`refreshProgressBarGradientForSession`](../youtube-playback-plox.user.js#L6279) | [6279](../youtube-playback-plox.user.js#L6279) |
| `fn` | [`resetProgressBarGradient`](../youtube-playback-plox.user.js#L6302) | [6302](../youtube-playback-plox.user.js#L6302) |
| `fn` | [`injectProgressBarCSS`](../youtube-playback-plox.user.js#L6334) | [6334](../youtube-playback-plox.user.js#L6334) |
| `fn` | [`getProgressColor`](../youtube-playback-plox.user.js#L6464) | [6464](../youtube-playback-plox.user.js#L6464) |
| `fn` | [`ratio`](../youtube-playback-plox.user.js#L6492) | [6492](../youtube-playback-plox.user.js#L6492) |
| `fn` | [`getProgressColorForText`](../youtube-playback-plox.user.js#L6501) | [6501](../youtube-playback-plox.user.js#L6501) |

## [💾 Storage + Settings](../youtube-playback-plox.user.js#L6515)
> [Line 6515](../youtube-playback-plox.user.js#L6515)

| Type | Name | Line |
|---|---|---|
| `fn` | [`boundedSetAdd`](../youtube-playback-plox.user.js#L6556) | [6556](../youtube-playback-plox.user.js#L6556) |
| `fn` | [`markLocalDeletion`](../youtube-playback-plox.user.js#L6569) | [6569](../youtube-playback-plox.user.js#L6569) |
| `fn` | [`rememberGMFallbackKey`](../youtube-playback-plox.user.js#L6580) | [6580](../youtube-playback-plox.user.js#L6580) |
| `fn` | [`rememberGMTombstone`](../youtube-playback-plox.user.js#L6591) | [6591](../youtube-playback-plox.user.js#L6591) |
| `fn` | [`bumpStorageKeyRevision`](../youtube-playback-plox.user.js#L6606) | [6606](../youtube-playback-plox.user.js#L6606) |
| `fn` | [`getStorageRevisionSnapshot`](../youtube-playback-plox.user.js#L6619) | [6619](../youtube-playback-plox.user.js#L6619) |
| `fn` | [`storageRevisionChanged`](../youtube-playback-plox.user.js#L6632) | [6632](../youtube-playback-plox.user.js#L6632) |
| `fn` | [`storageRevisionRetryNeeded`](../youtube-playback-plox.user.js#L6647) | [6647](../youtube-playback-plox.user.js#L6647) |
| `fn` | [`invalidateSessionSavedData`](../youtube-playback-plox.user.js#L6727) | [6727](../youtube-playback-plox.user.js#L6727) |
| `fn` | [`broadcastStorageChange`](../youtube-playback-plox.user.js#L6747) | [6747](../youtube-playback-plox.user.js#L6747) |
| `fn` | [`StorageAsync`](../youtube-playback-plox.user.js#L6770) | [6770](../youtube-playback-plox.user.js#L6770) |
| `module` | [`StorageAsync`](../youtube-playback-plox.user.js#L6770) | [6770](../youtube-playback-plox.user.js#L6770) |
| `fn` | [`enqueueDurableOperation`](../youtube-playback-plox.user.js#L6800) | [6800](../youtube-playback-plox.user.js#L6800) |
| `fn` | [`hasDurableGMStorage`](../youtube-playback-plox.user.js#L6813) | [6813](../youtube-playback-plox.user.js#L6813) |
| `fn` | [`hasAnyGMStorageApi`](../youtube-playback-plox.user.js#L6823) | [6823](../youtube-playback-plox.user.js#L6823) |
| `fn` | [`waitForDurableMutations`](../youtube-playback-plox.user.js#L6836) | [6836](../youtube-playback-plox.user.js#L6836) |
| `fn` | [`canUseIDB`](../youtube-playback-plox.user.js#L6841) | [6841](../youtube-playback-plox.user.js#L6841) |
| `fn` | [`isStorageRecordError`](../youtube-playback-plox.user.js#L6848) | [6848](../youtube-playback-plox.user.js#L6848) |
| `fn` | [`isStorageProviderError`](../youtube-playback-plox.user.js#L6858) | [6858](../youtube-playback-plox.user.js#L6858) |
| `fn` | [`scheduleQuarantineNotice`](../youtube-playback-plox.user.js#L6868) | [6868](../youtube-playback-plox.user.js#L6868) |
| `fn` | [`registerQuarantinedRecord`](../youtube-playback-plox.user.js#L6906) | [6906](../youtube-playback-plox.user.js#L6906) |
| `fn` | [`quarantineRecordError`](../youtube-playback-plox.user.js#L6928) | [6928](../youtube-playback-plox.user.js#L6928) |
| `fn` | [`getQuarantinedRecords`](../youtube-playback-plox.user.js#L6937) | [6937](../youtube-playback-plox.user.js#L6937) |
| `fn` | [`persistRepairedRows`](../youtube-playback-plox.user.js#L6948) | [6948](../youtube-playback-plox.user.js#L6948) |
| `fn` | [`buildStorageDamageReport`](../youtube-playback-plox.user.js#L6976) | [6976](../youtube-playback-plox.user.js#L6976) |
| `fn` | [`markIDBUnavailable`](../youtube-playback-plox.user.js#L7002) | [7002](../youtube-playback-plox.user.js#L7002) |
| `fn` | [`markIDBAvailable`](../youtube-playback-plox.user.js#L7007) | [7007](../youtube-playback-plox.user.js#L7007) |
| `fn` | [`pickNewerDurableRecord`](../youtube-playback-plox.user.js#L7018) | [7018](../youtube-playback-plox.user.js#L7018) |
| `fn` | [`getGMFallback`](../youtube-playback-plox.user.js#L7032) | [7032](../youtube-playback-plox.user.js#L7032) |
| `fn` | [`parseStoredRecord`](../youtube-playback-plox.user.js#L7061) | [7061](../youtube-playback-plox.user.js#L7061) |
| `fn` | [`setGMFallback`](../youtube-playback-plox.user.js#L7088) | [7088](../youtube-playback-plox.user.js#L7088) |
| `fn` | [`setGMFallbackNewestWins`](../youtube-playback-plox.user.js#L7102) | [7102](../youtube-playback-plox.user.js#L7102) |
| `fn` | [`deleteGMFallback`](../youtube-playback-plox.user.js#L7125) | [7125](../youtube-playback-plox.user.js#L7125) |
| `fn` | [`reconcileGMFallbackAfterIDB`](../youtube-playback-plox.user.js#L7162) | [7162](../youtube-playback-plox.user.js#L7162) |
| `fn` | [`reconcileGMFallbacksAfterIDB`](../youtube-playback-plox.user.js#L7253) | [7253](../youtube-playback-plox.user.js#L7253) |
| `fn` | [`initialize`](../youtube-playback-plox.user.js#L7337) | [7337](../youtube-playback-plox.user.js#L7337) |
| `fn` | [`get`](../youtube-playback-plox.user.js#L7402) | [7402](../youtube-playback-plox.user.js#L7402) |
| `fn` | [`set`](../youtube-playback-plox.user.js#L7607) | [7607](../youtube-playback-plox.user.js#L7607) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7611) | [7611](../youtube-playback-plox.user.js#L7611) |
| `fn` | [`setMany`](../youtube-playback-plox.user.js#L7704) | [7704](../youtube-playback-plox.user.js#L7704) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7715) | [7715](../youtube-playback-plox.user.js#L7715) |
| `fn` | [`deleteGMFallbackIfUnchanged`](../youtube-playback-plox.user.js#L7878) | [7878](../youtube-playback-plox.user.js#L7878) |
| `fn` | [`del`](../youtube-playback-plox.user.js#L7901) | [7901](../youtube-playback-plox.user.js#L7901) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7904) | [7904](../youtube-playback-plox.user.js#L7904) |
| `fn` | [`repairQuarantinedRecords`](../youtube-playback-plox.user.js#L8046) | [8046](../youtube-playback-plox.user.js#L8046) |
| `fn` | [`purgeQuarantinedRecords`](../youtube-playback-plox.user.js#L8099) | [8099](../youtube-playback-plox.user.js#L8099) |
| `fn` | [`keys`](../youtube-playback-plox.user.js#L8169) | [8169](../youtube-playback-plox.user.js#L8169) |
| `fn` | [`rawKeys`](../youtube-playback-plox.user.js#L8233) | [8233](../youtube-playback-plox.user.js#L8233) |
| `fn` | [`getCompleteVideoSnapshot`](../youtube-playback-plox.user.js#L8299) | [8299](../youtube-playback-plox.user.js#L8299) |
| `fn` | [`getBackendInfo`](../youtube-playback-plox.user.js#L8476) | [8476](../youtube-playback-plox.user.js#L8476) |
| `fn` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8505) | [8505](../youtube-playback-plox.user.js#L8505) |
| `module` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8505) | [8505](../youtube-playback-plox.user.js#L8505) |
| `fn` | [`openDatabase`](../youtube-playback-plox.user.js#L8513) | [8513](../youtube-playback-plox.user.js#L8513) |
| `fn` | [`failOpen`](../youtube-playback-plox.user.js#L8519) | [8519](../youtube-playback-plox.user.js#L8519) |
| `fn` | [`runInStore`](../youtube-playback-plox.user.js#L8580) | [8580](../youtube-playback-plox.user.js#L8580) |
| `fn` | [`enqueue`](../youtube-playback-plox.user.js#L8605) | [8605](../youtube-playback-plox.user.js#L8605) |
| `fn` | [`describeStoredValueType`](../youtube-playback-plox.user.js#L8621) | [8621](../youtube-playback-plox.user.js#L8621) |
| `fn` | [`isEmptyStoredValue`](../youtube-playback-plox.user.js#L8635) | [8635](../youtube-playback-plox.user.js#L8635) |
| `fn` | [`sanitizeToJsonSafe`](../youtube-playback-plox.user.js#L8656) | [8656](../youtube-playback-plox.user.js#L8656) |
| `fn` | [`attemptStoredValueRepair`](../youtube-playback-plox.user.js#L8703) | [8703](../youtube-playback-plox.user.js#L8703) |
| `fn` | [`sanitizeEntries`](../youtube-playback-plox.user.js#L8772) | [8772](../youtube-playback-plox.user.js#L8772) |
| `fn` | [`pushEntry`](../youtube-playback-plox.user.js#L8785) | [8785](../youtube-playback-plox.user.js#L8785) |
| `fn` | [`getAllEntries`](../youtube-playback-plox.user.js#L8890) | [8890](../youtube-playback-plox.user.js#L8890) |
| `fn` | [`repairEntries`](../youtube-playback-plox.user.js#L8902) | [8902](../youtube-playback-plox.user.js#L8902) |
| `fn` | [`putEntry`](../youtube-playback-plox.user.js#L8936) | [8936](../youtube-playback-plox.user.js#L8936) |
| `fn` | [`deleteEntry`](../youtube-playback-plox.user.js#L8940) | [8940](../youtube-playback-plox.user.js#L8940) |
| `fn` | [`bulkDelete`](../youtube-playback-plox.user.js#L8949) | [8949](../youtube-playback-plox.user.js#L8949) |
| `fn` | [`bulkPut`](../youtube-playback-plox.user.js#L8968) | [8968](../youtube-playback-plox.user.js#L8968) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L8995) | [8995](../youtube-playback-plox.user.js#L8995) |
| `fn` | [`diagnose`](../youtube-playback-plox.user.js#L9018) | [9018](../youtube-playback-plox.user.js#L9018) |
| `fn` | [`isNonVideoStorageKey`](../youtube-playback-plox.user.js#L9074) | [9074](../youtube-playback-plox.user.js#L9074) |
| `fn` | [`prefixKey`](../youtube-playback-plox.user.js#L9083) | [9083](../youtube-playback-plox.user.js#L9083) |
| `fn` | [`stripPrefix`](../youtube-playback-plox.user.js#L9084) | [9084](../youtube-playback-plox.user.js#L9084) |
| `fn` | [`hasPrefix`](../youtube-playback-plox.user.js#L9085) | [9085](../youtube-playback-plox.user.js#L9085) |
| `fn` | [`parseStoredObject`](../youtube-playback-plox.user.js#L9339) | [9339](../youtube-playback-plox.user.js#L9339) |
| `fn` | [`getSettings`](../youtube-playback-plox.user.js#L9349) | [9349](../youtube-playback-plox.user.js#L9349) |
| `fn` | [`getSettingsWithMeta`](../youtube-playback-plox.user.js#L9359) | [9359](../youtube-playback-plox.user.js#L9359) |
| `fn` | [`setSettings`](../youtube-playback-plox.user.js#L9377) | [9377](../youtube-playback-plox.user.js#L9377) |
| `fn` | [`normalizeSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9393) | [9393](../youtube-playback-plox.user.js#L9393) |
| `fn` | [`getSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9456) | [9456](../youtube-playback-plox.user.js#L9456) |
| `fn` | [`setSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9474) | [9474](../youtube-playback-plox.user.js#L9474) |
| `fn` | [`getFilters`](../youtube-playback-plox.user.js#L9482) | [9482](../youtube-playback-plox.user.js#L9482) |
| `fn` | [`setFilters`](../youtube-playback-plox.user.js#L9499) | [9499](../youtube-playback-plox.user.js#L9499) |

## [📢 Ad Caches](../youtube-playback-plox.user.js#L9515)
> [Line 9515](../youtube-playback-plox.user.js#L9515)

_No relevant functions or constants detected._

## [📢 Ad Detector](../youtube-playback-plox.user.js#L9541)
> [Line 9541](../youtube-playback-plox.user.js#L9541)

| Type | Name | Line |
|---|---|---|
| `module` | [`AdDetector`](../youtube-playback-plox.user.js#L9543) | [9543](../youtube-playback-plox.user.js#L9543) |
| `fn` | [`check`](../youtube-playback-plox.user.js#L9594) | [9594](../youtube-playback-plox.user.js#L9594) |

## [🎯 VirtualScroller](../youtube-playback-plox.user.js#L9734)
> [Line 9734](../youtube-playback-plox.user.js#L9734)

| Type | Name | Line |
|---|---|---|
| `class` | [`VirtualScroller`](../youtube-playback-plox.user.js#L9751) | [9751](../youtube-playback-plox.user.js#L9751) |

## [📤 Import/Export JSON](../youtube-playback-plox.user.js#L10240)
> [Line 10240](../youtube-playback-plox.user.js#L10240)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSyncData`](../youtube-playback-plox.user.js#L10249) | [10249](../youtube-playback-plox.user.js#L10249) |
| `fn` | [`exportDataToFile`](../youtube-playback-plox.user.js#L10280) | [10280](../youtube-playback-plox.user.js#L10280) |
| `fn` | [`exportStorageDamageReport`](../youtube-playback-plox.user.js#L10333) | [10333](../youtube-playback-plox.user.js#L10333) |
| `fn` | [`runStorageRepairFlow`](../youtube-playback-plox.user.js#L10372) | [10372](../youtube-playback-plox.user.js#L10372) |
| `fn` | [`renderStorageDamageNotice`](../youtube-playback-plox.user.js#L10439) | [10439](../youtube-playback-plox.user.js#L10439) |
| `fn` | [`copyExportDataToClipboard`](../youtube-playback-plox.user.js#L10500) | [10500](../youtube-playback-plox.user.js#L10500) |
| `fn` | [`mergeImportedVideoData`](../youtube-playback-plox.user.js#L10555) | [10555](../youtube-playback-plox.user.js#L10555) |
| `fn` | [`detectImportFormat`](../youtube-playback-plox.user.js#L10616) | [10616](../youtube-playback-plox.user.js#L10616) |
| `fn` | [`hasImportableRecords`](../youtube-playback-plox.user.js#L10630) | [10630](../youtube-playback-plox.user.js#L10630) |
| `fn` | [`looksLikeFreeTubeExport`](../youtube-playback-plox.user.js#L10647) | [10647](../youtube-playback-plox.user.js#L10647) |
| `fn` | [`parseImportPayload`](../youtube-playback-plox.user.js#L10660) | [10660](../youtube-playback-plox.user.js#L10660) |
| `fn` | [`createImportCommitGuard`](../youtube-playback-plox.user.js#L10699) | [10699](../youtube-playback-plox.user.js#L10699) |
| `fn` | [`commitImportedEntries`](../youtube-playback-plox.user.js#L10717) | [10717](../youtube-playback-plox.user.js#L10717) |
| `fn` | [`importDataFromFile`](../youtube-playback-plox.user.js#L10764) | [10764](../youtube-playback-plox.user.js#L10764) |

## [☁️ GitHub Backup](../youtube-playback-plox.user.js#L10858)
> [Line 10858](../youtube-playback-plox.user.js#L10858)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getGitHubErrorMsg`](../youtube-playback-plox.user.js#L10861) | [10861](../youtube-playback-plox.user.js#L10861) |
| `fn` | [`backupToGitHubGist`](../youtube-playback-plox.user.js#L10873) | [10873](../youtube-playback-plox.user.js#L10873) |
| `fn` | [`gistId`](../youtube-playback-plox.user.js#L10903) | [10903](../youtube-playback-plox.user.js#L10903) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L10904) | [10904](../youtube-playback-plox.user.js#L10904) |
| `fn` | [`sendGistRequest`](../youtube-playback-plox.user.js#L10926) | [10926](../youtube-playback-plox.user.js#L10926) |
| `fn` | [`backupToGithubRepository`](../youtube-playback-plox.user.js#L11022) | [11022](../youtube-playback-plox.user.js#L11022) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L11032) | [11032](../youtube-playback-plox.user.js#L11032) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11046) | [11046](../youtube-playback-plox.user.js#L11046) |
| `fn` | [`performRemoteBackup`](../youtube-playback-plox.user.js#L11232) | [11232](../youtube-playback-plox.user.js#L11232) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11253) | [11253](../youtube-playback-plox.user.js#L11253) |
| `fn` | [`checkGitHubBackup`](../youtube-playback-plox.user.js#L11332) | [11332](../youtube-playback-plox.user.js#L11332) |
| `fn` | [`intervalMs`](../youtube-playback-plox.user.js#L11368) | [11368](../youtube-playback-plox.user.js#L11368) |

## [📤 Import/Export FreeTube options](../youtube-playback-plox.user.js#L11401)
> [Line 11401](../youtube-playback-plox.user.js#L11401)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTube`](../youtube-playback-plox.user.js#L11402) | [11402](../youtube-playback-plox.user.js#L11402) |
| `fn` | [`importFromFreeTube`](../youtube-playback-plox.user.js#L11441) | [11441](../youtube-playback-plox.user.js#L11441) |

## [🔄 Normalize Video Data](../youtube-playback-plox.user.js#L11583)
> [Line 11583](../youtube-playback-plox.user.js#L11583)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeCompletionHistory`](../youtube-playback-plox.user.js#L11591) | [11591](../youtube-playback-plox.user.js#L11591) |
| `fn` | [`normalizeVideoData`](../youtube-playback-plox.user.js#L11619) | [11619](../youtube-playback-plox.user.js#L11619) |
| `fn` | [`safeText`](../youtube-playback-plox.user.js#L11622) | [11622](../youtube-playback-plox.user.js#L11622) |
| `fn` | [`safeNumber`](../youtube-playback-plox.user.js#L11627) | [11627](../youtube-playback-plox.user.js#L11627) |
| `fn` | [`safeNullableText`](../youtube-playback-plox.user.js#L11631) | [11631](../youtube-playback-plox.user.js#L11631) |

## [🔄 Convert To FreeTube](../youtube-playback-plox.user.js#L11685)
> [Line 11685](../youtube-playback-plox.user.js#L11685)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toFreeTubeFormat`](../youtube-playback-plox.user.js#L11691) | [11691](../youtube-playback-plox.user.js#L11691) |

## [Parse FreeTube DB](../youtube-playback-plox.user.js#L11776)
> [Line 11776](../youtube-playback-plox.user.js#L11776)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseFreeTubeDB`](../youtube-playback-plox.user.js#L11782) | [11782](../youtube-playback-plox.user.js#L11782) |

## [🔄 Convert From FreeTube](../youtube-playback-plox.user.js#L11869)
> [Line 11869](../youtube-playback-plox.user.js#L11869)

| Type | Name | Line |
|---|---|---|
| `fn` | [`fromFreeTubeFormat`](../youtube-playback-plox.user.js#L11875) | [11875](../youtube-playback-plox.user.js#L11875) |
| `fn` | [`progressPercent`](../youtube-playback-plox.user.js#L11884) | [11884](../youtube-playback-plox.user.js#L11884) |

## [⬆ Export To FreeTube](../youtube-playback-plox.user.js#L11899)
> [Line 11899](../youtube-playback-plox.user.js#L11899)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTubeFormat`](../youtube-playback-plox.user.js#L11904) | [11904](../youtube-playback-plox.user.js#L11904) |

## [⬇ Import From FreeTube](../youtube-playback-plox.user.js#L11943)
> [Line 11943](../youtube-playback-plox.user.js#L11943)

| Type | Name | Line |
|---|---|---|
| `fn` | [`importFromFreeTubeFormat`](../youtube-playback-plox.user.js#L11949) | [11949](../youtube-playback-plox.user.js#L11949) |

## [🔄 Insert Completion Event](../youtube-playback-plox.user.js#L12009)
> [Line 12009](../youtube-playback-plox.user.js#L12009)

| Type | Name | Line |
|---|---|---|
| `fn` | [`insertCompletionEvent`](../youtube-playback-plox.user.js#L12017) | [12017](../youtube-playback-plox.user.js#L12017) |
| `fn` | [`pickVideoInfoFields`](../youtube-playback-plox.user.js#L12045) | [12045](../youtube-playback-plox.user.js#L12045) |

## [💾 Save Video Generic](../youtube-playback-plox.user.js#L12056)
> [Line 12056](../youtube-playback-plox.user.js#L12056)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resetCompletionOnLoop`](../youtube-playback-plox.user.js#L12066) | [12066](../youtube-playback-plox.user.js#L12066) |
| `fn` | [`internalSaveVideoGeneric`](../youtube-playback-plox.user.js#L12084) | [12084](../youtube-playback-plox.user.js#L12084) |
| `fn` | [`isExpectedSessionCurrent`](../youtube-playback-plox.user.js#L12094) | [12094](../youtube-playback-plox.user.js#L12094) |
| `fn` | [`isDestructiveEpochCurrent`](../youtube-playback-plox.user.js#L12100) | [12100](../youtube-playback-plox.user.js#L12100) |
| `fn` | [`commitGuard`](../youtube-playback-plox.user.js#L12103) | [12103](../youtube-playback-plox.user.js#L12103) |
| `fn` | [`defaultPercent`](../youtube-playback-plox.user.js#L12191) | [12191](../youtube-playback-plox.user.js#L12191) |

## [📺 Helpers](../youtube-playback-plox.user.js#L12323)
> [Line 12323](../youtube-playback-plox.user.js#L12323)

_No relevant functions or constants detected._

## [📺 Gets saved video data](../youtube-playback-plox.user.js#L12326)
> [Line 12326](../youtube-playback-plox.user.js#L12326)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSavedVideoData`](../youtube-playback-plox.user.js#L12335) | [12335](../youtube-playback-plox.user.js#L12335) |

## [📺 Get Player Video ID](../youtube-playback-plox.user.js#L12383)
> [Line 12383](../youtube-playback-plox.user.js#L12383)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getPlayerVideoId`](../youtube-playback-plox.user.js#L12419) | [12419](../youtube-playback-plox.user.js#L12419) |
| `fn` | [`invalidatePlayerVideoIdCache`](../youtube-playback-plox.user.js#L12469) | [12469](../youtube-playback-plox.user.js#L12469) |

## [📺 Get YouTube Page Type](../youtube-playback-plox.user.js#L12473)
> [Line 12473](../youtube-playback-plox.user.js#L12473)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTypeFromPageManager`](../youtube-playback-plox.user.js#L12496) | [12496](../youtube-playback-plox.user.js#L12496) |
| `fn` | [`getTypeFromYtApp`](../youtube-playback-plox.user.js#L12536) | [12536](../youtube-playback-plox.user.js#L12536) |
| `fn` | [`detectFromURL`](../youtube-playback-plox.user.js#L12562) | [12562](../youtube-playback-plox.user.js#L12562) |
| `fn` | [`cachePageType`](../youtube-playback-plox.user.js#L12634) | [12634](../youtube-playback-plox.user.js#L12634) |
| `fn` | [`getYouTubePageType`](../youtube-playback-plox.user.js#L12653) | [12653](../youtube-playback-plox.user.js#L12653) |

## [YouTube Resource URL Parser](../youtube-playback-plox.user.js#L12678)
> [Line 12678](../youtube-playback-plox.user.js#L12678)

| Type | Name | Line |
|---|---|---|
| `fn` | [`_parseYouTubeResourceImpl`](../youtube-playback-plox.user.js#L12738) | [12738](../youtube-playback-plox.user.js#L12738) |
| `fn` | [`buildContext`](../youtube-playback-plox.user.js#L12774) | [12774](../youtube-playback-plox.user.js#L12774) |
| `fn` | [`parseYouTubeResource`](../youtube-playback-plox.user.js#L12885) | [12885](../youtube-playback-plox.user.js#L12885) |

## [📺 Get YouTube Video ID from URL](../youtube-playback-plox.user.js#L12895)
> [Line 12895](../youtube-playback-plox.user.js#L12895)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubeVideoIdFromUrl`](../youtube-playback-plox.user.js#L12905) | [12905](../youtube-playback-plox.user.js#L12905) |

## [📺 Get YouTube Video Context from URL](../youtube-playback-plox.user.js#L12917)
> [Line 12917](../youtube-playback-plox.user.js#L12917)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getYouTubeVideoContextFromUrl`](../youtube-playback-plox.user.js#L12929) | [12929](../youtube-playback-plox.user.js#L12929) |

## [📺 Get YouTube Playlist ID from URL](../youtube-playback-plox.user.js#L12945)
> [Line 12945](../youtube-playback-plox.user.js#L12945)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubePlaylistIdFromUrl`](../youtube-playback-plox.user.js#L12953) | [12953](../youtube-playback-plox.user.js#L12953) |
| `fn` | [`classifyPlaylist`](../youtube-playback-plox.user.js#L12977) | [12977](../youtube-playback-plox.user.js#L12977) |

## [📺 get Playlist Name](../youtube-playback-plox.user.js#L12990)
> [Line 12990](../youtube-playback-plox.user.js#L12990)

| Type | Name | Line |
|---|---|---|
| `fn` | [`shouldThrottlePlaylistNameFetch`](../youtube-playback-plox.user.js#L13011) | [13011](../youtube-playback-plox.user.js#L13011) |
| `fn` | [`extractYtInitialData`](../youtube-playback-plox.user.js#L13048) | [13048](../youtube-playback-plox.user.js#L13048) |
| `fn` | [`getPlaylistName`](../youtube-playback-plox.user.js#L13154) | [13154](../youtube-playback-plox.user.js#L13154) |
| `fn` | [`requestPromise`](../youtube-playback-plox.user.js#L13170) | [13170](../youtube-playback-plox.user.js#L13170) |
| `fn` | [`resolved`](../youtube-playback-plox.user.js#L13263) | [13263](../youtube-playback-plox.user.js#L13263) |

## [🕒 Time Display](../youtube-playback-plox.user.js#L13290)
> [Line 13290](../youtube-playback-plox.user.js#L13290)

| Type | Name | Line |
|---|---|---|
| `fn` | [`cancelPendingDisplayClear`](../youtube-playback-plox.user.js#L13314) | [13314](../youtube-playback-plox.user.js#L13314) |
| `fn` | [`scheduleDisplayClear`](../youtube-playback-plox.user.js#L13327) | [13327](../youtube-playback-plox.user.js#L13327) |

## [🖼️ Display Button Helpers](../youtube-playback-plox.user.js#L13336)
> [Line 13336](../youtube-playback-plox.user.js#L13336)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTimeDisplayMessage`](../youtube-playback-plox.user.js#L13344) | [13344](../youtube-playback-plox.user.js#L13344) |
| `fn` | [`hasTimeDisplayMessage`](../youtube-playback-plox.user.js#L13353) | [13353](../youtube-playback-plox.user.js#L13353) |
| `fn` | [`showDisplayMessage`](../youtube-playback-plox.user.js#L13363) | [13363](../youtube-playback-plox.user.js#L13363) |
| `fn` | [`restoreDisplayButtons`](../youtube-playback-plox.user.js#L13381) | [13381](../youtube-playback-plox.user.js#L13381) |
| `fn` | [`createSplitButtonGroup`](../youtube-playback-plox.user.js#L13412) | [13412](../youtube-playback-plox.user.js#L13412) |
| `fn` | [`getDisplayContextVideo`](../youtube-playback-plox.user.js#L13437) | [13437](../youtube-playback-plox.user.js#L13437) |
| `fn` | [`getDisplayContextPlayer`](../youtube-playback-plox.user.js#L13452) | [13452](../youtube-playback-plox.user.js#L13452) |
| `fn` | [`getPlaybackNotificationKind`](../youtube-playback-plox.user.js#L13467) | [13467](../youtube-playback-plox.user.js#L13467) |
| `fn` | [`buildPlaybackNotificationMessage`](../youtube-playback-plox.user.js#L13484) | [13484](../youtube-playback-plox.user.js#L13484) |
| `fn` | [`setupManualSaveButton`](../youtube-playback-plox.user.js#L13522) | [13522](../youtube-playback-plox.user.js#L13522) |
| `fn` | [`getActiveShortsControlsContainer`](../youtube-playback-plox.user.js#L13582) | [13582](../youtube-playback-plox.user.js#L13582) |
| `fn` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13627) | [13627](../youtube-playback-plox.user.js#L13627) |
| `module` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13627) | [13627](../youtube-playback-plox.user.js#L13627) |
| `fn` | [`getDisplayDisposables`](../youtube-playback-plox.user.js#L13649) | [13649](../youtube-playback-plox.user.js#L13649) |
| `fn` | [`disposeDisplayNode`](../youtube-playback-plox.user.js#L13662) | [13662](../youtube-playback-plox.user.js#L13662) |
| `fn` | [`getDisplay`](../youtube-playback-plox.user.js#L13669) | [13669](../youtube-playback-plox.user.js#L13669) |
| `fn` | [`matchesIdentity`](../youtube-playback-plox.user.js#L13679) | [13679](../youtube-playback-plox.user.js#L13679) |
| `fn` | [`getContextFromVideo`](../youtube-playback-plox.user.js#L13687) | [13687](../youtube-playback-plox.user.js#L13687) |
| `fn` | [`getFixedTimeMessage`](../youtube-playback-plox.user.js#L13695) | [13695](../youtube-playback-plox.user.js#L13695) |
| `fn` | [`releasePlayListener`](../youtube-playback-plox.user.js#L13718) | [13718](../youtube-playback-plox.user.js#L13718) |
| `fn` | [`addPlayClearListener`](../youtube-playback-plox.user.js#L13730) | [13730](../youtube-playback-plox.user.js#L13730) |
| `fn` | [`handlePlay`](../youtube-playback-plox.user.js#L13733) | [13733](../youtube-playback-plox.user.js#L13733) |
| `fn` | [`clearMessageContent`](../youtube-playback-plox.user.js#L13743) | [13743](../youtube-playback-plox.user.js#L13743) |
| `fn` | [`applySavedStateToDisplay`](../youtube-playback-plox.user.js#L13748) | [13748](../youtube-playback-plox.user.js#L13748) |
| `fn` | [`applyFixedStateToDisplay`](../youtube-playback-plox.user.js#L13771) | [13771](../youtube-playback-plox.user.js#L13771) |
| `fn` | [`scheduleShortsFrame`](../youtube-playback-plox.user.js#L13791) | [13791](../youtube-playback-plox.user.js#L13791) |
| `fn` | [`reanchorShortsDisplay`](../youtube-playback-plox.user.js#L13800) | [13800](../youtube-playback-plox.user.js#L13800) |
| `fn` | [`reattach`](../youtube-playback-plox.user.js#L13809) | [13809](../youtube-playback-plox.user.js#L13809) |
| `fn` | [`isMobileWatchDisplayFallback`](../youtube-playback-plox.user.js#L13857) | [13857](../youtube-playback-plox.user.js#L13857) |
| `fn` | [`ensure`](../youtube-playback-plox.user.js#L13871) | [13871](../youtube-playback-plox.user.js#L13871) |
| `fn` | [`target`](../youtube-playback-plox.user.js#L13979) | [13979](../youtube-playback-plox.user.js#L13979) |
| `fn` | [`show`](../youtube-playback-plox.user.js#L14035) | [14035](../youtube-playback-plox.user.js#L14035) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L14106) | [14106](../youtube-playback-plox.user.js#L14106) |
| `fn` | [`destroy`](../youtube-playback-plox.user.js#L14128) | [14128](../youtube-playback-plox.user.js#L14128) |
| `fn` | [`bind`](../youtube-playback-plox.user.js#L14142) | [14142](../youtube-playback-plox.user.js#L14142) |
| `fn` | [`release`](../youtube-playback-plox.user.js#L14146) | [14146](../youtube-playback-plox.user.js#L14146) |
| `fn` | [`syncFixedTime`](../youtube-playback-plox.user.js#L14153) | [14153](../youtube-playback-plox.user.js#L14153) |
| `fn` | [`syncSavedState`](../youtube-playback-plox.user.js#L14171) | [14171](../youtube-playback-plox.user.js#L14171) |
| `fn` | [`startShortsPanelObserver`](../youtube-playback-plox.user.js#L14185) | [14185](../youtube-playback-plox.user.js#L14185) |
| `fn` | [`stopShortsPanelObserver`](../youtube-playback-plox.user.js#L14233) | [14233](../youtube-playback-plox.user.js#L14233) |

## [🍞 Toasts](../youtube-playback-plox.user.js#L14260)
> [Line 14260](../youtube-playback-plox.user.js#L14260)

| Type | Name | Line |
|---|---|---|
| `fn` | [`disposeToastRuntime`](../youtube-playback-plox.user.js#L14272) | [14272](../youtube-playback-plox.user.js#L14272) |
| `fn` | [`registerToastRuntime`](../youtube-playback-plox.user.js#L14300) | [14300](../youtube-playback-plox.user.js#L14300) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14301) | [14301](../youtube-playback-plox.user.js#L14301) |
| `fn` | [`createToastContainer`](../youtube-playback-plox.user.js#L14317) | [14317](../youtube-playback-plox.user.js#L14317) |
| `fn` | [`fadeAndRemoveToast`](../youtube-playback-plox.user.js#L14350) | [14350](../youtube-playback-plox.user.js#L14350) |
| `fn` | [`onTransitionEnd`](../youtube-playback-plox.user.js#L14371) | [14371](../youtube-playback-plox.user.js#L14371) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14395) | [14395](../youtube-playback-plox.user.js#L14395) |
| `fn` | [`showFloatingToast`](../youtube-playback-plox.user.js#L14419) | [14419](../youtube-playback-plox.user.js#L14419) |

## [⚙️ Settings UI Rendering Helpers](../youtube-playback-plox.user.js#L14577)
> [Line 14577](../youtube-playback-plox.user.js#L14577)

| Type | Name | Line |
|---|---|---|
| `fn` | [`renderLanguageSection`](../youtube-playback-plox.user.js#L14580) | [14580](../youtube-playback-plox.user.js#L14580) |

## [🗂️ Settings Schema - Data-Driven UI](../youtube-playback-plox.user.js#L14624)
> [Line 14624](../youtube-playback-plox.user.js#L14624)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSchemaField`](../youtube-playback-plox.user.js#L14664) | [14664](../youtube-playback-plox.user.js#L14664) |
| `fn` | [`getSchemaFieldsBySection`](../youtube-playback-plox.user.js#L14670) | [14670](../youtube-playback-plox.user.js#L14670) |
| `fn` | [`createFormField`](../youtube-playback-plox.user.js#L14678) | [14678](../youtube-playback-plox.user.js#L14678) |
| `fn` | [`renderFields`](../youtube-playback-plox.user.js#L14724) | [14724](../youtube-playback-plox.user.js#L14724) |
| `fn` | [`renderGeneralSettingSection`](../youtube-playback-plox.user.js#L14728) | [14728](../youtube-playback-plox.user.js#L14728) |
| `fn` | [`renderManualSavingOptionsSection`](../youtube-playback-plox.user.js#L14731) | [14731](../youtube-playback-plox.user.js#L14731) |
| `fn` | [`renderAutomaticSavingOptionsSection`](../youtube-playback-plox.user.js#L14747) | [14747](../youtube-playback-plox.user.js#L14747) |
| `fn` | [`renderNotificationSettingsSection`](../youtube-playback-plox.user.js#L14756) | [14756](../youtube-playback-plox.user.js#L14756) |
| `fn` | [`renderAutoCleanupSection`](../youtube-playback-plox.user.js#L14786) | [14786](../youtube-playback-plox.user.js#L14786) |
| `fn` | [`renderGitHubBackupSection`](../youtube-playback-plox.user.js#L14800) | [14800](../youtube-playback-plox.user.js#L14800) |
| `fn` | [`renderTabContent`](../youtube-playback-plox.user.js#L14804) | [14804](../youtube-playback-plox.user.js#L14804) |

## [⚙️ Settings UI](../youtube-playback-plox.user.js#L14942)
> [Line 14942](../youtube-playback-plox.user.js#L14942)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSettingsUI`](../youtube-playback-plox.user.js#L14945) | [14945](../youtube-playback-plox.user.js#L14945) |
| `fn` | [`closeModal`](../youtube-playback-plox.user.js#L14976) | [14976](../youtube-playback-plox.user.js#L14976) |
| `fn` | [`onSettingsKeyDown`](../youtube-playback-plox.user.js#L14998) | [14998](../youtube-playback-plox.user.js#L14998) |
| `fn` | [`updateAlertPreview`](../youtube-playback-plox.user.js#L15081) | [15081](../youtube-playback-plox.user.js#L15081) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15168) | [15168](../youtube-playback-plox.user.js#L15168) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15169) | [15169](../youtube-playback-plox.user.js#L15169) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15258) | [15258](../youtube-playback-plox.user.js#L15258) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15259) | [15259](../youtube-playback-plox.user.js#L15259) |
| `fn` | [`getInnerTubeClientVersion`](../youtube-playback-plox.user.js#L15291) | [15291](../youtube-playback-plox.user.js#L15291) |
| `fn` | [`idbDiag`](../youtube-playback-plox.user.js#L15320) | [15320](../youtube-playback-plox.user.js#L15320) |
| `fn` | [`safeModeActive`](../youtube-playback-plox.user.js#L15338) | [15338](../youtube-playback-plox.user.js#L15338) |
| `fn` | [`activeSessions`](../youtube-playback-plox.user.js#L15339) | [15339](../youtube-playback-plox.user.js#L15339) |

## [📢 Notify Seek or Progress](../youtube-playback-plox.user.js#L15453)
> [Line 15453](../youtube-playback-plox.user.js#L15453)

| Type | Name | Line |
|---|---|---|
| `fn` | [`notifySeekOrProgress`](../youtube-playback-plox.user.js#L15455) | [15455](../youtube-playback-plox.user.js#L15455) |

## [🎵 Video Selection](../youtube-playback-plox.user.js#L15511)
> [Line 15511](../youtube-playback-plox.user.js#L15511)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toggleManagementMode`](../youtube-playback-plox.user.js#L15526) | [15526](../youtube-playback-plox.user.js#L15526) |
| `fn` | [`buildSkipParts`](../youtube-playback-plox.user.js#L15545) | [15545](../youtube-playback-plox.user.js#L15545) |
| `fn` | [`updateFooterButtons`](../youtube-playback-plox.user.js#L15559) | [15559](../youtube-playback-plox.user.js#L15559) |
| `fn` | [`getCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15636) | [15636](../youtube-playback-plox.user.js#L15636) |
| `fn` | [`setCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15643) | [15643](../youtube-playback-plox.user.js#L15643) |
| `fn` | [`createFooterActionMenu`](../youtube-playback-plox.user.js#L15685) | [15685](../youtube-playback-plox.user.js#L15685) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L15715) | [15715](../youtube-playback-plox.user.js#L15715) |
| `fn` | [`closeMenu`](../youtube-playback-plox.user.js#L15719) | [15719](../youtube-playback-plox.user.js#L15719) |
| `fn` | [`openMenu`](../youtube-playback-plox.user.js#L15728) | [15728](../youtube-playback-plox.user.js#L15728) |
| `fn` | [`closeImportMenu`](../youtube-playback-plox.user.js#L15824) | [15824](../youtube-playback-plox.user.js#L15824) |
| `fn` | [`onImportOutsideClick`](../youtube-playback-plox.user.js#L15833) | [15833](../youtube-playback-plox.user.js#L15833) |
| `fn` | [`refreshPlaylistState`](../youtube-playback-plox.user.js#L16235) | [16235](../youtube-playback-plox.user.js#L16235) |
| `fn` | [`updateManagementFooterState`](../youtube-playback-plox.user.js#L16297) | [16297](../youtube-playback-plox.user.js#L16297) |
| `fn` | [`togglePlaylistCreationMode`](../youtube-playback-plox.user.js#L16327) | [16327](../youtube-playback-plox.user.js#L16327) |
| `fn` | [`copyToClipboard`](../youtube-playback-plox.user.js#L16346) | [16346](../youtube-playback-plox.user.js#L16346) |
| `fn` | [`showSuccess`](../youtube-playback-plox.user.js#L16359) | [16359](../youtube-playback-plox.user.js#L16359) |
| `fn` | [`syncSelectionCheckboxes`](../youtube-playback-plox.user.js#L16440) | [16440](../youtube-playback-plox.user.js#L16440) |
| `fn` | [`createClearSelectionButton`](../youtube-playback-plox.user.js#L16453) | [16453](../youtube-playback-plox.user.js#L16453) |
| `fn` | [`toggleVideoSelection`](../youtube-playback-plox.user.js#L16471) | [16471](../youtube-playback-plox.user.js#L16471) |

## [📺 Video Observer & Processing Manager](../youtube-playback-plox.user.js#L16503)
> [Line 16503](../youtube-playback-plox.user.js#L16503)

| Type | Name | Line |
|---|---|---|
| `fn` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16509) | [16509](../youtube-playback-plox.user.js#L16509) |
| `module` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16509) | [16509](../youtube-playback-plox.user.js#L16509) |
| `fn` | [`isMiniplayerBlockingPreview`](../youtube-playback-plox.user.js#L16510) | [16510](../youtube-playback-plox.user.js#L16510) |
| `module` | [`CONTEXTS`](../youtube-playback-plox.user.js#L16519) | [16519](../youtube-playback-plox.user.js#L16519) |
| `fn` | [`getContextRoot`](../youtube-playback-plox.user.js#L16532) | [16532](../youtube-playback-plox.user.js#L16532) |
| `fn` | [`computeContextScore`](../youtube-playback-plox.user.js#L16543) | [16543](../youtube-playback-plox.user.js#L16543) |
| `fn` | [`resolveContext`](../youtube-playback-plox.user.js#L16560) | [16560](../youtube-playback-plox.user.js#L16560) |
| `fn` | [`getIneligibilityReason`](../youtube-playback-plox.user.js#L16594) | [16594](../youtube-playback-plox.user.js#L16594) |
| `fn` | [`canProcessContext`](../youtube-playback-plox.user.js#L16619) | [16619](../youtube-playback-plox.user.js#L16619) |
| `fn` | [`isContextLocked`](../youtube-playback-plox.user.js#L16621) | [16621](../youtube-playback-plox.user.js#L16621) |
| `fn` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16640) | [16640](../youtube-playback-plox.user.js#L16640) |
| `module` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16640) | [16640](../youtube-playback-plox.user.js#L16640) |
| `fn` | [`emit`](../youtube-playback-plox.user.js#L16642) | [16642](../youtube-playback-plox.user.js#L16642) |
| `fn` | [`logRoutingDecision`](../youtube-playback-plox.user.js#L16665) | [16665](../youtube-playback-plox.user.js#L16665) |
| `fn` | [`shouldDropVideoEvent`](../youtube-playback-plox.user.js#L16674) | [16674](../youtube-playback-plox.user.js#L16674) |
| `fn` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16683) | [16683](../youtube-playback-plox.user.js#L16683) |
| `module` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16683) | [16683](../youtube-playback-plox.user.js#L16683) |
| `fn` | [`prune`](../youtube-playback-plox.user.js#L16694) | [16694](../youtube-playback-plox.user.js#L16694) |
| `fn` | [`getTotal`](../youtube-playback-plox.user.js#L16699) | [16699](../youtube-playback-plox.user.js#L16699) |
| `fn` | [`track`](../youtube-playback-plox.user.js#L16704) | [16704](../youtube-playback-plox.user.js#L16704) |
| `fn` | [`note`](../youtube-playback-plox.user.js#L16724) | [16724](../youtube-playback-plox.user.js#L16724) |
| `fn` | [`maybeExit`](../youtube-playback-plox.user.js#L16728) | [16728](../youtube-playback-plox.user.js#L16728) |
| `fn` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16746) | [16746](../youtube-playback-plox.user.js#L16746) |
| `module` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16746) | [16746](../youtube-playback-plox.user.js#L16746) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L16748) | [16748](../youtube-playback-plox.user.js#L16748) |
| `fn` | [`ensureForSession`](../youtube-playback-plox.user.js#L16756) | [16756](../youtube-playback-plox.user.js#L16756) |

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16806)
> [Line 16806](../youtube-playback-plox.user.js#L16806)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16819) | [16819](../youtube-playback-plox.user.js#L16819) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16819) | [16819](../youtube-playback-plox.user.js#L16819) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L16841) | [16841](../youtube-playback-plox.user.js#L16841) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L16861) | [16861](../youtube-playback-plox.user.js#L16861) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L16887) | [16887](../youtube-playback-plox.user.js#L16887) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L16934) | [16934](../youtube-playback-plox.user.js#L16934) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L16964) | [16964](../youtube-playback-plox.user.js#L16964) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L16986) | [16986](../youtube-playback-plox.user.js#L16986) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17006) | [17006](../youtube-playback-plox.user.js#L17006) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17062) | [17062](../youtube-playback-plox.user.js#L17062) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17130) | [17130](../youtube-playback-plox.user.js#L17130) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17140) | [17140](../youtube-playback-plox.user.js#L17140) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17151) | [17151](../youtube-playback-plox.user.js#L17151) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17183) | [17183](../youtube-playback-plox.user.js#L17183) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17231) | [17231](../youtube-playback-plox.user.js#L17231) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17242) | [17242](../youtube-playback-plox.user.js#L17242) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17266) | [17266](../youtube-playback-plox.user.js#L17266) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17392) | [17392](../youtube-playback-plox.user.js#L17392) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17614) | [17614](../youtube-playback-plox.user.js#L17614) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17655) | [17655](../youtube-playback-plox.user.js#L17655) |

## [Processing Functions](../youtube-playback-plox.user.js#L17685)
> [Line 17685](../youtube-playback-plox.user.js#L17685)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17702) | [17702](../youtube-playback-plox.user.js#L17702) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17728) | [17728](../youtube-playback-plox.user.js#L17728) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17772) | [17772](../youtube-playback-plox.user.js#L17772) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17799) | [17799](../youtube-playback-plox.user.js#L17799) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17809) | [17809](../youtube-playback-plox.user.js#L17809) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17809) | [17809](../youtube-playback-plox.user.js#L17809) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17829) | [17829](../youtube-playback-plox.user.js#L17829) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L17834) | [17834](../youtube-playback-plox.user.js#L17834) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L17839) | [17839](../youtube-playback-plox.user.js#L17839) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L17846) | [17846](../youtube-playback-plox.user.js#L17846) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L17852) | [17852](../youtube-playback-plox.user.js#L17852) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L17870) | [17870](../youtube-playback-plox.user.js#L17870) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L17968) | [17968](../youtube-playback-plox.user.js#L17968) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18032) | [18032](../youtube-playback-plox.user.js#L18032) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18078) | [18078](../youtube-playback-plox.user.js#L18078) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18110) | [18110](../youtube-playback-plox.user.js#L18110) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18129) | [18129](../youtube-playback-plox.user.js#L18129) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18133) | [18133](../youtube-playback-plox.user.js#L18133) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18146) | [18146](../youtube-playback-plox.user.js#L18146) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18163) | [18163](../youtube-playback-plox.user.js#L18163) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18174) | [18174](../youtube-playback-plox.user.js#L18174) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18186) | [18186](../youtube-playback-plox.user.js#L18186) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18219) | [18219](../youtube-playback-plox.user.js#L18219) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18233) | [18233](../youtube-playback-plox.user.js#L18233) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18308) | [18308](../youtube-playback-plox.user.js#L18308) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18333) | [18333](../youtube-playback-plox.user.js#L18333) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18342) | [18342](../youtube-playback-plox.user.js#L18342) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18373) | [18373](../youtube-playback-plox.user.js#L18373) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18383) | [18383](../youtube-playback-plox.user.js#L18383) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18522) | [18522](../youtube-playback-plox.user.js#L18522) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18547) | [18547](../youtube-playback-plox.user.js#L18547) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18676) | [18676](../youtube-playback-plox.user.js#L18676) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L18876) | [18876](../youtube-playback-plox.user.js#L18876) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L18989) | [18989](../youtube-playback-plox.user.js#L18989) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19104) | [19104](../youtube-playback-plox.user.js#L19104) |

## [PlaybackController](../youtube-playback-plox.user.js#L19159)
> [Line 19159](../youtube-playback-plox.user.js#L19159)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19174) | [19174](../youtube-playback-plox.user.js#L19174) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19200) | [19200](../youtube-playback-plox.user.js#L19200) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19255) | [19255](../youtube-playback-plox.user.js#L19255) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19272) | [19272](../youtube-playback-plox.user.js#L19272) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19296) | [19296](../youtube-playback-plox.user.js#L19296) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19297) | [19297](../youtube-playback-plox.user.js#L19297) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19298) | [19298](../youtube-playback-plox.user.js#L19298) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19299) | [19299](../youtube-playback-plox.user.js#L19299) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19305) | [19305](../youtube-playback-plox.user.js#L19305) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19309) | [19309](../youtube-playback-plox.user.js#L19309) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19318) | [19318](../youtube-playback-plox.user.js#L19318) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19535) | [19535](../youtube-playback-plox.user.js#L19535) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19550) | [19550](../youtube-playback-plox.user.js#L19550) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19705) | [19705](../youtube-playback-plox.user.js#L19705) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L19853)
> [Line 19853](../youtube-playback-plox.user.js#L19853)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L19890) | [19890](../youtube-playback-plox.user.js#L19890) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L19905) | [19905](../youtube-playback-plox.user.js#L19905) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L19945) | [19945](../youtube-playback-plox.user.js#L19945) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L19958) | [19958](../youtube-playback-plox.user.js#L19958) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L19968) | [19968](../youtube-playback-plox.user.js#L19968) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20013) | [20013](../youtube-playback-plox.user.js#L20013) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20402)
> [Line 20402](../youtube-playback-plox.user.js#L20402)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20420) | [20420](../youtube-playback-plox.user.js#L20420) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20431) | [20431](../youtube-playback-plox.user.js#L20431) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20507) | [20507](../youtube-playback-plox.user.js#L20507) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20523) | [20523](../youtube-playback-plox.user.js#L20523) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20531) | [20531](../youtube-playback-plox.user.js#L20531) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20548) | [20548](../youtube-playback-plox.user.js#L20548) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20551) | [20551](../youtube-playback-plox.user.js#L20551) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20604)
> [Line 20604](../youtube-playback-plox.user.js#L20604)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20613) | [20613](../youtube-playback-plox.user.js#L20613) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20616) | [20616](../youtube-playback-plox.user.js#L20616) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20661) | [20661](../youtube-playback-plox.user.js#L20661) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20664) | [20664](../youtube-playback-plox.user.js#L20664) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20670) | [20670](../youtube-playback-plox.user.js#L20670) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20691) | [20691](../youtube-playback-plox.user.js#L20691) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L20812) | [20812](../youtube-playback-plox.user.js#L20812) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L20867) | [20867](../youtube-playback-plox.user.js#L20867) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L20892)
> [Line 20892](../youtube-playback-plox.user.js#L20892)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L20920) | [20920](../youtube-playback-plox.user.js#L20920) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L20934) | [20934](../youtube-playback-plox.user.js#L20934) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21000) | [21000](../youtube-playback-plox.user.js#L21000) |
| `fn` | [`batchLoadStorageData`](../youtube-playback-plox.user.js#L21029) | [21029](../youtube-playback-plox.user.js#L21029) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21070)
> [Line 21070](../youtube-playback-plox.user.js#L21070)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21077) | [21077](../youtube-playback-plox.user.js#L21077) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21089) | [21089](../youtube-playback-plox.user.js#L21089) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21093) | [21093](../youtube-playback-plox.user.js#L21093) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21110) | [21110](../youtube-playback-plox.user.js#L21110) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21173) | [21173](../youtube-playback-plox.user.js#L21173) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21197) | [21197](../youtube-playback-plox.user.js#L21197) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21229) | [21229](../youtube-playback-plox.user.js#L21229) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21273) | [21273](../youtube-playback-plox.user.js#L21273) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21285) | [21285](../youtube-playback-plox.user.js#L21285) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21306) | [21306](../youtube-playback-plox.user.js#L21306) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21336) | [21336](../youtube-playback-plox.user.js#L21336) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21369) | [21369](../youtube-playback-plox.user.js#L21369) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21390) | [21390](../youtube-playback-plox.user.js#L21390) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21420) | [21420](../youtube-playback-plox.user.js#L21420) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21466) | [21466](../youtube-playback-plox.user.js#L21466) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21541) | [21541](../youtube-playback-plox.user.js#L21541) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21554) | [21554](../youtube-playback-plox.user.js#L21554) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21568) | [21568](../youtube-playback-plox.user.js#L21568) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21583) | [21583](../youtube-playback-plox.user.js#L21583) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21616) | [21616](../youtube-playback-plox.user.js#L21616) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21621) | [21621](../youtube-playback-plox.user.js#L21621) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21707) | [21707](../youtube-playback-plox.user.js#L21707) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21718) | [21718](../youtube-playback-plox.user.js#L21718) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21798) | [21798](../youtube-playback-plox.user.js#L21798) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21815) | [21815](../youtube-playback-plox.user.js#L21815) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L21843) | [21843](../youtube-playback-plox.user.js#L21843) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L21978)
> [Line 21978](../youtube-playback-plox.user.js#L21978)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L21981) | [21981](../youtube-playback-plox.user.js#L21981) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L21996) | [21996](../youtube-playback-plox.user.js#L21996) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22007)
> [Line 22007](../youtube-playback-plox.user.js#L22007)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22010) | [22010](../youtube-playback-plox.user.js#L22010) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22148) | [22148](../youtube-playback-plox.user.js#L22148) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22158) | [22158](../youtube-playback-plox.user.js#L22158) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22228) | [22228](../youtube-playback-plox.user.js#L22228) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22237) | [22237](../youtube-playback-plox.user.js#L22237) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22268)
> [Line 22268](../youtube-playback-plox.user.js#L22268)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22277) | [22277](../youtube-playback-plox.user.js#L22277) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22304) | [22304](../youtube-playback-plox.user.js#L22304) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22317) | [22317](../youtube-playback-plox.user.js#L22317) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22321) | [22321](../youtube-playback-plox.user.js#L22321) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22387) | [22387](../youtube-playback-plox.user.js#L22387) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22409) | [22409](../youtube-playback-plox.user.js#L22409) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22442) | [22442](../youtube-playback-plox.user.js#L22442) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22471) | [22471](../youtube-playback-plox.user.js#L22471) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22512) | [22512](../youtube-playback-plox.user.js#L22512) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22560) | [22560](../youtube-playback-plox.user.js#L22560) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22566) | [22566](../youtube-playback-plox.user.js#L22566) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22585) | [22585](../youtube-playback-plox.user.js#L22585) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22619) | [22619](../youtube-playback-plox.user.js#L22619) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22671) | [22671](../youtube-playback-plox.user.js#L22671) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22686) | [22686](../youtube-playback-plox.user.js#L22686) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22727) | [22727](../youtube-playback-plox.user.js#L22727) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22760) | [22760](../youtube-playback-plox.user.js#L22760) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22766) | [22766](../youtube-playback-plox.user.js#L22766) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22782) | [22782](../youtube-playback-plox.user.js#L22782) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22792) | [22792](../youtube-playback-plox.user.js#L22792) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22800) | [22800](../youtube-playback-plox.user.js#L22800) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22805) | [22805](../youtube-playback-plox.user.js#L22805) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22812) | [22812](../youtube-playback-plox.user.js#L22812) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22815) | [22815](../youtube-playback-plox.user.js#L22815) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22819) | [22819](../youtube-playback-plox.user.js#L22819) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L22865) | [22865](../youtube-playback-plox.user.js#L22865) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L22865) | [22865](../youtube-playback-plox.user.js#L22865) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L22879) | [22879](../youtube-playback-plox.user.js#L22879) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23153) | [23153](../youtube-playback-plox.user.js#L23153) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23154) | [23154](../youtube-playback-plox.user.js#L23154) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23186) | [23186](../youtube-playback-plox.user.js#L23186) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23203) | [23203](../youtube-playback-plox.user.js#L23203) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23204) | [23204](../youtube-playback-plox.user.js#L23204) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23220) | [23220](../youtube-playback-plox.user.js#L23220) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23221) | [23221](../youtube-playback-plox.user.js#L23221) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23270) | [23270](../youtube-playback-plox.user.js#L23270) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23301) | [23301](../youtube-playback-plox.user.js#L23301) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23340) | [23340](../youtube-playback-plox.user.js#L23340) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23362) | [23362](../youtube-playback-plox.user.js#L23362) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23396) | [23396](../youtube-playback-plox.user.js#L23396) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23419) | [23419](../youtube-playback-plox.user.js#L23419) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23433) | [23433](../youtube-playback-plox.user.js#L23433) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23579) | [23579](../youtube-playback-plox.user.js#L23579) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23729) | [23729](../youtube-playback-plox.user.js#L23729) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23785) | [23785](../youtube-playback-plox.user.js#L23785) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23794) | [23794](../youtube-playback-plox.user.js#L23794) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23795) | [23795](../youtube-playback-plox.user.js#L23795) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23801) | [23801](../youtube-playback-plox.user.js#L23801) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23816) | [23816](../youtube-playback-plox.user.js#L23816) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L23851) | [23851](../youtube-playback-plox.user.js#L23851) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L23868) | [23868](../youtube-playback-plox.user.js#L23868) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L23917) | [23917](../youtube-playback-plox.user.js#L23917) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L23964) | [23964](../youtube-playback-plox.user.js#L23964) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L23978) | [23978](../youtube-playback-plox.user.js#L23978) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24207) | [24207](../youtube-playback-plox.user.js#L24207) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24230) | [24230](../youtube-playback-plox.user.js#L24230) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24231) | [24231](../youtube-playback-plox.user.js#L24231) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24289)
> [Line 24289](../youtube-playback-plox.user.js#L24289)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24308) | [24308](../youtube-playback-plox.user.js#L24308) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24309) | [24309](../youtube-playback-plox.user.js#L24309) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24338) | [24338](../youtube-playback-plox.user.js#L24338) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24353) | [24353](../youtube-playback-plox.user.js#L24353) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24373) | [24373](../youtube-playback-plox.user.js#L24373) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24557) | [24557](../youtube-playback-plox.user.js#L24557) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24560) | [24560](../youtube-playback-plox.user.js#L24560) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24573) | [24573](../youtube-playback-plox.user.js#L24573) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24641)
> [Line 24641](../youtube-playback-plox.user.js#L24641)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24650) | [24650](../youtube-playback-plox.user.js#L24650) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24660) | [24660](../youtube-playback-plox.user.js#L24660) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24673) | [24673](../youtube-playback-plox.user.js#L24673) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24699)
> [Line 24699](../youtube-playback-plox.user.js#L24699)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24708) | [24708](../youtube-playback-plox.user.js#L24708) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24730) | [24730](../youtube-playback-plox.user.js#L24730) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24757) | [24757](../youtube-playback-plox.user.js#L24757) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L24978) | [24978](../youtube-playback-plox.user.js#L24978) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L24998) | [24998](../youtube-playback-plox.user.js#L24998) |

## [🚀 Init](../youtube-playback-plox.user.js#L25202)
> [Line 25202](../youtube-playback-plox.user.js#L25202)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25215) | [25215](../youtube-playback-plox.user.js#L25215) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25239) | [25239](../youtube-playback-plox.user.js#L25239) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25647) | [25647](../youtube-playback-plox.user.js#L25647) |

