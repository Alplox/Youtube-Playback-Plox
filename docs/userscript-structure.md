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
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16942](../youtube-playback-plox.user.js#L16942)
64. [Processing Functions](#processing-functions) - [line 17828](../youtube-playback-plox.user.js#L17828)
65. [PlaybackController](#playbackcontroller) - [line 19318](../youtube-playback-plox.user.js#L19318)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 20016](../youtube-playback-plox.user.js#L20016)
67. [📂 Sort UI](#sort-ui) - [line 20565](../youtube-playback-plox.user.js#L20565)
68. [📂 Filters UI](#filters-ui) - [line 20767](../youtube-playback-plox.user.js#L20767)
69. [📂 Video List UI](#video-list-ui) - [line 21055](../youtube-playback-plox.user.js#L21055)
70. [📁 Update Video List](#update-video-list) - [line 21186](../youtube-playback-plox.user.js#L21186)
71. [🔘 Floating Button](#floating-button) - [line 22098](../youtube-playback-plox.user.js#L22098)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22127](../youtube-playback-plox.user.js#L22127)
73. [📂 Video Entry](#video-entry) - [line 22388](../youtube-playback-plox.user.js#L22388)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24409](../youtube-playback-plox.user.js#L24409)
75. [⚙️ Menu Commands](#menu-commands) - [line 24761](../youtube-playback-plox.user.js#L24761)
76. [🔄 Data Migration](#data-migration) - [line 24819](../youtube-playback-plox.user.js#L24819)
77. [🚀 Init](#init) - [line 25322](../youtube-playback-plox.user.js#L25322)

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

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16942)
> [Line 16942](../youtube-playback-plox.user.js#L16942)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16955) | [16955](../youtube-playback-plox.user.js#L16955) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16955) | [16955](../youtube-playback-plox.user.js#L16955) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L16977) | [16977](../youtube-playback-plox.user.js#L16977) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L16997) | [16997](../youtube-playback-plox.user.js#L16997) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L17025) | [17025](../youtube-playback-plox.user.js#L17025) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L17072) | [17072](../youtube-playback-plox.user.js#L17072) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L17105) | [17105](../youtube-playback-plox.user.js#L17105) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L17127) | [17127](../youtube-playback-plox.user.js#L17127) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17147) | [17147](../youtube-playback-plox.user.js#L17147) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17203) | [17203](../youtube-playback-plox.user.js#L17203) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17271) | [17271](../youtube-playback-plox.user.js#L17271) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17281) | [17281](../youtube-playback-plox.user.js#L17281) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17292) | [17292](../youtube-playback-plox.user.js#L17292) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17324) | [17324](../youtube-playback-plox.user.js#L17324) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17372) | [17372](../youtube-playback-plox.user.js#L17372) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17383) | [17383](../youtube-playback-plox.user.js#L17383) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17407) | [17407](../youtube-playback-plox.user.js#L17407) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17533) | [17533](../youtube-playback-plox.user.js#L17533) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17757) | [17757](../youtube-playback-plox.user.js#L17757) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17798) | [17798](../youtube-playback-plox.user.js#L17798) |

## [Processing Functions](../youtube-playback-plox.user.js#L17828)
> [Line 17828](../youtube-playback-plox.user.js#L17828)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17845) | [17845](../youtube-playback-plox.user.js#L17845) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17871) | [17871](../youtube-playback-plox.user.js#L17871) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17915) | [17915](../youtube-playback-plox.user.js#L17915) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17942) | [17942](../youtube-playback-plox.user.js#L17942) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17952) | [17952](../youtube-playback-plox.user.js#L17952) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17952) | [17952](../youtube-playback-plox.user.js#L17952) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17972) | [17972](../youtube-playback-plox.user.js#L17972) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L17977) | [17977](../youtube-playback-plox.user.js#L17977) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L17982) | [17982](../youtube-playback-plox.user.js#L17982) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L17989) | [17989](../youtube-playback-plox.user.js#L17989) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L17995) | [17995](../youtube-playback-plox.user.js#L17995) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L18013) | [18013](../youtube-playback-plox.user.js#L18013) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L18111) | [18111](../youtube-playback-plox.user.js#L18111) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18175) | [18175](../youtube-playback-plox.user.js#L18175) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18221) | [18221](../youtube-playback-plox.user.js#L18221) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18253) | [18253](../youtube-playback-plox.user.js#L18253) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18272) | [18272](../youtube-playback-plox.user.js#L18272) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18276) | [18276](../youtube-playback-plox.user.js#L18276) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18289) | [18289](../youtube-playback-plox.user.js#L18289) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18306) | [18306](../youtube-playback-plox.user.js#L18306) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18317) | [18317](../youtube-playback-plox.user.js#L18317) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18329) | [18329](../youtube-playback-plox.user.js#L18329) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18362) | [18362](../youtube-playback-plox.user.js#L18362) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18376) | [18376](../youtube-playback-plox.user.js#L18376) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18451) | [18451](../youtube-playback-plox.user.js#L18451) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18476) | [18476](../youtube-playback-plox.user.js#L18476) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18485) | [18485](../youtube-playback-plox.user.js#L18485) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18516) | [18516](../youtube-playback-plox.user.js#L18516) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18526) | [18526](../youtube-playback-plox.user.js#L18526) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18665) | [18665](../youtube-playback-plox.user.js#L18665) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18690) | [18690](../youtube-playback-plox.user.js#L18690) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18824) | [18824](../youtube-playback-plox.user.js#L18824) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L19035) | [19035](../youtube-playback-plox.user.js#L19035) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L19148) | [19148](../youtube-playback-plox.user.js#L19148) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19263) | [19263](../youtube-playback-plox.user.js#L19263) |

## [PlaybackController](../youtube-playback-plox.user.js#L19318)
> [Line 19318](../youtube-playback-plox.user.js#L19318)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19333) | [19333](../youtube-playback-plox.user.js#L19333) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19359) | [19359](../youtube-playback-plox.user.js#L19359) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19414) | [19414](../youtube-playback-plox.user.js#L19414) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19431) | [19431](../youtube-playback-plox.user.js#L19431) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19455) | [19455](../youtube-playback-plox.user.js#L19455) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19456) | [19456](../youtube-playback-plox.user.js#L19456) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19457) | [19457](../youtube-playback-plox.user.js#L19457) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19458) | [19458](../youtube-playback-plox.user.js#L19458) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19464) | [19464](../youtube-playback-plox.user.js#L19464) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19468) | [19468](../youtube-playback-plox.user.js#L19468) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19477) | [19477](../youtube-playback-plox.user.js#L19477) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19695) | [19695](../youtube-playback-plox.user.js#L19695) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19710) | [19710](../youtube-playback-plox.user.js#L19710) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19865) | [19865](../youtube-playback-plox.user.js#L19865) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L20016)
> [Line 20016](../youtube-playback-plox.user.js#L20016)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L20053) | [20053](../youtube-playback-plox.user.js#L20053) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L20068) | [20068](../youtube-playback-plox.user.js#L20068) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L20108) | [20108](../youtube-playback-plox.user.js#L20108) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L20121) | [20121](../youtube-playback-plox.user.js#L20121) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L20131) | [20131](../youtube-playback-plox.user.js#L20131) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20176) | [20176](../youtube-playback-plox.user.js#L20176) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20565)
> [Line 20565](../youtube-playback-plox.user.js#L20565)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20583) | [20583](../youtube-playback-plox.user.js#L20583) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20594) | [20594](../youtube-playback-plox.user.js#L20594) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20670) | [20670](../youtube-playback-plox.user.js#L20670) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20686) | [20686](../youtube-playback-plox.user.js#L20686) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20694) | [20694](../youtube-playback-plox.user.js#L20694) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20711) | [20711](../youtube-playback-plox.user.js#L20711) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20714) | [20714](../youtube-playback-plox.user.js#L20714) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20767)
> [Line 20767](../youtube-playback-plox.user.js#L20767)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20776) | [20776](../youtube-playback-plox.user.js#L20776) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20779) | [20779](../youtube-playback-plox.user.js#L20779) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20824) | [20824](../youtube-playback-plox.user.js#L20824) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20827) | [20827](../youtube-playback-plox.user.js#L20827) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20833) | [20833](../youtube-playback-plox.user.js#L20833) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20854) | [20854](../youtube-playback-plox.user.js#L20854) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L20975) | [20975](../youtube-playback-plox.user.js#L20975) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L21030) | [21030](../youtube-playback-plox.user.js#L21030) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L21055)
> [Line 21055](../youtube-playback-plox.user.js#L21055)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L21083) | [21083](../youtube-playback-plox.user.js#L21083) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L21097) | [21097](../youtube-playback-plox.user.js#L21097) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21163) | [21163](../youtube-playback-plox.user.js#L21163) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21186)
> [Line 21186](../youtube-playback-plox.user.js#L21186)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21193) | [21193](../youtube-playback-plox.user.js#L21193) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21205) | [21205](../youtube-playback-plox.user.js#L21205) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21209) | [21209](../youtube-playback-plox.user.js#L21209) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21226) | [21226](../youtube-playback-plox.user.js#L21226) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21289) | [21289](../youtube-playback-plox.user.js#L21289) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21314) | [21314](../youtube-playback-plox.user.js#L21314) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21346) | [21346](../youtube-playback-plox.user.js#L21346) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21390) | [21390](../youtube-playback-plox.user.js#L21390) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21402) | [21402](../youtube-playback-plox.user.js#L21402) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21423) | [21423](../youtube-playback-plox.user.js#L21423) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21453) | [21453](../youtube-playback-plox.user.js#L21453) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21486) | [21486](../youtube-playback-plox.user.js#L21486) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21507) | [21507](../youtube-playback-plox.user.js#L21507) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21537) | [21537](../youtube-playback-plox.user.js#L21537) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21586) | [21586](../youtube-playback-plox.user.js#L21586) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21661) | [21661](../youtube-playback-plox.user.js#L21661) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21674) | [21674](../youtube-playback-plox.user.js#L21674) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21688) | [21688](../youtube-playback-plox.user.js#L21688) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21703) | [21703](../youtube-playback-plox.user.js#L21703) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21736) | [21736](../youtube-playback-plox.user.js#L21736) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21741) | [21741](../youtube-playback-plox.user.js#L21741) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21827) | [21827](../youtube-playback-plox.user.js#L21827) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21838) | [21838](../youtube-playback-plox.user.js#L21838) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21918) | [21918](../youtube-playback-plox.user.js#L21918) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21935) | [21935](../youtube-playback-plox.user.js#L21935) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L21963) | [21963](../youtube-playback-plox.user.js#L21963) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L22098)
> [Line 22098](../youtube-playback-plox.user.js#L22098)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L22101) | [22101](../youtube-playback-plox.user.js#L22101) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L22116) | [22116](../youtube-playback-plox.user.js#L22116) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22127)
> [Line 22127](../youtube-playback-plox.user.js#L22127)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22130) | [22130](../youtube-playback-plox.user.js#L22130) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22268) | [22268](../youtube-playback-plox.user.js#L22268) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22278) | [22278](../youtube-playback-plox.user.js#L22278) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22348) | [22348](../youtube-playback-plox.user.js#L22348) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22357) | [22357](../youtube-playback-plox.user.js#L22357) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22388)
> [Line 22388](../youtube-playback-plox.user.js#L22388)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22397) | [22397](../youtube-playback-plox.user.js#L22397) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22424) | [22424](../youtube-playback-plox.user.js#L22424) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22437) | [22437](../youtube-playback-plox.user.js#L22437) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22441) | [22441](../youtube-playback-plox.user.js#L22441) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22507) | [22507](../youtube-playback-plox.user.js#L22507) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22529) | [22529](../youtube-playback-plox.user.js#L22529) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22562) | [22562](../youtube-playback-plox.user.js#L22562) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22591) | [22591](../youtube-playback-plox.user.js#L22591) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22632) | [22632](../youtube-playback-plox.user.js#L22632) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22680) | [22680](../youtube-playback-plox.user.js#L22680) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22686) | [22686](../youtube-playback-plox.user.js#L22686) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22705) | [22705](../youtube-playback-plox.user.js#L22705) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22739) | [22739](../youtube-playback-plox.user.js#L22739) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22791) | [22791](../youtube-playback-plox.user.js#L22791) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22806) | [22806](../youtube-playback-plox.user.js#L22806) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22847) | [22847](../youtube-playback-plox.user.js#L22847) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22880) | [22880](../youtube-playback-plox.user.js#L22880) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22886) | [22886](../youtube-playback-plox.user.js#L22886) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22902) | [22902](../youtube-playback-plox.user.js#L22902) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22912) | [22912](../youtube-playback-plox.user.js#L22912) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22920) | [22920](../youtube-playback-plox.user.js#L22920) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22925) | [22925](../youtube-playback-plox.user.js#L22925) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22932) | [22932](../youtube-playback-plox.user.js#L22932) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22935) | [22935](../youtube-playback-plox.user.js#L22935) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22939) | [22939](../youtube-playback-plox.user.js#L22939) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L22985) | [22985](../youtube-playback-plox.user.js#L22985) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L22985) | [22985](../youtube-playback-plox.user.js#L22985) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L22999) | [22999](../youtube-playback-plox.user.js#L22999) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23273) | [23273](../youtube-playback-plox.user.js#L23273) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23274) | [23274](../youtube-playback-plox.user.js#L23274) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23306) | [23306](../youtube-playback-plox.user.js#L23306) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23323) | [23323](../youtube-playback-plox.user.js#L23323) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23324) | [23324](../youtube-playback-plox.user.js#L23324) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23340) | [23340](../youtube-playback-plox.user.js#L23340) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23341) | [23341](../youtube-playback-plox.user.js#L23341) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23390) | [23390](../youtube-playback-plox.user.js#L23390) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23421) | [23421](../youtube-playback-plox.user.js#L23421) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23460) | [23460](../youtube-playback-plox.user.js#L23460) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23482) | [23482](../youtube-playback-plox.user.js#L23482) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23516) | [23516](../youtube-playback-plox.user.js#L23516) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23539) | [23539](../youtube-playback-plox.user.js#L23539) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23553) | [23553](../youtube-playback-plox.user.js#L23553) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23699) | [23699](../youtube-playback-plox.user.js#L23699) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23849) | [23849](../youtube-playback-plox.user.js#L23849) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23905) | [23905](../youtube-playback-plox.user.js#L23905) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23914) | [23914](../youtube-playback-plox.user.js#L23914) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23915) | [23915](../youtube-playback-plox.user.js#L23915) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23921) | [23921](../youtube-playback-plox.user.js#L23921) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23936) | [23936](../youtube-playback-plox.user.js#L23936) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L23971) | [23971](../youtube-playback-plox.user.js#L23971) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L23988) | [23988](../youtube-playback-plox.user.js#L23988) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L24037) | [24037](../youtube-playback-plox.user.js#L24037) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L24084) | [24084](../youtube-playback-plox.user.js#L24084) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L24098) | [24098](../youtube-playback-plox.user.js#L24098) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24327) | [24327](../youtube-playback-plox.user.js#L24327) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24350) | [24350](../youtube-playback-plox.user.js#L24350) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24351) | [24351](../youtube-playback-plox.user.js#L24351) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24409)
> [Line 24409](../youtube-playback-plox.user.js#L24409)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24428) | [24428](../youtube-playback-plox.user.js#L24428) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24429) | [24429](../youtube-playback-plox.user.js#L24429) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24458) | [24458](../youtube-playback-plox.user.js#L24458) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24473) | [24473](../youtube-playback-plox.user.js#L24473) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24493) | [24493](../youtube-playback-plox.user.js#L24493) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24677) | [24677](../youtube-playback-plox.user.js#L24677) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24680) | [24680](../youtube-playback-plox.user.js#L24680) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24693) | [24693](../youtube-playback-plox.user.js#L24693) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24761)
> [Line 24761](../youtube-playback-plox.user.js#L24761)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24770) | [24770](../youtube-playback-plox.user.js#L24770) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24780) | [24780](../youtube-playback-plox.user.js#L24780) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24793) | [24793](../youtube-playback-plox.user.js#L24793) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24819)
> [Line 24819](../youtube-playback-plox.user.js#L24819)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24828) | [24828](../youtube-playback-plox.user.js#L24828) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24850) | [24850](../youtube-playback-plox.user.js#L24850) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24877) | [24877](../youtube-playback-plox.user.js#L24877) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L25098) | [25098](../youtube-playback-plox.user.js#L25098) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L25118) | [25118](../youtube-playback-plox.user.js#L25118) |

## [🚀 Init](../youtube-playback-plox.user.js#L25322)
> [Line 25322](../youtube-playback-plox.user.js#L25322)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25335) | [25335](../youtube-playback-plox.user.js#L25335) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25359) | [25359](../youtube-playback-plox.user.js#L25359) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25767) | [25767](../youtube-playback-plox.user.js#L25767) |

