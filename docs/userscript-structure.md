# Userscript Structure
> Auto-generated from `youtube-playback-plox.user.js` · version 0.0.13-1
> **DO NOT EDIT MANUALLY** - regenerate with `node ./scripts/generate-structure.mjs`

---

## Sections index

1. [🔍 Logger System](#logger-system) - [line 144](../youtube-playback-plox.user.js#L144)
2. [🛡️ Initialization Guard (SPA Safety)](#initialization-guard-spa-safety) - [line 272](../youtube-playback-plox.user.js#L272)
3. [📦 Config](#config) - [line 415](../youtube-playback-plox.user.js#L415)
4. [📊 Global Constants](#global-constants) - [line 544](../youtube-playback-plox.user.js#L544)
5. [📊 Global Variables](#global-variables) - [line 607](../youtube-playback-plox.user.js#L607)
6. [🌐 Translations](#translations) - [line 641](../youtube-playback-plox.user.js#L641)
7. [🔧 Utils](#utils) - [line 1104](../youtube-playback-plox.user.js#L1104)
8. [🔧 Sanitize HTML](#sanitize-html) - [line 1107](../youtube-playback-plox.user.js#L1107)
9. [🔧 Is Visibly Displayed](#is-visibly-displayed) - [line 1193](../youtube-playback-plox.user.js#L1193)
10. [🔒 Focus containment](#focus-containment) - [line 1237](../youtube-playback-plox.user.js#L1237)
11. [🔧 queryFirst](#queryfirst) - [line 1274](../youtube-playback-plox.user.js#L1274)
12. [🔧 Format Time](#format-time) - [line 1292](../youtube-playback-plox.user.js#L1292)
13. [🔧 parseTimeToSeconds](#parsetimetoseconds) - [line 1336](../youtube-playback-plox.user.js#L1336)
14. [🔧 normalizeSeconds](#normalizeseconds) - [line 1384](../youtube-playback-plox.user.js#L1384)
15. [🔧 getUrlTimeParamSeconds](#geturltimeparamseconds) - [line 1410](../youtube-playback-plox.user.js#L1410)
16. [⏳ delay](#delay) - [line 1439](../youtube-playback-plox.user.js#L1439)
17. [🔧 setInnerHTML](#setinnerhtml) - [line 1579](../youtube-playback-plox.user.js#L1579)
18. [🔧 Create Element](#create-element) - [line 1654](../youtube-playback-plox.user.js#L1654)
19. [🔧 Debounce](#debounce) - [line 1791](../youtube-playback-plox.user.js#L1791)
20. [🔧 downloadBlobMobileSafe](#downloadblobmobilesafe) - [line 1826](../youtube-playback-plox.user.js#L1826)
21. [🗄️ Event Handlers store](#event-handlers-store) - [line 1896](../youtube-playback-plox.user.js#L1896)
22. [📝 Selector System](#selector-system) - [line 2012](../youtube-playback-plox.user.js#L2012)
23. [💾 Simple LRU Cache](#simple-lru-cache) - [line 2305](../youtube-playback-plox.user.js#L2305)
24. [⚙️ DOM Cache System](#dom-cache-system) - [line 2386](../youtube-playback-plox.user.js#L2386)
25. [🌐 Translation Functions](#translation-functions) - [line 2762](../youtube-playback-plox.user.js#L2762)
26. [🎨 Styles](#styles) - [line 2973](../youtube-playback-plox.user.js#L2973)
27. [🎨 Theme](#theme) - [line 5771](../youtube-playback-plox.user.js#L5771)
28. [🎨 SVG Icons](#svg-icons) - [line 5874](../youtube-playback-plox.user.js#L5874)
29. [🎨 Progress Bar Style](#progress-bar-style) - [line 6036](../youtube-playback-plox.user.js#L6036)
30. [💾 Storage + Settings](#storage-settings) - [line 6588](../youtube-playback-plox.user.js#L6588)
31. [📢 Ad Caches](#ad-caches) - [line 9569](../youtube-playback-plox.user.js#L9569)
32. [📢 Ad Detector](#ad-detector) - [line 9597](../youtube-playback-plox.user.js#L9597)
33. [🎯 VirtualScroller](#virtualscroller) - [line 9794](../youtube-playback-plox.user.js#L9794)
34. [📤 Import/Export JSON](#importexport-json) - [line 10308](../youtube-playback-plox.user.js#L10308)
35. [☁️ GitHub Backup](#github-backup) - [line 10926](../youtube-playback-plox.user.js#L10926)
36. [📤 Import/Export FreeTube options](#importexport-freetube-options) - [line 11469](../youtube-playback-plox.user.js#L11469)
37. [🔄 Normalize Video Data](#normalize-video-data) - [line 11651](../youtube-playback-plox.user.js#L11651)
38. [🔄 Convert To FreeTube](#convert-to-freetube) - [line 11753](../youtube-playback-plox.user.js#L11753)
39. [Parse FreeTube DB](#parse-freetube-db) - [line 11844](../youtube-playback-plox.user.js#L11844)
40. [🔄 Convert From FreeTube](#convert-from-freetube) - [line 11937](../youtube-playback-plox.user.js#L11937)
41. [⬆ Export To FreeTube](#export-to-freetube) - [line 11967](../youtube-playback-plox.user.js#L11967)
42. [⬇ Import From FreeTube](#import-from-freetube) - [line 12011](../youtube-playback-plox.user.js#L12011)
43. [🔄 Insert Completion Event](#insert-completion-event) - [line 12077](../youtube-playback-plox.user.js#L12077)
44. [💾 Save Video Generic](#save-video-generic) - [line 12124](../youtube-playback-plox.user.js#L12124)
45. [📺 Helpers](#helpers) - [line 12391](../youtube-playback-plox.user.js#L12391)
46. [📺 Gets saved video data](#gets-saved-video-data) - [line 12394](../youtube-playback-plox.user.js#L12394)
47. [📺 Get Player Video ID](#get-player-video-id) - [line 12451](../youtube-playback-plox.user.js#L12451)
48. [📺 Get YouTube Page Type](#get-youtube-page-type) - [line 12541](../youtube-playback-plox.user.js#L12541)
49. [YouTube Resource URL Parser](#youtube-resource-url-parser) - [line 12746](../youtube-playback-plox.user.js#L12746)
50. [📺 Get YouTube Video ID from URL](#get-youtube-video-id-from-url) - [line 12963](../youtube-playback-plox.user.js#L12963)
51. [📺 Get YouTube Video Context from URL](#get-youtube-video-context-from-url) - [line 12985](../youtube-playback-plox.user.js#L12985)
52. [📺 Get YouTube Playlist ID from URL](#get-youtube-playlist-id-from-url) - [line 13013](../youtube-playback-plox.user.js#L13013)
53. [📺 get Playlist Name](#get-playlist-name) - [line 13058](../youtube-playback-plox.user.js#L13058)
54. [🕒 Time Display](#time-display) - [line 13358](../youtube-playback-plox.user.js#L13358)
55. [🖼️ Display Button Helpers](#display-button-helpers) - [line 13404](../youtube-playback-plox.user.js#L13404)
56. [🍞 Toasts](#toasts) - [line 14365](../youtube-playback-plox.user.js#L14365)
57. [⚙️ Settings UI Rendering Helpers](#settings-ui-rendering-helpers) - [line 14682](../youtube-playback-plox.user.js#L14682)
58. [🗂️ Settings Schema - Data-Driven UI](#settings-schema---data-driven-ui) - [line 14729](../youtube-playback-plox.user.js#L14729)
59. [⚙️ Settings UI](#settings-ui) - [line 15047](../youtube-playback-plox.user.js#L15047)
60. [📢 Notify Seek or Progress](#notify-seek-or-progress) - [line 15558](../youtube-playback-plox.user.js#L15558)
61. [🎵 Video Selection](#video-selection) - [line 15616](../youtube-playback-plox.user.js#L15616)
62. [📺 Video Observer & Processing Manager](#video-observer-processing-manager) - [line 16608](../youtube-playback-plox.user.js#L16608)
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16967](../youtube-playback-plox.user.js#L16967)
64. [Processing Functions](#processing-functions) - [line 17853](../youtube-playback-plox.user.js#L17853)
65. [PlaybackController](#playbackcontroller) - [line 19343](../youtube-playback-plox.user.js#L19343)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 20041](../youtube-playback-plox.user.js#L20041)
67. [📂 Sort UI](#sort-ui) - [line 20590](../youtube-playback-plox.user.js#L20590)
68. [📂 Filters UI](#filters-ui) - [line 20792](../youtube-playback-plox.user.js#L20792)
69. [📂 Video List UI](#video-list-ui) - [line 21080](../youtube-playback-plox.user.js#L21080)
70. [📁 Update Video List](#update-video-list) - [line 21211](../youtube-playback-plox.user.js#L21211)
71. [🔘 Floating Button](#floating-button) - [line 22147](../youtube-playback-plox.user.js#L22147)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22176](../youtube-playback-plox.user.js#L22176)
73. [📂 Video Entry](#video-entry) - [line 22437](../youtube-playback-plox.user.js#L22437)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24470](../youtube-playback-plox.user.js#L24470)
75. [⚙️ Menu Commands](#menu-commands) - [line 24822](../youtube-playback-plox.user.js#L24822)
76. [🔄 Data Migration](#data-migration) - [line 24880](../youtube-playback-plox.user.js#L24880)
77. [🚀 Init](#init) - [line 25383](../youtube-playback-plox.user.js#L25383)

---

## [🔍 Logger System](../youtube-playback-plox.user.js#L144)
> [Line 144](../youtube-playback-plox.user.js#L144)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resolveArgs`](../youtube-playback-plox.user.js#L156) | [156](../youtube-playback-plox.user.js#L156) |
| `fn` | [`build`](../youtube-playback-plox.user.js#L158) | [158](../youtube-playback-plox.user.js#L158) |
| `fn` | [`consumeErrorLogBudget`](../youtube-playback-plox.user.js#L214) | [214](../youtube-playback-plox.user.js#L214) |
| `fn` | [`occurrences`](../youtube-playback-plox.user.js#L220) | [220](../youtube-playback-plox.user.js#L220) |
| `fn` | [`isOwnErrorEvent`](../youtube-playback-plox.user.js#L232) | [232](../youtube-playback-plox.user.js#L232) |
| `fn` | [`message`](../youtube-playback-plox.user.js#L240) | [240](../youtube-playback-plox.user.js#L240) |

## [🛡️ Initialization Guard (SPA Safety)](../youtube-playback-plox.user.js#L272)
> [Line 272](../youtube-playback-plox.user.js#L272)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isInstanceActive`](../youtube-playback-plox.user.js#L325) | [325](../youtube-playback-plox.user.js#L325) |
| `fn` | [`destroyToasts`](../youtube-playback-plox.user.js#L334) | [334](../youtube-playback-plox.user.js#L334) |
| `fn` | [`assertActiveInstance`](../youtube-playback-plox.user.js#L407) | [407](../youtube-playback-plox.user.js#L407) |

## [📦 Config](../youtube-playback-plox.user.js#L415)
> [Line 415](../youtube-playback-plox.user.js#L415)

_No relevant functions or constants detected._

## [📊 Global Constants](../youtube-playback-plox.user.js#L544)
> [Line 544](../youtube-playback-plox.user.js#L544)

| Type | Name | Line |
|---|---|---|
| `module` | [`TYPE_CONFIG`](../youtube-playback-plox.user.js#L562) | [562](../youtube-playback-plox.user.js#L562) |

## [📊 Global Variables](../youtube-playback-plox.user.js#L607)
> [Line 607](../youtube-playback-plox.user.js#L607)

_No relevant functions or constants detected._

## [🌐 Translations](../youtube-playback-plox.user.js#L641)
> [Line 641](../youtube-playback-plox.user.js#L641)

| Type | Name | Line |
|---|---|---|
| `fn` | [`loadTranslations`](../youtube-playback-plox.user.js#L971) | [971](../youtube-playback-plox.user.js#L971) |
| `fn` | [`fetchUrl`](../youtube-playback-plox.user.js#L1010) | [1010](../youtube-playback-plox.user.js#L1010) |

## [🔧 Utils](../youtube-playback-plox.user.js#L1104)
> [Line 1104](../youtube-playback-plox.user.js#L1104)

_No relevant functions or constants detected._

## [🔧 Sanitize HTML](../youtube-playback-plox.user.js#L1107)
> [Line 1107](../youtube-playback-plox.user.js#L1107)

| Type | Name | Line |
|---|---|---|
| `fn` | [`sanitizeHTML`](../youtube-playback-plox.user.js#L1117) | [1117](../youtube-playback-plox.user.js#L1117) |
| `module` | [`sanitizeHTML`](../youtube-playback-plox.user.js#L1117) | [1117](../youtube-playback-plox.user.js#L1117) |
| `fn` | [`getSafeUrl`](../youtube-playback-plox.user.js#L1141) | [1141](../youtube-playback-plox.user.js#L1141) |
| `fn` | [`getPlayerApi`](../youtube-playback-plox.user.js#L1166) | [1166](../youtube-playback-plox.user.js#L1166) |
| `fn` | [`scrubSensitiveData`](../youtube-playback-plox.user.js#L1181) | [1181](../youtube-playback-plox.user.js#L1181) |

## [🔧 Is Visibly Displayed](../youtube-playback-plox.user.js#L1193)
> [Line 1193](../youtube-playback-plox.user.js#L1193)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isVisiblyDisplayed`](../youtube-playback-plox.user.js#L1215) | [1215](../youtube-playback-plox.user.js#L1215) |

## [🔒 Focus containment](../youtube-playback-plox.user.js#L1237)
> [Line 1237](../youtube-playback-plox.user.js#L1237)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getFocusableElements`](../youtube-playback-plox.user.js#L1246) | [1246](../youtube-playback-plox.user.js#L1246) |
| `fn` | [`trapTabFocus`](../youtube-playback-plox.user.js#L1259) | [1259](../youtube-playback-plox.user.js#L1259) |

## [🔧 queryFirst](../youtube-playback-plox.user.js#L1274)
> [Line 1274](../youtube-playback-plox.user.js#L1274)

| Type | Name | Line |
|---|---|---|
| `fn` | [`queryFirst`](../youtube-playback-plox.user.js#L1283) | [1283](../youtube-playback-plox.user.js#L1283) |

## [🔧 Format Time](../youtube-playback-plox.user.js#L1292)
> [Line 1292](../youtube-playback-plox.user.js#L1292)

| Type | Name | Line |
|---|---|---|
| `fn` | [`formatTime`](../youtube-playback-plox.user.js#L1314) | [1314](../youtube-playback-plox.user.js#L1314) |

## [🔧 parseTimeToSeconds](../youtube-playback-plox.user.js#L1336)
> [Line 1336](../youtube-playback-plox.user.js#L1336)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseTimeToSeconds`](../youtube-playback-plox.user.js#L1359) | [1359](../youtube-playback-plox.user.js#L1359) |

## [🔧 normalizeSeconds](../youtube-playback-plox.user.js#L1384)
> [Line 1384](../youtube-playback-plox.user.js#L1384)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeSeconds`](../youtube-playback-plox.user.js#L1403) | [1403](../youtube-playback-plox.user.js#L1403) |

## [🔧 getUrlTimeParamSeconds](../youtube-playback-plox.user.js#L1410)
> [Line 1410](../youtube-playback-plox.user.js#L1410)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getUrlTimeParamSeconds`](../youtube-playback-plox.user.js#L1418) | [1418](../youtube-playback-plox.user.js#L1418) |

## [⏳ delay](../youtube-playback-plox.user.js#L1439)
> [Line 1439](../youtube-playback-plox.user.js#L1439)

| Type | Name | Line |
|---|---|---|
| `fn` | [`delay`](../youtube-playback-plox.user.js#L1445) | [1445](../youtube-playback-plox.user.js#L1445) |
| `fn` | [`withStorageTimeout`](../youtube-playback-plox.user.js#L1459) | [1459](../youtube-playback-plox.user.js#L1459) |
| `fn` | [`runGMMutation`](../youtube-playback-plox.user.js#L1486) | [1486](../youtube-playback-plox.user.js#L1486) |
| `fn` | [`gmGetValue`](../youtube-playback-plox.user.js#L1529) | [1529](../youtube-playback-plox.user.js#L1529) |
| `fn` | [`gmSetValue`](../youtube-playback-plox.user.js#L1547) | [1547](../youtube-playback-plox.user.js#L1547) |
| `fn` | [`gmDeleteValue`](../youtube-playback-plox.user.js#L1559) | [1559](../youtube-playback-plox.user.js#L1559) |
| `fn` | [`gmListValues`](../youtube-playback-plox.user.js#L1570) | [1570](../youtube-playback-plox.user.js#L1570) |

## [🔧 setInnerHTML](../youtube-playback-plox.user.js#L1579)
> [Line 1579](../youtube-playback-plox.user.js#L1579)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTrustedTypesPolicy`](../youtube-playback-plox.user.js#L1589) | [1589](../youtube-playback-plox.user.js#L1589) |
| `fn` | [`setInnerHTML`](../youtube-playback-plox.user.js#L1614) | [1614](../youtube-playback-plox.user.js#L1614) |

## [🔧 Create Element](../youtube-playback-plox.user.js#L1654)
> [Line 1654](../youtube-playback-plox.user.js#L1654)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createElement`](../youtube-playback-plox.user.js#L1672) | [1672](../youtube-playback-plox.user.js#L1672) |
| `fn` | [`append`](../youtube-playback-plox.user.js#L1734) | [1734](../youtube-playback-plox.user.js#L1734) |
| `fn` | [`applyNumericClamping`](../youtube-playback-plox.user.js#L1761) | [1761](../youtube-playback-plox.user.js#L1761) |
| `fn` | [`clamp`](../youtube-playback-plox.user.js#L1764) | [1764](../youtube-playback-plox.user.js#L1764) |

## [🔧 Debounce](../youtube-playback-plox.user.js#L1791)
> [Line 1791](../youtube-playback-plox.user.js#L1791)

| Type | Name | Line |
|---|---|---|
| `fn` | [`debounce`](../youtube-playback-plox.user.js#L1800) | [1800](../youtube-playback-plox.user.js#L1800) |
| `fn` | [`debounced`](../youtube-playback-plox.user.js#L1803) | [1803](../youtube-playback-plox.user.js#L1803) |

## [🔧 downloadBlobMobileSafe](../youtube-playback-plox.user.js#L1826)
> [Line 1826](../youtube-playback-plox.user.js#L1826)

| Type | Name | Line |
|---|---|---|
| `fn` | [`downloadBlobMobileSafe`](../youtube-playback-plox.user.js#L1834) | [1834](../youtube-playback-plox.user.js#L1834) |

## [🗄️ Event Handlers store](../youtube-playback-plox.user.js#L1896)
> [Line 1896](../youtube-playback-plox.user.js#L1896)

| Type | Name | Line |
|---|---|---|
| `class` | [`DisposableStore`](../youtube-playback-plox.user.js#L1902) | [1902](../youtube-playback-plox.user.js#L1902) |
| `fn` | [`addDisposableListener`](../youtube-playback-plox.user.js#L1988) | [1988](../youtube-playback-plox.user.js#L1988) |
| `fn` | [`removeListener`](../youtube-playback-plox.user.js#L1996) | [1996](../youtube-playback-plox.user.js#L1996) |
| `fn` | [`selfRetiringDispose`](../youtube-playback-plox.user.js#L1999) | [1999](../youtube-playback-plox.user.js#L1999) |

## [📝 Selector System](../youtube-playback-plox.user.js#L2012)
> [Line 2012](../youtube-playback-plox.user.js#L2012)

| Type | Name | Line |
|---|---|---|
| `module` | [`PREFIX`](../youtube-playback-plox.user.js#L2103) | [2103](../youtube-playback-plox.user.js#L2103) |
| `fn` | [`createSelectorSystem`](../youtube-playback-plox.user.js#L2128) | [2128](../youtube-playback-plox.user.js#L2128) |

## [💾 Simple LRU Cache](../youtube-playback-plox.user.js#L2305)
> [Line 2305](../youtube-playback-plox.user.js#L2305)

| Type | Name | Line |
|---|---|---|
| `class` | [`SimpleLRUCache`](../youtube-playback-plox.user.js#L2310) | [2310](../youtube-playback-plox.user.js#L2310) |

## [⚙️ DOM Cache System](../youtube-playback-plox.user.js#L2386)
> [Line 2386](../youtube-playback-plox.user.js#L2386)

| Type | Name | Line |
|---|---|---|
| `fn` | [`DOMHelpers`](../youtube-playback-plox.user.js#L2403) | [2403](../youtube-playback-plox.user.js#L2403) |
| `module` | [`DOMHelpers`](../youtube-playback-plox.user.js#L2403) | [2403](../youtube-playback-plox.user.js#L2403) |
| `fn` | [`get`](../youtube-playback-plox.user.js#L2435) | [2435](../youtube-playback-plox.user.js#L2435) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L2473) | [2473](../youtube-playback-plox.user.js#L2473) |

## [🌐 Translation Functions](../youtube-playback-plox.user.js#L2762)
> [Line 2762](../youtube-playback-plox.user.js#L2762)

| Type | Name | Line |
|---|---|---|
| `fn` | [`hasLanguage`](../youtube-playback-plox.user.js#L2776) | [2776](../youtube-playback-plox.user.js#L2776) |
| `fn` | [`resolveStartupLanguage`](../youtube-playback-plox.user.js#L2805) | [2805](../youtube-playback-plox.user.js#L2805) |
| `fn` | [`t`](../youtube-playback-plox.user.js#L2823) | [2823](../youtube-playback-plox.user.js#L2823) |
| `fn` | [`normParams`](../youtube-playback-plox.user.js#L2833) | [2833](../youtube-playback-plox.user.js#L2833) |
| `fn` | [`replaceParams`](../youtube-playback-plox.user.js#L2850) | [2850](../youtube-playback-plox.user.js#L2850) |
| `fn` | [`setLanguage`](../youtube-playback-plox.user.js#L2866) | [2866](../youtube-playback-plox.user.js#L2866) |
| `fn` | [`detectBrowserLanguage`](../youtube-playback-plox.user.js#L2928) | [2928](../youtube-playback-plox.user.js#L2928) |
| `fn` | [`candidates`](../youtube-playback-plox.user.js#L2930) | [2930](../youtube-playback-plox.user.js#L2930) |
| `fn` | [`normalized`](../youtube-playback-plox.user.js#L2949) | [2949](../youtube-playback-plox.user.js#L2949) |

## [🎨 Styles](../youtube-playback-plox.user.js#L2973)
> [Line 2973](../youtube-playback-plox.user.js#L2973)

_No relevant functions or constants detected._

## [🎨 Theme](../youtube-playback-plox.user.js#L5771)
> [Line 5771](../youtube-playback-plox.user.js#L5771)

| Type | Name | Line |
|---|---|---|
| `fn` | [`computeYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5786) | [5786](../youtube-playback-plox.user.js#L5786) |
| `fn` | [`isYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5804) | [5804](../youtube-playback-plox.user.js#L5804) |
| `fn` | [`applyTheme`](../youtube-playback-plox.user.js#L5818) | [5818](../youtube-playback-plox.user.js#L5818) |
| `fn` | [`observeThemeChanges`](../youtube-playback-plox.user.js#L5834) | [5834](../youtube-playback-plox.user.js#L5834) |
| `fn` | [`cleanupThemeObserver`](../youtube-playback-plox.user.js#L5857) | [5857](../youtube-playback-plox.user.js#L5857) |
| `fn` | [`cleanupGlobalListeners`](../youtube-playback-plox.user.js#L5868) | [5868](../youtube-playback-plox.user.js#L5868) |

## [🎨 SVG Icons](../youtube-playback-plox.user.js#L5874)
> [Line 5874](../youtube-playback-plox.user.js#L5874)

_No relevant functions or constants detected._

## [🎨 Progress Bar Style](../youtube-playback-plox.user.js#L6036)
> [Line 6036](../youtube-playback-plox.user.js#L6036)

| Type | Name | Line |
|---|---|---|
| `fn` | [`clearAllProgressGradientState`](../youtube-playback-plox.user.js#L6048) | [6048](../youtube-playback-plox.user.js#L6048) |
| `fn` | [`syncProgressGradientStateForContainer`](../youtube-playback-plox.user.js#L6064) | [6064](../youtube-playback-plox.user.js#L6064) |
| `fn` | [`resolvePlayerRootForGradient`](../youtube-playback-plox.user.js#L6087) | [6087](../youtube-playback-plox.user.js#L6087) |
| `fn` | [`clearProgressColorFromPlayerRoot`](../youtube-playback-plox.user.js#L6098) | [6098](../youtube-playback-plox.user.js#L6098) |
| `fn` | [`applyProgressColorToPlayerRoot`](../youtube-playback-plox.user.js#L6118) | [6118](../youtube-playback-plox.user.js#L6118) |
| `fn` | [`applyProgressColorToShortsSurfaces`](../youtube-playback-plox.user.js#L6142) | [6142](../youtube-playback-plox.user.js#L6142) |
| `fn` | [`repaintWatchProgressBarFromActivePlayer`](../youtube-playback-plox.user.js#L6162) | [6162](../youtube-playback-plox.user.js#L6162) |
| `fn` | [`scheduleProgressBarGradientRepaint`](../youtube-playback-plox.user.js#L6184) | [6184](../youtube-playback-plox.user.js#L6184) |
| `fn` | [`isCurrentSession`](../youtube-playback-plox.user.js#L6186) | [6186](../youtube-playback-plox.user.js#L6186) |
| `fn` | [`paint`](../youtube-playback-plox.user.js#L6193) | [6193](../youtube-playback-plox.user.js#L6193) |
| `fn` | [`isLivePlaybackForGradient`](../youtube-playback-plox.user.js#L6226) | [6226](../youtube-playback-plox.user.js#L6226) |
| `fn` | [`updateProgressBarGradient`](../youtube-playback-plox.user.js#L6263) | [6263](../youtube-playback-plox.user.js#L6263) |
| `fn` | [`refreshProgressBarGradientForSession`](../youtube-playback-plox.user.js#L6350) | [6350](../youtube-playback-plox.user.js#L6350) |
| `fn` | [`resetProgressBarGradient`](../youtube-playback-plox.user.js#L6375) | [6375](../youtube-playback-plox.user.js#L6375) |
| `fn` | [`injectProgressBarCSS`](../youtube-playback-plox.user.js#L6407) | [6407](../youtube-playback-plox.user.js#L6407) |
| `fn` | [`getProgressColor`](../youtube-playback-plox.user.js#L6537) | [6537](../youtube-playback-plox.user.js#L6537) |
| `fn` | [`ratio`](../youtube-playback-plox.user.js#L6565) | [6565](../youtube-playback-plox.user.js#L6565) |
| `fn` | [`getProgressColorForText`](../youtube-playback-plox.user.js#L6574) | [6574](../youtube-playback-plox.user.js#L6574) |

## [💾 Storage + Settings](../youtube-playback-plox.user.js#L6588)
> [Line 6588](../youtube-playback-plox.user.js#L6588)

| Type | Name | Line |
|---|---|---|
| `fn` | [`boundedSetAdd`](../youtube-playback-plox.user.js#L6629) | [6629](../youtube-playback-plox.user.js#L6629) |
| `fn` | [`markLocalDeletion`](../youtube-playback-plox.user.js#L6642) | [6642](../youtube-playback-plox.user.js#L6642) |
| `fn` | [`rememberGMFallbackKey`](../youtube-playback-plox.user.js#L6653) | [6653](../youtube-playback-plox.user.js#L6653) |
| `fn` | [`rememberGMTombstone`](../youtube-playback-plox.user.js#L6664) | [6664](../youtube-playback-plox.user.js#L6664) |
| `fn` | [`bumpStorageKeyRevision`](../youtube-playback-plox.user.js#L6679) | [6679](../youtube-playback-plox.user.js#L6679) |
| `fn` | [`getStorageRevisionSnapshot`](../youtube-playback-plox.user.js#L6692) | [6692](../youtube-playback-plox.user.js#L6692) |
| `fn` | [`storageRevisionChanged`](../youtube-playback-plox.user.js#L6705) | [6705](../youtube-playback-plox.user.js#L6705) |
| `fn` | [`storageRevisionRetryNeeded`](../youtube-playback-plox.user.js#L6720) | [6720](../youtube-playback-plox.user.js#L6720) |
| `fn` | [`invalidateSessionSavedData`](../youtube-playback-plox.user.js#L6799) | [6799](../youtube-playback-plox.user.js#L6799) |
| `fn` | [`broadcastStorageChange`](../youtube-playback-plox.user.js#L6819) | [6819](../youtube-playback-plox.user.js#L6819) |
| `fn` | [`StorageAsync`](../youtube-playback-plox.user.js#L6842) | [6842](../youtube-playback-plox.user.js#L6842) |
| `module` | [`StorageAsync`](../youtube-playback-plox.user.js#L6842) | [6842](../youtube-playback-plox.user.js#L6842) |
| `fn` | [`enqueueDurableOperation`](../youtube-playback-plox.user.js#L6872) | [6872](../youtube-playback-plox.user.js#L6872) |
| `fn` | [`hasDurableGMStorage`](../youtube-playback-plox.user.js#L6885) | [6885](../youtube-playback-plox.user.js#L6885) |
| `fn` | [`hasAnyGMStorageApi`](../youtube-playback-plox.user.js#L6895) | [6895](../youtube-playback-plox.user.js#L6895) |
| `fn` | [`waitForDurableMutations`](../youtube-playback-plox.user.js#L6908) | [6908](../youtube-playback-plox.user.js#L6908) |
| `fn` | [`canUseIDB`](../youtube-playback-plox.user.js#L6913) | [6913](../youtube-playback-plox.user.js#L6913) |
| `fn` | [`isStorageRecordError`](../youtube-playback-plox.user.js#L6920) | [6920](../youtube-playback-plox.user.js#L6920) |
| `fn` | [`isStorageProviderError`](../youtube-playback-plox.user.js#L6930) | [6930](../youtube-playback-plox.user.js#L6930) |
| `fn` | [`scheduleQuarantineNotice`](../youtube-playback-plox.user.js#L6940) | [6940](../youtube-playback-plox.user.js#L6940) |
| `fn` | [`registerQuarantinedRecord`](../youtube-playback-plox.user.js#L6978) | [6978](../youtube-playback-plox.user.js#L6978) |
| `fn` | [`quarantineRecordError`](../youtube-playback-plox.user.js#L7000) | [7000](../youtube-playback-plox.user.js#L7000) |
| `fn` | [`getQuarantinedRecords`](../youtube-playback-plox.user.js#L7009) | [7009](../youtube-playback-plox.user.js#L7009) |
| `fn` | [`persistRepairedRows`](../youtube-playback-plox.user.js#L7020) | [7020](../youtube-playback-plox.user.js#L7020) |
| `fn` | [`buildStorageDamageReport`](../youtube-playback-plox.user.js#L7046) | [7046](../youtube-playback-plox.user.js#L7046) |
| `fn` | [`markIDBUnavailable`](../youtube-playback-plox.user.js#L7072) | [7072](../youtube-playback-plox.user.js#L7072) |
| `fn` | [`markIDBAvailable`](../youtube-playback-plox.user.js#L7077) | [7077](../youtube-playback-plox.user.js#L7077) |
| `fn` | [`pickNewerDurableRecord`](../youtube-playback-plox.user.js#L7088) | [7088](../youtube-playback-plox.user.js#L7088) |
| `fn` | [`getGMFallback`](../youtube-playback-plox.user.js#L7102) | [7102](../youtube-playback-plox.user.js#L7102) |
| `fn` | [`parseStoredRecord`](../youtube-playback-plox.user.js#L7131) | [7131](../youtube-playback-plox.user.js#L7131) |
| `fn` | [`setGMFallback`](../youtube-playback-plox.user.js#L7158) | [7158](../youtube-playback-plox.user.js#L7158) |
| `fn` | [`setGMFallbackNewestWins`](../youtube-playback-plox.user.js#L7172) | [7172](../youtube-playback-plox.user.js#L7172) |
| `fn` | [`deleteGMFallback`](../youtube-playback-plox.user.js#L7195) | [7195](../youtube-playback-plox.user.js#L7195) |
| `fn` | [`reconcileGMFallbackAfterIDB`](../youtube-playback-plox.user.js#L7232) | [7232](../youtube-playback-plox.user.js#L7232) |
| `fn` | [`reconcileGMFallbacksAfterIDB`](../youtube-playback-plox.user.js#L7323) | [7323](../youtube-playback-plox.user.js#L7323) |
| `fn` | [`initialize`](../youtube-playback-plox.user.js#L7407) | [7407](../youtube-playback-plox.user.js#L7407) |
| `fn` | [`get`](../youtube-playback-plox.user.js#L7472) | [7472](../youtube-playback-plox.user.js#L7472) |
| `fn` | [`set`](../youtube-playback-plox.user.js#L7674) | [7674](../youtube-playback-plox.user.js#L7674) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7678) | [7678](../youtube-playback-plox.user.js#L7678) |
| `fn` | [`setMany`](../youtube-playback-plox.user.js#L7769) | [7769](../youtube-playback-plox.user.js#L7769) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7780) | [7780](../youtube-playback-plox.user.js#L7780) |
| `fn` | [`deleteGMFallbackIfUnchanged`](../youtube-playback-plox.user.js#L7941) | [7941](../youtube-playback-plox.user.js#L7941) |
| `fn` | [`del`](../youtube-playback-plox.user.js#L7964) | [7964](../youtube-playback-plox.user.js#L7964) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7967) | [7967](../youtube-playback-plox.user.js#L7967) |
| `fn` | [`repairQuarantinedRecords`](../youtube-playback-plox.user.js#L8106) | [8106](../youtube-playback-plox.user.js#L8106) |
| `fn` | [`purgeQuarantinedRecords`](../youtube-playback-plox.user.js#L8157) | [8157](../youtube-playback-plox.user.js#L8157) |
| `fn` | [`keys`](../youtube-playback-plox.user.js#L8223) | [8223](../youtube-playback-plox.user.js#L8223) |
| `fn` | [`rawKeys`](../youtube-playback-plox.user.js#L8287) | [8287](../youtube-playback-plox.user.js#L8287) |
| `fn` | [`getCompleteVideoSnapshot`](../youtube-playback-plox.user.js#L8353) | [8353](../youtube-playback-plox.user.js#L8353) |
| `fn` | [`getBackendInfo`](../youtube-playback-plox.user.js#L8530) | [8530](../youtube-playback-plox.user.js#L8530) |
| `fn` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8559) | [8559](../youtube-playback-plox.user.js#L8559) |
| `module` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8559) | [8559](../youtube-playback-plox.user.js#L8559) |
| `fn` | [`openDatabase`](../youtube-playback-plox.user.js#L8567) | [8567](../youtube-playback-plox.user.js#L8567) |
| `fn` | [`failOpen`](../youtube-playback-plox.user.js#L8573) | [8573](../youtube-playback-plox.user.js#L8573) |
| `fn` | [`runInStore`](../youtube-playback-plox.user.js#L8634) | [8634](../youtube-playback-plox.user.js#L8634) |
| `fn` | [`enqueue`](../youtube-playback-plox.user.js#L8659) | [8659](../youtube-playback-plox.user.js#L8659) |
| `fn` | [`describeStoredValueType`](../youtube-playback-plox.user.js#L8675) | [8675](../youtube-playback-plox.user.js#L8675) |
| `fn` | [`isEmptyStoredValue`](../youtube-playback-plox.user.js#L8689) | [8689](../youtube-playback-plox.user.js#L8689) |
| `fn` | [`sanitizeToJsonSafe`](../youtube-playback-plox.user.js#L8710) | [8710](../youtube-playback-plox.user.js#L8710) |
| `fn` | [`attemptStoredValueRepair`](../youtube-playback-plox.user.js#L8757) | [8757](../youtube-playback-plox.user.js#L8757) |
| `fn` | [`sanitizeEntries`](../youtube-playback-plox.user.js#L8826) | [8826](../youtube-playback-plox.user.js#L8826) |
| `fn` | [`pushEntry`](../youtube-playback-plox.user.js#L8839) | [8839](../youtube-playback-plox.user.js#L8839) |
| `fn` | [`getAllEntries`](../youtube-playback-plox.user.js#L8944) | [8944](../youtube-playback-plox.user.js#L8944) |
| `fn` | [`repairEntries`](../youtube-playback-plox.user.js#L8956) | [8956](../youtube-playback-plox.user.js#L8956) |
| `fn` | [`putEntry`](../youtube-playback-plox.user.js#L8990) | [8990](../youtube-playback-plox.user.js#L8990) |
| `fn` | [`deleteEntry`](../youtube-playback-plox.user.js#L8994) | [8994](../youtube-playback-plox.user.js#L8994) |
| `fn` | [`bulkDelete`](../youtube-playback-plox.user.js#L9003) | [9003](../youtube-playback-plox.user.js#L9003) |
| `fn` | [`bulkPut`](../youtube-playback-plox.user.js#L9022) | [9022](../youtube-playback-plox.user.js#L9022) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L9049) | [9049](../youtube-playback-plox.user.js#L9049) |
| `fn` | [`diagnose`](../youtube-playback-plox.user.js#L9072) | [9072](../youtube-playback-plox.user.js#L9072) |
| `fn` | [`isNonVideoStorageKey`](../youtube-playback-plox.user.js#L9128) | [9128](../youtube-playback-plox.user.js#L9128) |
| `fn` | [`prefixKey`](../youtube-playback-plox.user.js#L9137) | [9137](../youtube-playback-plox.user.js#L9137) |
| `fn` | [`stripPrefix`](../youtube-playback-plox.user.js#L9138) | [9138](../youtube-playback-plox.user.js#L9138) |
| `fn` | [`hasPrefix`](../youtube-playback-plox.user.js#L9139) | [9139](../youtube-playback-plox.user.js#L9139) |
| `fn` | [`parseStoredObject`](../youtube-playback-plox.user.js#L9393) | [9393](../youtube-playback-plox.user.js#L9393) |
| `fn` | [`getSettings`](../youtube-playback-plox.user.js#L9403) | [9403](../youtube-playback-plox.user.js#L9403) |
| `fn` | [`getSettingsWithMeta`](../youtube-playback-plox.user.js#L9413) | [9413](../youtube-playback-plox.user.js#L9413) |
| `fn` | [`setSettings`](../youtube-playback-plox.user.js#L9431) | [9431](../youtube-playback-plox.user.js#L9431) |
| `fn` | [`normalizeSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9447) | [9447](../youtube-playback-plox.user.js#L9447) |
| `fn` | [`getSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9510) | [9510](../youtube-playback-plox.user.js#L9510) |
| `fn` | [`setSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9528) | [9528](../youtube-playback-plox.user.js#L9528) |
| `fn` | [`getFilters`](../youtube-playback-plox.user.js#L9536) | [9536](../youtube-playback-plox.user.js#L9536) |
| `fn` | [`setFilters`](../youtube-playback-plox.user.js#L9553) | [9553](../youtube-playback-plox.user.js#L9553) |

## [📢 Ad Caches](../youtube-playback-plox.user.js#L9569)
> [Line 9569](../youtube-playback-plox.user.js#L9569)

_No relevant functions or constants detected._

## [📢 Ad Detector](../youtube-playback-plox.user.js#L9597)
> [Line 9597](../youtube-playback-plox.user.js#L9597)

| Type | Name | Line |
|---|---|---|
| `module` | [`AdDetector`](../youtube-playback-plox.user.js#L9599) | [9599](../youtube-playback-plox.user.js#L9599) |
| `fn` | [`check`](../youtube-playback-plox.user.js#L9650) | [9650](../youtube-playback-plox.user.js#L9650) |

## [🎯 VirtualScroller](../youtube-playback-plox.user.js#L9794)
> [Line 9794](../youtube-playback-plox.user.js#L9794)

| Type | Name | Line |
|---|---|---|
| `fn` | [`yieldToMainThread`](../youtube-playback-plox.user.js#L9803) | [9803](../youtube-playback-plox.user.js#L9803) |
| `class` | [`VirtualScroller`](../youtube-playback-plox.user.js#L9820) | [9820](../youtube-playback-plox.user.js#L9820) |

## [📤 Import/Export JSON](../youtube-playback-plox.user.js#L10308)
> [Line 10308](../youtube-playback-plox.user.js#L10308)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSyncData`](../youtube-playback-plox.user.js#L10317) | [10317](../youtube-playback-plox.user.js#L10317) |
| `fn` | [`exportDataToFile`](../youtube-playback-plox.user.js#L10348) | [10348](../youtube-playback-plox.user.js#L10348) |
| `fn` | [`exportStorageDamageReport`](../youtube-playback-plox.user.js#L10401) | [10401](../youtube-playback-plox.user.js#L10401) |
| `fn` | [`runStorageRepairFlow`](../youtube-playback-plox.user.js#L10440) | [10440](../youtube-playback-plox.user.js#L10440) |
| `fn` | [`renderStorageDamageNotice`](../youtube-playback-plox.user.js#L10507) | [10507](../youtube-playback-plox.user.js#L10507) |
| `fn` | [`copyExportDataToClipboard`](../youtube-playback-plox.user.js#L10568) | [10568](../youtube-playback-plox.user.js#L10568) |
| `fn` | [`mergeImportedVideoData`](../youtube-playback-plox.user.js#L10623) | [10623](../youtube-playback-plox.user.js#L10623) |
| `fn` | [`detectImportFormat`](../youtube-playback-plox.user.js#L10684) | [10684](../youtube-playback-plox.user.js#L10684) |
| `fn` | [`hasImportableRecords`](../youtube-playback-plox.user.js#L10698) | [10698](../youtube-playback-plox.user.js#L10698) |
| `fn` | [`looksLikeFreeTubeExport`](../youtube-playback-plox.user.js#L10715) | [10715](../youtube-playback-plox.user.js#L10715) |
| `fn` | [`parseImportPayload`](../youtube-playback-plox.user.js#L10728) | [10728](../youtube-playback-plox.user.js#L10728) |
| `fn` | [`createImportCommitGuard`](../youtube-playback-plox.user.js#L10767) | [10767](../youtube-playback-plox.user.js#L10767) |
| `fn` | [`commitImportedEntries`](../youtube-playback-plox.user.js#L10785) | [10785](../youtube-playback-plox.user.js#L10785) |
| `fn` | [`importDataFromFile`](../youtube-playback-plox.user.js#L10832) | [10832](../youtube-playback-plox.user.js#L10832) |

## [☁️ GitHub Backup](../youtube-playback-plox.user.js#L10926)
> [Line 10926](../youtube-playback-plox.user.js#L10926)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getGitHubErrorMsg`](../youtube-playback-plox.user.js#L10929) | [10929](../youtube-playback-plox.user.js#L10929) |
| `fn` | [`backupToGitHubGist`](../youtube-playback-plox.user.js#L10941) | [10941](../youtube-playback-plox.user.js#L10941) |
| `fn` | [`gistId`](../youtube-playback-plox.user.js#L10971) | [10971](../youtube-playback-plox.user.js#L10971) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L10972) | [10972](../youtube-playback-plox.user.js#L10972) |
| `fn` | [`sendGistRequest`](../youtube-playback-plox.user.js#L10994) | [10994](../youtube-playback-plox.user.js#L10994) |
| `fn` | [`backupToGithubRepository`](../youtube-playback-plox.user.js#L11090) | [11090](../youtube-playback-plox.user.js#L11090) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L11100) | [11100](../youtube-playback-plox.user.js#L11100) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11114) | [11114](../youtube-playback-plox.user.js#L11114) |
| `fn` | [`performRemoteBackup`](../youtube-playback-plox.user.js#L11300) | [11300](../youtube-playback-plox.user.js#L11300) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11321) | [11321](../youtube-playback-plox.user.js#L11321) |
| `fn` | [`checkGitHubBackup`](../youtube-playback-plox.user.js#L11400) | [11400](../youtube-playback-plox.user.js#L11400) |
| `fn` | [`intervalMs`](../youtube-playback-plox.user.js#L11436) | [11436](../youtube-playback-plox.user.js#L11436) |

## [📤 Import/Export FreeTube options](../youtube-playback-plox.user.js#L11469)
> [Line 11469](../youtube-playback-plox.user.js#L11469)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTube`](../youtube-playback-plox.user.js#L11470) | [11470](../youtube-playback-plox.user.js#L11470) |
| `fn` | [`importFromFreeTube`](../youtube-playback-plox.user.js#L11509) | [11509](../youtube-playback-plox.user.js#L11509) |

## [🔄 Normalize Video Data](../youtube-playback-plox.user.js#L11651)
> [Line 11651](../youtube-playback-plox.user.js#L11651)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeCompletionHistory`](../youtube-playback-plox.user.js#L11659) | [11659](../youtube-playback-plox.user.js#L11659) |
| `fn` | [`normalizeVideoData`](../youtube-playback-plox.user.js#L11687) | [11687](../youtube-playback-plox.user.js#L11687) |
| `fn` | [`safeText`](../youtube-playback-plox.user.js#L11690) | [11690](../youtube-playback-plox.user.js#L11690) |
| `fn` | [`safeNumber`](../youtube-playback-plox.user.js#L11695) | [11695](../youtube-playback-plox.user.js#L11695) |
| `fn` | [`safeNullableText`](../youtube-playback-plox.user.js#L11699) | [11699](../youtube-playback-plox.user.js#L11699) |

## [🔄 Convert To FreeTube](../youtube-playback-plox.user.js#L11753)
> [Line 11753](../youtube-playback-plox.user.js#L11753)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toFreeTubeFormat`](../youtube-playback-plox.user.js#L11759) | [11759](../youtube-playback-plox.user.js#L11759) |

## [Parse FreeTube DB](../youtube-playback-plox.user.js#L11844)
> [Line 11844](../youtube-playback-plox.user.js#L11844)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseFreeTubeDB`](../youtube-playback-plox.user.js#L11850) | [11850](../youtube-playback-plox.user.js#L11850) |

## [🔄 Convert From FreeTube](../youtube-playback-plox.user.js#L11937)
> [Line 11937](../youtube-playback-plox.user.js#L11937)

| Type | Name | Line |
|---|---|---|
| `fn` | [`fromFreeTubeFormat`](../youtube-playback-plox.user.js#L11943) | [11943](../youtube-playback-plox.user.js#L11943) |
| `fn` | [`progressPercent`](../youtube-playback-plox.user.js#L11952) | [11952](../youtube-playback-plox.user.js#L11952) |

## [⬆ Export To FreeTube](../youtube-playback-plox.user.js#L11967)
> [Line 11967](../youtube-playback-plox.user.js#L11967)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTubeFormat`](../youtube-playback-plox.user.js#L11972) | [11972](../youtube-playback-plox.user.js#L11972) |

## [⬇ Import From FreeTube](../youtube-playback-plox.user.js#L12011)
> [Line 12011](../youtube-playback-plox.user.js#L12011)

| Type | Name | Line |
|---|---|---|
| `fn` | [`importFromFreeTubeFormat`](../youtube-playback-plox.user.js#L12017) | [12017](../youtube-playback-plox.user.js#L12017) |

## [🔄 Insert Completion Event](../youtube-playback-plox.user.js#L12077)
> [Line 12077](../youtube-playback-plox.user.js#L12077)

| Type | Name | Line |
|---|---|---|
| `fn` | [`insertCompletionEvent`](../youtube-playback-plox.user.js#L12085) | [12085](../youtube-playback-plox.user.js#L12085) |
| `fn` | [`pickVideoInfoFields`](../youtube-playback-plox.user.js#L12113) | [12113](../youtube-playback-plox.user.js#L12113) |

## [💾 Save Video Generic](../youtube-playback-plox.user.js#L12124)
> [Line 12124](../youtube-playback-plox.user.js#L12124)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resetCompletionOnLoop`](../youtube-playback-plox.user.js#L12134) | [12134](../youtube-playback-plox.user.js#L12134) |
| `fn` | [`internalSaveVideoGeneric`](../youtube-playback-plox.user.js#L12152) | [12152](../youtube-playback-plox.user.js#L12152) |
| `fn` | [`isExpectedSessionCurrent`](../youtube-playback-plox.user.js#L12162) | [12162](../youtube-playback-plox.user.js#L12162) |
| `fn` | [`isDestructiveEpochCurrent`](../youtube-playback-plox.user.js#L12168) | [12168](../youtube-playback-plox.user.js#L12168) |
| `fn` | [`commitGuard`](../youtube-playback-plox.user.js#L12171) | [12171](../youtube-playback-plox.user.js#L12171) |
| `fn` | [`defaultPercent`](../youtube-playback-plox.user.js#L12259) | [12259](../youtube-playback-plox.user.js#L12259) |

## [📺 Helpers](../youtube-playback-plox.user.js#L12391)
> [Line 12391](../youtube-playback-plox.user.js#L12391)

_No relevant functions or constants detected._

## [📺 Gets saved video data](../youtube-playback-plox.user.js#L12394)
> [Line 12394](../youtube-playback-plox.user.js#L12394)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSavedVideoData`](../youtube-playback-plox.user.js#L12403) | [12403](../youtube-playback-plox.user.js#L12403) |

## [📺 Get Player Video ID](../youtube-playback-plox.user.js#L12451)
> [Line 12451](../youtube-playback-plox.user.js#L12451)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getPlayerVideoId`](../youtube-playback-plox.user.js#L12487) | [12487](../youtube-playback-plox.user.js#L12487) |
| `fn` | [`invalidatePlayerVideoIdCache`](../youtube-playback-plox.user.js#L12537) | [12537](../youtube-playback-plox.user.js#L12537) |

## [📺 Get YouTube Page Type](../youtube-playback-plox.user.js#L12541)
> [Line 12541](../youtube-playback-plox.user.js#L12541)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTypeFromPageManager`](../youtube-playback-plox.user.js#L12564) | [12564](../youtube-playback-plox.user.js#L12564) |
| `fn` | [`getTypeFromYtApp`](../youtube-playback-plox.user.js#L12604) | [12604](../youtube-playback-plox.user.js#L12604) |
| `fn` | [`detectFromURL`](../youtube-playback-plox.user.js#L12630) | [12630](../youtube-playback-plox.user.js#L12630) |
| `fn` | [`cachePageType`](../youtube-playback-plox.user.js#L12702) | [12702](../youtube-playback-plox.user.js#L12702) |
| `fn` | [`getYouTubePageType`](../youtube-playback-plox.user.js#L12721) | [12721](../youtube-playback-plox.user.js#L12721) |

## [YouTube Resource URL Parser](../youtube-playback-plox.user.js#L12746)
> [Line 12746](../youtube-playback-plox.user.js#L12746)

| Type | Name | Line |
|---|---|---|
| `fn` | [`_parseYouTubeResourceImpl`](../youtube-playback-plox.user.js#L12806) | [12806](../youtube-playback-plox.user.js#L12806) |
| `fn` | [`buildContext`](../youtube-playback-plox.user.js#L12842) | [12842](../youtube-playback-plox.user.js#L12842) |
| `fn` | [`parseYouTubeResource`](../youtube-playback-plox.user.js#L12953) | [12953](../youtube-playback-plox.user.js#L12953) |

## [📺 Get YouTube Video ID from URL](../youtube-playback-plox.user.js#L12963)
> [Line 12963](../youtube-playback-plox.user.js#L12963)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubeVideoIdFromUrl`](../youtube-playback-plox.user.js#L12973) | [12973](../youtube-playback-plox.user.js#L12973) |

## [📺 Get YouTube Video Context from URL](../youtube-playback-plox.user.js#L12985)
> [Line 12985](../youtube-playback-plox.user.js#L12985)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getYouTubeVideoContextFromUrl`](../youtube-playback-plox.user.js#L12997) | [12997](../youtube-playback-plox.user.js#L12997) |

## [📺 Get YouTube Playlist ID from URL](../youtube-playback-plox.user.js#L13013)
> [Line 13013](../youtube-playback-plox.user.js#L13013)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubePlaylistIdFromUrl`](../youtube-playback-plox.user.js#L13021) | [13021](../youtube-playback-plox.user.js#L13021) |
| `fn` | [`classifyPlaylist`](../youtube-playback-plox.user.js#L13045) | [13045](../youtube-playback-plox.user.js#L13045) |

## [📺 get Playlist Name](../youtube-playback-plox.user.js#L13058)
> [Line 13058](../youtube-playback-plox.user.js#L13058)

| Type | Name | Line |
|---|---|---|
| `fn` | [`shouldThrottlePlaylistNameFetch`](../youtube-playback-plox.user.js#L13079) | [13079](../youtube-playback-plox.user.js#L13079) |
| `fn` | [`extractYtInitialData`](../youtube-playback-plox.user.js#L13116) | [13116](../youtube-playback-plox.user.js#L13116) |
| `fn` | [`getPlaylistName`](../youtube-playback-plox.user.js#L13222) | [13222](../youtube-playback-plox.user.js#L13222) |
| `fn` | [`requestPromise`](../youtube-playback-plox.user.js#L13238) | [13238](../youtube-playback-plox.user.js#L13238) |
| `fn` | [`resolved`](../youtube-playback-plox.user.js#L13331) | [13331](../youtube-playback-plox.user.js#L13331) |

## [🕒 Time Display](../youtube-playback-plox.user.js#L13358)
> [Line 13358](../youtube-playback-plox.user.js#L13358)

| Type | Name | Line |
|---|---|---|
| `fn` | [`cancelPendingDisplayClear`](../youtube-playback-plox.user.js#L13382) | [13382](../youtube-playback-plox.user.js#L13382) |
| `fn` | [`scheduleDisplayClear`](../youtube-playback-plox.user.js#L13395) | [13395](../youtube-playback-plox.user.js#L13395) |

## [🖼️ Display Button Helpers](../youtube-playback-plox.user.js#L13404)
> [Line 13404](../youtube-playback-plox.user.js#L13404)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTimeDisplayMessage`](../youtube-playback-plox.user.js#L13412) | [13412](../youtube-playback-plox.user.js#L13412) |
| `fn` | [`hasTimeDisplayMessage`](../youtube-playback-plox.user.js#L13421) | [13421](../youtube-playback-plox.user.js#L13421) |
| `fn` | [`updateDisplayMessage`](../youtube-playback-plox.user.js#L13432) | [13432](../youtube-playback-plox.user.js#L13432) |
| `fn` | [`showDisplayMessage`](../youtube-playback-plox.user.js#L13459) | [13459](../youtube-playback-plox.user.js#L13459) |
| `fn` | [`restoreDisplayButtons`](../youtube-playback-plox.user.js#L13477) | [13477](../youtube-playback-plox.user.js#L13477) |
| `fn` | [`createSplitButtonGroup`](../youtube-playback-plox.user.js#L13508) | [13508](../youtube-playback-plox.user.js#L13508) |
| `fn` | [`getDisplayContextVideo`](../youtube-playback-plox.user.js#L13533) | [13533](../youtube-playback-plox.user.js#L13533) |
| `fn` | [`getDisplayContextPlayer`](../youtube-playback-plox.user.js#L13548) | [13548](../youtube-playback-plox.user.js#L13548) |
| `fn` | [`getPlaybackNotificationKind`](../youtube-playback-plox.user.js#L13563) | [13563](../youtube-playback-plox.user.js#L13563) |
| `fn` | [`buildPlaybackNotificationMessage`](../youtube-playback-plox.user.js#L13580) | [13580](../youtube-playback-plox.user.js#L13580) |
| `fn` | [`setupManualSaveButton`](../youtube-playback-plox.user.js#L13618) | [13618](../youtube-playback-plox.user.js#L13618) |
| `fn` | [`getActiveShortsControlsContainer`](../youtube-playback-plox.user.js#L13678) | [13678](../youtube-playback-plox.user.js#L13678) |
| `fn` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13723) | [13723](../youtube-playback-plox.user.js#L13723) |
| `module` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13723) | [13723](../youtube-playback-plox.user.js#L13723) |
| `fn` | [`getDisplayDisposables`](../youtube-playback-plox.user.js#L13745) | [13745](../youtube-playback-plox.user.js#L13745) |
| `fn` | [`disposeDisplayNode`](../youtube-playback-plox.user.js#L13758) | [13758](../youtube-playback-plox.user.js#L13758) |
| `fn` | [`getDisplay`](../youtube-playback-plox.user.js#L13765) | [13765](../youtube-playback-plox.user.js#L13765) |
| `fn` | [`matchesIdentity`](../youtube-playback-plox.user.js#L13775) | [13775](../youtube-playback-plox.user.js#L13775) |
| `fn` | [`getContextFromVideo`](../youtube-playback-plox.user.js#L13783) | [13783](../youtube-playback-plox.user.js#L13783) |
| `fn` | [`getFixedTimeMessage`](../youtube-playback-plox.user.js#L13791) | [13791](../youtube-playback-plox.user.js#L13791) |
| `fn` | [`releasePlayListener`](../youtube-playback-plox.user.js#L13814) | [13814](../youtube-playback-plox.user.js#L13814) |
| `fn` | [`addPlayClearListener`](../youtube-playback-plox.user.js#L13826) | [13826](../youtube-playback-plox.user.js#L13826) |
| `fn` | [`handlePlay`](../youtube-playback-plox.user.js#L13829) | [13829](../youtube-playback-plox.user.js#L13829) |
| `fn` | [`clearMessageContent`](../youtube-playback-plox.user.js#L13839) | [13839](../youtube-playback-plox.user.js#L13839) |
| `fn` | [`applySavedStateToDisplay`](../youtube-playback-plox.user.js#L13844) | [13844](../youtube-playback-plox.user.js#L13844) |
| `fn` | [`applyFixedStateToDisplay`](../youtube-playback-plox.user.js#L13867) | [13867](../youtube-playback-plox.user.js#L13867) |
| `fn` | [`scheduleShortsFrame`](../youtube-playback-plox.user.js#L13887) | [13887](../youtube-playback-plox.user.js#L13887) |
| `fn` | [`reanchorShortsDisplay`](../youtube-playback-plox.user.js#L13896) | [13896](../youtube-playback-plox.user.js#L13896) |
| `fn` | [`reattach`](../youtube-playback-plox.user.js#L13905) | [13905](../youtube-playback-plox.user.js#L13905) |
| `fn` | [`isMobileWatchDisplayFallback`](../youtube-playback-plox.user.js#L13953) | [13953](../youtube-playback-plox.user.js#L13953) |
| `fn` | [`ensure`](../youtube-playback-plox.user.js#L13967) | [13967](../youtube-playback-plox.user.js#L13967) |
| `fn` | [`target`](../youtube-playback-plox.user.js#L14080) | [14080](../youtube-playback-plox.user.js#L14080) |
| `fn` | [`show`](../youtube-playback-plox.user.js#L14140) | [14140](../youtube-playback-plox.user.js#L14140) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L14211) | [14211](../youtube-playback-plox.user.js#L14211) |
| `fn` | [`destroy`](../youtube-playback-plox.user.js#L14233) | [14233](../youtube-playback-plox.user.js#L14233) |
| `fn` | [`bind`](../youtube-playback-plox.user.js#L14247) | [14247](../youtube-playback-plox.user.js#L14247) |
| `fn` | [`release`](../youtube-playback-plox.user.js#L14251) | [14251](../youtube-playback-plox.user.js#L14251) |
| `fn` | [`syncFixedTime`](../youtube-playback-plox.user.js#L14258) | [14258](../youtube-playback-plox.user.js#L14258) |
| `fn` | [`syncSavedState`](../youtube-playback-plox.user.js#L14276) | [14276](../youtube-playback-plox.user.js#L14276) |
| `fn` | [`startShortsPanelObserver`](../youtube-playback-plox.user.js#L14290) | [14290](../youtube-playback-plox.user.js#L14290) |
| `fn` | [`stopShortsPanelObserver`](../youtube-playback-plox.user.js#L14338) | [14338](../youtube-playback-plox.user.js#L14338) |

## [🍞 Toasts](../youtube-playback-plox.user.js#L14365)
> [Line 14365](../youtube-playback-plox.user.js#L14365)

| Type | Name | Line |
|---|---|---|
| `fn` | [`disposeToastRuntime`](../youtube-playback-plox.user.js#L14377) | [14377](../youtube-playback-plox.user.js#L14377) |
| `fn` | [`registerToastRuntime`](../youtube-playback-plox.user.js#L14405) | [14405](../youtube-playback-plox.user.js#L14405) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14406) | [14406](../youtube-playback-plox.user.js#L14406) |
| `fn` | [`createToastContainer`](../youtube-playback-plox.user.js#L14422) | [14422](../youtube-playback-plox.user.js#L14422) |
| `fn` | [`fadeAndRemoveToast`](../youtube-playback-plox.user.js#L14455) | [14455](../youtube-playback-plox.user.js#L14455) |
| `fn` | [`onTransitionEnd`](../youtube-playback-plox.user.js#L14476) | [14476](../youtube-playback-plox.user.js#L14476) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14500) | [14500](../youtube-playback-plox.user.js#L14500) |
| `fn` | [`showFloatingToast`](../youtube-playback-plox.user.js#L14524) | [14524](../youtube-playback-plox.user.js#L14524) |

## [⚙️ Settings UI Rendering Helpers](../youtube-playback-plox.user.js#L14682)
> [Line 14682](../youtube-playback-plox.user.js#L14682)

| Type | Name | Line |
|---|---|---|
| `fn` | [`renderLanguageSection`](../youtube-playback-plox.user.js#L14685) | [14685](../youtube-playback-plox.user.js#L14685) |

## [🗂️ Settings Schema - Data-Driven UI](../youtube-playback-plox.user.js#L14729)
> [Line 14729](../youtube-playback-plox.user.js#L14729)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSchemaField`](../youtube-playback-plox.user.js#L14769) | [14769](../youtube-playback-plox.user.js#L14769) |
| `fn` | [`getSchemaFieldsBySection`](../youtube-playback-plox.user.js#L14775) | [14775](../youtube-playback-plox.user.js#L14775) |
| `fn` | [`createFormField`](../youtube-playback-plox.user.js#L14783) | [14783](../youtube-playback-plox.user.js#L14783) |
| `fn` | [`renderFields`](../youtube-playback-plox.user.js#L14829) | [14829](../youtube-playback-plox.user.js#L14829) |
| `fn` | [`renderGeneralSettingSection`](../youtube-playback-plox.user.js#L14833) | [14833](../youtube-playback-plox.user.js#L14833) |
| `fn` | [`renderManualSavingOptionsSection`](../youtube-playback-plox.user.js#L14836) | [14836](../youtube-playback-plox.user.js#L14836) |
| `fn` | [`renderAutomaticSavingOptionsSection`](../youtube-playback-plox.user.js#L14852) | [14852](../youtube-playback-plox.user.js#L14852) |
| `fn` | [`renderNotificationSettingsSection`](../youtube-playback-plox.user.js#L14861) | [14861](../youtube-playback-plox.user.js#L14861) |
| `fn` | [`renderAutoCleanupSection`](../youtube-playback-plox.user.js#L14891) | [14891](../youtube-playback-plox.user.js#L14891) |
| `fn` | [`renderGitHubBackupSection`](../youtube-playback-plox.user.js#L14905) | [14905](../youtube-playback-plox.user.js#L14905) |
| `fn` | [`renderTabContent`](../youtube-playback-plox.user.js#L14909) | [14909](../youtube-playback-plox.user.js#L14909) |

## [⚙️ Settings UI](../youtube-playback-plox.user.js#L15047)
> [Line 15047](../youtube-playback-plox.user.js#L15047)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSettingsUI`](../youtube-playback-plox.user.js#L15050) | [15050](../youtube-playback-plox.user.js#L15050) |
| `fn` | [`closeModal`](../youtube-playback-plox.user.js#L15081) | [15081](../youtube-playback-plox.user.js#L15081) |
| `fn` | [`onSettingsKeyDown`](../youtube-playback-plox.user.js#L15103) | [15103](../youtube-playback-plox.user.js#L15103) |
| `fn` | [`updateAlertPreview`](../youtube-playback-plox.user.js#L15186) | [15186](../youtube-playback-plox.user.js#L15186) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15273) | [15273](../youtube-playback-plox.user.js#L15273) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15274) | [15274](../youtube-playback-plox.user.js#L15274) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15363) | [15363](../youtube-playback-plox.user.js#L15363) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15364) | [15364](../youtube-playback-plox.user.js#L15364) |
| `fn` | [`getInnerTubeClientVersion`](../youtube-playback-plox.user.js#L15396) | [15396](../youtube-playback-plox.user.js#L15396) |
| `fn` | [`idbDiag`](../youtube-playback-plox.user.js#L15425) | [15425](../youtube-playback-plox.user.js#L15425) |
| `fn` | [`safeModeActive`](../youtube-playback-plox.user.js#L15443) | [15443](../youtube-playback-plox.user.js#L15443) |
| `fn` | [`activeSessions`](../youtube-playback-plox.user.js#L15444) | [15444](../youtube-playback-plox.user.js#L15444) |

## [📢 Notify Seek or Progress](../youtube-playback-plox.user.js#L15558)
> [Line 15558](../youtube-playback-plox.user.js#L15558)

| Type | Name | Line |
|---|---|---|
| `fn` | [`notifySeekOrProgress`](../youtube-playback-plox.user.js#L15560) | [15560](../youtube-playback-plox.user.js#L15560) |

## [🎵 Video Selection](../youtube-playback-plox.user.js#L15616)
> [Line 15616](../youtube-playback-plox.user.js#L15616)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toggleManagementMode`](../youtube-playback-plox.user.js#L15631) | [15631](../youtube-playback-plox.user.js#L15631) |
| `fn` | [`buildSkipParts`](../youtube-playback-plox.user.js#L15650) | [15650](../youtube-playback-plox.user.js#L15650) |
| `fn` | [`updateFooterButtons`](../youtube-playback-plox.user.js#L15664) | [15664](../youtube-playback-plox.user.js#L15664) |
| `fn` | [`getCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15741) | [15741](../youtube-playback-plox.user.js#L15741) |
| `fn` | [`setCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15748) | [15748](../youtube-playback-plox.user.js#L15748) |
| `fn` | [`createFooterActionMenu`](../youtube-playback-plox.user.js#L15790) | [15790](../youtube-playback-plox.user.js#L15790) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L15820) | [15820](../youtube-playback-plox.user.js#L15820) |
| `fn` | [`closeMenu`](../youtube-playback-plox.user.js#L15824) | [15824](../youtube-playback-plox.user.js#L15824) |
| `fn` | [`openMenu`](../youtube-playback-plox.user.js#L15833) | [15833](../youtube-playback-plox.user.js#L15833) |
| `fn` | [`closeImportMenu`](../youtube-playback-plox.user.js#L15929) | [15929](../youtube-playback-plox.user.js#L15929) |
| `fn` | [`onImportOutsideClick`](../youtube-playback-plox.user.js#L15938) | [15938](../youtube-playback-plox.user.js#L15938) |
| `fn` | [`refreshPlaylistState`](../youtube-playback-plox.user.js#L16340) | [16340](../youtube-playback-plox.user.js#L16340) |
| `fn` | [`updateManagementFooterState`](../youtube-playback-plox.user.js#L16402) | [16402](../youtube-playback-plox.user.js#L16402) |
| `fn` | [`togglePlaylistCreationMode`](../youtube-playback-plox.user.js#L16432) | [16432](../youtube-playback-plox.user.js#L16432) |
| `fn` | [`copyToClipboard`](../youtube-playback-plox.user.js#L16451) | [16451](../youtube-playback-plox.user.js#L16451) |
| `fn` | [`showSuccess`](../youtube-playback-plox.user.js#L16464) | [16464](../youtube-playback-plox.user.js#L16464) |
| `fn` | [`syncSelectionCheckboxes`](../youtube-playback-plox.user.js#L16545) | [16545](../youtube-playback-plox.user.js#L16545) |
| `fn` | [`createClearSelectionButton`](../youtube-playback-plox.user.js#L16558) | [16558](../youtube-playback-plox.user.js#L16558) |
| `fn` | [`toggleVideoSelection`](../youtube-playback-plox.user.js#L16576) | [16576](../youtube-playback-plox.user.js#L16576) |

## [📺 Video Observer & Processing Manager](../youtube-playback-plox.user.js#L16608)
> [Line 16608](../youtube-playback-plox.user.js#L16608)

| Type | Name | Line |
|---|---|---|
| `fn` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16614) | [16614](../youtube-playback-plox.user.js#L16614) |
| `module` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16614) | [16614](../youtube-playback-plox.user.js#L16614) |
| `fn` | [`isMiniplayerBlockingPreview`](../youtube-playback-plox.user.js#L16615) | [16615](../youtube-playback-plox.user.js#L16615) |
| `module` | [`CONTEXTS`](../youtube-playback-plox.user.js#L16624) | [16624](../youtube-playback-plox.user.js#L16624) |
| `fn` | [`getContextRoot`](../youtube-playback-plox.user.js#L16639) | [16639](../youtube-playback-plox.user.js#L16639) |
| `fn` | [`getContextRoots`](../youtube-playback-plox.user.js#L16672) | [16672](../youtube-playback-plox.user.js#L16672) |
| `fn` | [`computeContextScore`](../youtube-playback-plox.user.js#L16694) | [16694](../youtube-playback-plox.user.js#L16694) |
| `fn` | [`resolveContext`](../youtube-playback-plox.user.js#L16711) | [16711](../youtube-playback-plox.user.js#L16711) |
| `fn` | [`getIneligibilityReason`](../youtube-playback-plox.user.js#L16746) | [16746](../youtube-playback-plox.user.js#L16746) |
| `fn` | [`canProcessContext`](../youtube-playback-plox.user.js#L16771) | [16771](../youtube-playback-plox.user.js#L16771) |
| `fn` | [`isContextLocked`](../youtube-playback-plox.user.js#L16773) | [16773](../youtube-playback-plox.user.js#L16773) |
| `fn` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16797) | [16797](../youtube-playback-plox.user.js#L16797) |
| `module` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16797) | [16797](../youtube-playback-plox.user.js#L16797) |
| `fn` | [`emit`](../youtube-playback-plox.user.js#L16799) | [16799](../youtube-playback-plox.user.js#L16799) |
| `fn` | [`logRoutingDecision`](../youtube-playback-plox.user.js#L16822) | [16822](../youtube-playback-plox.user.js#L16822) |
| `fn` | [`shouldDropVideoEvent`](../youtube-playback-plox.user.js#L16831) | [16831](../youtube-playback-plox.user.js#L16831) |
| `fn` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16840) | [16840](../youtube-playback-plox.user.js#L16840) |
| `module` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16840) | [16840](../youtube-playback-plox.user.js#L16840) |
| `fn` | [`prune`](../youtube-playback-plox.user.js#L16851) | [16851](../youtube-playback-plox.user.js#L16851) |
| `fn` | [`getTotal`](../youtube-playback-plox.user.js#L16856) | [16856](../youtube-playback-plox.user.js#L16856) |
| `fn` | [`track`](../youtube-playback-plox.user.js#L16861) | [16861](../youtube-playback-plox.user.js#L16861) |
| `fn` | [`note`](../youtube-playback-plox.user.js#L16881) | [16881](../youtube-playback-plox.user.js#L16881) |
| `fn` | [`maybeExit`](../youtube-playback-plox.user.js#L16885) | [16885](../youtube-playback-plox.user.js#L16885) |
| `fn` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16903) | [16903](../youtube-playback-plox.user.js#L16903) |
| `module` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16903) | [16903](../youtube-playback-plox.user.js#L16903) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L16905) | [16905](../youtube-playback-plox.user.js#L16905) |
| `fn` | [`ensureForSession`](../youtube-playback-plox.user.js#L16913) | [16913](../youtube-playback-plox.user.js#L16913) |

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16967)
> [Line 16967](../youtube-playback-plox.user.js#L16967)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16980) | [16980](../youtube-playback-plox.user.js#L16980) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16980) | [16980](../youtube-playback-plox.user.js#L16980) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L17002) | [17002](../youtube-playback-plox.user.js#L17002) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L17022) | [17022](../youtube-playback-plox.user.js#L17022) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L17050) | [17050](../youtube-playback-plox.user.js#L17050) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L17097) | [17097](../youtube-playback-plox.user.js#L17097) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L17130) | [17130](../youtube-playback-plox.user.js#L17130) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L17152) | [17152](../youtube-playback-plox.user.js#L17152) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17172) | [17172](../youtube-playback-plox.user.js#L17172) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17228) | [17228](../youtube-playback-plox.user.js#L17228) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17296) | [17296](../youtube-playback-plox.user.js#L17296) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17306) | [17306](../youtube-playback-plox.user.js#L17306) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17317) | [17317](../youtube-playback-plox.user.js#L17317) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17349) | [17349](../youtube-playback-plox.user.js#L17349) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17397) | [17397](../youtube-playback-plox.user.js#L17397) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17408) | [17408](../youtube-playback-plox.user.js#L17408) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17432) | [17432](../youtube-playback-plox.user.js#L17432) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17558) | [17558](../youtube-playback-plox.user.js#L17558) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17782) | [17782](../youtube-playback-plox.user.js#L17782) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17823) | [17823](../youtube-playback-plox.user.js#L17823) |

## [Processing Functions](../youtube-playback-plox.user.js#L17853)
> [Line 17853](../youtube-playback-plox.user.js#L17853)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17870) | [17870](../youtube-playback-plox.user.js#L17870) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17896) | [17896](../youtube-playback-plox.user.js#L17896) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17940) | [17940](../youtube-playback-plox.user.js#L17940) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17967) | [17967](../youtube-playback-plox.user.js#L17967) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17977) | [17977](../youtube-playback-plox.user.js#L17977) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17977) | [17977](../youtube-playback-plox.user.js#L17977) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17997) | [17997](../youtube-playback-plox.user.js#L17997) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L18002) | [18002](../youtube-playback-plox.user.js#L18002) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L18007) | [18007](../youtube-playback-plox.user.js#L18007) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L18014) | [18014](../youtube-playback-plox.user.js#L18014) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L18020) | [18020](../youtube-playback-plox.user.js#L18020) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L18038) | [18038](../youtube-playback-plox.user.js#L18038) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L18136) | [18136](../youtube-playback-plox.user.js#L18136) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18200) | [18200](../youtube-playback-plox.user.js#L18200) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18246) | [18246](../youtube-playback-plox.user.js#L18246) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18278) | [18278](../youtube-playback-plox.user.js#L18278) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18297) | [18297](../youtube-playback-plox.user.js#L18297) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18301) | [18301](../youtube-playback-plox.user.js#L18301) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18314) | [18314](../youtube-playback-plox.user.js#L18314) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18331) | [18331](../youtube-playback-plox.user.js#L18331) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18342) | [18342](../youtube-playback-plox.user.js#L18342) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18354) | [18354](../youtube-playback-plox.user.js#L18354) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18387) | [18387](../youtube-playback-plox.user.js#L18387) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18401) | [18401](../youtube-playback-plox.user.js#L18401) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18476) | [18476](../youtube-playback-plox.user.js#L18476) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18501) | [18501](../youtube-playback-plox.user.js#L18501) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18510) | [18510](../youtube-playback-plox.user.js#L18510) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18541) | [18541](../youtube-playback-plox.user.js#L18541) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18551) | [18551](../youtube-playback-plox.user.js#L18551) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18690) | [18690](../youtube-playback-plox.user.js#L18690) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18715) | [18715](../youtube-playback-plox.user.js#L18715) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18849) | [18849](../youtube-playback-plox.user.js#L18849) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L19060) | [19060](../youtube-playback-plox.user.js#L19060) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L19173) | [19173](../youtube-playback-plox.user.js#L19173) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19288) | [19288](../youtube-playback-plox.user.js#L19288) |

## [PlaybackController](../youtube-playback-plox.user.js#L19343)
> [Line 19343](../youtube-playback-plox.user.js#L19343)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19358) | [19358](../youtube-playback-plox.user.js#L19358) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19384) | [19384](../youtube-playback-plox.user.js#L19384) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19439) | [19439](../youtube-playback-plox.user.js#L19439) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19456) | [19456](../youtube-playback-plox.user.js#L19456) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19480) | [19480](../youtube-playback-plox.user.js#L19480) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19481) | [19481](../youtube-playback-plox.user.js#L19481) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19482) | [19482](../youtube-playback-plox.user.js#L19482) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19483) | [19483](../youtube-playback-plox.user.js#L19483) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19489) | [19489](../youtube-playback-plox.user.js#L19489) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19493) | [19493](../youtube-playback-plox.user.js#L19493) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19502) | [19502](../youtube-playback-plox.user.js#L19502) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19720) | [19720](../youtube-playback-plox.user.js#L19720) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19735) | [19735](../youtube-playback-plox.user.js#L19735) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19890) | [19890](../youtube-playback-plox.user.js#L19890) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L20041)
> [Line 20041](../youtube-playback-plox.user.js#L20041)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L20078) | [20078](../youtube-playback-plox.user.js#L20078) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L20093) | [20093](../youtube-playback-plox.user.js#L20093) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L20133) | [20133](../youtube-playback-plox.user.js#L20133) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L20146) | [20146](../youtube-playback-plox.user.js#L20146) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L20156) | [20156](../youtube-playback-plox.user.js#L20156) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20201) | [20201](../youtube-playback-plox.user.js#L20201) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20590)
> [Line 20590](../youtube-playback-plox.user.js#L20590)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20608) | [20608](../youtube-playback-plox.user.js#L20608) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20619) | [20619](../youtube-playback-plox.user.js#L20619) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20695) | [20695](../youtube-playback-plox.user.js#L20695) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20711) | [20711](../youtube-playback-plox.user.js#L20711) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20719) | [20719](../youtube-playback-plox.user.js#L20719) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20736) | [20736](../youtube-playback-plox.user.js#L20736) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20739) | [20739](../youtube-playback-plox.user.js#L20739) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20792)
> [Line 20792](../youtube-playback-plox.user.js#L20792)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20801) | [20801](../youtube-playback-plox.user.js#L20801) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20804) | [20804](../youtube-playback-plox.user.js#L20804) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20849) | [20849](../youtube-playback-plox.user.js#L20849) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20852) | [20852](../youtube-playback-plox.user.js#L20852) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20858) | [20858](../youtube-playback-plox.user.js#L20858) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20879) | [20879](../youtube-playback-plox.user.js#L20879) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L21000) | [21000](../youtube-playback-plox.user.js#L21000) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L21055) | [21055](../youtube-playback-plox.user.js#L21055) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L21080)
> [Line 21080](../youtube-playback-plox.user.js#L21080)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L21108) | [21108](../youtube-playback-plox.user.js#L21108) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L21122) | [21122](../youtube-playback-plox.user.js#L21122) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21188) | [21188](../youtube-playback-plox.user.js#L21188) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21211)
> [Line 21211](../youtube-playback-plox.user.js#L21211)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21218) | [21218](../youtube-playback-plox.user.js#L21218) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21230) | [21230](../youtube-playback-plox.user.js#L21230) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21234) | [21234](../youtube-playback-plox.user.js#L21234) |
| `fn` | [`updateStatsBar`](../youtube-playback-plox.user.js#L21256) | [21256](../youtube-playback-plox.user.js#L21256) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21294) | [21294](../youtube-playback-plox.user.js#L21294) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21355) | [21355](../youtube-playback-plox.user.js#L21355) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21380) | [21380](../youtube-playback-plox.user.js#L21380) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21412) | [21412](../youtube-playback-plox.user.js#L21412) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21456) | [21456](../youtube-playback-plox.user.js#L21456) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21468) | [21468](../youtube-playback-plox.user.js#L21468) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21489) | [21489](../youtube-playback-plox.user.js#L21489) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21519) | [21519](../youtube-playback-plox.user.js#L21519) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21549) | [21549](../youtube-playback-plox.user.js#L21549) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21570) | [21570](../youtube-playback-plox.user.js#L21570) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21593) | [21593](../youtube-playback-plox.user.js#L21593) |
| `fn` | [`releaseLoadingState`](../youtube-playback-plox.user.js#L21619) | [21619](../youtube-playback-plox.user.js#L21619) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21638) | [21638](../youtube-playback-plox.user.js#L21638) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21710) | [21710](../youtube-playback-plox.user.js#L21710) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21723) | [21723](../youtube-playback-plox.user.js#L21723) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21737) | [21737](../youtube-playback-plox.user.js#L21737) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21752) | [21752](../youtube-playback-plox.user.js#L21752) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21785) | [21785](../youtube-playback-plox.user.js#L21785) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21790) | [21790](../youtube-playback-plox.user.js#L21790) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21876) | [21876](../youtube-playback-plox.user.js#L21876) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21887) | [21887](../youtube-playback-plox.user.js#L21887) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21967) | [21967](../youtube-playback-plox.user.js#L21967) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21984) | [21984](../youtube-playback-plox.user.js#L21984) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L22012) | [22012](../youtube-playback-plox.user.js#L22012) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L22147)
> [Line 22147](../youtube-playback-plox.user.js#L22147)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L22150) | [22150](../youtube-playback-plox.user.js#L22150) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L22165) | [22165](../youtube-playback-plox.user.js#L22165) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22176)
> [Line 22176](../youtube-playback-plox.user.js#L22176)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22179) | [22179](../youtube-playback-plox.user.js#L22179) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22317) | [22317](../youtube-playback-plox.user.js#L22317) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22327) | [22327](../youtube-playback-plox.user.js#L22327) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22397) | [22397](../youtube-playback-plox.user.js#L22397) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22406) | [22406](../youtube-playback-plox.user.js#L22406) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22437)
> [Line 22437](../youtube-playback-plox.user.js#L22437)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22446) | [22446](../youtube-playback-plox.user.js#L22446) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22473) | [22473](../youtube-playback-plox.user.js#L22473) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22486) | [22486](../youtube-playback-plox.user.js#L22486) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22490) | [22490](../youtube-playback-plox.user.js#L22490) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22556) | [22556](../youtube-playback-plox.user.js#L22556) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22578) | [22578](../youtube-playback-plox.user.js#L22578) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22611) | [22611](../youtube-playback-plox.user.js#L22611) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22640) | [22640](../youtube-playback-plox.user.js#L22640) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22681) | [22681](../youtube-playback-plox.user.js#L22681) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22729) | [22729](../youtube-playback-plox.user.js#L22729) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22735) | [22735](../youtube-playback-plox.user.js#L22735) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22754) | [22754](../youtube-playback-plox.user.js#L22754) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22788) | [22788](../youtube-playback-plox.user.js#L22788) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22840) | [22840](../youtube-playback-plox.user.js#L22840) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22855) | [22855](../youtube-playback-plox.user.js#L22855) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22896) | [22896](../youtube-playback-plox.user.js#L22896) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22929) | [22929](../youtube-playback-plox.user.js#L22929) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22935) | [22935](../youtube-playback-plox.user.js#L22935) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22951) | [22951](../youtube-playback-plox.user.js#L22951) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22961) | [22961](../youtube-playback-plox.user.js#L22961) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22969) | [22969](../youtube-playback-plox.user.js#L22969) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22974) | [22974](../youtube-playback-plox.user.js#L22974) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22981) | [22981](../youtube-playback-plox.user.js#L22981) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22984) | [22984](../youtube-playback-plox.user.js#L22984) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22988) | [22988](../youtube-playback-plox.user.js#L22988) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L23034) | [23034](../youtube-playback-plox.user.js#L23034) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L23034) | [23034](../youtube-playback-plox.user.js#L23034) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L23048) | [23048](../youtube-playback-plox.user.js#L23048) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23322) | [23322](../youtube-playback-plox.user.js#L23322) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23323) | [23323](../youtube-playback-plox.user.js#L23323) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23355) | [23355](../youtube-playback-plox.user.js#L23355) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23372) | [23372](../youtube-playback-plox.user.js#L23372) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23373) | [23373](../youtube-playback-plox.user.js#L23373) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23389) | [23389](../youtube-playback-plox.user.js#L23389) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23390) | [23390](../youtube-playback-plox.user.js#L23390) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23439) | [23439](../youtube-playback-plox.user.js#L23439) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23470) | [23470](../youtube-playback-plox.user.js#L23470) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23509) | [23509](../youtube-playback-plox.user.js#L23509) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23531) | [23531](../youtube-playback-plox.user.js#L23531) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23565) | [23565](../youtube-playback-plox.user.js#L23565) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23588) | [23588](../youtube-playback-plox.user.js#L23588) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23602) | [23602](../youtube-playback-plox.user.js#L23602) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23748) | [23748](../youtube-playback-plox.user.js#L23748) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23898) | [23898](../youtube-playback-plox.user.js#L23898) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23954) | [23954](../youtube-playback-plox.user.js#L23954) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23963) | [23963](../youtube-playback-plox.user.js#L23963) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23964) | [23964](../youtube-playback-plox.user.js#L23964) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23970) | [23970](../youtube-playback-plox.user.js#L23970) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23985) | [23985](../youtube-playback-plox.user.js#L23985) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L24027) | [24027](../youtube-playback-plox.user.js#L24027) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L24045) | [24045](../youtube-playback-plox.user.js#L24045) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L24097) | [24097](../youtube-playback-plox.user.js#L24097) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L24144) | [24144](../youtube-playback-plox.user.js#L24144) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L24159) | [24159](../youtube-playback-plox.user.js#L24159) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24388) | [24388](../youtube-playback-plox.user.js#L24388) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24411) | [24411](../youtube-playback-plox.user.js#L24411) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24412) | [24412](../youtube-playback-plox.user.js#L24412) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24470)
> [Line 24470](../youtube-playback-plox.user.js#L24470)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24489) | [24489](../youtube-playback-plox.user.js#L24489) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24490) | [24490](../youtube-playback-plox.user.js#L24490) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24519) | [24519](../youtube-playback-plox.user.js#L24519) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24534) | [24534](../youtube-playback-plox.user.js#L24534) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24554) | [24554](../youtube-playback-plox.user.js#L24554) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24738) | [24738](../youtube-playback-plox.user.js#L24738) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24741) | [24741](../youtube-playback-plox.user.js#L24741) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24754) | [24754](../youtube-playback-plox.user.js#L24754) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24822)
> [Line 24822](../youtube-playback-plox.user.js#L24822)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24831) | [24831](../youtube-playback-plox.user.js#L24831) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24841) | [24841](../youtube-playback-plox.user.js#L24841) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24854) | [24854](../youtube-playback-plox.user.js#L24854) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24880)
> [Line 24880](../youtube-playback-plox.user.js#L24880)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24889) | [24889](../youtube-playback-plox.user.js#L24889) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24911) | [24911](../youtube-playback-plox.user.js#L24911) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24938) | [24938](../youtube-playback-plox.user.js#L24938) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L25159) | [25159](../youtube-playback-plox.user.js#L25159) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L25179) | [25179](../youtube-playback-plox.user.js#L25179) |

## [🚀 Init](../youtube-playback-plox.user.js#L25383)
> [Line 25383](../youtube-playback-plox.user.js#L25383)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25396) | [25396](../youtube-playback-plox.user.js#L25396) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25420) | [25420](../youtube-playback-plox.user.js#L25420) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25828) | [25828](../youtube-playback-plox.user.js#L25828) |

