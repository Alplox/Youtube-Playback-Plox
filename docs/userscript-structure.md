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
27. [🎨 Theme](#theme) - [line 5758](../youtube-playback-plox.user.js#L5758)
28. [🎨 SVG Icons](#svg-icons) - [line 5861](../youtube-playback-plox.user.js#L5861)
29. [🎨 Progress Bar Style](#progress-bar-style) - [line 6023](../youtube-playback-plox.user.js#L6023)
30. [💾 Storage + Settings](#storage-settings) - [line 6575](../youtube-playback-plox.user.js#L6575)
31. [📢 Ad Caches](#ad-caches) - [line 9556](../youtube-playback-plox.user.js#L9556)
32. [📢 Ad Detector](#ad-detector) - [line 9584](../youtube-playback-plox.user.js#L9584)
33. [🎯 VirtualScroller](#virtualscroller) - [line 9781](../youtube-playback-plox.user.js#L9781)
34. [📤 Import/Export JSON](#importexport-json) - [line 10295](../youtube-playback-plox.user.js#L10295)
35. [☁️ GitHub Backup](#github-backup) - [line 10913](../youtube-playback-plox.user.js#L10913)
36. [📤 Import/Export FreeTube options](#importexport-freetube-options) - [line 11456](../youtube-playback-plox.user.js#L11456)
37. [🔄 Normalize Video Data](#normalize-video-data) - [line 11638](../youtube-playback-plox.user.js#L11638)
38. [🔄 Convert To FreeTube](#convert-to-freetube) - [line 11740](../youtube-playback-plox.user.js#L11740)
39. [Parse FreeTube DB](#parse-freetube-db) - [line 11831](../youtube-playback-plox.user.js#L11831)
40. [🔄 Convert From FreeTube](#convert-from-freetube) - [line 11924](../youtube-playback-plox.user.js#L11924)
41. [⬆ Export To FreeTube](#export-to-freetube) - [line 11954](../youtube-playback-plox.user.js#L11954)
42. [⬇ Import From FreeTube](#import-from-freetube) - [line 11998](../youtube-playback-plox.user.js#L11998)
43. [🔄 Insert Completion Event](#insert-completion-event) - [line 12064](../youtube-playback-plox.user.js#L12064)
44. [💾 Save Video Generic](#save-video-generic) - [line 12111](../youtube-playback-plox.user.js#L12111)
45. [📺 Helpers](#helpers) - [line 12378](../youtube-playback-plox.user.js#L12378)
46. [📺 Gets saved video data](#gets-saved-video-data) - [line 12381](../youtube-playback-plox.user.js#L12381)
47. [📺 Get Player Video ID](#get-player-video-id) - [line 12438](../youtube-playback-plox.user.js#L12438)
48. [📺 Get YouTube Page Type](#get-youtube-page-type) - [line 12528](../youtube-playback-plox.user.js#L12528)
49. [YouTube Resource URL Parser](#youtube-resource-url-parser) - [line 12733](../youtube-playback-plox.user.js#L12733)
50. [📺 Get YouTube Video ID from URL](#get-youtube-video-id-from-url) - [line 12950](../youtube-playback-plox.user.js#L12950)
51. [📺 Get YouTube Video Context from URL](#get-youtube-video-context-from-url) - [line 12972](../youtube-playback-plox.user.js#L12972)
52. [📺 Get YouTube Playlist ID from URL](#get-youtube-playlist-id-from-url) - [line 13000](../youtube-playback-plox.user.js#L13000)
53. [📺 get Playlist Name](#get-playlist-name) - [line 13045](../youtube-playback-plox.user.js#L13045)
54. [🕒 Time Display](#time-display) - [line 13345](../youtube-playback-plox.user.js#L13345)
55. [🖼️ Display Button Helpers](#display-button-helpers) - [line 13391](../youtube-playback-plox.user.js#L13391)
56. [🍞 Toasts](#toasts) - [line 14352](../youtube-playback-plox.user.js#L14352)
57. [⚙️ Settings UI Rendering Helpers](#settings-ui-rendering-helpers) - [line 14669](../youtube-playback-plox.user.js#L14669)
58. [🗂️ Settings Schema - Data-Driven UI](#settings-schema---data-driven-ui) - [line 14716](../youtube-playback-plox.user.js#L14716)
59. [⚙️ Settings UI](#settings-ui) - [line 15034](../youtube-playback-plox.user.js#L15034)
60. [📢 Notify Seek or Progress](#notify-seek-or-progress) - [line 15545](../youtube-playback-plox.user.js#L15545)
61. [🎵 Video Selection](#video-selection) - [line 15603](../youtube-playback-plox.user.js#L15603)
62. [📺 Video Observer & Processing Manager](#video-observer-processing-manager) - [line 16595](../youtube-playback-plox.user.js#L16595)
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16954](../youtube-playback-plox.user.js#L16954)
64. [Processing Functions](#processing-functions) - [line 17840](../youtube-playback-plox.user.js#L17840)
65. [PlaybackController](#playbackcontroller) - [line 19330](../youtube-playback-plox.user.js#L19330)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 20028](../youtube-playback-plox.user.js#L20028)
67. [📂 Sort UI](#sort-ui) - [line 20577](../youtube-playback-plox.user.js#L20577)
68. [📂 Filters UI](#filters-ui) - [line 20779](../youtube-playback-plox.user.js#L20779)
69. [📂 Video List UI](#video-list-ui) - [line 21067](../youtube-playback-plox.user.js#L21067)
70. [📁 Update Video List](#update-video-list) - [line 21198](../youtube-playback-plox.user.js#L21198)
71. [🔘 Floating Button](#floating-button) - [line 22126](../youtube-playback-plox.user.js#L22126)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22155](../youtube-playback-plox.user.js#L22155)
73. [📂 Video Entry](#video-entry) - [line 22416](../youtube-playback-plox.user.js#L22416)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24437](../youtube-playback-plox.user.js#L24437)
75. [⚙️ Menu Commands](#menu-commands) - [line 24789](../youtube-playback-plox.user.js#L24789)
76. [🔄 Data Migration](#data-migration) - [line 24847](../youtube-playback-plox.user.js#L24847)
77. [🚀 Init](#init) - [line 25350](../youtube-playback-plox.user.js#L25350)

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

## [🎨 Theme](../youtube-playback-plox.user.js#L5758)
> [Line 5758](../youtube-playback-plox.user.js#L5758)

| Type | Name | Line |
|---|---|---|
| `fn` | [`computeYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5773) | [5773](../youtube-playback-plox.user.js#L5773) |
| `fn` | [`isYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5791) | [5791](../youtube-playback-plox.user.js#L5791) |
| `fn` | [`applyTheme`](../youtube-playback-plox.user.js#L5805) | [5805](../youtube-playback-plox.user.js#L5805) |
| `fn` | [`observeThemeChanges`](../youtube-playback-plox.user.js#L5821) | [5821](../youtube-playback-plox.user.js#L5821) |
| `fn` | [`cleanupThemeObserver`](../youtube-playback-plox.user.js#L5844) | [5844](../youtube-playback-plox.user.js#L5844) |
| `fn` | [`cleanupGlobalListeners`](../youtube-playback-plox.user.js#L5855) | [5855](../youtube-playback-plox.user.js#L5855) |

## [🎨 SVG Icons](../youtube-playback-plox.user.js#L5861)
> [Line 5861](../youtube-playback-plox.user.js#L5861)

_No relevant functions or constants detected._

## [🎨 Progress Bar Style](../youtube-playback-plox.user.js#L6023)
> [Line 6023](../youtube-playback-plox.user.js#L6023)

| Type | Name | Line |
|---|---|---|
| `fn` | [`clearAllProgressGradientState`](../youtube-playback-plox.user.js#L6035) | [6035](../youtube-playback-plox.user.js#L6035) |
| `fn` | [`syncProgressGradientStateForContainer`](../youtube-playback-plox.user.js#L6051) | [6051](../youtube-playback-plox.user.js#L6051) |
| `fn` | [`resolvePlayerRootForGradient`](../youtube-playback-plox.user.js#L6074) | [6074](../youtube-playback-plox.user.js#L6074) |
| `fn` | [`clearProgressColorFromPlayerRoot`](../youtube-playback-plox.user.js#L6085) | [6085](../youtube-playback-plox.user.js#L6085) |
| `fn` | [`applyProgressColorToPlayerRoot`](../youtube-playback-plox.user.js#L6105) | [6105](../youtube-playback-plox.user.js#L6105) |
| `fn` | [`applyProgressColorToShortsSurfaces`](../youtube-playback-plox.user.js#L6129) | [6129](../youtube-playback-plox.user.js#L6129) |
| `fn` | [`repaintWatchProgressBarFromActivePlayer`](../youtube-playback-plox.user.js#L6149) | [6149](../youtube-playback-plox.user.js#L6149) |
| `fn` | [`scheduleProgressBarGradientRepaint`](../youtube-playback-plox.user.js#L6171) | [6171](../youtube-playback-plox.user.js#L6171) |
| `fn` | [`isCurrentSession`](../youtube-playback-plox.user.js#L6173) | [6173](../youtube-playback-plox.user.js#L6173) |
| `fn` | [`paint`](../youtube-playback-plox.user.js#L6180) | [6180](../youtube-playback-plox.user.js#L6180) |
| `fn` | [`isLivePlaybackForGradient`](../youtube-playback-plox.user.js#L6213) | [6213](../youtube-playback-plox.user.js#L6213) |
| `fn` | [`updateProgressBarGradient`](../youtube-playback-plox.user.js#L6250) | [6250](../youtube-playback-plox.user.js#L6250) |
| `fn` | [`refreshProgressBarGradientForSession`](../youtube-playback-plox.user.js#L6337) | [6337](../youtube-playback-plox.user.js#L6337) |
| `fn` | [`resetProgressBarGradient`](../youtube-playback-plox.user.js#L6362) | [6362](../youtube-playback-plox.user.js#L6362) |
| `fn` | [`injectProgressBarCSS`](../youtube-playback-plox.user.js#L6394) | [6394](../youtube-playback-plox.user.js#L6394) |
| `fn` | [`getProgressColor`](../youtube-playback-plox.user.js#L6524) | [6524](../youtube-playback-plox.user.js#L6524) |
| `fn` | [`ratio`](../youtube-playback-plox.user.js#L6552) | [6552](../youtube-playback-plox.user.js#L6552) |
| `fn` | [`getProgressColorForText`](../youtube-playback-plox.user.js#L6561) | [6561](../youtube-playback-plox.user.js#L6561) |

## [💾 Storage + Settings](../youtube-playback-plox.user.js#L6575)
> [Line 6575](../youtube-playback-plox.user.js#L6575)

| Type | Name | Line |
|---|---|---|
| `fn` | [`boundedSetAdd`](../youtube-playback-plox.user.js#L6616) | [6616](../youtube-playback-plox.user.js#L6616) |
| `fn` | [`markLocalDeletion`](../youtube-playback-plox.user.js#L6629) | [6629](../youtube-playback-plox.user.js#L6629) |
| `fn` | [`rememberGMFallbackKey`](../youtube-playback-plox.user.js#L6640) | [6640](../youtube-playback-plox.user.js#L6640) |
| `fn` | [`rememberGMTombstone`](../youtube-playback-plox.user.js#L6651) | [6651](../youtube-playback-plox.user.js#L6651) |
| `fn` | [`bumpStorageKeyRevision`](../youtube-playback-plox.user.js#L6666) | [6666](../youtube-playback-plox.user.js#L6666) |
| `fn` | [`getStorageRevisionSnapshot`](../youtube-playback-plox.user.js#L6679) | [6679](../youtube-playback-plox.user.js#L6679) |
| `fn` | [`storageRevisionChanged`](../youtube-playback-plox.user.js#L6692) | [6692](../youtube-playback-plox.user.js#L6692) |
| `fn` | [`storageRevisionRetryNeeded`](../youtube-playback-plox.user.js#L6707) | [6707](../youtube-playback-plox.user.js#L6707) |
| `fn` | [`invalidateSessionSavedData`](../youtube-playback-plox.user.js#L6786) | [6786](../youtube-playback-plox.user.js#L6786) |
| `fn` | [`broadcastStorageChange`](../youtube-playback-plox.user.js#L6806) | [6806](../youtube-playback-plox.user.js#L6806) |
| `fn` | [`StorageAsync`](../youtube-playback-plox.user.js#L6829) | [6829](../youtube-playback-plox.user.js#L6829) |
| `module` | [`StorageAsync`](../youtube-playback-plox.user.js#L6829) | [6829](../youtube-playback-plox.user.js#L6829) |
| `fn` | [`enqueueDurableOperation`](../youtube-playback-plox.user.js#L6859) | [6859](../youtube-playback-plox.user.js#L6859) |
| `fn` | [`hasDurableGMStorage`](../youtube-playback-plox.user.js#L6872) | [6872](../youtube-playback-plox.user.js#L6872) |
| `fn` | [`hasAnyGMStorageApi`](../youtube-playback-plox.user.js#L6882) | [6882](../youtube-playback-plox.user.js#L6882) |
| `fn` | [`waitForDurableMutations`](../youtube-playback-plox.user.js#L6895) | [6895](../youtube-playback-plox.user.js#L6895) |
| `fn` | [`canUseIDB`](../youtube-playback-plox.user.js#L6900) | [6900](../youtube-playback-plox.user.js#L6900) |
| `fn` | [`isStorageRecordError`](../youtube-playback-plox.user.js#L6907) | [6907](../youtube-playback-plox.user.js#L6907) |
| `fn` | [`isStorageProviderError`](../youtube-playback-plox.user.js#L6917) | [6917](../youtube-playback-plox.user.js#L6917) |
| `fn` | [`scheduleQuarantineNotice`](../youtube-playback-plox.user.js#L6927) | [6927](../youtube-playback-plox.user.js#L6927) |
| `fn` | [`registerQuarantinedRecord`](../youtube-playback-plox.user.js#L6965) | [6965](../youtube-playback-plox.user.js#L6965) |
| `fn` | [`quarantineRecordError`](../youtube-playback-plox.user.js#L6987) | [6987](../youtube-playback-plox.user.js#L6987) |
| `fn` | [`getQuarantinedRecords`](../youtube-playback-plox.user.js#L6996) | [6996](../youtube-playback-plox.user.js#L6996) |
| `fn` | [`persistRepairedRows`](../youtube-playback-plox.user.js#L7007) | [7007](../youtube-playback-plox.user.js#L7007) |
| `fn` | [`buildStorageDamageReport`](../youtube-playback-plox.user.js#L7033) | [7033](../youtube-playback-plox.user.js#L7033) |
| `fn` | [`markIDBUnavailable`](../youtube-playback-plox.user.js#L7059) | [7059](../youtube-playback-plox.user.js#L7059) |
| `fn` | [`markIDBAvailable`](../youtube-playback-plox.user.js#L7064) | [7064](../youtube-playback-plox.user.js#L7064) |
| `fn` | [`pickNewerDurableRecord`](../youtube-playback-plox.user.js#L7075) | [7075](../youtube-playback-plox.user.js#L7075) |
| `fn` | [`getGMFallback`](../youtube-playback-plox.user.js#L7089) | [7089](../youtube-playback-plox.user.js#L7089) |
| `fn` | [`parseStoredRecord`](../youtube-playback-plox.user.js#L7118) | [7118](../youtube-playback-plox.user.js#L7118) |
| `fn` | [`setGMFallback`](../youtube-playback-plox.user.js#L7145) | [7145](../youtube-playback-plox.user.js#L7145) |
| `fn` | [`setGMFallbackNewestWins`](../youtube-playback-plox.user.js#L7159) | [7159](../youtube-playback-plox.user.js#L7159) |
| `fn` | [`deleteGMFallback`](../youtube-playback-plox.user.js#L7182) | [7182](../youtube-playback-plox.user.js#L7182) |
| `fn` | [`reconcileGMFallbackAfterIDB`](../youtube-playback-plox.user.js#L7219) | [7219](../youtube-playback-plox.user.js#L7219) |
| `fn` | [`reconcileGMFallbacksAfterIDB`](../youtube-playback-plox.user.js#L7310) | [7310](../youtube-playback-plox.user.js#L7310) |
| `fn` | [`initialize`](../youtube-playback-plox.user.js#L7394) | [7394](../youtube-playback-plox.user.js#L7394) |
| `fn` | [`get`](../youtube-playback-plox.user.js#L7459) | [7459](../youtube-playback-plox.user.js#L7459) |
| `fn` | [`set`](../youtube-playback-plox.user.js#L7661) | [7661](../youtube-playback-plox.user.js#L7661) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7665) | [7665](../youtube-playback-plox.user.js#L7665) |
| `fn` | [`setMany`](../youtube-playback-plox.user.js#L7756) | [7756](../youtube-playback-plox.user.js#L7756) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7767) | [7767](../youtube-playback-plox.user.js#L7767) |
| `fn` | [`deleteGMFallbackIfUnchanged`](../youtube-playback-plox.user.js#L7928) | [7928](../youtube-playback-plox.user.js#L7928) |
| `fn` | [`del`](../youtube-playback-plox.user.js#L7951) | [7951](../youtube-playback-plox.user.js#L7951) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7954) | [7954](../youtube-playback-plox.user.js#L7954) |
| `fn` | [`repairQuarantinedRecords`](../youtube-playback-plox.user.js#L8093) | [8093](../youtube-playback-plox.user.js#L8093) |
| `fn` | [`purgeQuarantinedRecords`](../youtube-playback-plox.user.js#L8144) | [8144](../youtube-playback-plox.user.js#L8144) |
| `fn` | [`keys`](../youtube-playback-plox.user.js#L8210) | [8210](../youtube-playback-plox.user.js#L8210) |
| `fn` | [`rawKeys`](../youtube-playback-plox.user.js#L8274) | [8274](../youtube-playback-plox.user.js#L8274) |
| `fn` | [`getCompleteVideoSnapshot`](../youtube-playback-plox.user.js#L8340) | [8340](../youtube-playback-plox.user.js#L8340) |
| `fn` | [`getBackendInfo`](../youtube-playback-plox.user.js#L8517) | [8517](../youtube-playback-plox.user.js#L8517) |
| `fn` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8546) | [8546](../youtube-playback-plox.user.js#L8546) |
| `module` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8546) | [8546](../youtube-playback-plox.user.js#L8546) |
| `fn` | [`openDatabase`](../youtube-playback-plox.user.js#L8554) | [8554](../youtube-playback-plox.user.js#L8554) |
| `fn` | [`failOpen`](../youtube-playback-plox.user.js#L8560) | [8560](../youtube-playback-plox.user.js#L8560) |
| `fn` | [`runInStore`](../youtube-playback-plox.user.js#L8621) | [8621](../youtube-playback-plox.user.js#L8621) |
| `fn` | [`enqueue`](../youtube-playback-plox.user.js#L8646) | [8646](../youtube-playback-plox.user.js#L8646) |
| `fn` | [`describeStoredValueType`](../youtube-playback-plox.user.js#L8662) | [8662](../youtube-playback-plox.user.js#L8662) |
| `fn` | [`isEmptyStoredValue`](../youtube-playback-plox.user.js#L8676) | [8676](../youtube-playback-plox.user.js#L8676) |
| `fn` | [`sanitizeToJsonSafe`](../youtube-playback-plox.user.js#L8697) | [8697](../youtube-playback-plox.user.js#L8697) |
| `fn` | [`attemptStoredValueRepair`](../youtube-playback-plox.user.js#L8744) | [8744](../youtube-playback-plox.user.js#L8744) |
| `fn` | [`sanitizeEntries`](../youtube-playback-plox.user.js#L8813) | [8813](../youtube-playback-plox.user.js#L8813) |
| `fn` | [`pushEntry`](../youtube-playback-plox.user.js#L8826) | [8826](../youtube-playback-plox.user.js#L8826) |
| `fn` | [`getAllEntries`](../youtube-playback-plox.user.js#L8931) | [8931](../youtube-playback-plox.user.js#L8931) |
| `fn` | [`repairEntries`](../youtube-playback-plox.user.js#L8943) | [8943](../youtube-playback-plox.user.js#L8943) |
| `fn` | [`putEntry`](../youtube-playback-plox.user.js#L8977) | [8977](../youtube-playback-plox.user.js#L8977) |
| `fn` | [`deleteEntry`](../youtube-playback-plox.user.js#L8981) | [8981](../youtube-playback-plox.user.js#L8981) |
| `fn` | [`bulkDelete`](../youtube-playback-plox.user.js#L8990) | [8990](../youtube-playback-plox.user.js#L8990) |
| `fn` | [`bulkPut`](../youtube-playback-plox.user.js#L9009) | [9009](../youtube-playback-plox.user.js#L9009) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L9036) | [9036](../youtube-playback-plox.user.js#L9036) |
| `fn` | [`diagnose`](../youtube-playback-plox.user.js#L9059) | [9059](../youtube-playback-plox.user.js#L9059) |
| `fn` | [`isNonVideoStorageKey`](../youtube-playback-plox.user.js#L9115) | [9115](../youtube-playback-plox.user.js#L9115) |
| `fn` | [`prefixKey`](../youtube-playback-plox.user.js#L9124) | [9124](../youtube-playback-plox.user.js#L9124) |
| `fn` | [`stripPrefix`](../youtube-playback-plox.user.js#L9125) | [9125](../youtube-playback-plox.user.js#L9125) |
| `fn` | [`hasPrefix`](../youtube-playback-plox.user.js#L9126) | [9126](../youtube-playback-plox.user.js#L9126) |
| `fn` | [`parseStoredObject`](../youtube-playback-plox.user.js#L9380) | [9380](../youtube-playback-plox.user.js#L9380) |
| `fn` | [`getSettings`](../youtube-playback-plox.user.js#L9390) | [9390](../youtube-playback-plox.user.js#L9390) |
| `fn` | [`getSettingsWithMeta`](../youtube-playback-plox.user.js#L9400) | [9400](../youtube-playback-plox.user.js#L9400) |
| `fn` | [`setSettings`](../youtube-playback-plox.user.js#L9418) | [9418](../youtube-playback-plox.user.js#L9418) |
| `fn` | [`normalizeSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9434) | [9434](../youtube-playback-plox.user.js#L9434) |
| `fn` | [`getSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9497) | [9497](../youtube-playback-plox.user.js#L9497) |
| `fn` | [`setSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9515) | [9515](../youtube-playback-plox.user.js#L9515) |
| `fn` | [`getFilters`](../youtube-playback-plox.user.js#L9523) | [9523](../youtube-playback-plox.user.js#L9523) |
| `fn` | [`setFilters`](../youtube-playback-plox.user.js#L9540) | [9540](../youtube-playback-plox.user.js#L9540) |

## [📢 Ad Caches](../youtube-playback-plox.user.js#L9556)
> [Line 9556](../youtube-playback-plox.user.js#L9556)

_No relevant functions or constants detected._

## [📢 Ad Detector](../youtube-playback-plox.user.js#L9584)
> [Line 9584](../youtube-playback-plox.user.js#L9584)

| Type | Name | Line |
|---|---|---|
| `module` | [`AdDetector`](../youtube-playback-plox.user.js#L9586) | [9586](../youtube-playback-plox.user.js#L9586) |
| `fn` | [`check`](../youtube-playback-plox.user.js#L9637) | [9637](../youtube-playback-plox.user.js#L9637) |

## [🎯 VirtualScroller](../youtube-playback-plox.user.js#L9781)
> [Line 9781](../youtube-playback-plox.user.js#L9781)

| Type | Name | Line |
|---|---|---|
| `fn` | [`yieldToMainThread`](../youtube-playback-plox.user.js#L9790) | [9790](../youtube-playback-plox.user.js#L9790) |
| `class` | [`VirtualScroller`](../youtube-playback-plox.user.js#L9807) | [9807](../youtube-playback-plox.user.js#L9807) |

## [📤 Import/Export JSON](../youtube-playback-plox.user.js#L10295)
> [Line 10295](../youtube-playback-plox.user.js#L10295)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSyncData`](../youtube-playback-plox.user.js#L10304) | [10304](../youtube-playback-plox.user.js#L10304) |
| `fn` | [`exportDataToFile`](../youtube-playback-plox.user.js#L10335) | [10335](../youtube-playback-plox.user.js#L10335) |
| `fn` | [`exportStorageDamageReport`](../youtube-playback-plox.user.js#L10388) | [10388](../youtube-playback-plox.user.js#L10388) |
| `fn` | [`runStorageRepairFlow`](../youtube-playback-plox.user.js#L10427) | [10427](../youtube-playback-plox.user.js#L10427) |
| `fn` | [`renderStorageDamageNotice`](../youtube-playback-plox.user.js#L10494) | [10494](../youtube-playback-plox.user.js#L10494) |
| `fn` | [`copyExportDataToClipboard`](../youtube-playback-plox.user.js#L10555) | [10555](../youtube-playback-plox.user.js#L10555) |
| `fn` | [`mergeImportedVideoData`](../youtube-playback-plox.user.js#L10610) | [10610](../youtube-playback-plox.user.js#L10610) |
| `fn` | [`detectImportFormat`](../youtube-playback-plox.user.js#L10671) | [10671](../youtube-playback-plox.user.js#L10671) |
| `fn` | [`hasImportableRecords`](../youtube-playback-plox.user.js#L10685) | [10685](../youtube-playback-plox.user.js#L10685) |
| `fn` | [`looksLikeFreeTubeExport`](../youtube-playback-plox.user.js#L10702) | [10702](../youtube-playback-plox.user.js#L10702) |
| `fn` | [`parseImportPayload`](../youtube-playback-plox.user.js#L10715) | [10715](../youtube-playback-plox.user.js#L10715) |
| `fn` | [`createImportCommitGuard`](../youtube-playback-plox.user.js#L10754) | [10754](../youtube-playback-plox.user.js#L10754) |
| `fn` | [`commitImportedEntries`](../youtube-playback-plox.user.js#L10772) | [10772](../youtube-playback-plox.user.js#L10772) |
| `fn` | [`importDataFromFile`](../youtube-playback-plox.user.js#L10819) | [10819](../youtube-playback-plox.user.js#L10819) |

## [☁️ GitHub Backup](../youtube-playback-plox.user.js#L10913)
> [Line 10913](../youtube-playback-plox.user.js#L10913)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getGitHubErrorMsg`](../youtube-playback-plox.user.js#L10916) | [10916](../youtube-playback-plox.user.js#L10916) |
| `fn` | [`backupToGitHubGist`](../youtube-playback-plox.user.js#L10928) | [10928](../youtube-playback-plox.user.js#L10928) |
| `fn` | [`gistId`](../youtube-playback-plox.user.js#L10958) | [10958](../youtube-playback-plox.user.js#L10958) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L10959) | [10959](../youtube-playback-plox.user.js#L10959) |
| `fn` | [`sendGistRequest`](../youtube-playback-plox.user.js#L10981) | [10981](../youtube-playback-plox.user.js#L10981) |
| `fn` | [`backupToGithubRepository`](../youtube-playback-plox.user.js#L11077) | [11077](../youtube-playback-plox.user.js#L11077) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L11087) | [11087](../youtube-playback-plox.user.js#L11087) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11101) | [11101](../youtube-playback-plox.user.js#L11101) |
| `fn` | [`performRemoteBackup`](../youtube-playback-plox.user.js#L11287) | [11287](../youtube-playback-plox.user.js#L11287) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11308) | [11308](../youtube-playback-plox.user.js#L11308) |
| `fn` | [`checkGitHubBackup`](../youtube-playback-plox.user.js#L11387) | [11387](../youtube-playback-plox.user.js#L11387) |
| `fn` | [`intervalMs`](../youtube-playback-plox.user.js#L11423) | [11423](../youtube-playback-plox.user.js#L11423) |

## [📤 Import/Export FreeTube options](../youtube-playback-plox.user.js#L11456)
> [Line 11456](../youtube-playback-plox.user.js#L11456)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTube`](../youtube-playback-plox.user.js#L11457) | [11457](../youtube-playback-plox.user.js#L11457) |
| `fn` | [`importFromFreeTube`](../youtube-playback-plox.user.js#L11496) | [11496](../youtube-playback-plox.user.js#L11496) |

## [🔄 Normalize Video Data](../youtube-playback-plox.user.js#L11638)
> [Line 11638](../youtube-playback-plox.user.js#L11638)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeCompletionHistory`](../youtube-playback-plox.user.js#L11646) | [11646](../youtube-playback-plox.user.js#L11646) |
| `fn` | [`normalizeVideoData`](../youtube-playback-plox.user.js#L11674) | [11674](../youtube-playback-plox.user.js#L11674) |
| `fn` | [`safeText`](../youtube-playback-plox.user.js#L11677) | [11677](../youtube-playback-plox.user.js#L11677) |
| `fn` | [`safeNumber`](../youtube-playback-plox.user.js#L11682) | [11682](../youtube-playback-plox.user.js#L11682) |
| `fn` | [`safeNullableText`](../youtube-playback-plox.user.js#L11686) | [11686](../youtube-playback-plox.user.js#L11686) |

## [🔄 Convert To FreeTube](../youtube-playback-plox.user.js#L11740)
> [Line 11740](../youtube-playback-plox.user.js#L11740)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toFreeTubeFormat`](../youtube-playback-plox.user.js#L11746) | [11746](../youtube-playback-plox.user.js#L11746) |

## [Parse FreeTube DB](../youtube-playback-plox.user.js#L11831)
> [Line 11831](../youtube-playback-plox.user.js#L11831)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseFreeTubeDB`](../youtube-playback-plox.user.js#L11837) | [11837](../youtube-playback-plox.user.js#L11837) |

## [🔄 Convert From FreeTube](../youtube-playback-plox.user.js#L11924)
> [Line 11924](../youtube-playback-plox.user.js#L11924)

| Type | Name | Line |
|---|---|---|
| `fn` | [`fromFreeTubeFormat`](../youtube-playback-plox.user.js#L11930) | [11930](../youtube-playback-plox.user.js#L11930) |
| `fn` | [`progressPercent`](../youtube-playback-plox.user.js#L11939) | [11939](../youtube-playback-plox.user.js#L11939) |

## [⬆ Export To FreeTube](../youtube-playback-plox.user.js#L11954)
> [Line 11954](../youtube-playback-plox.user.js#L11954)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTubeFormat`](../youtube-playback-plox.user.js#L11959) | [11959](../youtube-playback-plox.user.js#L11959) |

## [⬇ Import From FreeTube](../youtube-playback-plox.user.js#L11998)
> [Line 11998](../youtube-playback-plox.user.js#L11998)

| Type | Name | Line |
|---|---|---|
| `fn` | [`importFromFreeTubeFormat`](../youtube-playback-plox.user.js#L12004) | [12004](../youtube-playback-plox.user.js#L12004) |

## [🔄 Insert Completion Event](../youtube-playback-plox.user.js#L12064)
> [Line 12064](../youtube-playback-plox.user.js#L12064)

| Type | Name | Line |
|---|---|---|
| `fn` | [`insertCompletionEvent`](../youtube-playback-plox.user.js#L12072) | [12072](../youtube-playback-plox.user.js#L12072) |
| `fn` | [`pickVideoInfoFields`](../youtube-playback-plox.user.js#L12100) | [12100](../youtube-playback-plox.user.js#L12100) |

## [💾 Save Video Generic](../youtube-playback-plox.user.js#L12111)
> [Line 12111](../youtube-playback-plox.user.js#L12111)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resetCompletionOnLoop`](../youtube-playback-plox.user.js#L12121) | [12121](../youtube-playback-plox.user.js#L12121) |
| `fn` | [`internalSaveVideoGeneric`](../youtube-playback-plox.user.js#L12139) | [12139](../youtube-playback-plox.user.js#L12139) |
| `fn` | [`isExpectedSessionCurrent`](../youtube-playback-plox.user.js#L12149) | [12149](../youtube-playback-plox.user.js#L12149) |
| `fn` | [`isDestructiveEpochCurrent`](../youtube-playback-plox.user.js#L12155) | [12155](../youtube-playback-plox.user.js#L12155) |
| `fn` | [`commitGuard`](../youtube-playback-plox.user.js#L12158) | [12158](../youtube-playback-plox.user.js#L12158) |
| `fn` | [`defaultPercent`](../youtube-playback-plox.user.js#L12246) | [12246](../youtube-playback-plox.user.js#L12246) |

## [📺 Helpers](../youtube-playback-plox.user.js#L12378)
> [Line 12378](../youtube-playback-plox.user.js#L12378)

_No relevant functions or constants detected._

## [📺 Gets saved video data](../youtube-playback-plox.user.js#L12381)
> [Line 12381](../youtube-playback-plox.user.js#L12381)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSavedVideoData`](../youtube-playback-plox.user.js#L12390) | [12390](../youtube-playback-plox.user.js#L12390) |

## [📺 Get Player Video ID](../youtube-playback-plox.user.js#L12438)
> [Line 12438](../youtube-playback-plox.user.js#L12438)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getPlayerVideoId`](../youtube-playback-plox.user.js#L12474) | [12474](../youtube-playback-plox.user.js#L12474) |
| `fn` | [`invalidatePlayerVideoIdCache`](../youtube-playback-plox.user.js#L12524) | [12524](../youtube-playback-plox.user.js#L12524) |

## [📺 Get YouTube Page Type](../youtube-playback-plox.user.js#L12528)
> [Line 12528](../youtube-playback-plox.user.js#L12528)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTypeFromPageManager`](../youtube-playback-plox.user.js#L12551) | [12551](../youtube-playback-plox.user.js#L12551) |
| `fn` | [`getTypeFromYtApp`](../youtube-playback-plox.user.js#L12591) | [12591](../youtube-playback-plox.user.js#L12591) |
| `fn` | [`detectFromURL`](../youtube-playback-plox.user.js#L12617) | [12617](../youtube-playback-plox.user.js#L12617) |
| `fn` | [`cachePageType`](../youtube-playback-plox.user.js#L12689) | [12689](../youtube-playback-plox.user.js#L12689) |
| `fn` | [`getYouTubePageType`](../youtube-playback-plox.user.js#L12708) | [12708](../youtube-playback-plox.user.js#L12708) |

## [YouTube Resource URL Parser](../youtube-playback-plox.user.js#L12733)
> [Line 12733](../youtube-playback-plox.user.js#L12733)

| Type | Name | Line |
|---|---|---|
| `fn` | [`_parseYouTubeResourceImpl`](../youtube-playback-plox.user.js#L12793) | [12793](../youtube-playback-plox.user.js#L12793) |
| `fn` | [`buildContext`](../youtube-playback-plox.user.js#L12829) | [12829](../youtube-playback-plox.user.js#L12829) |
| `fn` | [`parseYouTubeResource`](../youtube-playback-plox.user.js#L12940) | [12940](../youtube-playback-plox.user.js#L12940) |

## [📺 Get YouTube Video ID from URL](../youtube-playback-plox.user.js#L12950)
> [Line 12950](../youtube-playback-plox.user.js#L12950)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubeVideoIdFromUrl`](../youtube-playback-plox.user.js#L12960) | [12960](../youtube-playback-plox.user.js#L12960) |

## [📺 Get YouTube Video Context from URL](../youtube-playback-plox.user.js#L12972)
> [Line 12972](../youtube-playback-plox.user.js#L12972)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getYouTubeVideoContextFromUrl`](../youtube-playback-plox.user.js#L12984) | [12984](../youtube-playback-plox.user.js#L12984) |

## [📺 Get YouTube Playlist ID from URL](../youtube-playback-plox.user.js#L13000)
> [Line 13000](../youtube-playback-plox.user.js#L13000)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubePlaylistIdFromUrl`](../youtube-playback-plox.user.js#L13008) | [13008](../youtube-playback-plox.user.js#L13008) |
| `fn` | [`classifyPlaylist`](../youtube-playback-plox.user.js#L13032) | [13032](../youtube-playback-plox.user.js#L13032) |

## [📺 get Playlist Name](../youtube-playback-plox.user.js#L13045)
> [Line 13045](../youtube-playback-plox.user.js#L13045)

| Type | Name | Line |
|---|---|---|
| `fn` | [`shouldThrottlePlaylistNameFetch`](../youtube-playback-plox.user.js#L13066) | [13066](../youtube-playback-plox.user.js#L13066) |
| `fn` | [`extractYtInitialData`](../youtube-playback-plox.user.js#L13103) | [13103](../youtube-playback-plox.user.js#L13103) |
| `fn` | [`getPlaylistName`](../youtube-playback-plox.user.js#L13209) | [13209](../youtube-playback-plox.user.js#L13209) |
| `fn` | [`requestPromise`](../youtube-playback-plox.user.js#L13225) | [13225](../youtube-playback-plox.user.js#L13225) |
| `fn` | [`resolved`](../youtube-playback-plox.user.js#L13318) | [13318](../youtube-playback-plox.user.js#L13318) |

## [🕒 Time Display](../youtube-playback-plox.user.js#L13345)
> [Line 13345](../youtube-playback-plox.user.js#L13345)

| Type | Name | Line |
|---|---|---|
| `fn` | [`cancelPendingDisplayClear`](../youtube-playback-plox.user.js#L13369) | [13369](../youtube-playback-plox.user.js#L13369) |
| `fn` | [`scheduleDisplayClear`](../youtube-playback-plox.user.js#L13382) | [13382](../youtube-playback-plox.user.js#L13382) |

## [🖼️ Display Button Helpers](../youtube-playback-plox.user.js#L13391)
> [Line 13391](../youtube-playback-plox.user.js#L13391)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTimeDisplayMessage`](../youtube-playback-plox.user.js#L13399) | [13399](../youtube-playback-plox.user.js#L13399) |
| `fn` | [`hasTimeDisplayMessage`](../youtube-playback-plox.user.js#L13408) | [13408](../youtube-playback-plox.user.js#L13408) |
| `fn` | [`updateDisplayMessage`](../youtube-playback-plox.user.js#L13419) | [13419](../youtube-playback-plox.user.js#L13419) |
| `fn` | [`showDisplayMessage`](../youtube-playback-plox.user.js#L13446) | [13446](../youtube-playback-plox.user.js#L13446) |
| `fn` | [`restoreDisplayButtons`](../youtube-playback-plox.user.js#L13464) | [13464](../youtube-playback-plox.user.js#L13464) |
| `fn` | [`createSplitButtonGroup`](../youtube-playback-plox.user.js#L13495) | [13495](../youtube-playback-plox.user.js#L13495) |
| `fn` | [`getDisplayContextVideo`](../youtube-playback-plox.user.js#L13520) | [13520](../youtube-playback-plox.user.js#L13520) |
| `fn` | [`getDisplayContextPlayer`](../youtube-playback-plox.user.js#L13535) | [13535](../youtube-playback-plox.user.js#L13535) |
| `fn` | [`getPlaybackNotificationKind`](../youtube-playback-plox.user.js#L13550) | [13550](../youtube-playback-plox.user.js#L13550) |
| `fn` | [`buildPlaybackNotificationMessage`](../youtube-playback-plox.user.js#L13567) | [13567](../youtube-playback-plox.user.js#L13567) |
| `fn` | [`setupManualSaveButton`](../youtube-playback-plox.user.js#L13605) | [13605](../youtube-playback-plox.user.js#L13605) |
| `fn` | [`getActiveShortsControlsContainer`](../youtube-playback-plox.user.js#L13665) | [13665](../youtube-playback-plox.user.js#L13665) |
| `fn` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13710) | [13710](../youtube-playback-plox.user.js#L13710) |
| `module` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13710) | [13710](../youtube-playback-plox.user.js#L13710) |
| `fn` | [`getDisplayDisposables`](../youtube-playback-plox.user.js#L13732) | [13732](../youtube-playback-plox.user.js#L13732) |
| `fn` | [`disposeDisplayNode`](../youtube-playback-plox.user.js#L13745) | [13745](../youtube-playback-plox.user.js#L13745) |
| `fn` | [`getDisplay`](../youtube-playback-plox.user.js#L13752) | [13752](../youtube-playback-plox.user.js#L13752) |
| `fn` | [`matchesIdentity`](../youtube-playback-plox.user.js#L13762) | [13762](../youtube-playback-plox.user.js#L13762) |
| `fn` | [`getContextFromVideo`](../youtube-playback-plox.user.js#L13770) | [13770](../youtube-playback-plox.user.js#L13770) |
| `fn` | [`getFixedTimeMessage`](../youtube-playback-plox.user.js#L13778) | [13778](../youtube-playback-plox.user.js#L13778) |
| `fn` | [`releasePlayListener`](../youtube-playback-plox.user.js#L13801) | [13801](../youtube-playback-plox.user.js#L13801) |
| `fn` | [`addPlayClearListener`](../youtube-playback-plox.user.js#L13813) | [13813](../youtube-playback-plox.user.js#L13813) |
| `fn` | [`handlePlay`](../youtube-playback-plox.user.js#L13816) | [13816](../youtube-playback-plox.user.js#L13816) |
| `fn` | [`clearMessageContent`](../youtube-playback-plox.user.js#L13826) | [13826](../youtube-playback-plox.user.js#L13826) |
| `fn` | [`applySavedStateToDisplay`](../youtube-playback-plox.user.js#L13831) | [13831](../youtube-playback-plox.user.js#L13831) |
| `fn` | [`applyFixedStateToDisplay`](../youtube-playback-plox.user.js#L13854) | [13854](../youtube-playback-plox.user.js#L13854) |
| `fn` | [`scheduleShortsFrame`](../youtube-playback-plox.user.js#L13874) | [13874](../youtube-playback-plox.user.js#L13874) |
| `fn` | [`reanchorShortsDisplay`](../youtube-playback-plox.user.js#L13883) | [13883](../youtube-playback-plox.user.js#L13883) |
| `fn` | [`reattach`](../youtube-playback-plox.user.js#L13892) | [13892](../youtube-playback-plox.user.js#L13892) |
| `fn` | [`isMobileWatchDisplayFallback`](../youtube-playback-plox.user.js#L13940) | [13940](../youtube-playback-plox.user.js#L13940) |
| `fn` | [`ensure`](../youtube-playback-plox.user.js#L13954) | [13954](../youtube-playback-plox.user.js#L13954) |
| `fn` | [`target`](../youtube-playback-plox.user.js#L14067) | [14067](../youtube-playback-plox.user.js#L14067) |
| `fn` | [`show`](../youtube-playback-plox.user.js#L14127) | [14127](../youtube-playback-plox.user.js#L14127) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L14198) | [14198](../youtube-playback-plox.user.js#L14198) |
| `fn` | [`destroy`](../youtube-playback-plox.user.js#L14220) | [14220](../youtube-playback-plox.user.js#L14220) |
| `fn` | [`bind`](../youtube-playback-plox.user.js#L14234) | [14234](../youtube-playback-plox.user.js#L14234) |
| `fn` | [`release`](../youtube-playback-plox.user.js#L14238) | [14238](../youtube-playback-plox.user.js#L14238) |
| `fn` | [`syncFixedTime`](../youtube-playback-plox.user.js#L14245) | [14245](../youtube-playback-plox.user.js#L14245) |
| `fn` | [`syncSavedState`](../youtube-playback-plox.user.js#L14263) | [14263](../youtube-playback-plox.user.js#L14263) |
| `fn` | [`startShortsPanelObserver`](../youtube-playback-plox.user.js#L14277) | [14277](../youtube-playback-plox.user.js#L14277) |
| `fn` | [`stopShortsPanelObserver`](../youtube-playback-plox.user.js#L14325) | [14325](../youtube-playback-plox.user.js#L14325) |

## [🍞 Toasts](../youtube-playback-plox.user.js#L14352)
> [Line 14352](../youtube-playback-plox.user.js#L14352)

| Type | Name | Line |
|---|---|---|
| `fn` | [`disposeToastRuntime`](../youtube-playback-plox.user.js#L14364) | [14364](../youtube-playback-plox.user.js#L14364) |
| `fn` | [`registerToastRuntime`](../youtube-playback-plox.user.js#L14392) | [14392](../youtube-playback-plox.user.js#L14392) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14393) | [14393](../youtube-playback-plox.user.js#L14393) |
| `fn` | [`createToastContainer`](../youtube-playback-plox.user.js#L14409) | [14409](../youtube-playback-plox.user.js#L14409) |
| `fn` | [`fadeAndRemoveToast`](../youtube-playback-plox.user.js#L14442) | [14442](../youtube-playback-plox.user.js#L14442) |
| `fn` | [`onTransitionEnd`](../youtube-playback-plox.user.js#L14463) | [14463](../youtube-playback-plox.user.js#L14463) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14487) | [14487](../youtube-playback-plox.user.js#L14487) |
| `fn` | [`showFloatingToast`](../youtube-playback-plox.user.js#L14511) | [14511](../youtube-playback-plox.user.js#L14511) |

## [⚙️ Settings UI Rendering Helpers](../youtube-playback-plox.user.js#L14669)
> [Line 14669](../youtube-playback-plox.user.js#L14669)

| Type | Name | Line |
|---|---|---|
| `fn` | [`renderLanguageSection`](../youtube-playback-plox.user.js#L14672) | [14672](../youtube-playback-plox.user.js#L14672) |

## [🗂️ Settings Schema - Data-Driven UI](../youtube-playback-plox.user.js#L14716)
> [Line 14716](../youtube-playback-plox.user.js#L14716)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSchemaField`](../youtube-playback-plox.user.js#L14756) | [14756](../youtube-playback-plox.user.js#L14756) |
| `fn` | [`getSchemaFieldsBySection`](../youtube-playback-plox.user.js#L14762) | [14762](../youtube-playback-plox.user.js#L14762) |
| `fn` | [`createFormField`](../youtube-playback-plox.user.js#L14770) | [14770](../youtube-playback-plox.user.js#L14770) |
| `fn` | [`renderFields`](../youtube-playback-plox.user.js#L14816) | [14816](../youtube-playback-plox.user.js#L14816) |
| `fn` | [`renderGeneralSettingSection`](../youtube-playback-plox.user.js#L14820) | [14820](../youtube-playback-plox.user.js#L14820) |
| `fn` | [`renderManualSavingOptionsSection`](../youtube-playback-plox.user.js#L14823) | [14823](../youtube-playback-plox.user.js#L14823) |
| `fn` | [`renderAutomaticSavingOptionsSection`](../youtube-playback-plox.user.js#L14839) | [14839](../youtube-playback-plox.user.js#L14839) |
| `fn` | [`renderNotificationSettingsSection`](../youtube-playback-plox.user.js#L14848) | [14848](../youtube-playback-plox.user.js#L14848) |
| `fn` | [`renderAutoCleanupSection`](../youtube-playback-plox.user.js#L14878) | [14878](../youtube-playback-plox.user.js#L14878) |
| `fn` | [`renderGitHubBackupSection`](../youtube-playback-plox.user.js#L14892) | [14892](../youtube-playback-plox.user.js#L14892) |
| `fn` | [`renderTabContent`](../youtube-playback-plox.user.js#L14896) | [14896](../youtube-playback-plox.user.js#L14896) |

## [⚙️ Settings UI](../youtube-playback-plox.user.js#L15034)
> [Line 15034](../youtube-playback-plox.user.js#L15034)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSettingsUI`](../youtube-playback-plox.user.js#L15037) | [15037](../youtube-playback-plox.user.js#L15037) |
| `fn` | [`closeModal`](../youtube-playback-plox.user.js#L15068) | [15068](../youtube-playback-plox.user.js#L15068) |
| `fn` | [`onSettingsKeyDown`](../youtube-playback-plox.user.js#L15090) | [15090](../youtube-playback-plox.user.js#L15090) |
| `fn` | [`updateAlertPreview`](../youtube-playback-plox.user.js#L15173) | [15173](../youtube-playback-plox.user.js#L15173) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15260) | [15260](../youtube-playback-plox.user.js#L15260) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15261) | [15261](../youtube-playback-plox.user.js#L15261) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15350) | [15350](../youtube-playback-plox.user.js#L15350) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15351) | [15351](../youtube-playback-plox.user.js#L15351) |
| `fn` | [`getInnerTubeClientVersion`](../youtube-playback-plox.user.js#L15383) | [15383](../youtube-playback-plox.user.js#L15383) |
| `fn` | [`idbDiag`](../youtube-playback-plox.user.js#L15412) | [15412](../youtube-playback-plox.user.js#L15412) |
| `fn` | [`safeModeActive`](../youtube-playback-plox.user.js#L15430) | [15430](../youtube-playback-plox.user.js#L15430) |
| `fn` | [`activeSessions`](../youtube-playback-plox.user.js#L15431) | [15431](../youtube-playback-plox.user.js#L15431) |

## [📢 Notify Seek or Progress](../youtube-playback-plox.user.js#L15545)
> [Line 15545](../youtube-playback-plox.user.js#L15545)

| Type | Name | Line |
|---|---|---|
| `fn` | [`notifySeekOrProgress`](../youtube-playback-plox.user.js#L15547) | [15547](../youtube-playback-plox.user.js#L15547) |

## [🎵 Video Selection](../youtube-playback-plox.user.js#L15603)
> [Line 15603](../youtube-playback-plox.user.js#L15603)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toggleManagementMode`](../youtube-playback-plox.user.js#L15618) | [15618](../youtube-playback-plox.user.js#L15618) |
| `fn` | [`buildSkipParts`](../youtube-playback-plox.user.js#L15637) | [15637](../youtube-playback-plox.user.js#L15637) |
| `fn` | [`updateFooterButtons`](../youtube-playback-plox.user.js#L15651) | [15651](../youtube-playback-plox.user.js#L15651) |
| `fn` | [`getCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15728) | [15728](../youtube-playback-plox.user.js#L15728) |
| `fn` | [`setCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15735) | [15735](../youtube-playback-plox.user.js#L15735) |
| `fn` | [`createFooterActionMenu`](../youtube-playback-plox.user.js#L15777) | [15777](../youtube-playback-plox.user.js#L15777) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L15807) | [15807](../youtube-playback-plox.user.js#L15807) |
| `fn` | [`closeMenu`](../youtube-playback-plox.user.js#L15811) | [15811](../youtube-playback-plox.user.js#L15811) |
| `fn` | [`openMenu`](../youtube-playback-plox.user.js#L15820) | [15820](../youtube-playback-plox.user.js#L15820) |
| `fn` | [`closeImportMenu`](../youtube-playback-plox.user.js#L15916) | [15916](../youtube-playback-plox.user.js#L15916) |
| `fn` | [`onImportOutsideClick`](../youtube-playback-plox.user.js#L15925) | [15925](../youtube-playback-plox.user.js#L15925) |
| `fn` | [`refreshPlaylistState`](../youtube-playback-plox.user.js#L16327) | [16327](../youtube-playback-plox.user.js#L16327) |
| `fn` | [`updateManagementFooterState`](../youtube-playback-plox.user.js#L16389) | [16389](../youtube-playback-plox.user.js#L16389) |
| `fn` | [`togglePlaylistCreationMode`](../youtube-playback-plox.user.js#L16419) | [16419](../youtube-playback-plox.user.js#L16419) |
| `fn` | [`copyToClipboard`](../youtube-playback-plox.user.js#L16438) | [16438](../youtube-playback-plox.user.js#L16438) |
| `fn` | [`showSuccess`](../youtube-playback-plox.user.js#L16451) | [16451](../youtube-playback-plox.user.js#L16451) |
| `fn` | [`syncSelectionCheckboxes`](../youtube-playback-plox.user.js#L16532) | [16532](../youtube-playback-plox.user.js#L16532) |
| `fn` | [`createClearSelectionButton`](../youtube-playback-plox.user.js#L16545) | [16545](../youtube-playback-plox.user.js#L16545) |
| `fn` | [`toggleVideoSelection`](../youtube-playback-plox.user.js#L16563) | [16563](../youtube-playback-plox.user.js#L16563) |

## [📺 Video Observer & Processing Manager](../youtube-playback-plox.user.js#L16595)
> [Line 16595](../youtube-playback-plox.user.js#L16595)

| Type | Name | Line |
|---|---|---|
| `fn` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16601) | [16601](../youtube-playback-plox.user.js#L16601) |
| `module` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16601) | [16601](../youtube-playback-plox.user.js#L16601) |
| `fn` | [`isMiniplayerBlockingPreview`](../youtube-playback-plox.user.js#L16602) | [16602](../youtube-playback-plox.user.js#L16602) |
| `module` | [`CONTEXTS`](../youtube-playback-plox.user.js#L16611) | [16611](../youtube-playback-plox.user.js#L16611) |
| `fn` | [`getContextRoot`](../youtube-playback-plox.user.js#L16626) | [16626](../youtube-playback-plox.user.js#L16626) |
| `fn` | [`getContextRoots`](../youtube-playback-plox.user.js#L16659) | [16659](../youtube-playback-plox.user.js#L16659) |
| `fn` | [`computeContextScore`](../youtube-playback-plox.user.js#L16681) | [16681](../youtube-playback-plox.user.js#L16681) |
| `fn` | [`resolveContext`](../youtube-playback-plox.user.js#L16698) | [16698](../youtube-playback-plox.user.js#L16698) |
| `fn` | [`getIneligibilityReason`](../youtube-playback-plox.user.js#L16733) | [16733](../youtube-playback-plox.user.js#L16733) |
| `fn` | [`canProcessContext`](../youtube-playback-plox.user.js#L16758) | [16758](../youtube-playback-plox.user.js#L16758) |
| `fn` | [`isContextLocked`](../youtube-playback-plox.user.js#L16760) | [16760](../youtube-playback-plox.user.js#L16760) |
| `fn` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16784) | [16784](../youtube-playback-plox.user.js#L16784) |
| `module` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16784) | [16784](../youtube-playback-plox.user.js#L16784) |
| `fn` | [`emit`](../youtube-playback-plox.user.js#L16786) | [16786](../youtube-playback-plox.user.js#L16786) |
| `fn` | [`logRoutingDecision`](../youtube-playback-plox.user.js#L16809) | [16809](../youtube-playback-plox.user.js#L16809) |
| `fn` | [`shouldDropVideoEvent`](../youtube-playback-plox.user.js#L16818) | [16818](../youtube-playback-plox.user.js#L16818) |
| `fn` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16827) | [16827](../youtube-playback-plox.user.js#L16827) |
| `module` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16827) | [16827](../youtube-playback-plox.user.js#L16827) |
| `fn` | [`prune`](../youtube-playback-plox.user.js#L16838) | [16838](../youtube-playback-plox.user.js#L16838) |
| `fn` | [`getTotal`](../youtube-playback-plox.user.js#L16843) | [16843](../youtube-playback-plox.user.js#L16843) |
| `fn` | [`track`](../youtube-playback-plox.user.js#L16848) | [16848](../youtube-playback-plox.user.js#L16848) |
| `fn` | [`note`](../youtube-playback-plox.user.js#L16868) | [16868](../youtube-playback-plox.user.js#L16868) |
| `fn` | [`maybeExit`](../youtube-playback-plox.user.js#L16872) | [16872](../youtube-playback-plox.user.js#L16872) |
| `fn` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16890) | [16890](../youtube-playback-plox.user.js#L16890) |
| `module` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16890) | [16890](../youtube-playback-plox.user.js#L16890) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L16892) | [16892](../youtube-playback-plox.user.js#L16892) |
| `fn` | [`ensureForSession`](../youtube-playback-plox.user.js#L16900) | [16900](../youtube-playback-plox.user.js#L16900) |

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16954)
> [Line 16954](../youtube-playback-plox.user.js#L16954)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16967) | [16967](../youtube-playback-plox.user.js#L16967) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16967) | [16967](../youtube-playback-plox.user.js#L16967) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L16989) | [16989](../youtube-playback-plox.user.js#L16989) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L17009) | [17009](../youtube-playback-plox.user.js#L17009) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L17037) | [17037](../youtube-playback-plox.user.js#L17037) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L17084) | [17084](../youtube-playback-plox.user.js#L17084) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L17117) | [17117](../youtube-playback-plox.user.js#L17117) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L17139) | [17139](../youtube-playback-plox.user.js#L17139) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17159) | [17159](../youtube-playback-plox.user.js#L17159) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17215) | [17215](../youtube-playback-plox.user.js#L17215) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17283) | [17283](../youtube-playback-plox.user.js#L17283) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17293) | [17293](../youtube-playback-plox.user.js#L17293) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17304) | [17304](../youtube-playback-plox.user.js#L17304) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17336) | [17336](../youtube-playback-plox.user.js#L17336) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17384) | [17384](../youtube-playback-plox.user.js#L17384) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17395) | [17395](../youtube-playback-plox.user.js#L17395) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17419) | [17419](../youtube-playback-plox.user.js#L17419) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17545) | [17545](../youtube-playback-plox.user.js#L17545) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17769) | [17769](../youtube-playback-plox.user.js#L17769) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17810) | [17810](../youtube-playback-plox.user.js#L17810) |

## [Processing Functions](../youtube-playback-plox.user.js#L17840)
> [Line 17840](../youtube-playback-plox.user.js#L17840)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17857) | [17857](../youtube-playback-plox.user.js#L17857) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17883) | [17883](../youtube-playback-plox.user.js#L17883) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17927) | [17927](../youtube-playback-plox.user.js#L17927) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17954) | [17954](../youtube-playback-plox.user.js#L17954) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17964) | [17964](../youtube-playback-plox.user.js#L17964) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17964) | [17964](../youtube-playback-plox.user.js#L17964) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17984) | [17984](../youtube-playback-plox.user.js#L17984) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L17989) | [17989](../youtube-playback-plox.user.js#L17989) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L17994) | [17994](../youtube-playback-plox.user.js#L17994) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L18001) | [18001](../youtube-playback-plox.user.js#L18001) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L18007) | [18007](../youtube-playback-plox.user.js#L18007) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L18025) | [18025](../youtube-playback-plox.user.js#L18025) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L18123) | [18123](../youtube-playback-plox.user.js#L18123) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18187) | [18187](../youtube-playback-plox.user.js#L18187) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18233) | [18233](../youtube-playback-plox.user.js#L18233) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18265) | [18265](../youtube-playback-plox.user.js#L18265) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18284) | [18284](../youtube-playback-plox.user.js#L18284) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18288) | [18288](../youtube-playback-plox.user.js#L18288) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18301) | [18301](../youtube-playback-plox.user.js#L18301) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18318) | [18318](../youtube-playback-plox.user.js#L18318) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18329) | [18329](../youtube-playback-plox.user.js#L18329) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18341) | [18341](../youtube-playback-plox.user.js#L18341) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18374) | [18374](../youtube-playback-plox.user.js#L18374) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18388) | [18388](../youtube-playback-plox.user.js#L18388) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18463) | [18463](../youtube-playback-plox.user.js#L18463) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18488) | [18488](../youtube-playback-plox.user.js#L18488) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18497) | [18497](../youtube-playback-plox.user.js#L18497) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18528) | [18528](../youtube-playback-plox.user.js#L18528) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18538) | [18538](../youtube-playback-plox.user.js#L18538) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18677) | [18677](../youtube-playback-plox.user.js#L18677) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18702) | [18702](../youtube-playback-plox.user.js#L18702) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18836) | [18836](../youtube-playback-plox.user.js#L18836) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L19047) | [19047](../youtube-playback-plox.user.js#L19047) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L19160) | [19160](../youtube-playback-plox.user.js#L19160) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19275) | [19275](../youtube-playback-plox.user.js#L19275) |

## [PlaybackController](../youtube-playback-plox.user.js#L19330)
> [Line 19330](../youtube-playback-plox.user.js#L19330)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19345) | [19345](../youtube-playback-plox.user.js#L19345) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19371) | [19371](../youtube-playback-plox.user.js#L19371) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19426) | [19426](../youtube-playback-plox.user.js#L19426) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19443) | [19443](../youtube-playback-plox.user.js#L19443) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19467) | [19467](../youtube-playback-plox.user.js#L19467) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19468) | [19468](../youtube-playback-plox.user.js#L19468) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19469) | [19469](../youtube-playback-plox.user.js#L19469) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19470) | [19470](../youtube-playback-plox.user.js#L19470) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19476) | [19476](../youtube-playback-plox.user.js#L19476) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19480) | [19480](../youtube-playback-plox.user.js#L19480) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19489) | [19489](../youtube-playback-plox.user.js#L19489) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19707) | [19707](../youtube-playback-plox.user.js#L19707) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19722) | [19722](../youtube-playback-plox.user.js#L19722) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19877) | [19877](../youtube-playback-plox.user.js#L19877) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L20028)
> [Line 20028](../youtube-playback-plox.user.js#L20028)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L20065) | [20065](../youtube-playback-plox.user.js#L20065) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L20080) | [20080](../youtube-playback-plox.user.js#L20080) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L20120) | [20120](../youtube-playback-plox.user.js#L20120) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L20133) | [20133](../youtube-playback-plox.user.js#L20133) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L20143) | [20143](../youtube-playback-plox.user.js#L20143) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20188) | [20188](../youtube-playback-plox.user.js#L20188) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20577)
> [Line 20577](../youtube-playback-plox.user.js#L20577)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20595) | [20595](../youtube-playback-plox.user.js#L20595) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20606) | [20606](../youtube-playback-plox.user.js#L20606) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20682) | [20682](../youtube-playback-plox.user.js#L20682) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20698) | [20698](../youtube-playback-plox.user.js#L20698) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20706) | [20706](../youtube-playback-plox.user.js#L20706) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20723) | [20723](../youtube-playback-plox.user.js#L20723) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20726) | [20726](../youtube-playback-plox.user.js#L20726) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20779)
> [Line 20779](../youtube-playback-plox.user.js#L20779)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20788) | [20788](../youtube-playback-plox.user.js#L20788) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20791) | [20791](../youtube-playback-plox.user.js#L20791) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20836) | [20836](../youtube-playback-plox.user.js#L20836) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20839) | [20839](../youtube-playback-plox.user.js#L20839) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20845) | [20845](../youtube-playback-plox.user.js#L20845) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20866) | [20866](../youtube-playback-plox.user.js#L20866) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L20987) | [20987](../youtube-playback-plox.user.js#L20987) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L21042) | [21042](../youtube-playback-plox.user.js#L21042) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L21067)
> [Line 21067](../youtube-playback-plox.user.js#L21067)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L21095) | [21095](../youtube-playback-plox.user.js#L21095) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L21109) | [21109](../youtube-playback-plox.user.js#L21109) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21175) | [21175](../youtube-playback-plox.user.js#L21175) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21198)
> [Line 21198](../youtube-playback-plox.user.js#L21198)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21205) | [21205](../youtube-playback-plox.user.js#L21205) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21217) | [21217](../youtube-playback-plox.user.js#L21217) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21221) | [21221](../youtube-playback-plox.user.js#L21221) |
| `fn` | [`updateStatsBar`](../youtube-playback-plox.user.js#L21240) | [21240](../youtube-playback-plox.user.js#L21240) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21273) | [21273](../youtube-playback-plox.user.js#L21273) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21334) | [21334](../youtube-playback-plox.user.js#L21334) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21359) | [21359](../youtube-playback-plox.user.js#L21359) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21391) | [21391](../youtube-playback-plox.user.js#L21391) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21435) | [21435](../youtube-playback-plox.user.js#L21435) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21447) | [21447](../youtube-playback-plox.user.js#L21447) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21468) | [21468](../youtube-playback-plox.user.js#L21468) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21498) | [21498](../youtube-playback-plox.user.js#L21498) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21528) | [21528](../youtube-playback-plox.user.js#L21528) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21549) | [21549](../youtube-playback-plox.user.js#L21549) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21572) | [21572](../youtube-playback-plox.user.js#L21572) |
| `fn` | [`releaseLoadingState`](../youtube-playback-plox.user.js#L21598) | [21598](../youtube-playback-plox.user.js#L21598) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21617) | [21617](../youtube-playback-plox.user.js#L21617) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21689) | [21689](../youtube-playback-plox.user.js#L21689) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21702) | [21702](../youtube-playback-plox.user.js#L21702) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21716) | [21716](../youtube-playback-plox.user.js#L21716) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21731) | [21731](../youtube-playback-plox.user.js#L21731) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21764) | [21764](../youtube-playback-plox.user.js#L21764) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21769) | [21769](../youtube-playback-plox.user.js#L21769) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21855) | [21855](../youtube-playback-plox.user.js#L21855) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21866) | [21866](../youtube-playback-plox.user.js#L21866) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21946) | [21946](../youtube-playback-plox.user.js#L21946) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21963) | [21963](../youtube-playback-plox.user.js#L21963) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L21991) | [21991](../youtube-playback-plox.user.js#L21991) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L22126)
> [Line 22126](../youtube-playback-plox.user.js#L22126)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L22129) | [22129](../youtube-playback-plox.user.js#L22129) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L22144) | [22144](../youtube-playback-plox.user.js#L22144) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22155)
> [Line 22155](../youtube-playback-plox.user.js#L22155)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22158) | [22158](../youtube-playback-plox.user.js#L22158) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22296) | [22296](../youtube-playback-plox.user.js#L22296) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22306) | [22306](../youtube-playback-plox.user.js#L22306) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22376) | [22376](../youtube-playback-plox.user.js#L22376) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22385) | [22385](../youtube-playback-plox.user.js#L22385) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22416)
> [Line 22416](../youtube-playback-plox.user.js#L22416)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22425) | [22425](../youtube-playback-plox.user.js#L22425) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22452) | [22452](../youtube-playback-plox.user.js#L22452) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22465) | [22465](../youtube-playback-plox.user.js#L22465) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22469) | [22469](../youtube-playback-plox.user.js#L22469) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22535) | [22535](../youtube-playback-plox.user.js#L22535) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22557) | [22557](../youtube-playback-plox.user.js#L22557) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22590) | [22590](../youtube-playback-plox.user.js#L22590) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22619) | [22619](../youtube-playback-plox.user.js#L22619) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22660) | [22660](../youtube-playback-plox.user.js#L22660) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22708) | [22708](../youtube-playback-plox.user.js#L22708) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22714) | [22714](../youtube-playback-plox.user.js#L22714) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22733) | [22733](../youtube-playback-plox.user.js#L22733) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22767) | [22767](../youtube-playback-plox.user.js#L22767) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22819) | [22819](../youtube-playback-plox.user.js#L22819) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22834) | [22834](../youtube-playback-plox.user.js#L22834) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22875) | [22875](../youtube-playback-plox.user.js#L22875) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22908) | [22908](../youtube-playback-plox.user.js#L22908) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22914) | [22914](../youtube-playback-plox.user.js#L22914) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22930) | [22930](../youtube-playback-plox.user.js#L22930) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22940) | [22940](../youtube-playback-plox.user.js#L22940) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22948) | [22948](../youtube-playback-plox.user.js#L22948) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22953) | [22953](../youtube-playback-plox.user.js#L22953) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22960) | [22960](../youtube-playback-plox.user.js#L22960) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22963) | [22963](../youtube-playback-plox.user.js#L22963) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22967) | [22967](../youtube-playback-plox.user.js#L22967) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L23013) | [23013](../youtube-playback-plox.user.js#L23013) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L23013) | [23013](../youtube-playback-plox.user.js#L23013) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L23027) | [23027](../youtube-playback-plox.user.js#L23027) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23301) | [23301](../youtube-playback-plox.user.js#L23301) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23302) | [23302](../youtube-playback-plox.user.js#L23302) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23334) | [23334](../youtube-playback-plox.user.js#L23334) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23351) | [23351](../youtube-playback-plox.user.js#L23351) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23352) | [23352](../youtube-playback-plox.user.js#L23352) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23368) | [23368](../youtube-playback-plox.user.js#L23368) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23369) | [23369](../youtube-playback-plox.user.js#L23369) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23418) | [23418](../youtube-playback-plox.user.js#L23418) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23449) | [23449](../youtube-playback-plox.user.js#L23449) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23488) | [23488](../youtube-playback-plox.user.js#L23488) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23510) | [23510](../youtube-playback-plox.user.js#L23510) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23544) | [23544](../youtube-playback-plox.user.js#L23544) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23567) | [23567](../youtube-playback-plox.user.js#L23567) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23581) | [23581](../youtube-playback-plox.user.js#L23581) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23727) | [23727](../youtube-playback-plox.user.js#L23727) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23877) | [23877](../youtube-playback-plox.user.js#L23877) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23933) | [23933](../youtube-playback-plox.user.js#L23933) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23942) | [23942](../youtube-playback-plox.user.js#L23942) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23943) | [23943](../youtube-playback-plox.user.js#L23943) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23949) | [23949](../youtube-playback-plox.user.js#L23949) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23964) | [23964](../youtube-playback-plox.user.js#L23964) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L23999) | [23999](../youtube-playback-plox.user.js#L23999) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L24016) | [24016](../youtube-playback-plox.user.js#L24016) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L24065) | [24065](../youtube-playback-plox.user.js#L24065) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L24112) | [24112](../youtube-playback-plox.user.js#L24112) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L24126) | [24126](../youtube-playback-plox.user.js#L24126) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24355) | [24355](../youtube-playback-plox.user.js#L24355) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24378) | [24378](../youtube-playback-plox.user.js#L24378) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24379) | [24379](../youtube-playback-plox.user.js#L24379) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24437)
> [Line 24437](../youtube-playback-plox.user.js#L24437)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24456) | [24456](../youtube-playback-plox.user.js#L24456) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24457) | [24457](../youtube-playback-plox.user.js#L24457) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24486) | [24486](../youtube-playback-plox.user.js#L24486) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24501) | [24501](../youtube-playback-plox.user.js#L24501) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24521) | [24521](../youtube-playback-plox.user.js#L24521) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24705) | [24705](../youtube-playback-plox.user.js#L24705) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24708) | [24708](../youtube-playback-plox.user.js#L24708) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24721) | [24721](../youtube-playback-plox.user.js#L24721) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24789)
> [Line 24789](../youtube-playback-plox.user.js#L24789)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24798) | [24798](../youtube-playback-plox.user.js#L24798) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24808) | [24808](../youtube-playback-plox.user.js#L24808) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24821) | [24821](../youtube-playback-plox.user.js#L24821) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24847)
> [Line 24847](../youtube-playback-plox.user.js#L24847)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24856) | [24856](../youtube-playback-plox.user.js#L24856) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24878) | [24878](../youtube-playback-plox.user.js#L24878) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24905) | [24905](../youtube-playback-plox.user.js#L24905) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L25126) | [25126](../youtube-playback-plox.user.js#L25126) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L25146) | [25146](../youtube-playback-plox.user.js#L25146) |

## [🚀 Init](../youtube-playback-plox.user.js#L25350)
> [Line 25350](../youtube-playback-plox.user.js#L25350)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25363) | [25363](../youtube-playback-plox.user.js#L25363) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25387) | [25387](../youtube-playback-plox.user.js#L25387) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25795) | [25795](../youtube-playback-plox.user.js#L25795) |

