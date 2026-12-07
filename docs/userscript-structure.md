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
34. [📤 Import/Export JSON](#importexport-json) - [line 10283](../youtube-playback-plox.user.js#L10283)
35. [☁️ GitHub Backup](#github-backup) - [line 10901](../youtube-playback-plox.user.js#L10901)
36. [📤 Import/Export FreeTube options](#importexport-freetube-options) - [line 11444](../youtube-playback-plox.user.js#L11444)
37. [🔄 Normalize Video Data](#normalize-video-data) - [line 11626](../youtube-playback-plox.user.js#L11626)
38. [🔄 Convert To FreeTube](#convert-to-freetube) - [line 11728](../youtube-playback-plox.user.js#L11728)
39. [Parse FreeTube DB](#parse-freetube-db) - [line 11819](../youtube-playback-plox.user.js#L11819)
40. [🔄 Convert From FreeTube](#convert-from-freetube) - [line 11912](../youtube-playback-plox.user.js#L11912)
41. [⬆ Export To FreeTube](#export-to-freetube) - [line 11942](../youtube-playback-plox.user.js#L11942)
42. [⬇ Import From FreeTube](#import-from-freetube) - [line 11986](../youtube-playback-plox.user.js#L11986)
43. [🔄 Insert Completion Event](#insert-completion-event) - [line 12052](../youtube-playback-plox.user.js#L12052)
44. [💾 Save Video Generic](#save-video-generic) - [line 12099](../youtube-playback-plox.user.js#L12099)
45. [📺 Helpers](#helpers) - [line 12366](../youtube-playback-plox.user.js#L12366)
46. [📺 Gets saved video data](#gets-saved-video-data) - [line 12369](../youtube-playback-plox.user.js#L12369)
47. [📺 Get Player Video ID](#get-player-video-id) - [line 12426](../youtube-playback-plox.user.js#L12426)
48. [📺 Get YouTube Page Type](#get-youtube-page-type) - [line 12516](../youtube-playback-plox.user.js#L12516)
49. [YouTube Resource URL Parser](#youtube-resource-url-parser) - [line 12721](../youtube-playback-plox.user.js#L12721)
50. [📺 Get YouTube Video ID from URL](#get-youtube-video-id-from-url) - [line 12938](../youtube-playback-plox.user.js#L12938)
51. [📺 Get YouTube Video Context from URL](#get-youtube-video-context-from-url) - [line 12960](../youtube-playback-plox.user.js#L12960)
52. [📺 Get YouTube Playlist ID from URL](#get-youtube-playlist-id-from-url) - [line 12988](../youtube-playback-plox.user.js#L12988)
53. [📺 get Playlist Name](#get-playlist-name) - [line 13033](../youtube-playback-plox.user.js#L13033)
54. [🕒 Time Display](#time-display) - [line 13333](../youtube-playback-plox.user.js#L13333)
55. [🖼️ Display Button Helpers](#display-button-helpers) - [line 13379](../youtube-playback-plox.user.js#L13379)
56. [🍞 Toasts](#toasts) - [line 14340](../youtube-playback-plox.user.js#L14340)
57. [⚙️ Settings UI Rendering Helpers](#settings-ui-rendering-helpers) - [line 14657](../youtube-playback-plox.user.js#L14657)
58. [🗂️ Settings Schema - Data-Driven UI](#settings-schema---data-driven-ui) - [line 14704](../youtube-playback-plox.user.js#L14704)
59. [⚙️ Settings UI](#settings-ui) - [line 15022](../youtube-playback-plox.user.js#L15022)
60. [📢 Notify Seek or Progress](#notify-seek-or-progress) - [line 15533](../youtube-playback-plox.user.js#L15533)
61. [🎵 Video Selection](#video-selection) - [line 15591](../youtube-playback-plox.user.js#L15591)
62. [📺 Video Observer & Processing Manager](#video-observer-processing-manager) - [line 16583](../youtube-playback-plox.user.js#L16583)
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16938](../youtube-playback-plox.user.js#L16938)
64. [Processing Functions](#processing-functions) - [line 17824](../youtube-playback-plox.user.js#L17824)
65. [PlaybackController](#playbackcontroller) - [line 19314](../youtube-playback-plox.user.js#L19314)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 20012](../youtube-playback-plox.user.js#L20012)
67. [📂 Sort UI](#sort-ui) - [line 20561](../youtube-playback-plox.user.js#L20561)
68. [📂 Filters UI](#filters-ui) - [line 20763](../youtube-playback-plox.user.js#L20763)
69. [📂 Video List UI](#video-list-ui) - [line 21051](../youtube-playback-plox.user.js#L21051)
70. [📁 Update Video List](#update-video-list) - [line 21182](../youtube-playback-plox.user.js#L21182)
71. [🔘 Floating Button](#floating-button) - [line 22094](../youtube-playback-plox.user.js#L22094)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22123](../youtube-playback-plox.user.js#L22123)
73. [📂 Video Entry](#video-entry) - [line 22384](../youtube-playback-plox.user.js#L22384)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24405](../youtube-playback-plox.user.js#L24405)
75. [⚙️ Menu Commands](#menu-commands) - [line 24757](../youtube-playback-plox.user.js#L24757)
76. [🔄 Data Migration](#data-migration) - [line 24815](../youtube-playback-plox.user.js#L24815)
77. [🚀 Init](#init) - [line 25318](../youtube-playback-plox.user.js#L25318)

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
| `fn` | [`yieldToMainThread`](../youtube-playback-plox.user.js#L9778) | [9778](../youtube-playback-plox.user.js#L9778) |
| `class` | [`VirtualScroller`](../youtube-playback-plox.user.js#L9795) | [9795](../youtube-playback-plox.user.js#L9795) |

## [📤 Import/Export JSON](../youtube-playback-plox.user.js#L10283)
> [Line 10283](../youtube-playback-plox.user.js#L10283)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSyncData`](../youtube-playback-plox.user.js#L10292) | [10292](../youtube-playback-plox.user.js#L10292) |
| `fn` | [`exportDataToFile`](../youtube-playback-plox.user.js#L10323) | [10323](../youtube-playback-plox.user.js#L10323) |
| `fn` | [`exportStorageDamageReport`](../youtube-playback-plox.user.js#L10376) | [10376](../youtube-playback-plox.user.js#L10376) |
| `fn` | [`runStorageRepairFlow`](../youtube-playback-plox.user.js#L10415) | [10415](../youtube-playback-plox.user.js#L10415) |
| `fn` | [`renderStorageDamageNotice`](../youtube-playback-plox.user.js#L10482) | [10482](../youtube-playback-plox.user.js#L10482) |
| `fn` | [`copyExportDataToClipboard`](../youtube-playback-plox.user.js#L10543) | [10543](../youtube-playback-plox.user.js#L10543) |
| `fn` | [`mergeImportedVideoData`](../youtube-playback-plox.user.js#L10598) | [10598](../youtube-playback-plox.user.js#L10598) |
| `fn` | [`detectImportFormat`](../youtube-playback-plox.user.js#L10659) | [10659](../youtube-playback-plox.user.js#L10659) |
| `fn` | [`hasImportableRecords`](../youtube-playback-plox.user.js#L10673) | [10673](../youtube-playback-plox.user.js#L10673) |
| `fn` | [`looksLikeFreeTubeExport`](../youtube-playback-plox.user.js#L10690) | [10690](../youtube-playback-plox.user.js#L10690) |
| `fn` | [`parseImportPayload`](../youtube-playback-plox.user.js#L10703) | [10703](../youtube-playback-plox.user.js#L10703) |
| `fn` | [`createImportCommitGuard`](../youtube-playback-plox.user.js#L10742) | [10742](../youtube-playback-plox.user.js#L10742) |
| `fn` | [`commitImportedEntries`](../youtube-playback-plox.user.js#L10760) | [10760](../youtube-playback-plox.user.js#L10760) |
| `fn` | [`importDataFromFile`](../youtube-playback-plox.user.js#L10807) | [10807](../youtube-playback-plox.user.js#L10807) |

## [☁️ GitHub Backup](../youtube-playback-plox.user.js#L10901)
> [Line 10901](../youtube-playback-plox.user.js#L10901)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getGitHubErrorMsg`](../youtube-playback-plox.user.js#L10904) | [10904](../youtube-playback-plox.user.js#L10904) |
| `fn` | [`backupToGitHubGist`](../youtube-playback-plox.user.js#L10916) | [10916](../youtube-playback-plox.user.js#L10916) |
| `fn` | [`gistId`](../youtube-playback-plox.user.js#L10946) | [10946](../youtube-playback-plox.user.js#L10946) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L10947) | [10947](../youtube-playback-plox.user.js#L10947) |
| `fn` | [`sendGistRequest`](../youtube-playback-plox.user.js#L10969) | [10969](../youtube-playback-plox.user.js#L10969) |
| `fn` | [`backupToGithubRepository`](../youtube-playback-plox.user.js#L11065) | [11065](../youtube-playback-plox.user.js#L11065) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L11075) | [11075](../youtube-playback-plox.user.js#L11075) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11089) | [11089](../youtube-playback-plox.user.js#L11089) |
| `fn` | [`performRemoteBackup`](../youtube-playback-plox.user.js#L11275) | [11275](../youtube-playback-plox.user.js#L11275) |
| `fn` | [`cleanToken`](../youtube-playback-plox.user.js#L11296) | [11296](../youtube-playback-plox.user.js#L11296) |
| `fn` | [`checkGitHubBackup`](../youtube-playback-plox.user.js#L11375) | [11375](../youtube-playback-plox.user.js#L11375) |
| `fn` | [`intervalMs`](../youtube-playback-plox.user.js#L11411) | [11411](../youtube-playback-plox.user.js#L11411) |

## [📤 Import/Export FreeTube options](../youtube-playback-plox.user.js#L11444)
> [Line 11444](../youtube-playback-plox.user.js#L11444)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTube`](../youtube-playback-plox.user.js#L11445) | [11445](../youtube-playback-plox.user.js#L11445) |
| `fn` | [`importFromFreeTube`](../youtube-playback-plox.user.js#L11484) | [11484](../youtube-playback-plox.user.js#L11484) |

## [🔄 Normalize Video Data](../youtube-playback-plox.user.js#L11626)
> [Line 11626](../youtube-playback-plox.user.js#L11626)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeCompletionHistory`](../youtube-playback-plox.user.js#L11634) | [11634](../youtube-playback-plox.user.js#L11634) |
| `fn` | [`normalizeVideoData`](../youtube-playback-plox.user.js#L11662) | [11662](../youtube-playback-plox.user.js#L11662) |
| `fn` | [`safeText`](../youtube-playback-plox.user.js#L11665) | [11665](../youtube-playback-plox.user.js#L11665) |
| `fn` | [`safeNumber`](../youtube-playback-plox.user.js#L11670) | [11670](../youtube-playback-plox.user.js#L11670) |
| `fn` | [`safeNullableText`](../youtube-playback-plox.user.js#L11674) | [11674](../youtube-playback-plox.user.js#L11674) |

## [🔄 Convert To FreeTube](../youtube-playback-plox.user.js#L11728)
> [Line 11728](../youtube-playback-plox.user.js#L11728)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toFreeTubeFormat`](../youtube-playback-plox.user.js#L11734) | [11734](../youtube-playback-plox.user.js#L11734) |

## [Parse FreeTube DB](../youtube-playback-plox.user.js#L11819)
> [Line 11819](../youtube-playback-plox.user.js#L11819)

| Type | Name | Line |
|---|---|---|
| `fn` | [`parseFreeTubeDB`](../youtube-playback-plox.user.js#L11825) | [11825](../youtube-playback-plox.user.js#L11825) |

## [🔄 Convert From FreeTube](../youtube-playback-plox.user.js#L11912)
> [Line 11912](../youtube-playback-plox.user.js#L11912)

| Type | Name | Line |
|---|---|---|
| `fn` | [`fromFreeTubeFormat`](../youtube-playback-plox.user.js#L11918) | [11918](../youtube-playback-plox.user.js#L11918) |
| `fn` | [`progressPercent`](../youtube-playback-plox.user.js#L11927) | [11927](../youtube-playback-plox.user.js#L11927) |

## [⬆ Export To FreeTube](../youtube-playback-plox.user.js#L11942)
> [Line 11942](../youtube-playback-plox.user.js#L11942)

| Type | Name | Line |
|---|---|---|
| `fn` | [`exportToFreeTubeFormat`](../youtube-playback-plox.user.js#L11947) | [11947](../youtube-playback-plox.user.js#L11947) |

## [⬇ Import From FreeTube](../youtube-playback-plox.user.js#L11986)
> [Line 11986](../youtube-playback-plox.user.js#L11986)

| Type | Name | Line |
|---|---|---|
| `fn` | [`importFromFreeTubeFormat`](../youtube-playback-plox.user.js#L11992) | [11992](../youtube-playback-plox.user.js#L11992) |

## [🔄 Insert Completion Event](../youtube-playback-plox.user.js#L12052)
> [Line 12052](../youtube-playback-plox.user.js#L12052)

| Type | Name | Line |
|---|---|---|
| `fn` | [`insertCompletionEvent`](../youtube-playback-plox.user.js#L12060) | [12060](../youtube-playback-plox.user.js#L12060) |
| `fn` | [`pickVideoInfoFields`](../youtube-playback-plox.user.js#L12088) | [12088](../youtube-playback-plox.user.js#L12088) |

## [💾 Save Video Generic](../youtube-playback-plox.user.js#L12099)
> [Line 12099](../youtube-playback-plox.user.js#L12099)

| Type | Name | Line |
|---|---|---|
| `fn` | [`resetCompletionOnLoop`](../youtube-playback-plox.user.js#L12109) | [12109](../youtube-playback-plox.user.js#L12109) |
| `fn` | [`internalSaveVideoGeneric`](../youtube-playback-plox.user.js#L12127) | [12127](../youtube-playback-plox.user.js#L12127) |
| `fn` | [`isExpectedSessionCurrent`](../youtube-playback-plox.user.js#L12137) | [12137](../youtube-playback-plox.user.js#L12137) |
| `fn` | [`isDestructiveEpochCurrent`](../youtube-playback-plox.user.js#L12143) | [12143](../youtube-playback-plox.user.js#L12143) |
| `fn` | [`commitGuard`](../youtube-playback-plox.user.js#L12146) | [12146](../youtube-playback-plox.user.js#L12146) |
| `fn` | [`defaultPercent`](../youtube-playback-plox.user.js#L12234) | [12234](../youtube-playback-plox.user.js#L12234) |

## [📺 Helpers](../youtube-playback-plox.user.js#L12366)
> [Line 12366](../youtube-playback-plox.user.js#L12366)

_No relevant functions or constants detected._

## [📺 Gets saved video data](../youtube-playback-plox.user.js#L12369)
> [Line 12369](../youtube-playback-plox.user.js#L12369)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSavedVideoData`](../youtube-playback-plox.user.js#L12378) | [12378](../youtube-playback-plox.user.js#L12378) |

## [📺 Get Player Video ID](../youtube-playback-plox.user.js#L12426)
> [Line 12426](../youtube-playback-plox.user.js#L12426)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getPlayerVideoId`](../youtube-playback-plox.user.js#L12462) | [12462](../youtube-playback-plox.user.js#L12462) |
| `fn` | [`invalidatePlayerVideoIdCache`](../youtube-playback-plox.user.js#L12512) | [12512](../youtube-playback-plox.user.js#L12512) |

## [📺 Get YouTube Page Type](../youtube-playback-plox.user.js#L12516)
> [Line 12516](../youtube-playback-plox.user.js#L12516)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTypeFromPageManager`](../youtube-playback-plox.user.js#L12539) | [12539](../youtube-playback-plox.user.js#L12539) |
| `fn` | [`getTypeFromYtApp`](../youtube-playback-plox.user.js#L12579) | [12579](../youtube-playback-plox.user.js#L12579) |
| `fn` | [`detectFromURL`](../youtube-playback-plox.user.js#L12605) | [12605](../youtube-playback-plox.user.js#L12605) |
| `fn` | [`cachePageType`](../youtube-playback-plox.user.js#L12677) | [12677](../youtube-playback-plox.user.js#L12677) |
| `fn` | [`getYouTubePageType`](../youtube-playback-plox.user.js#L12696) | [12696](../youtube-playback-plox.user.js#L12696) |

## [YouTube Resource URL Parser](../youtube-playback-plox.user.js#L12721)
> [Line 12721](../youtube-playback-plox.user.js#L12721)

| Type | Name | Line |
|---|---|---|
| `fn` | [`_parseYouTubeResourceImpl`](../youtube-playback-plox.user.js#L12781) | [12781](../youtube-playback-plox.user.js#L12781) |
| `fn` | [`buildContext`](../youtube-playback-plox.user.js#L12817) | [12817](../youtube-playback-plox.user.js#L12817) |
| `fn` | [`parseYouTubeResource`](../youtube-playback-plox.user.js#L12928) | [12928](../youtube-playback-plox.user.js#L12928) |

## [📺 Get YouTube Video ID from URL](../youtube-playback-plox.user.js#L12938)
> [Line 12938](../youtube-playback-plox.user.js#L12938)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubeVideoIdFromUrl`](../youtube-playback-plox.user.js#L12948) | [12948](../youtube-playback-plox.user.js#L12948) |

## [📺 Get YouTube Video Context from URL](../youtube-playback-plox.user.js#L12960)
> [Line 12960](../youtube-playback-plox.user.js#L12960)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getYouTubeVideoContextFromUrl`](../youtube-playback-plox.user.js#L12972) | [12972](../youtube-playback-plox.user.js#L12972) |

## [📺 Get YouTube Playlist ID from URL](../youtube-playback-plox.user.js#L12988)
> [Line 12988](../youtube-playback-plox.user.js#L12988)

| Type | Name | Line |
|---|---|---|
| `fn` | [`extractYouTubePlaylistIdFromUrl`](../youtube-playback-plox.user.js#L12996) | [12996](../youtube-playback-plox.user.js#L12996) |
| `fn` | [`classifyPlaylist`](../youtube-playback-plox.user.js#L13020) | [13020](../youtube-playback-plox.user.js#L13020) |

## [📺 get Playlist Name](../youtube-playback-plox.user.js#L13033)
> [Line 13033](../youtube-playback-plox.user.js#L13033)

| Type | Name | Line |
|---|---|---|
| `fn` | [`shouldThrottlePlaylistNameFetch`](../youtube-playback-plox.user.js#L13054) | [13054](../youtube-playback-plox.user.js#L13054) |
| `fn` | [`extractYtInitialData`](../youtube-playback-plox.user.js#L13091) | [13091](../youtube-playback-plox.user.js#L13091) |
| `fn` | [`getPlaylistName`](../youtube-playback-plox.user.js#L13197) | [13197](../youtube-playback-plox.user.js#L13197) |
| `fn` | [`requestPromise`](../youtube-playback-plox.user.js#L13213) | [13213](../youtube-playback-plox.user.js#L13213) |
| `fn` | [`resolved`](../youtube-playback-plox.user.js#L13306) | [13306](../youtube-playback-plox.user.js#L13306) |

## [🕒 Time Display](../youtube-playback-plox.user.js#L13333)
> [Line 13333](../youtube-playback-plox.user.js#L13333)

| Type | Name | Line |
|---|---|---|
| `fn` | [`cancelPendingDisplayClear`](../youtube-playback-plox.user.js#L13357) | [13357](../youtube-playback-plox.user.js#L13357) |
| `fn` | [`scheduleDisplayClear`](../youtube-playback-plox.user.js#L13370) | [13370](../youtube-playback-plox.user.js#L13370) |

## [🖼️ Display Button Helpers](../youtube-playback-plox.user.js#L13379)
> [Line 13379](../youtube-playback-plox.user.js#L13379)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getTimeDisplayMessage`](../youtube-playback-plox.user.js#L13387) | [13387](../youtube-playback-plox.user.js#L13387) |
| `fn` | [`hasTimeDisplayMessage`](../youtube-playback-plox.user.js#L13396) | [13396](../youtube-playback-plox.user.js#L13396) |
| `fn` | [`updateDisplayMessage`](../youtube-playback-plox.user.js#L13407) | [13407](../youtube-playback-plox.user.js#L13407) |
| `fn` | [`showDisplayMessage`](../youtube-playback-plox.user.js#L13434) | [13434](../youtube-playback-plox.user.js#L13434) |
| `fn` | [`restoreDisplayButtons`](../youtube-playback-plox.user.js#L13452) | [13452](../youtube-playback-plox.user.js#L13452) |
| `fn` | [`createSplitButtonGroup`](../youtube-playback-plox.user.js#L13483) | [13483](../youtube-playback-plox.user.js#L13483) |
| `fn` | [`getDisplayContextVideo`](../youtube-playback-plox.user.js#L13508) | [13508](../youtube-playback-plox.user.js#L13508) |
| `fn` | [`getDisplayContextPlayer`](../youtube-playback-plox.user.js#L13523) | [13523](../youtube-playback-plox.user.js#L13523) |
| `fn` | [`getPlaybackNotificationKind`](../youtube-playback-plox.user.js#L13538) | [13538](../youtube-playback-plox.user.js#L13538) |
| `fn` | [`buildPlaybackNotificationMessage`](../youtube-playback-plox.user.js#L13555) | [13555](../youtube-playback-plox.user.js#L13555) |
| `fn` | [`setupManualSaveButton`](../youtube-playback-plox.user.js#L13593) | [13593](../youtube-playback-plox.user.js#L13593) |
| `fn` | [`getActiveShortsControlsContainer`](../youtube-playback-plox.user.js#L13653) | [13653](../youtube-playback-plox.user.js#L13653) |
| `fn` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13698) | [13698](../youtube-playback-plox.user.js#L13698) |
| `module` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13698) | [13698](../youtube-playback-plox.user.js#L13698) |
| `fn` | [`getDisplayDisposables`](../youtube-playback-plox.user.js#L13720) | [13720](../youtube-playback-plox.user.js#L13720) |
| `fn` | [`disposeDisplayNode`](../youtube-playback-plox.user.js#L13733) | [13733](../youtube-playback-plox.user.js#L13733) |
| `fn` | [`getDisplay`](../youtube-playback-plox.user.js#L13740) | [13740](../youtube-playback-plox.user.js#L13740) |
| `fn` | [`matchesIdentity`](../youtube-playback-plox.user.js#L13750) | [13750](../youtube-playback-plox.user.js#L13750) |
| `fn` | [`getContextFromVideo`](../youtube-playback-plox.user.js#L13758) | [13758](../youtube-playback-plox.user.js#L13758) |
| `fn` | [`getFixedTimeMessage`](../youtube-playback-plox.user.js#L13766) | [13766](../youtube-playback-plox.user.js#L13766) |
| `fn` | [`releasePlayListener`](../youtube-playback-plox.user.js#L13789) | [13789](../youtube-playback-plox.user.js#L13789) |
| `fn` | [`addPlayClearListener`](../youtube-playback-plox.user.js#L13801) | [13801](../youtube-playback-plox.user.js#L13801) |
| `fn` | [`handlePlay`](../youtube-playback-plox.user.js#L13804) | [13804](../youtube-playback-plox.user.js#L13804) |
| `fn` | [`clearMessageContent`](../youtube-playback-plox.user.js#L13814) | [13814](../youtube-playback-plox.user.js#L13814) |
| `fn` | [`applySavedStateToDisplay`](../youtube-playback-plox.user.js#L13819) | [13819](../youtube-playback-plox.user.js#L13819) |
| `fn` | [`applyFixedStateToDisplay`](../youtube-playback-plox.user.js#L13842) | [13842](../youtube-playback-plox.user.js#L13842) |
| `fn` | [`scheduleShortsFrame`](../youtube-playback-plox.user.js#L13862) | [13862](../youtube-playback-plox.user.js#L13862) |
| `fn` | [`reanchorShortsDisplay`](../youtube-playback-plox.user.js#L13871) | [13871](../youtube-playback-plox.user.js#L13871) |
| `fn` | [`reattach`](../youtube-playback-plox.user.js#L13880) | [13880](../youtube-playback-plox.user.js#L13880) |
| `fn` | [`isMobileWatchDisplayFallback`](../youtube-playback-plox.user.js#L13928) | [13928](../youtube-playback-plox.user.js#L13928) |
| `fn` | [`ensure`](../youtube-playback-plox.user.js#L13942) | [13942](../youtube-playback-plox.user.js#L13942) |
| `fn` | [`target`](../youtube-playback-plox.user.js#L14055) | [14055](../youtube-playback-plox.user.js#L14055) |
| `fn` | [`show`](../youtube-playback-plox.user.js#L14115) | [14115](../youtube-playback-plox.user.js#L14115) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L14186) | [14186](../youtube-playback-plox.user.js#L14186) |
| `fn` | [`destroy`](../youtube-playback-plox.user.js#L14208) | [14208](../youtube-playback-plox.user.js#L14208) |
| `fn` | [`bind`](../youtube-playback-plox.user.js#L14222) | [14222](../youtube-playback-plox.user.js#L14222) |
| `fn` | [`release`](../youtube-playback-plox.user.js#L14226) | [14226](../youtube-playback-plox.user.js#L14226) |
| `fn` | [`syncFixedTime`](../youtube-playback-plox.user.js#L14233) | [14233](../youtube-playback-plox.user.js#L14233) |
| `fn` | [`syncSavedState`](../youtube-playback-plox.user.js#L14251) | [14251](../youtube-playback-plox.user.js#L14251) |
| `fn` | [`startShortsPanelObserver`](../youtube-playback-plox.user.js#L14265) | [14265](../youtube-playback-plox.user.js#L14265) |
| `fn` | [`stopShortsPanelObserver`](../youtube-playback-plox.user.js#L14313) | [14313](../youtube-playback-plox.user.js#L14313) |

## [🍞 Toasts](../youtube-playback-plox.user.js#L14340)
> [Line 14340](../youtube-playback-plox.user.js#L14340)

| Type | Name | Line |
|---|---|---|
| `fn` | [`disposeToastRuntime`](../youtube-playback-plox.user.js#L14352) | [14352](../youtube-playback-plox.user.js#L14352) |
| `fn` | [`registerToastRuntime`](../youtube-playback-plox.user.js#L14380) | [14380](../youtube-playback-plox.user.js#L14380) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14381) | [14381](../youtube-playback-plox.user.js#L14381) |
| `fn` | [`createToastContainer`](../youtube-playback-plox.user.js#L14397) | [14397](../youtube-playback-plox.user.js#L14397) |
| `fn` | [`fadeAndRemoveToast`](../youtube-playback-plox.user.js#L14430) | [14430](../youtube-playback-plox.user.js#L14430) |
| `fn` | [`onTransitionEnd`](../youtube-playback-plox.user.js#L14451) | [14451](../youtube-playback-plox.user.js#L14451) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14475) | [14475](../youtube-playback-plox.user.js#L14475) |
| `fn` | [`showFloatingToast`](../youtube-playback-plox.user.js#L14499) | [14499](../youtube-playback-plox.user.js#L14499) |

## [⚙️ Settings UI Rendering Helpers](../youtube-playback-plox.user.js#L14657)
> [Line 14657](../youtube-playback-plox.user.js#L14657)

| Type | Name | Line |
|---|---|---|
| `fn` | [`renderLanguageSection`](../youtube-playback-plox.user.js#L14660) | [14660](../youtube-playback-plox.user.js#L14660) |

## [🗂️ Settings Schema - Data-Driven UI](../youtube-playback-plox.user.js#L14704)
> [Line 14704](../youtube-playback-plox.user.js#L14704)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSchemaField`](../youtube-playback-plox.user.js#L14744) | [14744](../youtube-playback-plox.user.js#L14744) |
| `fn` | [`getSchemaFieldsBySection`](../youtube-playback-plox.user.js#L14750) | [14750](../youtube-playback-plox.user.js#L14750) |
| `fn` | [`createFormField`](../youtube-playback-plox.user.js#L14758) | [14758](../youtube-playback-plox.user.js#L14758) |
| `fn` | [`renderFields`](../youtube-playback-plox.user.js#L14804) | [14804](../youtube-playback-plox.user.js#L14804) |
| `fn` | [`renderGeneralSettingSection`](../youtube-playback-plox.user.js#L14808) | [14808](../youtube-playback-plox.user.js#L14808) |
| `fn` | [`renderManualSavingOptionsSection`](../youtube-playback-plox.user.js#L14811) | [14811](../youtube-playback-plox.user.js#L14811) |
| `fn` | [`renderAutomaticSavingOptionsSection`](../youtube-playback-plox.user.js#L14827) | [14827](../youtube-playback-plox.user.js#L14827) |
| `fn` | [`renderNotificationSettingsSection`](../youtube-playback-plox.user.js#L14836) | [14836](../youtube-playback-plox.user.js#L14836) |
| `fn` | [`renderAutoCleanupSection`](../youtube-playback-plox.user.js#L14866) | [14866](../youtube-playback-plox.user.js#L14866) |
| `fn` | [`renderGitHubBackupSection`](../youtube-playback-plox.user.js#L14880) | [14880](../youtube-playback-plox.user.js#L14880) |
| `fn` | [`renderTabContent`](../youtube-playback-plox.user.js#L14884) | [14884](../youtube-playback-plox.user.js#L14884) |

## [⚙️ Settings UI](../youtube-playback-plox.user.js#L15022)
> [Line 15022](../youtube-playback-plox.user.js#L15022)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSettingsUI`](../youtube-playback-plox.user.js#L15025) | [15025](../youtube-playback-plox.user.js#L15025) |
| `fn` | [`closeModal`](../youtube-playback-plox.user.js#L15056) | [15056](../youtube-playback-plox.user.js#L15056) |
| `fn` | [`onSettingsKeyDown`](../youtube-playback-plox.user.js#L15078) | [15078](../youtube-playback-plox.user.js#L15078) |
| `fn` | [`updateAlertPreview`](../youtube-playback-plox.user.js#L15161) | [15161](../youtube-playback-plox.user.js#L15161) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15248) | [15248](../youtube-playback-plox.user.js#L15248) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15249) | [15249](../youtube-playback-plox.user.js#L15249) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15338) | [15338](../youtube-playback-plox.user.js#L15338) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15339) | [15339](../youtube-playback-plox.user.js#L15339) |
| `fn` | [`getInnerTubeClientVersion`](../youtube-playback-plox.user.js#L15371) | [15371](../youtube-playback-plox.user.js#L15371) |
| `fn` | [`idbDiag`](../youtube-playback-plox.user.js#L15400) | [15400](../youtube-playback-plox.user.js#L15400) |
| `fn` | [`safeModeActive`](../youtube-playback-plox.user.js#L15418) | [15418](../youtube-playback-plox.user.js#L15418) |
| `fn` | [`activeSessions`](../youtube-playback-plox.user.js#L15419) | [15419](../youtube-playback-plox.user.js#L15419) |

## [📢 Notify Seek or Progress](../youtube-playback-plox.user.js#L15533)
> [Line 15533](../youtube-playback-plox.user.js#L15533)

| Type | Name | Line |
|---|---|---|
| `fn` | [`notifySeekOrProgress`](../youtube-playback-plox.user.js#L15535) | [15535](../youtube-playback-plox.user.js#L15535) |

## [🎵 Video Selection](../youtube-playback-plox.user.js#L15591)
> [Line 15591](../youtube-playback-plox.user.js#L15591)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toggleManagementMode`](../youtube-playback-plox.user.js#L15606) | [15606](../youtube-playback-plox.user.js#L15606) |
| `fn` | [`buildSkipParts`](../youtube-playback-plox.user.js#L15625) | [15625](../youtube-playback-plox.user.js#L15625) |
| `fn` | [`updateFooterButtons`](../youtube-playback-plox.user.js#L15639) | [15639](../youtube-playback-plox.user.js#L15639) |
| `fn` | [`getCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15716) | [15716](../youtube-playback-plox.user.js#L15716) |
| `fn` | [`setCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15723) | [15723](../youtube-playback-plox.user.js#L15723) |
| `fn` | [`createFooterActionMenu`](../youtube-playback-plox.user.js#L15765) | [15765](../youtube-playback-plox.user.js#L15765) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L15795) | [15795](../youtube-playback-plox.user.js#L15795) |
| `fn` | [`closeMenu`](../youtube-playback-plox.user.js#L15799) | [15799](../youtube-playback-plox.user.js#L15799) |
| `fn` | [`openMenu`](../youtube-playback-plox.user.js#L15808) | [15808](../youtube-playback-plox.user.js#L15808) |
| `fn` | [`closeImportMenu`](../youtube-playback-plox.user.js#L15904) | [15904](../youtube-playback-plox.user.js#L15904) |
| `fn` | [`onImportOutsideClick`](../youtube-playback-plox.user.js#L15913) | [15913](../youtube-playback-plox.user.js#L15913) |
| `fn` | [`refreshPlaylistState`](../youtube-playback-plox.user.js#L16315) | [16315](../youtube-playback-plox.user.js#L16315) |
| `fn` | [`updateManagementFooterState`](../youtube-playback-plox.user.js#L16377) | [16377](../youtube-playback-plox.user.js#L16377) |
| `fn` | [`togglePlaylistCreationMode`](../youtube-playback-plox.user.js#L16407) | [16407](../youtube-playback-plox.user.js#L16407) |
| `fn` | [`copyToClipboard`](../youtube-playback-plox.user.js#L16426) | [16426](../youtube-playback-plox.user.js#L16426) |
| `fn` | [`showSuccess`](../youtube-playback-plox.user.js#L16439) | [16439](../youtube-playback-plox.user.js#L16439) |
| `fn` | [`syncSelectionCheckboxes`](../youtube-playback-plox.user.js#L16520) | [16520](../youtube-playback-plox.user.js#L16520) |
| `fn` | [`createClearSelectionButton`](../youtube-playback-plox.user.js#L16533) | [16533](../youtube-playback-plox.user.js#L16533) |
| `fn` | [`toggleVideoSelection`](../youtube-playback-plox.user.js#L16551) | [16551](../youtube-playback-plox.user.js#L16551) |

## [📺 Video Observer & Processing Manager](../youtube-playback-plox.user.js#L16583)
> [Line 16583](../youtube-playback-plox.user.js#L16583)

| Type | Name | Line |
|---|---|---|
| `fn` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16589) | [16589](../youtube-playback-plox.user.js#L16589) |
| `module` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16589) | [16589](../youtube-playback-plox.user.js#L16589) |
| `fn` | [`isMiniplayerBlockingPreview`](../youtube-playback-plox.user.js#L16590) | [16590](../youtube-playback-plox.user.js#L16590) |
| `module` | [`CONTEXTS`](../youtube-playback-plox.user.js#L16599) | [16599](../youtube-playback-plox.user.js#L16599) |
| `fn` | [`getContextRoot`](../youtube-playback-plox.user.js#L16614) | [16614](../youtube-playback-plox.user.js#L16614) |
| `fn` | [`getContextRoots`](../youtube-playback-plox.user.js#L16647) | [16647](../youtube-playback-plox.user.js#L16647) |
| `fn` | [`computeContextScore`](../youtube-playback-plox.user.js#L16669) | [16669](../youtube-playback-plox.user.js#L16669) |
| `fn` | [`resolveContext`](../youtube-playback-plox.user.js#L16686) | [16686](../youtube-playback-plox.user.js#L16686) |
| `fn` | [`getIneligibilityReason`](../youtube-playback-plox.user.js#L16721) | [16721](../youtube-playback-plox.user.js#L16721) |
| `fn` | [`canProcessContext`](../youtube-playback-plox.user.js#L16746) | [16746](../youtube-playback-plox.user.js#L16746) |
| `fn` | [`isContextLocked`](../youtube-playback-plox.user.js#L16748) | [16748](../youtube-playback-plox.user.js#L16748) |
| `fn` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16772) | [16772](../youtube-playback-plox.user.js#L16772) |
| `module` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16772) | [16772](../youtube-playback-plox.user.js#L16772) |
| `fn` | [`emit`](../youtube-playback-plox.user.js#L16774) | [16774](../youtube-playback-plox.user.js#L16774) |
| `fn` | [`logRoutingDecision`](../youtube-playback-plox.user.js#L16797) | [16797](../youtube-playback-plox.user.js#L16797) |
| `fn` | [`shouldDropVideoEvent`](../youtube-playback-plox.user.js#L16806) | [16806](../youtube-playback-plox.user.js#L16806) |
| `fn` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16815) | [16815](../youtube-playback-plox.user.js#L16815) |
| `module` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16815) | [16815](../youtube-playback-plox.user.js#L16815) |
| `fn` | [`prune`](../youtube-playback-plox.user.js#L16826) | [16826](../youtube-playback-plox.user.js#L16826) |
| `fn` | [`getTotal`](../youtube-playback-plox.user.js#L16831) | [16831](../youtube-playback-plox.user.js#L16831) |
| `fn` | [`track`](../youtube-playback-plox.user.js#L16836) | [16836](../youtube-playback-plox.user.js#L16836) |
| `fn` | [`note`](../youtube-playback-plox.user.js#L16856) | [16856](../youtube-playback-plox.user.js#L16856) |
| `fn` | [`maybeExit`](../youtube-playback-plox.user.js#L16860) | [16860](../youtube-playback-plox.user.js#L16860) |
| `fn` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16878) | [16878](../youtube-playback-plox.user.js#L16878) |
| `module` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16878) | [16878](../youtube-playback-plox.user.js#L16878) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L16880) | [16880](../youtube-playback-plox.user.js#L16880) |
| `fn` | [`ensureForSession`](../youtube-playback-plox.user.js#L16888) | [16888](../youtube-playback-plox.user.js#L16888) |

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16938)
> [Line 16938](../youtube-playback-plox.user.js#L16938)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16951) | [16951](../youtube-playback-plox.user.js#L16951) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16951) | [16951](../youtube-playback-plox.user.js#L16951) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L16973) | [16973](../youtube-playback-plox.user.js#L16973) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L16993) | [16993](../youtube-playback-plox.user.js#L16993) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L17021) | [17021](../youtube-playback-plox.user.js#L17021) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L17068) | [17068](../youtube-playback-plox.user.js#L17068) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L17101) | [17101](../youtube-playback-plox.user.js#L17101) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L17123) | [17123](../youtube-playback-plox.user.js#L17123) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17143) | [17143](../youtube-playback-plox.user.js#L17143) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17199) | [17199](../youtube-playback-plox.user.js#L17199) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17267) | [17267](../youtube-playback-plox.user.js#L17267) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17277) | [17277](../youtube-playback-plox.user.js#L17277) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17288) | [17288](../youtube-playback-plox.user.js#L17288) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17320) | [17320](../youtube-playback-plox.user.js#L17320) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17368) | [17368](../youtube-playback-plox.user.js#L17368) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17379) | [17379](../youtube-playback-plox.user.js#L17379) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17403) | [17403](../youtube-playback-plox.user.js#L17403) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17529) | [17529](../youtube-playback-plox.user.js#L17529) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17753) | [17753](../youtube-playback-plox.user.js#L17753) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17794) | [17794](../youtube-playback-plox.user.js#L17794) |

## [Processing Functions](../youtube-playback-plox.user.js#L17824)
> [Line 17824](../youtube-playback-plox.user.js#L17824)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17841) | [17841](../youtube-playback-plox.user.js#L17841) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17867) | [17867](../youtube-playback-plox.user.js#L17867) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17911) | [17911](../youtube-playback-plox.user.js#L17911) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17938) | [17938](../youtube-playback-plox.user.js#L17938) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17948) | [17948](../youtube-playback-plox.user.js#L17948) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17948) | [17948](../youtube-playback-plox.user.js#L17948) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17968) | [17968](../youtube-playback-plox.user.js#L17968) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L17973) | [17973](../youtube-playback-plox.user.js#L17973) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L17978) | [17978](../youtube-playback-plox.user.js#L17978) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L17985) | [17985](../youtube-playback-plox.user.js#L17985) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L17991) | [17991](../youtube-playback-plox.user.js#L17991) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L18009) | [18009](../youtube-playback-plox.user.js#L18009) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L18107) | [18107](../youtube-playback-plox.user.js#L18107) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18171) | [18171](../youtube-playback-plox.user.js#L18171) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18217) | [18217](../youtube-playback-plox.user.js#L18217) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18249) | [18249](../youtube-playback-plox.user.js#L18249) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18268) | [18268](../youtube-playback-plox.user.js#L18268) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18272) | [18272](../youtube-playback-plox.user.js#L18272) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18285) | [18285](../youtube-playback-plox.user.js#L18285) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18302) | [18302](../youtube-playback-plox.user.js#L18302) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18313) | [18313](../youtube-playback-plox.user.js#L18313) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18325) | [18325](../youtube-playback-plox.user.js#L18325) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18358) | [18358](../youtube-playback-plox.user.js#L18358) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18372) | [18372](../youtube-playback-plox.user.js#L18372) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18447) | [18447](../youtube-playback-plox.user.js#L18447) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18472) | [18472](../youtube-playback-plox.user.js#L18472) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18481) | [18481](../youtube-playback-plox.user.js#L18481) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18512) | [18512](../youtube-playback-plox.user.js#L18512) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18522) | [18522](../youtube-playback-plox.user.js#L18522) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18661) | [18661](../youtube-playback-plox.user.js#L18661) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18686) | [18686](../youtube-playback-plox.user.js#L18686) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18820) | [18820](../youtube-playback-plox.user.js#L18820) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L19031) | [19031](../youtube-playback-plox.user.js#L19031) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L19144) | [19144](../youtube-playback-plox.user.js#L19144) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19259) | [19259](../youtube-playback-plox.user.js#L19259) |

## [PlaybackController](../youtube-playback-plox.user.js#L19314)
> [Line 19314](../youtube-playback-plox.user.js#L19314)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19329) | [19329](../youtube-playback-plox.user.js#L19329) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19355) | [19355](../youtube-playback-plox.user.js#L19355) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19410) | [19410](../youtube-playback-plox.user.js#L19410) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19427) | [19427](../youtube-playback-plox.user.js#L19427) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19451) | [19451](../youtube-playback-plox.user.js#L19451) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19452) | [19452](../youtube-playback-plox.user.js#L19452) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19453) | [19453](../youtube-playback-plox.user.js#L19453) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19454) | [19454](../youtube-playback-plox.user.js#L19454) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19460) | [19460](../youtube-playback-plox.user.js#L19460) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19464) | [19464](../youtube-playback-plox.user.js#L19464) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19473) | [19473](../youtube-playback-plox.user.js#L19473) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19691) | [19691](../youtube-playback-plox.user.js#L19691) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19706) | [19706](../youtube-playback-plox.user.js#L19706) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19861) | [19861](../youtube-playback-plox.user.js#L19861) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L20012)
> [Line 20012](../youtube-playback-plox.user.js#L20012)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L20049) | [20049](../youtube-playback-plox.user.js#L20049) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L20064) | [20064](../youtube-playback-plox.user.js#L20064) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L20104) | [20104](../youtube-playback-plox.user.js#L20104) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L20117) | [20117](../youtube-playback-plox.user.js#L20117) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L20127) | [20127](../youtube-playback-plox.user.js#L20127) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20172) | [20172](../youtube-playback-plox.user.js#L20172) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20561)
> [Line 20561](../youtube-playback-plox.user.js#L20561)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20579) | [20579](../youtube-playback-plox.user.js#L20579) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20590) | [20590](../youtube-playback-plox.user.js#L20590) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20666) | [20666](../youtube-playback-plox.user.js#L20666) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20682) | [20682](../youtube-playback-plox.user.js#L20682) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20690) | [20690](../youtube-playback-plox.user.js#L20690) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20707) | [20707](../youtube-playback-plox.user.js#L20707) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20710) | [20710](../youtube-playback-plox.user.js#L20710) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20763)
> [Line 20763](../youtube-playback-plox.user.js#L20763)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20772) | [20772](../youtube-playback-plox.user.js#L20772) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20775) | [20775](../youtube-playback-plox.user.js#L20775) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20820) | [20820](../youtube-playback-plox.user.js#L20820) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20823) | [20823](../youtube-playback-plox.user.js#L20823) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20829) | [20829](../youtube-playback-plox.user.js#L20829) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20850) | [20850](../youtube-playback-plox.user.js#L20850) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L20971) | [20971](../youtube-playback-plox.user.js#L20971) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L21026) | [21026](../youtube-playback-plox.user.js#L21026) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L21051)
> [Line 21051](../youtube-playback-plox.user.js#L21051)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L21079) | [21079](../youtube-playback-plox.user.js#L21079) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L21093) | [21093](../youtube-playback-plox.user.js#L21093) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21159) | [21159](../youtube-playback-plox.user.js#L21159) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21182)
> [Line 21182](../youtube-playback-plox.user.js#L21182)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21189) | [21189](../youtube-playback-plox.user.js#L21189) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21201) | [21201](../youtube-playback-plox.user.js#L21201) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21205) | [21205](../youtube-playback-plox.user.js#L21205) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21222) | [21222](../youtube-playback-plox.user.js#L21222) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21285) | [21285](../youtube-playback-plox.user.js#L21285) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21310) | [21310](../youtube-playback-plox.user.js#L21310) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21342) | [21342](../youtube-playback-plox.user.js#L21342) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21386) | [21386](../youtube-playback-plox.user.js#L21386) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21398) | [21398](../youtube-playback-plox.user.js#L21398) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21419) | [21419](../youtube-playback-plox.user.js#L21419) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21449) | [21449](../youtube-playback-plox.user.js#L21449) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21482) | [21482](../youtube-playback-plox.user.js#L21482) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21503) | [21503](../youtube-playback-plox.user.js#L21503) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21533) | [21533](../youtube-playback-plox.user.js#L21533) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21582) | [21582](../youtube-playback-plox.user.js#L21582) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21657) | [21657](../youtube-playback-plox.user.js#L21657) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21670) | [21670](../youtube-playback-plox.user.js#L21670) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21684) | [21684](../youtube-playback-plox.user.js#L21684) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21699) | [21699](../youtube-playback-plox.user.js#L21699) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21732) | [21732](../youtube-playback-plox.user.js#L21732) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21737) | [21737](../youtube-playback-plox.user.js#L21737) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21823) | [21823](../youtube-playback-plox.user.js#L21823) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21834) | [21834](../youtube-playback-plox.user.js#L21834) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21914) | [21914](../youtube-playback-plox.user.js#L21914) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21931) | [21931](../youtube-playback-plox.user.js#L21931) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L21959) | [21959](../youtube-playback-plox.user.js#L21959) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L22094)
> [Line 22094](../youtube-playback-plox.user.js#L22094)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L22097) | [22097](../youtube-playback-plox.user.js#L22097) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L22112) | [22112](../youtube-playback-plox.user.js#L22112) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22123)
> [Line 22123](../youtube-playback-plox.user.js#L22123)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22126) | [22126](../youtube-playback-plox.user.js#L22126) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22264) | [22264](../youtube-playback-plox.user.js#L22264) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22274) | [22274](../youtube-playback-plox.user.js#L22274) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22344) | [22344](../youtube-playback-plox.user.js#L22344) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22353) | [22353](../youtube-playback-plox.user.js#L22353) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22384)
> [Line 22384](../youtube-playback-plox.user.js#L22384)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22393) | [22393](../youtube-playback-plox.user.js#L22393) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22420) | [22420](../youtube-playback-plox.user.js#L22420) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22433) | [22433](../youtube-playback-plox.user.js#L22433) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22437) | [22437](../youtube-playback-plox.user.js#L22437) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22503) | [22503](../youtube-playback-plox.user.js#L22503) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22525) | [22525](../youtube-playback-plox.user.js#L22525) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22558) | [22558](../youtube-playback-plox.user.js#L22558) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22587) | [22587](../youtube-playback-plox.user.js#L22587) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22628) | [22628](../youtube-playback-plox.user.js#L22628) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22676) | [22676](../youtube-playback-plox.user.js#L22676) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22682) | [22682](../youtube-playback-plox.user.js#L22682) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22701) | [22701](../youtube-playback-plox.user.js#L22701) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22735) | [22735](../youtube-playback-plox.user.js#L22735) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22787) | [22787](../youtube-playback-plox.user.js#L22787) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22802) | [22802](../youtube-playback-plox.user.js#L22802) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22843) | [22843](../youtube-playback-plox.user.js#L22843) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22876) | [22876](../youtube-playback-plox.user.js#L22876) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22882) | [22882](../youtube-playback-plox.user.js#L22882) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22898) | [22898](../youtube-playback-plox.user.js#L22898) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22908) | [22908](../youtube-playback-plox.user.js#L22908) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22916) | [22916](../youtube-playback-plox.user.js#L22916) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22921) | [22921](../youtube-playback-plox.user.js#L22921) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22928) | [22928](../youtube-playback-plox.user.js#L22928) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22931) | [22931](../youtube-playback-plox.user.js#L22931) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22935) | [22935](../youtube-playback-plox.user.js#L22935) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L22981) | [22981](../youtube-playback-plox.user.js#L22981) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L22981) | [22981](../youtube-playback-plox.user.js#L22981) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L22995) | [22995](../youtube-playback-plox.user.js#L22995) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23269) | [23269](../youtube-playback-plox.user.js#L23269) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23270) | [23270](../youtube-playback-plox.user.js#L23270) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23302) | [23302](../youtube-playback-plox.user.js#L23302) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23319) | [23319](../youtube-playback-plox.user.js#L23319) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23320) | [23320](../youtube-playback-plox.user.js#L23320) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23336) | [23336](../youtube-playback-plox.user.js#L23336) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23337) | [23337](../youtube-playback-plox.user.js#L23337) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23386) | [23386](../youtube-playback-plox.user.js#L23386) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23417) | [23417](../youtube-playback-plox.user.js#L23417) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23456) | [23456](../youtube-playback-plox.user.js#L23456) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23478) | [23478](../youtube-playback-plox.user.js#L23478) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23512) | [23512](../youtube-playback-plox.user.js#L23512) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23535) | [23535](../youtube-playback-plox.user.js#L23535) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23549) | [23549](../youtube-playback-plox.user.js#L23549) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23695) | [23695](../youtube-playback-plox.user.js#L23695) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23845) | [23845](../youtube-playback-plox.user.js#L23845) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23901) | [23901](../youtube-playback-plox.user.js#L23901) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23910) | [23910](../youtube-playback-plox.user.js#L23910) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23911) | [23911](../youtube-playback-plox.user.js#L23911) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23917) | [23917](../youtube-playback-plox.user.js#L23917) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23932) | [23932](../youtube-playback-plox.user.js#L23932) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L23967) | [23967](../youtube-playback-plox.user.js#L23967) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L23984) | [23984](../youtube-playback-plox.user.js#L23984) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L24033) | [24033](../youtube-playback-plox.user.js#L24033) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L24080) | [24080](../youtube-playback-plox.user.js#L24080) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L24094) | [24094](../youtube-playback-plox.user.js#L24094) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24323) | [24323](../youtube-playback-plox.user.js#L24323) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24346) | [24346](../youtube-playback-plox.user.js#L24346) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24347) | [24347](../youtube-playback-plox.user.js#L24347) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24405)
> [Line 24405](../youtube-playback-plox.user.js#L24405)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24424) | [24424](../youtube-playback-plox.user.js#L24424) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24425) | [24425](../youtube-playback-plox.user.js#L24425) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24454) | [24454](../youtube-playback-plox.user.js#L24454) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24469) | [24469](../youtube-playback-plox.user.js#L24469) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24489) | [24489](../youtube-playback-plox.user.js#L24489) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24673) | [24673](../youtube-playback-plox.user.js#L24673) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24676) | [24676](../youtube-playback-plox.user.js#L24676) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24689) | [24689](../youtube-playback-plox.user.js#L24689) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24757)
> [Line 24757](../youtube-playback-plox.user.js#L24757)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24766) | [24766](../youtube-playback-plox.user.js#L24766) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24776) | [24776](../youtube-playback-plox.user.js#L24776) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24789) | [24789](../youtube-playback-plox.user.js#L24789) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24815)
> [Line 24815](../youtube-playback-plox.user.js#L24815)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24824) | [24824](../youtube-playback-plox.user.js#L24824) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24846) | [24846](../youtube-playback-plox.user.js#L24846) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24873) | [24873](../youtube-playback-plox.user.js#L24873) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L25094) | [25094](../youtube-playback-plox.user.js#L25094) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L25114) | [25114](../youtube-playback-plox.user.js#L25114) |

## [🚀 Init](../youtube-playback-plox.user.js#L25318)
> [Line 25318](../youtube-playback-plox.user.js#L25318)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25331) | [25331](../youtube-playback-plox.user.js#L25331) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25355) | [25355](../youtube-playback-plox.user.js#L25355) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25763) | [25763](../youtube-playback-plox.user.js#L25763) |

