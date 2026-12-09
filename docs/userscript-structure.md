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
27. [🎨 Theme](#theme) - [line 5766](../youtube-playback-plox.user.js#L5766)
28. [🎨 SVG Icons](#svg-icons) - [line 5869](../youtube-playback-plox.user.js#L5869)
29. [🎨 Progress Bar Style](#progress-bar-style) - [line 6031](../youtube-playback-plox.user.js#L6031)
30. [💾 Storage + Settings](#storage-settings) - [line 6583](../youtube-playback-plox.user.js#L6583)
31. [📢 Ad Caches](#ad-caches) - [line 9564](../youtube-playback-plox.user.js#L9564)
32. [📢 Ad Detector](#ad-detector) - [line 9592](../youtube-playback-plox.user.js#L9592)
33. [🎯 VirtualScroller](#virtualscroller) - [line 9789](../youtube-playback-plox.user.js#L9789)
34. [📤 Import/Export JSON](#importexport-json) - [line 10303](../youtube-playback-plox.user.js#L10303)
35. [☁️ GitHub Backup](#github-backup) - [line 10921](../youtube-playback-plox.user.js#L10921)
36. [📤 Import/Export FreeTube options](#importexport-freetube-options) - [line 11464](../youtube-playback-plox.user.js#L11464)
37. [🔄 Normalize Video Data](#normalize-video-data) - [line 11646](../youtube-playback-plox.user.js#L11646)
38. [🔄 Convert To FreeTube](#convert-to-freetube) - [line 11748](../youtube-playback-plox.user.js#L11748)
39. [Parse FreeTube DB](#parse-freetube-db) - [line 11839](../youtube-playback-plox.user.js#L11839)
40. [🔄 Convert From FreeTube](#convert-from-freetube) - [line 11932](../youtube-playback-plox.user.js#L11932)
41. [⬆ Export To FreeTube](#export-to-freetube) - [line 11962](../youtube-playback-plox.user.js#L11962)
42. [⬇ Import From FreeTube](#import-from-freetube) - [line 12006](../youtube-playback-plox.user.js#L12006)
43. [🔄 Insert Completion Event](#insert-completion-event) - [line 12072](../youtube-playback-plox.user.js#L12072)
44. [💾 Save Video Generic](#save-video-generic) - [line 12119](../youtube-playback-plox.user.js#L12119)
45. [📺 Helpers](#helpers) - [line 12386](../youtube-playback-plox.user.js#L12386)
46. [📺 Gets saved video data](#gets-saved-video-data) - [line 12389](../youtube-playback-plox.user.js#L12389)
47. [📺 Get Player Video ID](#get-player-video-id) - [line 12446](../youtube-playback-plox.user.js#L12446)
48. [📺 Get YouTube Page Type](#get-youtube-page-type) - [line 12536](../youtube-playback-plox.user.js#L12536)
49. [YouTube Resource URL Parser](#youtube-resource-url-parser) - [line 12741](../youtube-playback-plox.user.js#L12741)
50. [📺 Get YouTube Video ID from URL](#get-youtube-video-id-from-url) - [line 12958](../youtube-playback-plox.user.js#L12958)
51. [📺 Get YouTube Video Context from URL](#get-youtube-video-context-from-url) - [line 12980](../youtube-playback-plox.user.js#L12980)
52. [📺 Get YouTube Playlist ID from URL](#get-youtube-playlist-id-from-url) - [line 13008](../youtube-playback-plox.user.js#L13008)
53. [📺 get Playlist Name](#get-playlist-name) - [line 13053](../youtube-playback-plox.user.js#L13053)
54. [🕒 Time Display](#time-display) - [line 13353](../youtube-playback-plox.user.js#L13353)
55. [🖼️ Display Button Helpers](#display-button-helpers) - [line 13399](../youtube-playback-plox.user.js#L13399)
56. [🍞 Toasts](#toasts) - [line 14360](../youtube-playback-plox.user.js#L14360)
57. [⚙️ Settings UI Rendering Helpers](#settings-ui-rendering-helpers) - [line 14677](../youtube-playback-plox.user.js#L14677)
58. [🗂️ Settings Schema - Data-Driven UI](#settings-schema---data-driven-ui) - [line 14724](../youtube-playback-plox.user.js#L14724)
59. [⚙️ Settings UI](#settings-ui) - [line 15042](../youtube-playback-plox.user.js#L15042)
60. [📢 Notify Seek or Progress](#notify-seek-or-progress) - [line 15553](../youtube-playback-plox.user.js#L15553)
61. [🎵 Video Selection](#video-selection) - [line 15611](../youtube-playback-plox.user.js#L15611)
62. [📺 Video Observer & Processing Manager](#video-observer-processing-manager) - [line 16603](../youtube-playback-plox.user.js#L16603)
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16962](../youtube-playback-plox.user.js#L16962)
64. [Processing Functions](#processing-functions) - [line 17848](../youtube-playback-plox.user.js#L17848)
65. [PlaybackController](#playbackcontroller) - [line 19338](../youtube-playback-plox.user.js#L19338)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 20036](../youtube-playback-plox.user.js#L20036)
67. [📂 Sort UI](#sort-ui) - [line 20585](../youtube-playback-plox.user.js#L20585)
68. [📂 Filters UI](#filters-ui) - [line 20787](../youtube-playback-plox.user.js#L20787)
69. [📂 Video List UI](#video-list-ui) - [line 21075](../youtube-playback-plox.user.js#L21075)
70. [📁 Update Video List](#update-video-list) - [line 21206](../youtube-playback-plox.user.js#L21206)
71. [🔘 Floating Button](#floating-button) - [line 22142](../youtube-playback-plox.user.js#L22142)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22171](../youtube-playback-plox.user.js#L22171)
73. [📂 Video Entry](#video-entry) - [line 22432](../youtube-playback-plox.user.js#L22432)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24453](../youtube-playback-plox.user.js#L24453)
75. [⚙️ Menu Commands](#menu-commands) - [line 24805](../youtube-playback-plox.user.js#L24805)
76. [🔄 Data Migration](#data-migration) - [line 24863](../youtube-playback-plox.user.js#L24863)
77. [🚀 Init](#init) - [line 25366](../youtube-playback-plox.user.js#L25366)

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

## [🎨 Theme](../youtube-playback-plox.user.js#L5766)
> [Line 5766](../youtube-playback-plox.user.js#L5766)

| Type | Name | Line |
|---|---|---|
| `fn` | [`computeYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5781) | [5781](../youtube-playback-plox.user.js#L5781) |
| `fn` | [`isYouTubeDarkTheme`](../youtube-playback-plox.user.js#L5799) | [5799](../youtube-playback-plox.user.js#L5799) |
| `fn` | [`applyTheme`](../youtube-playback-plox.user.js#L5813) | [5813](../youtube-playback-plox.user.js#L5813) |
| `fn` | [`observeThemeChanges`](../youtube-playback-plox.user.js#L5829) | [5829](../youtube-playback-plox.user.js#L5829) |
| `fn` | [`cleanupThemeObserver`](../youtube-playback-plox.user.js#L5852) | [5852](../youtube-playback-plox.user.js#L5852) |
| `fn` | [`cleanupGlobalListeners`](../youtube-playback-plox.user.js#L5863) | [5863](../youtube-playback-plox.user.js#L5863) |

## [🎨 SVG Icons](../youtube-playback-plox.user.js#L5869)
> [Line 5869](../youtube-playback-plox.user.js#L5869)

_No relevant functions or constants detected._

## [🎨 Progress Bar Style](../youtube-playback-plox.user.js#L6031)
> [Line 6031](../youtube-playback-plox.user.js#L6031)

| Type | Name | Line |
|---|---|---|
| `fn` | [`clearAllProgressGradientState`](../youtube-playback-plox.user.js#L6043) | [6043](../youtube-playback-plox.user.js#L6043) |
| `fn` | [`syncProgressGradientStateForContainer`](../youtube-playback-plox.user.js#L6059) | [6059](../youtube-playback-plox.user.js#L6059) |
| `fn` | [`resolvePlayerRootForGradient`](../youtube-playback-plox.user.js#L6082) | [6082](../youtube-playback-plox.user.js#L6082) |
| `fn` | [`clearProgressColorFromPlayerRoot`](../youtube-playback-plox.user.js#L6093) | [6093](../youtube-playback-plox.user.js#L6093) |
| `fn` | [`applyProgressColorToPlayerRoot`](../youtube-playback-plox.user.js#L6113) | [6113](../youtube-playback-plox.user.js#L6113) |
| `fn` | [`applyProgressColorToShortsSurfaces`](../youtube-playback-plox.user.js#L6137) | [6137](../youtube-playback-plox.user.js#L6137) |
| `fn` | [`repaintWatchProgressBarFromActivePlayer`](../youtube-playback-plox.user.js#L6157) | [6157](../youtube-playback-plox.user.js#L6157) |
| `fn` | [`scheduleProgressBarGradientRepaint`](../youtube-playback-plox.user.js#L6179) | [6179](../youtube-playback-plox.user.js#L6179) |
| `fn` | [`isCurrentSession`](../youtube-playback-plox.user.js#L6181) | [6181](../youtube-playback-plox.user.js#L6181) |
| `fn` | [`paint`](../youtube-playback-plox.user.js#L6188) | [6188](../youtube-playback-plox.user.js#L6188) |
| `fn` | [`isLivePlaybackForGradient`](../youtube-playback-plox.user.js#L6221) | [6221](../youtube-playback-plox.user.js#L6221) |
| `fn` | [`updateProgressBarGradient`](../youtube-playback-plox.user.js#L6258) | [6258](../youtube-playback-plox.user.js#L6258) |
| `fn` | [`refreshProgressBarGradientForSession`](../youtube-playback-plox.user.js#L6345) | [6345](../youtube-playback-plox.user.js#L6345) |
| `fn` | [`resetProgressBarGradient`](../youtube-playback-plox.user.js#L6370) | [6370](../youtube-playback-plox.user.js#L6370) |
| `fn` | [`injectProgressBarCSS`](../youtube-playback-plox.user.js#L6402) | [6402](../youtube-playback-plox.user.js#L6402) |
| `fn` | [`getProgressColor`](../youtube-playback-plox.user.js#L6532) | [6532](../youtube-playback-plox.user.js#L6532) |
| `fn` | [`ratio`](../youtube-playback-plox.user.js#L6560) | [6560](../youtube-playback-plox.user.js#L6560) |
| `fn` | [`getProgressColorForText`](../youtube-playback-plox.user.js#L6569) | [6569](../youtube-playback-plox.user.js#L6569) |

## [💾 Storage + Settings](../youtube-playback-plox.user.js#L6583)
> [Line 6583](../youtube-playback-plox.user.js#L6583)

| Type | Name | Line |
|---|---|---|
| `fn` | [`boundedSetAdd`](../youtube-playback-plox.user.js#L6624) | [6624](../youtube-playback-plox.user.js#L6624) |
| `fn` | [`markLocalDeletion`](../youtube-playback-plox.user.js#L6637) | [6637](../youtube-playback-plox.user.js#L6637) |
| `fn` | [`rememberGMFallbackKey`](../youtube-playback-plox.user.js#L6648) | [6648](../youtube-playback-plox.user.js#L6648) |
| `fn` | [`rememberGMTombstone`](../youtube-playback-plox.user.js#L6659) | [6659](../youtube-playback-plox.user.js#L6659) |
| `fn` | [`bumpStorageKeyRevision`](../youtube-playback-plox.user.js#L6674) | [6674](../youtube-playback-plox.user.js#L6674) |
| `fn` | [`getStorageRevisionSnapshot`](../youtube-playback-plox.user.js#L6687) | [6687](../youtube-playback-plox.user.js#L6687) |
| `fn` | [`storageRevisionChanged`](../youtube-playback-plox.user.js#L6700) | [6700](../youtube-playback-plox.user.js#L6700) |
| `fn` | [`storageRevisionRetryNeeded`](../youtube-playback-plox.user.js#L6715) | [6715](../youtube-playback-plox.user.js#L6715) |
| `fn` | [`invalidateSessionSavedData`](../youtube-playback-plox.user.js#L6794) | [6794](../youtube-playback-plox.user.js#L6794) |
| `fn` | [`broadcastStorageChange`](../youtube-playback-plox.user.js#L6814) | [6814](../youtube-playback-plox.user.js#L6814) |
| `fn` | [`StorageAsync`](../youtube-playback-plox.user.js#L6837) | [6837](../youtube-playback-plox.user.js#L6837) |
| `module` | [`StorageAsync`](../youtube-playback-plox.user.js#L6837) | [6837](../youtube-playback-plox.user.js#L6837) |
| `fn` | [`enqueueDurableOperation`](../youtube-playback-plox.user.js#L6867) | [6867](../youtube-playback-plox.user.js#L6867) |
| `fn` | [`hasDurableGMStorage`](../youtube-playback-plox.user.js#L6880) | [6880](../youtube-playback-plox.user.js#L6880) |
| `fn` | [`hasAnyGMStorageApi`](../youtube-playback-plox.user.js#L6890) | [6890](../youtube-playback-plox.user.js#L6890) |
| `fn` | [`waitForDurableMutations`](../youtube-playback-plox.user.js#L6903) | [6903](../youtube-playback-plox.user.js#L6903) |
| `fn` | [`canUseIDB`](../youtube-playback-plox.user.js#L6908) | [6908](../youtube-playback-plox.user.js#L6908) |
| `fn` | [`isStorageRecordError`](../youtube-playback-plox.user.js#L6915) | [6915](../youtube-playback-plox.user.js#L6915) |
| `fn` | [`isStorageProviderError`](../youtube-playback-plox.user.js#L6925) | [6925](../youtube-playback-plox.user.js#L6925) |
| `fn` | [`scheduleQuarantineNotice`](../youtube-playback-plox.user.js#L6935) | [6935](../youtube-playback-plox.user.js#L6935) |
| `fn` | [`registerQuarantinedRecord`](../youtube-playback-plox.user.js#L6973) | [6973](../youtube-playback-plox.user.js#L6973) |
| `fn` | [`quarantineRecordError`](../youtube-playback-plox.user.js#L6995) | [6995](../youtube-playback-plox.user.js#L6995) |
| `fn` | [`getQuarantinedRecords`](../youtube-playback-plox.user.js#L7004) | [7004](../youtube-playback-plox.user.js#L7004) |
| `fn` | [`persistRepairedRows`](../youtube-playback-plox.user.js#L7015) | [7015](../youtube-playback-plox.user.js#L7015) |
| `fn` | [`buildStorageDamageReport`](../youtube-playback-plox.user.js#L7041) | [7041](../youtube-playback-plox.user.js#L7041) |
| `fn` | [`markIDBUnavailable`](../youtube-playback-plox.user.js#L7067) | [7067](../youtube-playback-plox.user.js#L7067) |
| `fn` | [`markIDBAvailable`](../youtube-playback-plox.user.js#L7072) | [7072](../youtube-playback-plox.user.js#L7072) |
| `fn` | [`pickNewerDurableRecord`](../youtube-playback-plox.user.js#L7083) | [7083](../youtube-playback-plox.user.js#L7083) |
| `fn` | [`getGMFallback`](../youtube-playback-plox.user.js#L7097) | [7097](../youtube-playback-plox.user.js#L7097) |
| `fn` | [`parseStoredRecord`](../youtube-playback-plox.user.js#L7126) | [7126](../youtube-playback-plox.user.js#L7126) |
| `fn` | [`setGMFallback`](../youtube-playback-plox.user.js#L7153) | [7153](../youtube-playback-plox.user.js#L7153) |
| `fn` | [`setGMFallbackNewestWins`](../youtube-playback-plox.user.js#L7167) | [7167](../youtube-playback-plox.user.js#L7167) |
| `fn` | [`deleteGMFallback`](../youtube-playback-plox.user.js#L7190) | [7190](../youtube-playback-plox.user.js#L7190) |
| `fn` | [`reconcileGMFallbackAfterIDB`](../youtube-playback-plox.user.js#L7227) | [7227](../youtube-playback-plox.user.js#L7227) |
| `fn` | [`reconcileGMFallbacksAfterIDB`](../youtube-playback-plox.user.js#L7318) | [7318](../youtube-playback-plox.user.js#L7318) |
| `fn` | [`initialize`](../youtube-playback-plox.user.js#L7402) | [7402](../youtube-playback-plox.user.js#L7402) |
| `fn` | [`get`](../youtube-playback-plox.user.js#L7467) | [7467](../youtube-playback-plox.user.js#L7467) |
| `fn` | [`set`](../youtube-playback-plox.user.js#L7669) | [7669](../youtube-playback-plox.user.js#L7669) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7673) | [7673](../youtube-playback-plox.user.js#L7673) |
| `fn` | [`setMany`](../youtube-playback-plox.user.js#L7764) | [7764](../youtube-playback-plox.user.js#L7764) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7775) | [7775](../youtube-playback-plox.user.js#L7775) |
| `fn` | [`deleteGMFallbackIfUnchanged`](../youtube-playback-plox.user.js#L7936) | [7936](../youtube-playback-plox.user.js#L7936) |
| `fn` | [`del`](../youtube-playback-plox.user.js#L7959) | [7959](../youtube-playback-plox.user.js#L7959) |
| `fn` | [`assertCommitAllowed`](../youtube-playback-plox.user.js#L7962) | [7962](../youtube-playback-plox.user.js#L7962) |
| `fn` | [`repairQuarantinedRecords`](../youtube-playback-plox.user.js#L8101) | [8101](../youtube-playback-plox.user.js#L8101) |
| `fn` | [`purgeQuarantinedRecords`](../youtube-playback-plox.user.js#L8152) | [8152](../youtube-playback-plox.user.js#L8152) |
| `fn` | [`keys`](../youtube-playback-plox.user.js#L8218) | [8218](../youtube-playback-plox.user.js#L8218) |
| `fn` | [`rawKeys`](../youtube-playback-plox.user.js#L8282) | [8282](../youtube-playback-plox.user.js#L8282) |
| `fn` | [`getCompleteVideoSnapshot`](../youtube-playback-plox.user.js#L8348) | [8348](../youtube-playback-plox.user.js#L8348) |
| `fn` | [`getBackendInfo`](../youtube-playback-plox.user.js#L8525) | [8525](../youtube-playback-plox.user.js#L8525) |
| `fn` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8554) | [8554](../youtube-playback-plox.user.js#L8554) |
| `module` | [`IndexedDBAdapter`](../youtube-playback-plox.user.js#L8554) | [8554](../youtube-playback-plox.user.js#L8554) |
| `fn` | [`openDatabase`](../youtube-playback-plox.user.js#L8562) | [8562](../youtube-playback-plox.user.js#L8562) |
| `fn` | [`failOpen`](../youtube-playback-plox.user.js#L8568) | [8568](../youtube-playback-plox.user.js#L8568) |
| `fn` | [`runInStore`](../youtube-playback-plox.user.js#L8629) | [8629](../youtube-playback-plox.user.js#L8629) |
| `fn` | [`enqueue`](../youtube-playback-plox.user.js#L8654) | [8654](../youtube-playback-plox.user.js#L8654) |
| `fn` | [`describeStoredValueType`](../youtube-playback-plox.user.js#L8670) | [8670](../youtube-playback-plox.user.js#L8670) |
| `fn` | [`isEmptyStoredValue`](../youtube-playback-plox.user.js#L8684) | [8684](../youtube-playback-plox.user.js#L8684) |
| `fn` | [`sanitizeToJsonSafe`](../youtube-playback-plox.user.js#L8705) | [8705](../youtube-playback-plox.user.js#L8705) |
| `fn` | [`attemptStoredValueRepair`](../youtube-playback-plox.user.js#L8752) | [8752](../youtube-playback-plox.user.js#L8752) |
| `fn` | [`sanitizeEntries`](../youtube-playback-plox.user.js#L8821) | [8821](../youtube-playback-plox.user.js#L8821) |
| `fn` | [`pushEntry`](../youtube-playback-plox.user.js#L8834) | [8834](../youtube-playback-plox.user.js#L8834) |
| `fn` | [`getAllEntries`](../youtube-playback-plox.user.js#L8939) | [8939](../youtube-playback-plox.user.js#L8939) |
| `fn` | [`repairEntries`](../youtube-playback-plox.user.js#L8951) | [8951](../youtube-playback-plox.user.js#L8951) |
| `fn` | [`putEntry`](../youtube-playback-plox.user.js#L8985) | [8985](../youtube-playback-plox.user.js#L8985) |
| `fn` | [`deleteEntry`](../youtube-playback-plox.user.js#L8989) | [8989](../youtube-playback-plox.user.js#L8989) |
| `fn` | [`bulkDelete`](../youtube-playback-plox.user.js#L8998) | [8998](../youtube-playback-plox.user.js#L8998) |
| `fn` | [`bulkPut`](../youtube-playback-plox.user.js#L9017) | [9017](../youtube-playback-plox.user.js#L9017) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L9044) | [9044](../youtube-playback-plox.user.js#L9044) |
| `fn` | [`diagnose`](../youtube-playback-plox.user.js#L9067) | [9067](../youtube-playback-plox.user.js#L9067) |
| `fn` | [`isNonVideoStorageKey`](../youtube-playback-plox.user.js#L9123) | [9123](../youtube-playback-plox.user.js#L9123) |
| `fn` | [`prefixKey`](../youtube-playback-plox.user.js#L9132) | [9132](../youtube-playback-plox.user.js#L9132) |
| `fn` | [`stripPrefix`](../youtube-playback-plox.user.js#L9133) | [9133](../youtube-playback-plox.user.js#L9133) |
| `fn` | [`hasPrefix`](../youtube-playback-plox.user.js#L9134) | [9134](../youtube-playback-plox.user.js#L9134) |
| `fn` | [`parseStoredObject`](../youtube-playback-plox.user.js#L9388) | [9388](../youtube-playback-plox.user.js#L9388) |
| `fn` | [`getSettings`](../youtube-playback-plox.user.js#L9398) | [9398](../youtube-playback-plox.user.js#L9398) |
| `fn` | [`getSettingsWithMeta`](../youtube-playback-plox.user.js#L9408) | [9408](../youtube-playback-plox.user.js#L9408) |
| `fn` | [`setSettings`](../youtube-playback-plox.user.js#L9426) | [9426](../youtube-playback-plox.user.js#L9426) |
| `fn` | [`normalizeSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9442) | [9442](../youtube-playback-plox.user.js#L9442) |
| `fn` | [`getSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9505) | [9505](../youtube-playback-plox.user.js#L9505) |
| `fn` | [`setSavedVideosModalSettings`](../youtube-playback-plox.user.js#L9523) | [9523](../youtube-playback-plox.user.js#L9523) |
| `fn` | [`getFilters`](../youtube-playback-plox.user.js#L9531) | [9531](../youtube-playback-plox.user.js#L9531) |
| `fn` | [`setFilters`](../youtube-playback-plox.user.js#L9548) | [9548](../youtube-playback-plox.user.js#L9548) |

## [📢 Ad Caches](../youtube-playback-plox.user.js#L9564)
> [Line 9564](../youtube-playback-plox.user.js#L9564)

_No relevant functions or constants detected._

## [📢 Ad Detector](../youtube-playback-plox.user.js#L9592)
> [Line 9592](../youtube-playback-plox.user.js#L9592)

| Type | Name | Line |
|---|---|---|
| `module` | [`AdDetector`](../youtube-playback-plox.user.js#L9594) | [9594](../youtube-playback-plox.user.js#L9594) |
| `fn` | [`check`](../youtube-playback-plox.user.js#L9645) | [9645](../youtube-playback-plox.user.js#L9645) |

## [🎯 VirtualScroller](../youtube-playback-plox.user.js#L9789)
> [Line 9789](../youtube-playback-plox.user.js#L9789)

| Type | Name | Line |
|---|---|---|
| `fn` | [`yieldToMainThread`](../youtube-playback-plox.user.js#L9798) | [9798](../youtube-playback-plox.user.js#L9798) |
| `class` | [`VirtualScroller`](../youtube-playback-plox.user.js#L9815) | [9815](../youtube-playback-plox.user.js#L9815) |

## [📤 Import/Export JSON](../youtube-playback-plox.user.js#L10303)
> [Line 10303](../youtube-playback-plox.user.js#L10303)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSyncData`](../youtube-playback-plox.user.js#L10312) | [10312](../youtube-playback-plox.user.js#L10312) |
| `fn` | [`exportDataToFile`](../youtube-playback-plox.user.js#L10343) | [10343](../youtube-playback-plox.user.js#L10343) |
| `fn` | [`exportStorageDamageReport`](../youtube-playback-plox.user.js#L10396) | [10396](../youtube-playback-plox.user.js#L10396) |
| `fn` | [`runStorageRepairFlow`](../youtube-playback-plox.user.js#L10435) | [10435](../youtube-playback-plox.user.js#L10435) |
| `fn` | [`renderStorageDamageNotice`](../youtube-playback-plox.user.js#L10502) | [10502](../youtube-playback-plox.user.js#L10502) |
| `fn` | [`copyExportDataToClipboard`](../youtube-playback-plox.user.js#L10563) | [10563](../youtube-playback-plox.user.js#L10563) |
| `fn` | [`mergeImportedVideoData`](../youtube-playback-plox.user.js#L10618) | [10618](../youtube-playback-plox.user.js#L10618) |
| `fn` | [`detectImportFormat`](../youtube-playback-plox.user.js#L10679) | [10679](../youtube-playback-plox.user.js#L10679) |
| `fn` | [`hasImportableRecords`](../youtube-playback-plox.user.js#L10693) | [10693](../youtube-playback-plox.user.js#L10693) |
| `fn` | [`looksLikeFreeTubeExport`](../youtube-playback-plox.user.js#L10710) | [10710](../youtube-playback-plox.user.js#L10710) |
| `fn` | [`parseImportPayload`](../youtube-playback-plox.user.js#L10723) | [10723](../youtube-playback-plox.user.js#L10723) |
| `fn` | [`createImportCommitGuard`](../youtube-playback-plox.user.js#L10762) | [10762](../youtube-playback-plox.user.js#L10762) |
| `fn` | [`commitImportedEntries`](../youtube-playback-plox.user.js#L10780) | [10780](../youtube-playback-plox.user.js#L10780) |
| `fn` | [`importDataFromFile`](../youtube-playback-plox.user.js#L10827) | [10827](../youtube-playback-plox.user.js#L10827) |

## [☁️ GitHub Backup](../youtube-playback-plox.user.js#L10921)
> [Line 10921](../youtube-playback-plox.user.js#L10921)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getGitHubErrorMsg`](../youtube-playback-plox.user.js#L10924) | [10924](../youtube-playback-plox.user.js#L10924) |
| `fn` | [`backupToGitHubGist`](../youtube-playback-plox.user.js#L10936) | [10936](../youtube-playback-plox.user.js#L10936) |
| `fn` | [`gistId`](../youtube-playback-plox.user.js#L10966) | [10966](../youtube-playback-plox.user.js#L10966) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L10967) | [10967](../youtube-playback-plox.user.js#L10967) |
| `fn` | [`sendGistRequest`](../youtube-playback-plox.user.js#L10989) | [10989](../youtube-playback-plox.user.js#L10989) |
| `fn` | [`backupToGithubRepository`](../youtube-playback-plox.user.js#L11085) | [11085](../youtube-playback-plox.user.js#L11085) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L11095) | [11095](../youtube-playback-plox.user.js#L11095) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11109) | [11109](../youtube-playback-plox.user.js#L11109) |
| `fn` | [`performRemoteBackup`](../youtube-playback-plox.user.js#L11295) | [11295](../youtube-playback-plox.user.js#L11295) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11316) | [11316](../youtube-playback-plox.user.js#L11316) |
| `fn` | [`checkGitHubBackup`](../youtube-playback-plox.user.js#L11395) | [11395](../youtube-playback-plox.user.js#L11395) |
| `fn` | [`intervalMs`](../youtube-playback-plox.user.js#L11431) | [11431](../youtube-playback-plox.user.js#L11431) |

## [📤 Import/Export FreeTube options](../youtube-playback-plox.user.js#L11464)
> [Line 11464](../youtube-playback-plox.user.js#L11464)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTube`](../youtube-playback-plox.user.js#L11465) | [11465](../youtube-playback-plox.user.js#L11465) |
| `fn` | [`importFromFreeTube`](../youtube-playback-plox.user.js#L11504) | [11504](../youtube-playback-plox.user.js#L11504) |

## [🔄 Normalize Video Data](../youtube-playback-plox.user.js#L11646)
> [Line 11646](../youtube-playback-plox.user.js#L11646)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeCompletionHistory`](../youtube-playback-plox.user.js#L11654) | [11654](../youtube-playback-plox.user.js#L11654) |
| `fn` | [`normalizeVideoData`](../youtube-playback-plox.user.js#L11682) | [11682](../youtube-playback-plox.user.js#L11682) |
| `fn` | [`safeText`](../youtube-playback-plox.user.js#L11685) | [11685](../youtube-playback-plox.user.js#L11685) |
| `fn` | [`safeNumber`](../youtube-playback-plox.user.js#L11690) | [11690](../youtube-playback-plox.user.js#L11690) |
| `fn` | [`safeNullableText`](../youtube-playback-plox.user.js#L11694) | [11694](../youtube-playback-plox.user.js#L11694) |

## [🔄 Convert To FreeTube](../youtube-playback-plox.user.js#L11748)
> [Line 11748](../youtube-playback-plox.user.js#L11748)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toFreeTubeFormat`](../youtube-playback-plox.user.js#L11754) | [11754](../youtube-playback-plox.user.js#L11754) |

## [Parse FreeTube DB](../youtube-playback-plox.user.js#L11839)
> [Line 11839](../youtube-playback-plox.user.js#L11839)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseFreeTubeDB`](../youtube-playback-plox.user.js#L11845) | [11845](../youtube-playback-plox.user.js#L11845) |

## [🔄 Convert From FreeTube](../youtube-playback-plox.user.js#L11932)
> [Line 11932](../youtube-playback-plox.user.js#L11932)

| Type | Name | Line |
|---|---|---|
| `fn` | [`fromFreeTubeFormat`](../youtube-playback-plox.user.js#L11938) | [11938](../youtube-playback-plox.user.js#L11938) |
| `fn` | [`progressPercent`](../youtube-playback-plox.user.js#L11947) | [11947](../youtube-playback-plox.user.js#L11947) |

## [⬆ Export To FreeTube](../youtube-playback-plox.user.js#L11962)
> [Line 11962](../youtube-playback-plox.user.js#L11962)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTubeFormat`](../youtube-playback-plox.user.js#L11967) | [11967](../youtube-playback-plox.user.js#L11967) |

## [⬇ Import From FreeTube](../youtube-playback-plox.user.js#L12006)
> [Line 12006](../youtube-playback-plox.user.js#L12006)

| Type | Name | Line |
|---|---|---|
| `fn` | [`importFromFreeTubeFormat`](../youtube-playback-plox.user.js#L12012) | [12012](../youtube-playback-plox.user.js#L12012) |

## [🔄 Insert Completion Event](../youtube-playback-plox.user.js#L12072)
> [Line 12072](../youtube-playback-plox.user.js#L12072)

| Type | Name | Line |
|---|---|---|
| `fn` | [`insertCompletionEvent`](../youtube-playback-plox.user.js#L12080) | [12080](../youtube-playback-plox.user.js#L12080) |
| `fn` | [`pickVideoInfoFields`](../youtube-playback-plox.user.js#L12108) | [12108](../youtube-playback-plox.user.js#L12108) |

## [💾 Save Video Generic](../youtube-playback-plox.user.js#L12119)
> [Line 12119](../youtube-playback-plox.user.js#L12119)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resetCompletionOnLoop`](../youtube-playback-plox.user.js#L12129) | [12129](../youtube-playback-plox.user.js#L12129) |
| `fn` | [`internalSaveVideoGeneric`](../youtube-playback-plox.user.js#L12147) | [12147](../youtube-playback-plox.user.js#L12147) |
| `fn` | [`isExpectedSessionCurrent`](../youtube-playback-plox.user.js#L12157) | [12157](../youtube-playback-plox.user.js#L12157) |
| `fn` | [`isDestructiveEpochCurrent`](../youtube-playback-plox.user.js#L12163) | [12163](../youtube-playback-plox.user.js#L12163) |
| `fn` | [`commitGuard`](../youtube-playback-plox.user.js#L12166) | [12166](../youtube-playback-plox.user.js#L12166) |
| `fn` | [`defaultPercent`](../youtube-playback-plox.user.js#L12254) | [12254](../youtube-playback-plox.user.js#L12254) |

## [📺 Helpers](../youtube-playback-plox.user.js#L12386)
> [Line 12386](../youtube-playback-plox.user.js#L12386)

_No relevant functions or constants detected._

## [📺 Gets saved video data](../youtube-playback-plox.user.js#L12389)
> [Line 12389](../youtube-playback-plox.user.js#L12389)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSavedVideoData`](../youtube-playback-plox.user.js#L12398) | [12398](../youtube-playback-plox.user.js#L12398) |

## [📺 Get Player Video ID](../youtube-playback-plox.user.js#L12446)
> [Line 12446](../youtube-playback-plox.user.js#L12446)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getPlayerVideoId`](../youtube-playback-plox.user.js#L12482) | [12482](../youtube-playback-plox.user.js#L12482) |
| `fn` | [`invalidatePlayerVideoIdCache`](../youtube-playback-plox.user.js#L12532) | [12532](../youtube-playback-plox.user.js#L12532) |

## [📺 Get YouTube Page Type](../youtube-playback-plox.user.js#L12536)
> [Line 12536](../youtube-playback-plox.user.js#L12536)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTypeFromPageManager`](../youtube-playback-plox.user.js#L12559) | [12559](../youtube-playback-plox.user.js#L12559) |
| `fn` | [`getTypeFromYtApp`](../youtube-playback-plox.user.js#L12599) | [12599](../youtube-playback-plox.user.js#L12599) |
| `fn` | [`detectFromURL`](../youtube-playback-plox.user.js#L12625) | [12625](../youtube-playback-plox.user.js#L12625) |
| `fn` | [`cachePageType`](../youtube-playback-plox.user.js#L12697) | [12697](../youtube-playback-plox.user.js#L12697) |
| `fn` | [`getYouTubePageType`](../youtube-playback-plox.user.js#L12716) | [12716](../youtube-playback-plox.user.js#L12716) |

## [YouTube Resource URL Parser](../youtube-playback-plox.user.js#L12741)
> [Line 12741](../youtube-playback-plox.user.js#L12741)

| Type | Name | Line |
|---|---|---|
| `fn` | [`_parseYouTubeResourceImpl`](../youtube-playback-plox.user.js#L12801) | [12801](../youtube-playback-plox.user.js#L12801) |
| `fn` | [`buildContext`](../youtube-playback-plox.user.js#L12837) | [12837](../youtube-playback-plox.user.js#L12837) |
| `fn` | [`parseYouTubeResource`](../youtube-playback-plox.user.js#L12948) | [12948](../youtube-playback-plox.user.js#L12948) |

## [📺 Get YouTube Video ID from URL](../youtube-playback-plox.user.js#L12958)
> [Line 12958](../youtube-playback-plox.user.js#L12958)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubeVideoIdFromUrl`](../youtube-playback-plox.user.js#L12968) | [12968](../youtube-playback-plox.user.js#L12968) |

## [📺 Get YouTube Video Context from URL](../youtube-playback-plox.user.js#L12980)
> [Line 12980](../youtube-playback-plox.user.js#L12980)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getYouTubeVideoContextFromUrl`](../youtube-playback-plox.user.js#L12992) | [12992](../youtube-playback-plox.user.js#L12992) |

## [📺 Get YouTube Playlist ID from URL](../youtube-playback-plox.user.js#L13008)
> [Line 13008](../youtube-playback-plox.user.js#L13008)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubePlaylistIdFromUrl`](../youtube-playback-plox.user.js#L13016) | [13016](../youtube-playback-plox.user.js#L13016) |
| `fn` | [`classifyPlaylist`](../youtube-playback-plox.user.js#L13040) | [13040](../youtube-playback-plox.user.js#L13040) |

## [📺 get Playlist Name](../youtube-playback-plox.user.js#L13053)
> [Line 13053](../youtube-playback-plox.user.js#L13053)

| Type | Name | Line |
|---|---|---|
| `fn` | [`shouldThrottlePlaylistNameFetch`](../youtube-playback-plox.user.js#L13074) | [13074](../youtube-playback-plox.user.js#L13074) |
| `fn` | [`extractYtInitialData`](../youtube-playback-plox.user.js#L13111) | [13111](../youtube-playback-plox.user.js#L13111) |
| `fn` | [`getPlaylistName`](../youtube-playback-plox.user.js#L13217) | [13217](../youtube-playback-plox.user.js#L13217) |
| `fn` | [`requestPromise`](../youtube-playback-plox.user.js#L13233) | [13233](../youtube-playback-plox.user.js#L13233) |
| `fn` | [`resolved`](../youtube-playback-plox.user.js#L13326) | [13326](../youtube-playback-plox.user.js#L13326) |

## [🕒 Time Display](../youtube-playback-plox.user.js#L13353)
> [Line 13353](../youtube-playback-plox.user.js#L13353)

| Type | Name | Line |
|---|---|---|
| `fn` | [`cancelPendingDisplayClear`](../youtube-playback-plox.user.js#L13377) | [13377](../youtube-playback-plox.user.js#L13377) |
| `fn` | [`scheduleDisplayClear`](../youtube-playback-plox.user.js#L13390) | [13390](../youtube-playback-plox.user.js#L13390) |

## [🖼️ Display Button Helpers](../youtube-playback-plox.user.js#L13399)
> [Line 13399](../youtube-playback-plox.user.js#L13399)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTimeDisplayMessage`](../youtube-playback-plox.user.js#L13407) | [13407](../youtube-playback-plox.user.js#L13407) |
| `fn` | [`hasTimeDisplayMessage`](../youtube-playback-plox.user.js#L13416) | [13416](../youtube-playback-plox.user.js#L13416) |
| `fn` | [`updateDisplayMessage`](../youtube-playback-plox.user.js#L13427) | [13427](../youtube-playback-plox.user.js#L13427) |
| `fn` | [`showDisplayMessage`](../youtube-playback-plox.user.js#L13454) | [13454](../youtube-playback-plox.user.js#L13454) |
| `fn` | [`restoreDisplayButtons`](../youtube-playback-plox.user.js#L13472) | [13472](../youtube-playback-plox.user.js#L13472) |
| `fn` | [`createSplitButtonGroup`](../youtube-playback-plox.user.js#L13503) | [13503](../youtube-playback-plox.user.js#L13503) |
| `fn` | [`getDisplayContextVideo`](../youtube-playback-plox.user.js#L13528) | [13528](../youtube-playback-plox.user.js#L13528) |
| `fn` | [`getDisplayContextPlayer`](../youtube-playback-plox.user.js#L13543) | [13543](../youtube-playback-plox.user.js#L13543) |
| `fn` | [`getPlaybackNotificationKind`](../youtube-playback-plox.user.js#L13558) | [13558](../youtube-playback-plox.user.js#L13558) |
| `fn` | [`buildPlaybackNotificationMessage`](../youtube-playback-plox.user.js#L13575) | [13575](../youtube-playback-plox.user.js#L13575) |
| `fn` | [`setupManualSaveButton`](../youtube-playback-plox.user.js#L13613) | [13613](../youtube-playback-plox.user.js#L13613) |
| `fn` | [`getActiveShortsControlsContainer`](../youtube-playback-plox.user.js#L13673) | [13673](../youtube-playback-plox.user.js#L13673) |
| `fn` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13718) | [13718](../youtube-playback-plox.user.js#L13718) |
| `module` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13718) | [13718](../youtube-playback-plox.user.js#L13718) |
| `fn` | [`getDisplayDisposables`](../youtube-playback-plox.user.js#L13740) | [13740](../youtube-playback-plox.user.js#L13740) |
| `fn` | [`disposeDisplayNode`](../youtube-playback-plox.user.js#L13753) | [13753](../youtube-playback-plox.user.js#L13753) |
| `fn` | [`getDisplay`](../youtube-playback-plox.user.js#L13760) | [13760](../youtube-playback-plox.user.js#L13760) |
| `fn` | [`matchesIdentity`](../youtube-playback-plox.user.js#L13770) | [13770](../youtube-playback-plox.user.js#L13770) |
| `fn` | [`getContextFromVideo`](../youtube-playback-plox.user.js#L13778) | [13778](../youtube-playback-plox.user.js#L13778) |
| `fn` | [`getFixedTimeMessage`](../youtube-playback-plox.user.js#L13786) | [13786](../youtube-playback-plox.user.js#L13786) |
| `fn` | [`releasePlayListener`](../youtube-playback-plox.user.js#L13809) | [13809](../youtube-playback-plox.user.js#L13809) |
| `fn` | [`addPlayClearListener`](../youtube-playback-plox.user.js#L13821) | [13821](../youtube-playback-plox.user.js#L13821) |
| `fn` | [`handlePlay`](../youtube-playback-plox.user.js#L13824) | [13824](../youtube-playback-plox.user.js#L13824) |
| `fn` | [`clearMessageContent`](../youtube-playback-plox.user.js#L13834) | [13834](../youtube-playback-plox.user.js#L13834) |
| `fn` | [`applySavedStateToDisplay`](../youtube-playback-plox.user.js#L13839) | [13839](../youtube-playback-plox.user.js#L13839) |
| `fn` | [`applyFixedStateToDisplay`](../youtube-playback-plox.user.js#L13862) | [13862](../youtube-playback-plox.user.js#L13862) |
| `fn` | [`scheduleShortsFrame`](../youtube-playback-plox.user.js#L13882) | [13882](../youtube-playback-plox.user.js#L13882) |
| `fn` | [`reanchorShortsDisplay`](../youtube-playback-plox.user.js#L13891) | [13891](../youtube-playback-plox.user.js#L13891) |
| `fn` | [`reattach`](../youtube-playback-plox.user.js#L13900) | [13900](../youtube-playback-plox.user.js#L13900) |
| `fn` | [`isMobileWatchDisplayFallback`](../youtube-playback-plox.user.js#L13948) | [13948](../youtube-playback-plox.user.js#L13948) |
| `fn` | [`ensure`](../youtube-playback-plox.user.js#L13962) | [13962](../youtube-playback-plox.user.js#L13962) |
| `fn` | [`target`](../youtube-playback-plox.user.js#L14075) | [14075](../youtube-playback-plox.user.js#L14075) |
| `fn` | [`show`](../youtube-playback-plox.user.js#L14135) | [14135](../youtube-playback-plox.user.js#L14135) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L14206) | [14206](../youtube-playback-plox.user.js#L14206) |
| `fn` | [`destroy`](../youtube-playback-plox.user.js#L14228) | [14228](../youtube-playback-plox.user.js#L14228) |
| `fn` | [`bind`](../youtube-playback-plox.user.js#L14242) | [14242](../youtube-playback-plox.user.js#L14242) |
| `fn` | [`release`](../youtube-playback-plox.user.js#L14246) | [14246](../youtube-playback-plox.user.js#L14246) |
| `fn` | [`syncFixedTime`](../youtube-playback-plox.user.js#L14253) | [14253](../youtube-playback-plox.user.js#L14253) |
| `fn` | [`syncSavedState`](../youtube-playback-plox.user.js#L14271) | [14271](../youtube-playback-plox.user.js#L14271) |
| `fn` | [`startShortsPanelObserver`](../youtube-playback-plox.user.js#L14285) | [14285](../youtube-playback-plox.user.js#L14285) |
| `fn` | [`stopShortsPanelObserver`](../youtube-playback-plox.user.js#L14333) | [14333](../youtube-playback-plox.user.js#L14333) |

## [🍞 Toasts](../youtube-playback-plox.user.js#L14360)
> [Line 14360](../youtube-playback-plox.user.js#L14360)

| Type | Name | Line |
|---|---|---|
| `fn` | [`disposeToastRuntime`](../youtube-playback-plox.user.js#L14372) | [14372](../youtube-playback-plox.user.js#L14372) |
| `fn` | [`registerToastRuntime`](../youtube-playback-plox.user.js#L14400) | [14400](../youtube-playback-plox.user.js#L14400) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14401) | [14401](../youtube-playback-plox.user.js#L14401) |
| `fn` | [`createToastContainer`](../youtube-playback-plox.user.js#L14417) | [14417](../youtube-playback-plox.user.js#L14417) |
| `fn` | [`fadeAndRemoveToast`](../youtube-playback-plox.user.js#L14450) | [14450](../youtube-playback-plox.user.js#L14450) |
| `fn` | [`onTransitionEnd`](../youtube-playback-plox.user.js#L14471) | [14471](../youtube-playback-plox.user.js#L14471) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14495) | [14495](../youtube-playback-plox.user.js#L14495) |
| `fn` | [`showFloatingToast`](../youtube-playback-plox.user.js#L14519) | [14519](../youtube-playback-plox.user.js#L14519) |

## [⚙️ Settings UI Rendering Helpers](../youtube-playback-plox.user.js#L14677)
> [Line 14677](../youtube-playback-plox.user.js#L14677)

| Type | Name | Line |
|---|---|---|
| `fn` | [`renderLanguageSection`](../youtube-playback-plox.user.js#L14680) | [14680](../youtube-playback-plox.user.js#L14680) |

## [🗂️ Settings Schema - Data-Driven UI](../youtube-playback-plox.user.js#L14724)
> [Line 14724](../youtube-playback-plox.user.js#L14724)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSchemaField`](../youtube-playback-plox.user.js#L14764) | [14764](../youtube-playback-plox.user.js#L14764) |
| `fn` | [`getSchemaFieldsBySection`](../youtube-playback-plox.user.js#L14770) | [14770](../youtube-playback-plox.user.js#L14770) |
| `fn` | [`createFormField`](../youtube-playback-plox.user.js#L14778) | [14778](../youtube-playback-plox.user.js#L14778) |
| `fn` | [`renderFields`](../youtube-playback-plox.user.js#L14824) | [14824](../youtube-playback-plox.user.js#L14824) |
| `fn` | [`renderGeneralSettingSection`](../youtube-playback-plox.user.js#L14828) | [14828](../youtube-playback-plox.user.js#L14828) |
| `fn` | [`renderManualSavingOptionsSection`](../youtube-playback-plox.user.js#L14831) | [14831](../youtube-playback-plox.user.js#L14831) |
| `fn` | [`renderAutomaticSavingOptionsSection`](../youtube-playback-plox.user.js#L14847) | [14847](../youtube-playback-plox.user.js#L14847) |
| `fn` | [`renderNotificationSettingsSection`](../youtube-playback-plox.user.js#L14856) | [14856](../youtube-playback-plox.user.js#L14856) |
| `fn` | [`renderAutoCleanupSection`](../youtube-playback-plox.user.js#L14886) | [14886](../youtube-playback-plox.user.js#L14886) |
| `fn` | [`renderGitHubBackupSection`](../youtube-playback-plox.user.js#L14900) | [14900](../youtube-playback-plox.user.js#L14900) |
| `fn` | [`renderTabContent`](../youtube-playback-plox.user.js#L14904) | [14904](../youtube-playback-plox.user.js#L14904) |

## [⚙️ Settings UI](../youtube-playback-plox.user.js#L15042)
> [Line 15042](../youtube-playback-plox.user.js#L15042)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSettingsUI`](../youtube-playback-plox.user.js#L15045) | [15045](../youtube-playback-plox.user.js#L15045) |
| `fn` | [`closeModal`](../youtube-playback-plox.user.js#L15076) | [15076](../youtube-playback-plox.user.js#L15076) |
| `fn` | [`onSettingsKeyDown`](../youtube-playback-plox.user.js#L15098) | [15098](../youtube-playback-plox.user.js#L15098) |
| `fn` | [`updateAlertPreview`](../youtube-playback-plox.user.js#L15181) | [15181](../youtube-playback-plox.user.js#L15181) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15268) | [15268](../youtube-playback-plox.user.js#L15268) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15269) | [15269](../youtube-playback-plox.user.js#L15269) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15358) | [15358](../youtube-playback-plox.user.js#L15358) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15359) | [15359](../youtube-playback-plox.user.js#L15359) |
| `fn` | [`getInnerTubeClientVersion`](../youtube-playback-plox.user.js#L15391) | [15391](../youtube-playback-plox.user.js#L15391) |
| `fn` | [`idbDiag`](../youtube-playback-plox.user.js#L15420) | [15420](../youtube-playback-plox.user.js#L15420) |
| `fn` | [`safeModeActive`](../youtube-playback-plox.user.js#L15438) | [15438](../youtube-playback-plox.user.js#L15438) |
| `fn` | [`activeSessions`](../youtube-playback-plox.user.js#L15439) | [15439](../youtube-playback-plox.user.js#L15439) |

## [📢 Notify Seek or Progress](../youtube-playback-plox.user.js#L15553)
> [Line 15553](../youtube-playback-plox.user.js#L15553)

| Type | Name | Line |
|---|---|---|
| `fn` | [`notifySeekOrProgress`](../youtube-playback-plox.user.js#L15555) | [15555](../youtube-playback-plox.user.js#L15555) |

## [🎵 Video Selection](../youtube-playback-plox.user.js#L15611)
> [Line 15611](../youtube-playback-plox.user.js#L15611)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toggleManagementMode`](../youtube-playback-plox.user.js#L15626) | [15626](../youtube-playback-plox.user.js#L15626) |
| `fn` | [`buildSkipParts`](../youtube-playback-plox.user.js#L15645) | [15645](../youtube-playback-plox.user.js#L15645) |
| `fn` | [`updateFooterButtons`](../youtube-playback-plox.user.js#L15659) | [15659](../youtube-playback-plox.user.js#L15659) |
| `fn` | [`getCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15736) | [15736](../youtube-playback-plox.user.js#L15736) |
| `fn` | [`setCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15743) | [15743](../youtube-playback-plox.user.js#L15743) |
| `fn` | [`createFooterActionMenu`](../youtube-playback-plox.user.js#L15785) | [15785](../youtube-playback-plox.user.js#L15785) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L15815) | [15815](../youtube-playback-plox.user.js#L15815) |
| `fn` | [`closeMenu`](../youtube-playback-plox.user.js#L15819) | [15819](../youtube-playback-plox.user.js#L15819) |
| `fn` | [`openMenu`](../youtube-playback-plox.user.js#L15828) | [15828](../youtube-playback-plox.user.js#L15828) |
| `fn` | [`closeImportMenu`](../youtube-playback-plox.user.js#L15924) | [15924](../youtube-playback-plox.user.js#L15924) |
| `fn` | [`onImportOutsideClick`](../youtube-playback-plox.user.js#L15933) | [15933](../youtube-playback-plox.user.js#L15933) |
| `fn` | [`refreshPlaylistState`](../youtube-playback-plox.user.js#L16335) | [16335](../youtube-playback-plox.user.js#L16335) |
| `fn` | [`updateManagementFooterState`](../youtube-playback-plox.user.js#L16397) | [16397](../youtube-playback-plox.user.js#L16397) |
| `fn` | [`togglePlaylistCreationMode`](../youtube-playback-plox.user.js#L16427) | [16427](../youtube-playback-plox.user.js#L16427) |
| `fn` | [`copyToClipboard`](../youtube-playback-plox.user.js#L16446) | [16446](../youtube-playback-plox.user.js#L16446) |
| `fn` | [`showSuccess`](../youtube-playback-plox.user.js#L16459) | [16459](../youtube-playback-plox.user.js#L16459) |
| `fn` | [`syncSelectionCheckboxes`](../youtube-playback-plox.user.js#L16540) | [16540](../youtube-playback-plox.user.js#L16540) |
| `fn` | [`createClearSelectionButton`](../youtube-playback-plox.user.js#L16553) | [16553](../youtube-playback-plox.user.js#L16553) |
| `fn` | [`toggleVideoSelection`](../youtube-playback-plox.user.js#L16571) | [16571](../youtube-playback-plox.user.js#L16571) |

## [📺 Video Observer & Processing Manager](../youtube-playback-plox.user.js#L16603)
> [Line 16603](../youtube-playback-plox.user.js#L16603)

| Type | Name | Line |
|---|---|---|
| `fn` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16609) | [16609](../youtube-playback-plox.user.js#L16609) |
| `module` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16609) | [16609](../youtube-playback-plox.user.js#L16609) |
| `fn` | [`isMiniplayerBlockingPreview`](../youtube-playback-plox.user.js#L16610) | [16610](../youtube-playback-plox.user.js#L16610) |
| `module` | [`CONTEXTS`](../youtube-playback-plox.user.js#L16619) | [16619](../youtube-playback-plox.user.js#L16619) |
| `fn` | [`getContextRoot`](../youtube-playback-plox.user.js#L16634) | [16634](../youtube-playback-plox.user.js#L16634) |
| `fn` | [`getContextRoots`](../youtube-playback-plox.user.js#L16667) | [16667](../youtube-playback-plox.user.js#L16667) |
| `fn` | [`computeContextScore`](../youtube-playback-plox.user.js#L16689) | [16689](../youtube-playback-plox.user.js#L16689) |
| `fn` | [`resolveContext`](../youtube-playback-plox.user.js#L16706) | [16706](../youtube-playback-plox.user.js#L16706) |
| `fn` | [`getIneligibilityReason`](../youtube-playback-plox.user.js#L16741) | [16741](../youtube-playback-plox.user.js#L16741) |
| `fn` | [`canProcessContext`](../youtube-playback-plox.user.js#L16766) | [16766](../youtube-playback-plox.user.js#L16766) |
| `fn` | [`isContextLocked`](../youtube-playback-plox.user.js#L16768) | [16768](../youtube-playback-plox.user.js#L16768) |
| `fn` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16792) | [16792](../youtube-playback-plox.user.js#L16792) |
| `module` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16792) | [16792](../youtube-playback-plox.user.js#L16792) |
| `fn` | [`emit`](../youtube-playback-plox.user.js#L16794) | [16794](../youtube-playback-plox.user.js#L16794) |
| `fn` | [`logRoutingDecision`](../youtube-playback-plox.user.js#L16817) | [16817](../youtube-playback-plox.user.js#L16817) |
| `fn` | [`shouldDropVideoEvent`](../youtube-playback-plox.user.js#L16826) | [16826](../youtube-playback-plox.user.js#L16826) |
| `fn` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16835) | [16835](../youtube-playback-plox.user.js#L16835) |
| `module` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16835) | [16835](../youtube-playback-plox.user.js#L16835) |
| `fn` | [`prune`](../youtube-playback-plox.user.js#L16846) | [16846](../youtube-playback-plox.user.js#L16846) |
| `fn` | [`getTotal`](../youtube-playback-plox.user.js#L16851) | [16851](../youtube-playback-plox.user.js#L16851) |
| `fn` | [`track`](../youtube-playback-plox.user.js#L16856) | [16856](../youtube-playback-plox.user.js#L16856) |
| `fn` | [`note`](../youtube-playback-plox.user.js#L16876) | [16876](../youtube-playback-plox.user.js#L16876) |
| `fn` | [`maybeExit`](../youtube-playback-plox.user.js#L16880) | [16880](../youtube-playback-plox.user.js#L16880) |
| `fn` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16898) | [16898](../youtube-playback-plox.user.js#L16898) |
| `module` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16898) | [16898](../youtube-playback-plox.user.js#L16898) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L16900) | [16900](../youtube-playback-plox.user.js#L16900) |
| `fn` | [`ensureForSession`](../youtube-playback-plox.user.js#L16908) | [16908](../youtube-playback-plox.user.js#L16908) |

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16962)
> [Line 16962](../youtube-playback-plox.user.js#L16962)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16975) | [16975](../youtube-playback-plox.user.js#L16975) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16975) | [16975](../youtube-playback-plox.user.js#L16975) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L16997) | [16997](../youtube-playback-plox.user.js#L16997) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L17017) | [17017](../youtube-playback-plox.user.js#L17017) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L17045) | [17045](../youtube-playback-plox.user.js#L17045) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L17092) | [17092](../youtube-playback-plox.user.js#L17092) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L17125) | [17125](../youtube-playback-plox.user.js#L17125) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L17147) | [17147](../youtube-playback-plox.user.js#L17147) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17167) | [17167](../youtube-playback-plox.user.js#L17167) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17223) | [17223](../youtube-playback-plox.user.js#L17223) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17291) | [17291](../youtube-playback-plox.user.js#L17291) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17301) | [17301](../youtube-playback-plox.user.js#L17301) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17312) | [17312](../youtube-playback-plox.user.js#L17312) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17344) | [17344](../youtube-playback-plox.user.js#L17344) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17392) | [17392](../youtube-playback-plox.user.js#L17392) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17403) | [17403](../youtube-playback-plox.user.js#L17403) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17427) | [17427](../youtube-playback-plox.user.js#L17427) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17553) | [17553](../youtube-playback-plox.user.js#L17553) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17777) | [17777](../youtube-playback-plox.user.js#L17777) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17818) | [17818](../youtube-playback-plox.user.js#L17818) |

## [Processing Functions](../youtube-playback-plox.user.js#L17848)
> [Line 17848](../youtube-playback-plox.user.js#L17848)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17865) | [17865](../youtube-playback-plox.user.js#L17865) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17891) | [17891](../youtube-playback-plox.user.js#L17891) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17935) | [17935](../youtube-playback-plox.user.js#L17935) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17962) | [17962](../youtube-playback-plox.user.js#L17962) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17972) | [17972](../youtube-playback-plox.user.js#L17972) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17972) | [17972](../youtube-playback-plox.user.js#L17972) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17992) | [17992](../youtube-playback-plox.user.js#L17992) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L17997) | [17997](../youtube-playback-plox.user.js#L17997) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L18002) | [18002](../youtube-playback-plox.user.js#L18002) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L18009) | [18009](../youtube-playback-plox.user.js#L18009) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L18015) | [18015](../youtube-playback-plox.user.js#L18015) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L18033) | [18033](../youtube-playback-plox.user.js#L18033) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L18131) | [18131](../youtube-playback-plox.user.js#L18131) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18195) | [18195](../youtube-playback-plox.user.js#L18195) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18241) | [18241](../youtube-playback-plox.user.js#L18241) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18273) | [18273](../youtube-playback-plox.user.js#L18273) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18292) | [18292](../youtube-playback-plox.user.js#L18292) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18296) | [18296](../youtube-playback-plox.user.js#L18296) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18309) | [18309](../youtube-playback-plox.user.js#L18309) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18326) | [18326](../youtube-playback-plox.user.js#L18326) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18337) | [18337](../youtube-playback-plox.user.js#L18337) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18349) | [18349](../youtube-playback-plox.user.js#L18349) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18382) | [18382](../youtube-playback-plox.user.js#L18382) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18396) | [18396](../youtube-playback-plox.user.js#L18396) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18471) | [18471](../youtube-playback-plox.user.js#L18471) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18496) | [18496](../youtube-playback-plox.user.js#L18496) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18505) | [18505](../youtube-playback-plox.user.js#L18505) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18536) | [18536](../youtube-playback-plox.user.js#L18536) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18546) | [18546](../youtube-playback-plox.user.js#L18546) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18685) | [18685](../youtube-playback-plox.user.js#L18685) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18710) | [18710](../youtube-playback-plox.user.js#L18710) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18844) | [18844](../youtube-playback-plox.user.js#L18844) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L19055) | [19055](../youtube-playback-plox.user.js#L19055) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L19168) | [19168](../youtube-playback-plox.user.js#L19168) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19283) | [19283](../youtube-playback-plox.user.js#L19283) |

## [PlaybackController](../youtube-playback-plox.user.js#L19338)
> [Line 19338](../youtube-playback-plox.user.js#L19338)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19353) | [19353](../youtube-playback-plox.user.js#L19353) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19379) | [19379](../youtube-playback-plox.user.js#L19379) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19434) | [19434](../youtube-playback-plox.user.js#L19434) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19451) | [19451](../youtube-playback-plox.user.js#L19451) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19475) | [19475](../youtube-playback-plox.user.js#L19475) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19476) | [19476](../youtube-playback-plox.user.js#L19476) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19477) | [19477](../youtube-playback-plox.user.js#L19477) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19478) | [19478](../youtube-playback-plox.user.js#L19478) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19484) | [19484](../youtube-playback-plox.user.js#L19484) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19488) | [19488](../youtube-playback-plox.user.js#L19488) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19497) | [19497](../youtube-playback-plox.user.js#L19497) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19715) | [19715](../youtube-playback-plox.user.js#L19715) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19730) | [19730](../youtube-playback-plox.user.js#L19730) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19885) | [19885](../youtube-playback-plox.user.js#L19885) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L20036)
> [Line 20036](../youtube-playback-plox.user.js#L20036)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L20073) | [20073](../youtube-playback-plox.user.js#L20073) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L20088) | [20088](../youtube-playback-plox.user.js#L20088) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L20128) | [20128](../youtube-playback-plox.user.js#L20128) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L20141) | [20141](../youtube-playback-plox.user.js#L20141) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L20151) | [20151](../youtube-playback-plox.user.js#L20151) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20196) | [20196](../youtube-playback-plox.user.js#L20196) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20585)
> [Line 20585](../youtube-playback-plox.user.js#L20585)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20603) | [20603](../youtube-playback-plox.user.js#L20603) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20614) | [20614](../youtube-playback-plox.user.js#L20614) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20690) | [20690](../youtube-playback-plox.user.js#L20690) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20706) | [20706](../youtube-playback-plox.user.js#L20706) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20714) | [20714](../youtube-playback-plox.user.js#L20714) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20731) | [20731](../youtube-playback-plox.user.js#L20731) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20734) | [20734](../youtube-playback-plox.user.js#L20734) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20787)
> [Line 20787](../youtube-playback-plox.user.js#L20787)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20796) | [20796](../youtube-playback-plox.user.js#L20796) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20799) | [20799](../youtube-playback-plox.user.js#L20799) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20844) | [20844](../youtube-playback-plox.user.js#L20844) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20847) | [20847](../youtube-playback-plox.user.js#L20847) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20853) | [20853](../youtube-playback-plox.user.js#L20853) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20874) | [20874](../youtube-playback-plox.user.js#L20874) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L20995) | [20995](../youtube-playback-plox.user.js#L20995) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L21050) | [21050](../youtube-playback-plox.user.js#L21050) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L21075)
> [Line 21075](../youtube-playback-plox.user.js#L21075)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L21103) | [21103](../youtube-playback-plox.user.js#L21103) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L21117) | [21117](../youtube-playback-plox.user.js#L21117) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21183) | [21183](../youtube-playback-plox.user.js#L21183) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21206)
> [Line 21206](../youtube-playback-plox.user.js#L21206)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21213) | [21213](../youtube-playback-plox.user.js#L21213) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21225) | [21225](../youtube-playback-plox.user.js#L21225) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21229) | [21229](../youtube-playback-plox.user.js#L21229) |
| `fn` | [`updateStatsBar`](../youtube-playback-plox.user.js#L21251) | [21251](../youtube-playback-plox.user.js#L21251) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21289) | [21289](../youtube-playback-plox.user.js#L21289) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21350) | [21350](../youtube-playback-plox.user.js#L21350) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21375) | [21375](../youtube-playback-plox.user.js#L21375) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21407) | [21407](../youtube-playback-plox.user.js#L21407) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21451) | [21451](../youtube-playback-plox.user.js#L21451) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21463) | [21463](../youtube-playback-plox.user.js#L21463) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21484) | [21484](../youtube-playback-plox.user.js#L21484) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21514) | [21514](../youtube-playback-plox.user.js#L21514) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21544) | [21544](../youtube-playback-plox.user.js#L21544) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21565) | [21565](../youtube-playback-plox.user.js#L21565) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21588) | [21588](../youtube-playback-plox.user.js#L21588) |
| `fn` | [`releaseLoadingState`](../youtube-playback-plox.user.js#L21614) | [21614](../youtube-playback-plox.user.js#L21614) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21633) | [21633](../youtube-playback-plox.user.js#L21633) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21705) | [21705](../youtube-playback-plox.user.js#L21705) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21718) | [21718](../youtube-playback-plox.user.js#L21718) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21732) | [21732](../youtube-playback-plox.user.js#L21732) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21747) | [21747](../youtube-playback-plox.user.js#L21747) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21780) | [21780](../youtube-playback-plox.user.js#L21780) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21785) | [21785](../youtube-playback-plox.user.js#L21785) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21871) | [21871](../youtube-playback-plox.user.js#L21871) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21882) | [21882](../youtube-playback-plox.user.js#L21882) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21962) | [21962](../youtube-playback-plox.user.js#L21962) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21979) | [21979](../youtube-playback-plox.user.js#L21979) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L22007) | [22007](../youtube-playback-plox.user.js#L22007) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L22142)
> [Line 22142](../youtube-playback-plox.user.js#L22142)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L22145) | [22145](../youtube-playback-plox.user.js#L22145) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L22160) | [22160](../youtube-playback-plox.user.js#L22160) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22171)
> [Line 22171](../youtube-playback-plox.user.js#L22171)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22174) | [22174](../youtube-playback-plox.user.js#L22174) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22312) | [22312](../youtube-playback-plox.user.js#L22312) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22322) | [22322](../youtube-playback-plox.user.js#L22322) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22392) | [22392](../youtube-playback-plox.user.js#L22392) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22401) | [22401](../youtube-playback-plox.user.js#L22401) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22432)
> [Line 22432](../youtube-playback-plox.user.js#L22432)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22441) | [22441](../youtube-playback-plox.user.js#L22441) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22468) | [22468](../youtube-playback-plox.user.js#L22468) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22481) | [22481](../youtube-playback-plox.user.js#L22481) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22485) | [22485](../youtube-playback-plox.user.js#L22485) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22551) | [22551](../youtube-playback-plox.user.js#L22551) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22573) | [22573](../youtube-playback-plox.user.js#L22573) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22606) | [22606](../youtube-playback-plox.user.js#L22606) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22635) | [22635](../youtube-playback-plox.user.js#L22635) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22676) | [22676](../youtube-playback-plox.user.js#L22676) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22724) | [22724](../youtube-playback-plox.user.js#L22724) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22730) | [22730](../youtube-playback-plox.user.js#L22730) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22749) | [22749](../youtube-playback-plox.user.js#L22749) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22783) | [22783](../youtube-playback-plox.user.js#L22783) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22835) | [22835](../youtube-playback-plox.user.js#L22835) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22850) | [22850](../youtube-playback-plox.user.js#L22850) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22891) | [22891](../youtube-playback-plox.user.js#L22891) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22924) | [22924](../youtube-playback-plox.user.js#L22924) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22930) | [22930](../youtube-playback-plox.user.js#L22930) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22946) | [22946](../youtube-playback-plox.user.js#L22946) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22956) | [22956](../youtube-playback-plox.user.js#L22956) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22964) | [22964](../youtube-playback-plox.user.js#L22964) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22969) | [22969](../youtube-playback-plox.user.js#L22969) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22976) | [22976](../youtube-playback-plox.user.js#L22976) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22979) | [22979](../youtube-playback-plox.user.js#L22979) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22983) | [22983](../youtube-playback-plox.user.js#L22983) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L23029) | [23029](../youtube-playback-plox.user.js#L23029) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L23029) | [23029](../youtube-playback-plox.user.js#L23029) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L23043) | [23043](../youtube-playback-plox.user.js#L23043) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23317) | [23317](../youtube-playback-plox.user.js#L23317) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23318) | [23318](../youtube-playback-plox.user.js#L23318) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23350) | [23350](../youtube-playback-plox.user.js#L23350) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23367) | [23367](../youtube-playback-plox.user.js#L23367) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23368) | [23368](../youtube-playback-plox.user.js#L23368) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23384) | [23384](../youtube-playback-plox.user.js#L23384) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23385) | [23385](../youtube-playback-plox.user.js#L23385) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23434) | [23434](../youtube-playback-plox.user.js#L23434) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23465) | [23465](../youtube-playback-plox.user.js#L23465) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23504) | [23504](../youtube-playback-plox.user.js#L23504) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23526) | [23526](../youtube-playback-plox.user.js#L23526) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23560) | [23560](../youtube-playback-plox.user.js#L23560) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23583) | [23583](../youtube-playback-plox.user.js#L23583) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23597) | [23597](../youtube-playback-plox.user.js#L23597) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23743) | [23743](../youtube-playback-plox.user.js#L23743) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23893) | [23893](../youtube-playback-plox.user.js#L23893) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23949) | [23949](../youtube-playback-plox.user.js#L23949) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23958) | [23958](../youtube-playback-plox.user.js#L23958) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23959) | [23959](../youtube-playback-plox.user.js#L23959) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23965) | [23965](../youtube-playback-plox.user.js#L23965) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23980) | [23980](../youtube-playback-plox.user.js#L23980) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L24015) | [24015](../youtube-playback-plox.user.js#L24015) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L24032) | [24032](../youtube-playback-plox.user.js#L24032) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L24081) | [24081](../youtube-playback-plox.user.js#L24081) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L24128) | [24128](../youtube-playback-plox.user.js#L24128) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L24142) | [24142](../youtube-playback-plox.user.js#L24142) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24371) | [24371](../youtube-playback-plox.user.js#L24371) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24394) | [24394](../youtube-playback-plox.user.js#L24394) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24395) | [24395](../youtube-playback-plox.user.js#L24395) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24453)
> [Line 24453](../youtube-playback-plox.user.js#L24453)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24472) | [24472](../youtube-playback-plox.user.js#L24472) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24473) | [24473](../youtube-playback-plox.user.js#L24473) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24502) | [24502](../youtube-playback-plox.user.js#L24502) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24517) | [24517](../youtube-playback-plox.user.js#L24517) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24537) | [24537](../youtube-playback-plox.user.js#L24537) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24721) | [24721](../youtube-playback-plox.user.js#L24721) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24724) | [24724](../youtube-playback-plox.user.js#L24724) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24737) | [24737](../youtube-playback-plox.user.js#L24737) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24805)
> [Line 24805](../youtube-playback-plox.user.js#L24805)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24814) | [24814](../youtube-playback-plox.user.js#L24814) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24824) | [24824](../youtube-playback-plox.user.js#L24824) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24837) | [24837](../youtube-playback-plox.user.js#L24837) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24863)
> [Line 24863](../youtube-playback-plox.user.js#L24863)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24872) | [24872](../youtube-playback-plox.user.js#L24872) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24894) | [24894](../youtube-playback-plox.user.js#L24894) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24921) | [24921](../youtube-playback-plox.user.js#L24921) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L25142) | [25142](../youtube-playback-plox.user.js#L25142) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L25162) | [25162](../youtube-playback-plox.user.js#L25162) |

## [🚀 Init](../youtube-playback-plox.user.js#L25366)
> [Line 25366](../youtube-playback-plox.user.js#L25366)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25379) | [25379](../youtube-playback-plox.user.js#L25379) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25403) | [25403](../youtube-playback-plox.user.js#L25403) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25811) | [25811](../youtube-playback-plox.user.js#L25811) |

