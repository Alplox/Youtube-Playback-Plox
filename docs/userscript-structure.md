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
56. [🍞 Toasts](#toasts) - [line 14332](../youtube-playback-plox.user.js#L14332)
57. [⚙️ Settings UI Rendering Helpers](#settings-ui-rendering-helpers) - [line 14649](../youtube-playback-plox.user.js#L14649)
58. [🗂️ Settings Schema - Data-Driven UI](#settings-schema---data-driven-ui) - [line 14696](../youtube-playback-plox.user.js#L14696)
59. [⚙️ Settings UI](#settings-ui) - [line 15014](../youtube-playback-plox.user.js#L15014)
60. [📢 Notify Seek or Progress](#notify-seek-or-progress) - [line 15525](../youtube-playback-plox.user.js#L15525)
61. [🎵 Video Selection](#video-selection) - [line 15583](../youtube-playback-plox.user.js#L15583)
62. [📺 Video Observer & Processing Manager](#video-observer-processing-manager) - [line 16575](../youtube-playback-plox.user.js#L16575)
63. [📡 Video Observer Manager](#video-observer-manager) - [line 16930](../youtube-playback-plox.user.js#L16930)
64. [Processing Functions](#processing-functions) - [line 17816](../youtube-playback-plox.user.js#L17816)
65. [PlaybackController](#playbackcontroller) - [line 19306](../youtube-playback-plox.user.js#L19306)
66. [📋 Get Cascaded Video Info](#get-cascaded-video-info) - [line 20004](../youtube-playback-plox.user.js#L20004)
67. [📂 Sort UI](#sort-ui) - [line 20553](../youtube-playback-plox.user.js#L20553)
68. [📂 Filters UI](#filters-ui) - [line 20755](../youtube-playback-plox.user.js#L20755)
69. [📂 Video List UI](#video-list-ui) - [line 21043](../youtube-playback-plox.user.js#L21043)
70. [📁 Update Video List](#update-video-list) - [line 21221](../youtube-playback-plox.user.js#L21221)
71. [🔘 Floating Button](#floating-button) - [line 22129](../youtube-playback-plox.user.js#L22129)
72. [📂 Show Saved Videos List](#show-saved-videos-list) - [line 22158](../youtube-playback-plox.user.js#L22158)
73. [📂 Video Entry](#video-entry) - [line 22419](../youtube-playback-plox.user.js#L22419)
74. [🗑️ Clear All Data](#clear-all-data) - [line 24440](../youtube-playback-plox.user.js#L24440)
75. [⚙️ Menu Commands](#menu-commands) - [line 24792](../youtube-playback-plox.user.js#L24792)
76. [🔄 Data Migration](#data-migration) - [line 24850](../youtube-playback-plox.user.js#L24850)
77. [🚀 Init](#init) - [line 25353](../youtube-playback-plox.user.js#L25353)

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
| `fn` | [`updateDisplayMessage`](../youtube-playback-plox.user.js#L13399) | [13399](../youtube-playback-plox.user.js#L13399) |
| `fn` | [`showDisplayMessage`](../youtube-playback-plox.user.js#L13426) | [13426](../youtube-playback-plox.user.js#L13426) |
| `fn` | [`restoreDisplayButtons`](../youtube-playback-plox.user.js#L13444) | [13444](../youtube-playback-plox.user.js#L13444) |
| `fn` | [`createSplitButtonGroup`](../youtube-playback-plox.user.js#L13475) | [13475](../youtube-playback-plox.user.js#L13475) |
| `fn` | [`getDisplayContextVideo`](../youtube-playback-plox.user.js#L13500) | [13500](../youtube-playback-plox.user.js#L13500) |
| `fn` | [`getDisplayContextPlayer`](../youtube-playback-plox.user.js#L13515) | [13515](../youtube-playback-plox.user.js#L13515) |
| `fn` | [`getPlaybackNotificationKind`](../youtube-playback-plox.user.js#L13530) | [13530](../youtube-playback-plox.user.js#L13530) |
| `fn` | [`buildPlaybackNotificationMessage`](../youtube-playback-plox.user.js#L13547) | [13547](../youtube-playback-plox.user.js#L13547) |
| `fn` | [`setupManualSaveButton`](../youtube-playback-plox.user.js#L13585) | [13585](../youtube-playback-plox.user.js#L13585) |
| `fn` | [`getActiveShortsControlsContainer`](../youtube-playback-plox.user.js#L13645) | [13645](../youtube-playback-plox.user.js#L13645) |
| `fn` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13690) | [13690](../youtube-playback-plox.user.js#L13690) |
| `module` | [`PlaybackDisplayManager`](../youtube-playback-plox.user.js#L13690) | [13690](../youtube-playback-plox.user.js#L13690) |
| `fn` | [`getDisplayDisposables`](../youtube-playback-plox.user.js#L13712) | [13712](../youtube-playback-plox.user.js#L13712) |
| `fn` | [`disposeDisplayNode`](../youtube-playback-plox.user.js#L13725) | [13725](../youtube-playback-plox.user.js#L13725) |
| `fn` | [`getDisplay`](../youtube-playback-plox.user.js#L13732) | [13732](../youtube-playback-plox.user.js#L13732) |
| `fn` | [`matchesIdentity`](../youtube-playback-plox.user.js#L13742) | [13742](../youtube-playback-plox.user.js#L13742) |
| `fn` | [`getContextFromVideo`](../youtube-playback-plox.user.js#L13750) | [13750](../youtube-playback-plox.user.js#L13750) |
| `fn` | [`getFixedTimeMessage`](../youtube-playback-plox.user.js#L13758) | [13758](../youtube-playback-plox.user.js#L13758) |
| `fn` | [`releasePlayListener`](../youtube-playback-plox.user.js#L13781) | [13781](../youtube-playback-plox.user.js#L13781) |
| `fn` | [`addPlayClearListener`](../youtube-playback-plox.user.js#L13793) | [13793](../youtube-playback-plox.user.js#L13793) |
| `fn` | [`handlePlay`](../youtube-playback-plox.user.js#L13796) | [13796](../youtube-playback-plox.user.js#L13796) |
| `fn` | [`clearMessageContent`](../youtube-playback-plox.user.js#L13806) | [13806](../youtube-playback-plox.user.js#L13806) |
| `fn` | [`applySavedStateToDisplay`](../youtube-playback-plox.user.js#L13811) | [13811](../youtube-playback-plox.user.js#L13811) |
| `fn` | [`applyFixedStateToDisplay`](../youtube-playback-plox.user.js#L13834) | [13834](../youtube-playback-plox.user.js#L13834) |
| `fn` | [`scheduleShortsFrame`](../youtube-playback-plox.user.js#L13854) | [13854](../youtube-playback-plox.user.js#L13854) |
| `fn` | [`reanchorShortsDisplay`](../youtube-playback-plox.user.js#L13863) | [13863](../youtube-playback-plox.user.js#L13863) |
| `fn` | [`reattach`](../youtube-playback-plox.user.js#L13872) | [13872](../youtube-playback-plox.user.js#L13872) |
| `fn` | [`isMobileWatchDisplayFallback`](../youtube-playback-plox.user.js#L13920) | [13920](../youtube-playback-plox.user.js#L13920) |
| `fn` | [`ensure`](../youtube-playback-plox.user.js#L13934) | [13934](../youtube-playback-plox.user.js#L13934) |
| `fn` | [`target`](../youtube-playback-plox.user.js#L14047) | [14047](../youtube-playback-plox.user.js#L14047) |
| `fn` | [`show`](../youtube-playback-plox.user.js#L14107) | [14107](../youtube-playback-plox.user.js#L14107) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L14178) | [14178](../youtube-playback-plox.user.js#L14178) |
| `fn` | [`destroy`](../youtube-playback-plox.user.js#L14200) | [14200](../youtube-playback-plox.user.js#L14200) |
| `fn` | [`bind`](../youtube-playback-plox.user.js#L14214) | [14214](../youtube-playback-plox.user.js#L14214) |
| `fn` | [`release`](../youtube-playback-plox.user.js#L14218) | [14218](../youtube-playback-plox.user.js#L14218) |
| `fn` | [`syncFixedTime`](../youtube-playback-plox.user.js#L14225) | [14225](../youtube-playback-plox.user.js#L14225) |
| `fn` | [`syncSavedState`](../youtube-playback-plox.user.js#L14243) | [14243](../youtube-playback-plox.user.js#L14243) |
| `fn` | [`startShortsPanelObserver`](../youtube-playback-plox.user.js#L14257) | [14257](../youtube-playback-plox.user.js#L14257) |
| `fn` | [`stopShortsPanelObserver`](../youtube-playback-plox.user.js#L14305) | [14305](../youtube-playback-plox.user.js#L14305) |

## [🍞 Toasts](../youtube-playback-plox.user.js#L14332)
> [Line 14332](../youtube-playback-plox.user.js#L14332)

| Type | Name | Line |
|---|---|---|
| `fn` | [`disposeToastRuntime`](../youtube-playback-plox.user.js#L14344) | [14344](../youtube-playback-plox.user.js#L14344) |
| `fn` | [`registerToastRuntime`](../youtube-playback-plox.user.js#L14372) | [14372](../youtube-playback-plox.user.js#L14372) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14373) | [14373](../youtube-playback-plox.user.js#L14373) |
| `fn` | [`createToastContainer`](../youtube-playback-plox.user.js#L14389) | [14389](../youtube-playback-plox.user.js#L14389) |
| `fn` | [`fadeAndRemoveToast`](../youtube-playback-plox.user.js#L14422) | [14422](../youtube-playback-plox.user.js#L14422) |
| `fn` | [`onTransitionEnd`](../youtube-playback-plox.user.js#L14443) | [14443](../youtube-playback-plox.user.js#L14443) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L14467) | [14467](../youtube-playback-plox.user.js#L14467) |
| `fn` | [`showFloatingToast`](../youtube-playback-plox.user.js#L14491) | [14491](../youtube-playback-plox.user.js#L14491) |

## [⚙️ Settings UI Rendering Helpers](../youtube-playback-plox.user.js#L14649)
> [Line 14649](../youtube-playback-plox.user.js#L14649)

| Type | Name | Line |
|---|---|---|
| `fn` | [`renderLanguageSection`](../youtube-playback-plox.user.js#L14652) | [14652](../youtube-playback-plox.user.js#L14652) |

## [🗂️ Settings Schema - Data-Driven UI](../youtube-playback-plox.user.js#L14696)
> [Line 14696](../youtube-playback-plox.user.js#L14696)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSchemaField`](../youtube-playback-plox.user.js#L14736) | [14736](../youtube-playback-plox.user.js#L14736) |
| `fn` | [`getSchemaFieldsBySection`](../youtube-playback-plox.user.js#L14742) | [14742](../youtube-playback-plox.user.js#L14742) |
| `fn` | [`createFormField`](../youtube-playback-plox.user.js#L14750) | [14750](../youtube-playback-plox.user.js#L14750) |
| `fn` | [`renderFields`](../youtube-playback-plox.user.js#L14796) | [14796](../youtube-playback-plox.user.js#L14796) |
| `fn` | [`renderGeneralSettingSection`](../youtube-playback-plox.user.js#L14800) | [14800](../youtube-playback-plox.user.js#L14800) |
| `fn` | [`renderManualSavingOptionsSection`](../youtube-playback-plox.user.js#L14803) | [14803](../youtube-playback-plox.user.js#L14803) |
| `fn` | [`renderAutomaticSavingOptionsSection`](../youtube-playback-plox.user.js#L14819) | [14819](../youtube-playback-plox.user.js#L14819) |
| `fn` | [`renderNotificationSettingsSection`](../youtube-playback-plox.user.js#L14828) | [14828](../youtube-playback-plox.user.js#L14828) |
| `fn` | [`renderAutoCleanupSection`](../youtube-playback-plox.user.js#L14858) | [14858](../youtube-playback-plox.user.js#L14858) |
| `fn` | [`renderGitHubBackupSection`](../youtube-playback-plox.user.js#L14872) | [14872](../youtube-playback-plox.user.js#L14872) |
| `fn` | [`renderTabContent`](../youtube-playback-plox.user.js#L14876) | [14876](../youtube-playback-plox.user.js#L14876) |

## [⚙️ Settings UI](../youtube-playback-plox.user.js#L15014)
> [Line 15014](../youtube-playback-plox.user.js#L15014)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSettingsUI`](../youtube-playback-plox.user.js#L15017) | [15017](../youtube-playback-plox.user.js#L15017) |
| `fn` | [`closeModal`](../youtube-playback-plox.user.js#L15048) | [15048](../youtube-playback-plox.user.js#L15048) |
| `fn` | [`onSettingsKeyDown`](../youtube-playback-plox.user.js#L15070) | [15070](../youtube-playback-plox.user.js#L15070) |
| `fn` | [`updateAlertPreview`](../youtube-playback-plox.user.js#L15153) | [15153](../youtube-playback-plox.user.js#L15153) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15240) | [15240](../youtube-playback-plox.user.js#L15240) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15241) | [15241](../youtube-playback-plox.user.js#L15241) |
| `fn` | [`getVal`](../youtube-playback-plox.user.js#L15330) | [15330](../youtube-playback-plox.user.js#L15330) |
| `fn` | [`isChecked`](../youtube-playback-plox.user.js#L15331) | [15331](../youtube-playback-plox.user.js#L15331) |
| `fn` | [`getInnerTubeClientVersion`](../youtube-playback-plox.user.js#L15363) | [15363](../youtube-playback-plox.user.js#L15363) |
| `fn` | [`idbDiag`](../youtube-playback-plox.user.js#L15392) | [15392](../youtube-playback-plox.user.js#L15392) |
| `fn` | [`safeModeActive`](../youtube-playback-plox.user.js#L15410) | [15410](../youtube-playback-plox.user.js#L15410) |
| `fn` | [`activeSessions`](../youtube-playback-plox.user.js#L15411) | [15411](../youtube-playback-plox.user.js#L15411) |

## [📢 Notify Seek or Progress](../youtube-playback-plox.user.js#L15525)
> [Line 15525](../youtube-playback-plox.user.js#L15525)

| Type | Name | Line |
|---|---|---|
| `fn` | [`notifySeekOrProgress`](../youtube-playback-plox.user.js#L15527) | [15527](../youtube-playback-plox.user.js#L15527) |

## [🎵 Video Selection](../youtube-playback-plox.user.js#L15583)
> [Line 15583](../youtube-playback-plox.user.js#L15583)

| Type | Name | Line |
|---|---|---|
| `fn` | [`toggleManagementMode`](../youtube-playback-plox.user.js#L15598) | [15598](../youtube-playback-plox.user.js#L15598) |
| `fn` | [`buildSkipParts`](../youtube-playback-plox.user.js#L15617) | [15617](../youtube-playback-plox.user.js#L15617) |
| `fn` | [`updateFooterButtons`](../youtube-playback-plox.user.js#L15631) | [15631](../youtube-playback-plox.user.js#L15631) |
| `fn` | [`getCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15708) | [15708](../youtube-playback-plox.user.js#L15708) |
| `fn` | [`setCurrentlyOpenFooterMenu`](../youtube-playback-plox.user.js#L15715) | [15715](../youtube-playback-plox.user.js#L15715) |
| `fn` | [`createFooterActionMenu`](../youtube-playback-plox.user.js#L15757) | [15757](../youtube-playback-plox.user.js#L15757) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L15787) | [15787](../youtube-playback-plox.user.js#L15787) |
| `fn` | [`closeMenu`](../youtube-playback-plox.user.js#L15791) | [15791](../youtube-playback-plox.user.js#L15791) |
| `fn` | [`openMenu`](../youtube-playback-plox.user.js#L15800) | [15800](../youtube-playback-plox.user.js#L15800) |
| `fn` | [`closeImportMenu`](../youtube-playback-plox.user.js#L15896) | [15896](../youtube-playback-plox.user.js#L15896) |
| `fn` | [`onImportOutsideClick`](../youtube-playback-plox.user.js#L15905) | [15905](../youtube-playback-plox.user.js#L15905) |
| `fn` | [`refreshPlaylistState`](../youtube-playback-plox.user.js#L16307) | [16307](../youtube-playback-plox.user.js#L16307) |
| `fn` | [`updateManagementFooterState`](../youtube-playback-plox.user.js#L16369) | [16369](../youtube-playback-plox.user.js#L16369) |
| `fn` | [`togglePlaylistCreationMode`](../youtube-playback-plox.user.js#L16399) | [16399](../youtube-playback-plox.user.js#L16399) |
| `fn` | [`copyToClipboard`](../youtube-playback-plox.user.js#L16418) | [16418](../youtube-playback-plox.user.js#L16418) |
| `fn` | [`showSuccess`](../youtube-playback-plox.user.js#L16431) | [16431](../youtube-playback-plox.user.js#L16431) |
| `fn` | [`syncSelectionCheckboxes`](../youtube-playback-plox.user.js#L16512) | [16512](../youtube-playback-plox.user.js#L16512) |
| `fn` | [`createClearSelectionButton`](../youtube-playback-plox.user.js#L16525) | [16525](../youtube-playback-plox.user.js#L16525) |
| `fn` | [`toggleVideoSelection`](../youtube-playback-plox.user.js#L16543) | [16543](../youtube-playback-plox.user.js#L16543) |

## [📺 Video Observer & Processing Manager](../youtube-playback-plox.user.js#L16575)
> [Line 16575](../youtube-playback-plox.user.js#L16575)

| Type | Name | Line |
|---|---|---|
| `fn` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16581) | [16581](../youtube-playback-plox.user.js#L16581) |
| `module` | [`RouteContextResolver`](../youtube-playback-plox.user.js#L16581) | [16581](../youtube-playback-plox.user.js#L16581) |
| `fn` | [`isMiniplayerBlockingPreview`](../youtube-playback-plox.user.js#L16582) | [16582](../youtube-playback-plox.user.js#L16582) |
| `module` | [`CONTEXTS`](../youtube-playback-plox.user.js#L16591) | [16591](../youtube-playback-plox.user.js#L16591) |
| `fn` | [`getContextRoot`](../youtube-playback-plox.user.js#L16606) | [16606](../youtube-playback-plox.user.js#L16606) |
| `fn` | [`getContextRoots`](../youtube-playback-plox.user.js#L16639) | [16639](../youtube-playback-plox.user.js#L16639) |
| `fn` | [`computeContextScore`](../youtube-playback-plox.user.js#L16661) | [16661](../youtube-playback-plox.user.js#L16661) |
| `fn` | [`resolveContext`](../youtube-playback-plox.user.js#L16678) | [16678](../youtube-playback-plox.user.js#L16678) |
| `fn` | [`getIneligibilityReason`](../youtube-playback-plox.user.js#L16713) | [16713](../youtube-playback-plox.user.js#L16713) |
| `fn` | [`canProcessContext`](../youtube-playback-plox.user.js#L16738) | [16738](../youtube-playback-plox.user.js#L16738) |
| `fn` | [`isContextLocked`](../youtube-playback-plox.user.js#L16740) | [16740](../youtube-playback-plox.user.js#L16740) |
| `fn` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16764) | [16764](../youtube-playback-plox.user.js#L16764) |
| `module` | [`SessionTelemetry`](../youtube-playback-plox.user.js#L16764) | [16764](../youtube-playback-plox.user.js#L16764) |
| `fn` | [`emit`](../youtube-playback-plox.user.js#L16766) | [16766](../youtube-playback-plox.user.js#L16766) |
| `fn` | [`logRoutingDecision`](../youtube-playback-plox.user.js#L16789) | [16789](../youtube-playback-plox.user.js#L16789) |
| `fn` | [`shouldDropVideoEvent`](../youtube-playback-plox.user.js#L16798) | [16798](../youtube-playback-plox.user.js#L16798) |
| `fn` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16807) | [16807](../youtube-playback-plox.user.js#L16807) |
| `module` | [`FailSafeManager`](../youtube-playback-plox.user.js#L16807) | [16807](../youtube-playback-plox.user.js#L16807) |
| `fn` | [`prune`](../youtube-playback-plox.user.js#L16818) | [16818](../youtube-playback-plox.user.js#L16818) |
| `fn` | [`getTotal`](../youtube-playback-plox.user.js#L16823) | [16823](../youtube-playback-plox.user.js#L16823) |
| `fn` | [`track`](../youtube-playback-plox.user.js#L16828) | [16828](../youtube-playback-plox.user.js#L16828) |
| `fn` | [`note`](../youtube-playback-plox.user.js#L16848) | [16848](../youtube-playback-plox.user.js#L16848) |
| `fn` | [`maybeExit`](../youtube-playback-plox.user.js#L16852) | [16852](../youtube-playback-plox.user.js#L16852) |
| `fn` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16870) | [16870](../youtube-playback-plox.user.js#L16870) |
| `module` | [`SessionFallbackManager`](../youtube-playback-plox.user.js#L16870) | [16870](../youtube-playback-plox.user.js#L16870) |
| `fn` | [`clear`](../youtube-playback-plox.user.js#L16872) | [16872](../youtube-playback-plox.user.js#L16872) |
| `fn` | [`ensureForSession`](../youtube-playback-plox.user.js#L16880) | [16880](../youtube-playback-plox.user.js#L16880) |

## [📡 Video Observer Manager](../youtube-playback-plox.user.js#L16930)
> [Line 16930](../youtube-playback-plox.user.js#L16930)

| Type | Name | Line |
|---|---|---|
| `fn` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16943) | [16943](../youtube-playback-plox.user.js#L16943) |
| `module` | [`VideoObserverManager`](../youtube-playback-plox.user.js#L16943) | [16943](../youtube-playback-plox.user.js#L16943) |
| `fn` | [`resetSessionAndEnqueue`](../youtube-playback-plox.user.js#L16965) | [16965](../youtube-playback-plox.user.js#L16965) |
| `fn` | [`processMutationsForVideo`](../youtube-playback-plox.user.js#L16985) | [16985](../youtube-playback-plox.user.js#L16985) |
| `fn` | [`processBatch`](../youtube-playback-plox.user.js#L17013) | [17013](../youtube-playback-plox.user.js#L17013) |
| `fn` | [`ensurePreviewWatchdog`](../youtube-playback-plox.user.js#L17060) | [17060](../youtube-playback-plox.user.js#L17060) |
| `fn` | [`clearWatchPlayerWait`](../youtube-playback-plox.user.js#L17093) | [17093](../youtube-playback-plox.user.js#L17093) |
| `fn` | [`waitForWatchPlayerReactive`](../youtube-playback-plox.user.js#L17115) | [17115](../youtube-playback-plox.user.js#L17115) |
| `fn` | [`tryProcess`](../youtube-playback-plox.user.js#L17135) | [17135](../youtube-playback-plox.user.js#L17135) |
| `fn` | [`bootstrap`](../youtube-playback-plox.user.js#L17191) | [17191](../youtube-playback-plox.user.js#L17191) |
| `fn` | [`scheduleAdRecovery`](../youtube-playback-plox.user.js#L17259) | [17259](../youtube-playback-plox.user.js#L17259) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17269) | [17269](../youtube-playback-plox.user.js#L17269) |
| `fn` | [`onAdWait`](../youtube-playback-plox.user.js#L17280) | [17280](../youtube-playback-plox.user.js#L17280) |
| `fn` | [`enqueueVideo`](../youtube-playback-plox.user.js#L17312) | [17312](../youtube-playback-plox.user.js#L17312) |
| `fn` | [`enqueueWithResolver`](../youtube-playback-plox.user.js#L17360) | [17360](../youtube-playback-plox.user.js#L17360) |
| `fn` | [`requeueMiniplayer`](../youtube-playback-plox.user.js#L17371) | [17371](../youtube-playback-plox.user.js#L17371) |
| `fn` | [`initObservers`](../youtube-playback-plox.user.js#L17395) | [17395](../youtube-playback-plox.user.js#L17395) |
| `fn` | [`clearPlayerCache`](../youtube-playback-plox.user.js#L17521) | [17521](../youtube-playback-plox.user.js#L17521) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L17745) | [17745](../youtube-playback-plox.user.js#L17745) |
| `fn` | [`clearCache`](../youtube-playback-plox.user.js#L17786) | [17786](../youtube-playback-plox.user.js#L17786) |

## [Processing Functions](../youtube-playback-plox.user.js#L17816)
> [Line 17816](../youtube-playback-plox.user.js#L17816)

| Type | Name | Line |
|---|---|---|
| `fn` | [`isSessionStale`](../youtube-playback-plox.user.js#L17833) | [17833](../youtube-playback-plox.user.js#L17833) |
| `fn` | [`scheduleIdMismatchRetry`](../youtube-playback-plox.user.js#L17859) | [17859](../youtube-playback-plox.user.js#L17859) |
| `fn` | [`createSessionTimeout`](../youtube-playback-plox.user.js#L17903) | [17903](../youtube-playback-plox.user.js#L17903) |
| `fn` | [`clearSessionTimeouts`](../youtube-playback-plox.user.js#L17930) | [17930](../youtube-playback-plox.user.js#L17930) |
| `fn` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17940) | [17940](../youtube-playback-plox.user.js#L17940) |
| `module` | [`SessionOrchestrator`](../youtube-playback-plox.user.js#L17940) | [17940](../youtube-playback-plox.user.js#L17940) |
| `fn` | [`clearPendingRecovery`](../youtube-playback-plox.user.js#L17960) | [17960](../youtube-playback-plox.user.js#L17960) |
| `fn` | [`buildSessionId`](../youtube-playback-plox.user.js#L17965) | [17965](../youtube-playback-plox.user.js#L17965) |
| `fn` | [`buildIdentityKey`](../youtube-playback-plox.user.js#L17970) | [17970](../youtube-playback-plox.user.js#L17970) |
| `fn` | [`canTransition`](../youtube-playback-plox.user.js#L17977) | [17977](../youtube-playback-plox.user.js#L17977) |
| `fn` | [`transitionState`](../youtube-playback-plox.user.js#L17983) | [17983](../youtube-playback-plox.user.js#L17983) |
| `fn` | [`startSession`](../youtube-playback-plox.user.js#L18001) | [18001](../youtube-playback-plox.user.js#L18001) |
| `fn` | [`finalizeSession`](../youtube-playback-plox.user.js#L18099) | [18099](../youtube-playback-plox.user.js#L18099) |
| `fn` | [`handoffSession`](../youtube-playback-plox.user.js#L18163) | [18163](../youtube-playback-plox.user.js#L18163) |
| `fn` | [`shouldSkipResumeForActivePlayback`](../youtube-playback-plox.user.js#L18209) | [18209](../youtube-playback-plox.user.js#L18209) |
| `fn` | [`isAwaitingFirstPlayback`](../youtube-playback-plox.user.js#L18241) | [18241](../youtube-playback-plox.user.js#L18241) |
| `fn` | [`isProgressInCompletionZone`](../youtube-playback-plox.user.js#L18260) | [18260](../youtube-playback-plox.user.js#L18260) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18264) | [18264](../youtube-playback-plox.user.js#L18264) |
| `fn` | [`isPlayerReportingEnd`](../youtube-playback-plox.user.js#L18277) | [18277](../youtube-playback-plox.user.js#L18277) |
| `fn` | [`isResumeAtCompletionZone`](../youtube-playback-plox.user.js#L18294) | [18294](../youtube-playback-plox.user.js#L18294) |
| `fn` | [`finishPercent`](../youtube-playback-plox.user.js#L18305) | [18305](../youtube-playback-plox.user.js#L18305) |
| `fn` | [`stopAllSessions`](../youtube-playback-plox.user.js#L18317) | [18317](../youtube-playback-plox.user.js#L18317) |
| `fn` | [`absorbSaveResult`](../youtube-playback-plox.user.js#L18350) | [18350](../youtube-playback-plox.user.js#L18350) |
| `fn` | [`startProcessingSession`](../youtube-playback-plox.user.js#L18364) | [18364](../youtube-playback-plox.user.js#L18364) |
| `fn` | [`fastPlaylistId`](../youtube-playback-plox.user.js#L18439) | [18439](../youtube-playback-plox.user.js#L18439) |
| `fn` | [`handleNaturalEnd`](../youtube-playback-plox.user.js#L18464) | [18464](../youtube-playback-plox.user.js#L18464) |
| `fn` | [`persistCompletion`](../youtube-playback-plox.user.js#L18473) | [18473](../youtube-playback-plox.user.js#L18473) |
| `fn` | [`handleSeekingForGradient`](../youtube-playback-plox.user.js#L18504) | [18504](../youtube-playback-plox.user.js#L18504) |
| `fn` | [`handleSeekedForGradient`](../youtube-playback-plox.user.js#L18514) | [18514](../youtube-playback-plox.user.js#L18514) |
| `fn` | [`canValidateStandalone`](../youtube-playback-plox.user.js#L18653) | [18653](../youtube-playback-plox.user.js#L18653) |
| `fn` | [`sessionTick`](../youtube-playback-plox.user.js#L18678) | [18678](../youtube-playback-plox.user.js#L18678) |
| `fn` | [`isHiddenGhost`](../youtube-playback-plox.user.js#L18812) | [18812](../youtube-playback-plox.user.js#L18812) |
| `module` | [`PROCESS_MEDIA_VIDEO_CONFIG`](../youtube-playback-plox.user.js#L19023) | [19023](../youtube-playback-plox.user.js#L19023) |
| `fn` | [`helperVideoId`](../youtube-playback-plox.user.js#L19136) | [19136](../youtube-playback-plox.user.js#L19136) |
| `fn` | [`processMediaVideo`](../youtube-playback-plox.user.js#L19251) | [19251](../youtube-playback-plox.user.js#L19251) |

## [PlaybackController](../youtube-playback-plox.user.js#L19306)
> [Line 19306](../youtube-playback-plox.user.js#L19306)

| Type | Name | Line |
|---|---|---|
| `fn` | [`mapLiveAbsoluteToWindow`](../youtube-playback-plox.user.js#L19321) | [19321](../youtube-playback-plox.user.js#L19321) |
| `fn` | [`applySeek`](../youtube-playback-plox.user.js#L19347) | [19347](../youtube-playback-plox.user.js#L19347) |
| `fn` | [`getExpectedDuration`](../youtube-playback-plox.user.js#L19402) | [19402](../youtube-playback-plox.user.js#L19402) |
| `fn` | [`isReady`](../youtube-playback-plox.user.js#L19419) | [19419](../youtube-playback-plox.user.js#L19419) |
| `fn` | [`removeMetadataListener`](../youtube-playback-plox.user.js#L19443) | [19443](../youtube-playback-plox.user.js#L19443) |
| `fn` | [`removeCanPlayListener`](../youtube-playback-plox.user.js#L19444) | [19444](../youtube-playback-plox.user.js#L19444) |
| `fn` | [`removeAbortListener`](../youtube-playback-plox.user.js#L19445) | [19445](../youtube-playback-plox.user.js#L19445) |
| `fn` | [`cleanup`](../youtube-playback-plox.user.js#L19446) | [19446](../youtube-playback-plox.user.js#L19446) |
| `fn` | [`rejectAsStale`](../youtube-playback-plox.user.js#L19452) | [19452](../youtube-playback-plox.user.js#L19452) |
| `fn` | [`onReady`](../youtube-playback-plox.user.js#L19456) | [19456](../youtube-playback-plox.user.js#L19456) |
| `fn` | [`onAbort`](../youtube-playback-plox.user.js#L19465) | [19465](../youtube-playback-plox.user.js#L19465) |
| `fn` | [`restoreThrottleMarker`](../youtube-playback-plox.user.js#L19683) | [19683](../youtube-playback-plox.user.js#L19683) |
| `fn` | [`readApiNumber`](../youtube-playback-plox.user.js#L19698) | [19698](../youtube-playback-plox.user.js#L19698) |
| `fn` | [`cooldownElapsed`](../youtube-playback-plox.user.js#L19853) | [19853](../youtube-playback-plox.user.js#L19853) |

## [📋 Get Cascaded Video Info](../youtube-playback-plox.user.js#L20004)
> [Line 20004](../youtube-playback-plox.user.js#L20004)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getInnerTubeConfig`](../youtube-playback-plox.user.js#L20041) | [20041](../youtube-playback-plox.user.js#L20041) |
| `fn` | [`fetchInnerTubeJson`](../youtube-playback-plox.user.js#L20056) | [20056](../youtube-playback-plox.user.js#L20056) |
| `fn` | [`fetchShortsViews`](../youtube-playback-plox.user.js#L20096) | [20096](../youtube-playback-plox.user.js#L20096) |
| `fn` | [`fetchPlaylistTitle`](../youtube-playback-plox.user.js#L20109) | [20109](../youtube-playback-plox.user.js#L20109) |
| `fn` | [`getCascadedVideoInfo`](../youtube-playback-plox.user.js#L20119) | [20119](../youtube-playback-plox.user.js#L20119) |
| `fn` | [`finalizeInfo`](../youtube-playback-plox.user.js#L20164) | [20164](../youtube-playback-plox.user.js#L20164) |

## [📂 Sort UI](../youtube-playback-plox.user.js#L20553)
> [Line 20553](../youtube-playback-plox.user.js#L20553)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createCustomDropdown`](../youtube-playback-plox.user.js#L20571) | [20571](../youtube-playback-plox.user.js#L20571) |
| `fn` | [`findOption`](../youtube-playback-plox.user.js#L20582) | [20582](../youtube-playback-plox.user.js#L20582) |
| `fn` | [`openList`](../youtube-playback-plox.user.js#L20658) | [20658](../youtube-playback-plox.user.js#L20658) |
| `fn` | [`closeList`](../youtube-playback-plox.user.js#L20674) | [20674](../youtube-playback-plox.user.js#L20674) |
| `fn` | [`onOutsideClick`](../youtube-playback-plox.user.js#L20682) | [20682](../youtube-playback-plox.user.js#L20682) |
| `fn` | [`createSortSelector`](../youtube-playback-plox.user.js#L20699) | [20699](../youtube-playback-plox.user.js#L20699) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20702) | [20702](../youtube-playback-plox.user.js#L20702) |

## [📂 Filters UI](../youtube-playback-plox.user.js#L20755)
> [Line 20755](../youtube-playback-plox.user.js#L20755)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFilterSelector`](../youtube-playback-plox.user.js#L20764) | [20764](../youtube-playback-plox.user.js#L20764) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20767) | [20767](../youtube-playback-plox.user.js#L20767) |
| `fn` | [`createRangeFilter`](../youtube-playback-plox.user.js#L20812) | [20812](../youtube-playback-plox.user.js#L20812) |
| `fn` | [`isDefault`](../youtube-playback-plox.user.js#L20815) | [20815](../youtube-playback-plox.user.js#L20815) |
| `fn` | [`getProgressIcon`](../youtube-playback-plox.user.js#L20821) | [20821](../youtube-playback-plox.user.js#L20821) |
| `fn` | [`updateActive`](../youtube-playback-plox.user.js#L20842) | [20842](../youtube-playback-plox.user.js#L20842) |
| `fn` | [`updateFromInputs`](../youtube-playback-plox.user.js#L20963) | [20963](../youtube-playback-plox.user.js#L20963) |
| `fn` | [`createSearchInput`](../youtube-playback-plox.user.js#L21018) | [21018](../youtube-playback-plox.user.js#L21018) |

## [📂 Video List UI](../youtube-playback-plox.user.js#L21043)
> [Line 21043](../youtube-playback-plox.user.js#L21043)

| Type | Name | Line |
|---|---|---|
| `fn` | [`acquireBodyOverflow`](../youtube-playback-plox.user.js#L21071) | [21071](../youtube-playback-plox.user.js#L21071) |
| `fn` | [`releaseBodyOverflow`](../youtube-playback-plox.user.js#L21085) | [21085](../youtube-playback-plox.user.js#L21085) |
| `fn` | [`getVirtualScrollerVideoItems`](../youtube-playback-plox.user.js#L21151) | [21151](../youtube-playback-plox.user.js#L21151) |
| `fn` | [`batchLoadStorageData`](../youtube-playback-plox.user.js#L21180) | [21180](../youtube-playback-plox.user.js#L21180) |

## [📁 Update Video List](../youtube-playback-plox.user.js#L21221)
> [Line 21221](../youtube-playback-plox.user.js#L21221)

| Type | Name | Line |
|---|---|---|
| `fn` | [`getSortValue`](../youtube-playback-plox.user.js#L21228) | [21228](../youtube-playback-plox.user.js#L21228) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21240) | [21240](../youtube-playback-plox.user.js#L21240) |
| `fn` | [`prog`](../youtube-playback-plox.user.js#L21244) | [21244](../youtube-playback-plox.user.js#L21244) |
| `fn` | [`showLoadingState`](../youtube-playback-plox.user.js#L21261) | [21261](../youtube-playback-plox.user.js#L21261) |
| `fn` | [`loadVideoItems`](../youtube-playback-plox.user.js#L21324) | [21324](../youtube-playback-plox.user.js#L21324) |
| `fn` | [`resolvePlaylistTitles`](../youtube-playback-plox.user.js#L21348) | [21348](../youtube-playback-plox.user.js#L21348) |
| `fn` | [`filterItems`](../youtube-playback-plox.user.js#L21380) | [21380](../youtube-playback-plox.user.js#L21380) |
| `fn` | [`buildVirtualItems`](../youtube-playback-plox.user.js#L21424) | [21424](../youtube-playback-plox.user.js#L21424) |
| `fn` | [`flushRowChunk`](../youtube-playback-plox.user.js#L21436) | [21436](../youtube-playback-plox.user.js#L21436) |
| `fn` | [`headerTitle`](../youtube-playback-plox.user.js#L21457) | [21457](../youtube-playback-plox.user.js#L21457) |
| `fn` | [`showEmptyState`](../youtube-playback-plox.user.js#L21487) | [21487](../youtube-playback-plox.user.js#L21487) |
| `fn` | [`showListLoadErrorState`](../youtube-playback-plox.user.js#L21520) | [21520](../youtube-playback-plox.user.js#L21520) |
| `fn` | [`updateVirtualScroller`](../youtube-playback-plox.user.js#L21541) | [21541](../youtube-playback-plox.user.js#L21541) |
| `fn` | [`initVirtualScroller`](../youtube-playback-plox.user.js#L21571) | [21571](../youtube-playback-plox.user.js#L21571) |
| `fn` | [`itemWidth`](../youtube-playback-plox.user.js#L21617) | [21617](../youtube-playback-plox.user.js#L21617) |
| `fn` | [`resolveGridCols`](../youtube-playback-plox.user.js#L21692) | [21692](../youtube-playback-plox.user.js#L21692) |
| `fn` | [`destroyVirtualScroller`](../youtube-playback-plox.user.js#L21705) | [21705](../youtube-playback-plox.user.js#L21705) |
| `fn` | [`disconnectVirtualScrollerObserver`](../youtube-playback-plox.user.js#L21719) | [21719](../youtube-playback-plox.user.js#L21719) |
| `fn` | [`connectResizeObserver`](../youtube-playback-plox.user.js#L21734) | [21734](../youtube-playback-plox.user.js#L21734) |
| `fn` | [`updateVideoList`](../youtube-playback-plox.user.js#L21767) | [21767](../youtube-playback-plox.user.js#L21767) |
| `fn` | [`isCurrentRender`](../youtube-playback-plox.user.js#L21772) | [21772](../youtube-playback-plox.user.js#L21772) |
| `fn` | [`requestVideoListUpdate`](../youtube-playback-plox.user.js#L21858) | [21858](../youtube-playback-plox.user.js#L21858) |
| `fn` | [`closeModalVideos`](../youtube-playback-plox.user.js#L21869) | [21869](../youtube-playback-plox.user.js#L21869) |
| `fn` | [`formatBytes`](../youtube-playback-plox.user.js#L21949) | [21949](../youtube-playback-plox.user.js#L21949) |
| `fn` | [`calculateScriptStorageUsage`](../youtube-playback-plox.user.js#L21966) | [21966](../youtube-playback-plox.user.js#L21966) |
| `fn` | [`updateStorageUsageIndicator`](../youtube-playback-plox.user.js#L21994) | [21994](../youtube-playback-plox.user.js#L21994) |

## [🔘 Floating Button](../youtube-playback-plox.user.js#L22129)
> [Line 22129](../youtube-playback-plox.user.js#L22129)

| Type | Name | Line |
|---|---|---|
| `fn` | [`createFloatingButton`](../youtube-playback-plox.user.js#L22132) | [22132](../youtube-playback-plox.user.js#L22132) |
| `fn` | [`updateVisibility`](../youtube-playback-plox.user.js#L22147) | [22147](../youtube-playback-plox.user.js#L22147) |

## [📂 Show Saved Videos List](../youtube-playback-plox.user.js#L22158)
> [Line 22158](../youtube-playback-plox.user.js#L22158)

| Type | Name | Line |
|---|---|---|
| `fn` | [`showSavedVideosList`](../youtube-playback-plox.user.js#L22161) | [22161](../youtube-playback-plox.user.js#L22161) |
| `fn` | [`toggleAdvanced`](../youtube-playback-plox.user.js#L22299) | [22299](../youtube-playback-plox.user.js#L22299) |
| `fn` | [`updateActiveFilterBadge`](../youtube-playback-plox.user.js#L22309) | [22309](../youtube-playback-plox.user.js#L22309) |
| `fn` | [`handleOverlayClick`](../youtube-playback-plox.user.js#L22379) | [22379](../youtube-playback-plox.user.js#L22379) |
| `fn` | [`onSavedVideosKeyDown`](../youtube-playback-plox.user.js#L22388) | [22388](../youtube-playback-plox.user.js#L22388) |

## [📂 Video Entry](../youtube-playback-plox.user.js#L22419)
> [Line 22419](../youtube-playback-plox.user.js#L22419)

| Type | Name | Line |
|---|---|---|
| `fn` | [`pickPlaylistVariant`](../youtube-playback-plox.user.js#L22428) | [22428](../youtube-playback-plox.user.js#L22428) |
| `fn` | [`generatePlaylistColor`](../youtube-playback-plox.user.js#L22455) | [22455](../youtube-playback-plox.user.js#L22455) |
| `fn` | [`generatePlaylistBorderColor`](../youtube-playback-plox.user.js#L22468) | [22468](../youtube-playback-plox.user.js#L22468) |
| `fn` | [`handleForceTimeAction`](../youtube-playback-plox.user.js#L22472) | [22472](../youtube-playback-plox.user.js#L22472) |
| `fn` | [`handleUnlinkPlaylistAction`](../youtube-playback-plox.user.js#L22538) | [22538](../youtube-playback-plox.user.js#L22538) |
| `fn` | [`handleDeleteEntryAction`](../youtube-playback-plox.user.js#L22560) | [22560](../youtube-playback-plox.user.js#L22560) |
| `fn` | [`undoDelete`](../youtube-playback-plox.user.js#L22593) | [22593](../youtube-playback-plox.user.js#L22593) |
| `fn` | [`handleToggleProtectionAction`](../youtube-playback-plox.user.js#L22622) | [22622](../youtube-playback-plox.user.js#L22622) |
| `fn` | [`cleanTitleForSpotifySearch`](../youtube-playback-plox.user.js#L22663) | [22663](../youtube-playback-plox.user.js#L22663) |
| `fn` | [`savedVideoActionIdToAttrSuffix`](../youtube-playback-plox.user.js#L22711) | [22711](../youtube-playback-plox.user.js#L22711) |
| `fn` | [`closeSavedVideoOverflowMenu`](../youtube-playback-plox.user.js#L22717) | [22717](../youtube-playback-plox.user.js#L22717) |
| `fn` | [`rowElToSavedVideoActionContext`](../youtube-playback-plox.user.js#L22736) | [22736](../youtube-playback-plox.user.js#L22736) |
| `fn` | [`openSavedVideosRowActionMenu`](../youtube-playback-plox.user.js#L22770) | [22770](../youtube-playback-plox.user.js#L22770) |
| `fn` | [`applySavedVideoActionDatasetToVideosContainer`](../youtube-playback-plox.user.js#L22822) | [22822](../youtube-playback-plox.user.js#L22822) |
| `fn` | [`entryButtonsShown`](../youtube-playback-plox.user.js#L22837) | [22837](../youtube-playback-plox.user.js#L22837) |
| `fn` | [`generateVideoObsidianMarkdown`](../youtube-playback-plox.user.js#L22878) | [22878](../youtube-playback-plox.user.js#L22878) |
| `fn` | [`formatDate`](../youtube-playback-plox.user.js#L22911) | [22911](../youtube-playback-plox.user.js#L22911) |
| `fn` | [`formatRelativeDate`](../youtube-playback-plox.user.js#L22917) | [22917](../youtube-playback-plox.user.js#L22917) |
| `fn` | [`formatDuration`](../youtube-playback-plox.user.js#L22933) | [22933](../youtube-playback-plox.user.js#L22933) |
| `fn` | [`watchPercent`](../youtube-playback-plox.user.js#L22943) | [22943](../youtube-playback-plox.user.js#L22943) |
| `fn` | [`progressBar`](../youtube-playback-plox.user.js#L22951) | [22951](../youtube-playback-plox.user.js#L22951) |
| `fn` | [`escYaml`](../youtube-playback-plox.user.js#L22956) | [22956](../youtube-playback-plox.user.js#L22956) |
| `fn` | [`escMd`](../youtube-playback-plox.user.js#L22963) | [22963](../youtube-playback-plox.user.js#L22963) |
| `fn` | [`oneLine`](../youtube-playback-plox.user.js#L22966) | [22966](../youtube-playback-plox.user.js#L22966) |
| `fn` | [`formatDescription`](../youtube-playback-plox.user.js#L22970) | [22970](../youtube-playback-plox.user.js#L22970) |
| `fn` | [`normHistory`](../youtube-playback-plox.user.js#L23016) | [23016](../youtube-playback-plox.user.js#L23016) |
| `module` | [`normHistory`](../youtube-playback-plox.user.js#L23016) | [23016](../youtube-playback-plox.user.js#L23016) |
| `fn` | [`validEvents`](../youtube-playback-plox.user.js#L23030) | [23030](../youtube-playback-plox.user.js#L23030) |
| `fn` | [`createModeSelector`](../youtube-playback-plox.user.js#L23304) | [23304](../youtube-playback-plox.user.js#L23304) |
| `fn` | [`sync`](../youtube-playback-plox.user.js#L23305) | [23305](../youtube-playback-plox.user.js#L23305) |
| `fn` | [`createViewModeSelector`](../youtube-playback-plox.user.js#L23337) | [23337](../youtube-playback-plox.user.js#L23337) |
| `fn` | [`syncGridOptionsVisibility`](../youtube-playback-plox.user.js#L23354) | [23354](../youtube-playback-plox.user.js#L23354) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23355) | [23355](../youtube-playback-plox.user.js#L23355) |
| `fn` | [`syncViewModeBtn`](../youtube-playback-plox.user.js#L23371) | [23371](../youtube-playback-plox.user.js#L23371) |
| `fn` | [`isGrid`](../youtube-playback-plox.user.js#L23372) | [23372](../youtube-playback-plox.user.js#L23372) |
| `fn` | [`syncExpModeBtn`](../youtube-playback-plox.user.js#L23421) | [23421](../youtube-playback-plox.user.js#L23421) |
| `fn` | [`createOverflowToggle`](../youtube-playback-plox.user.js#L23452) | [23452](../youtube-playback-plox.user.js#L23452) |
| `fn` | [`makeToolbarGroup`](../youtube-playback-plox.user.js#L23491) | [23491](../youtube-playback-plox.user.js#L23491) |
| `fn` | [`makeDisplayToggle`](../youtube-playback-plox.user.js#L23513) | [23513](../youtube-playback-plox.user.js#L23513) |
| `fn` | [`mountSavedVideosModalActionsToolbar`](../youtube-playback-plox.user.js#L23547) | [23547](../youtube-playback-plox.user.js#L23547) |
| `fn` | [`syncSectionExpanded`](../youtube-playback-plox.user.js#L23570) | [23570](../youtube-playback-plox.user.js#L23570) |
| `fn` | [`makeToggleRow`](../youtube-playback-plox.user.js#L23584) | [23584](../youtube-playback-plox.user.js#L23584) |
| `fn` | [`makeModeRow`](../youtube-playback-plox.user.js#L23730) | [23730](../youtube-playback-plox.user.js#L23730) |
| `fn` | [`setupModalEventDelegation`](../youtube-playback-plox.user.js#L23880) | [23880](../youtube-playback-plox.user.js#L23880) |
| `fn` | [`applyThumbnailToImage`](../youtube-playback-plox.user.js#L23936) | [23936](../youtube-playback-plox.user.js#L23936) |
| `fn` | [`removeLoadListener`](../youtube-playback-plox.user.js#L23945) | [23945](../youtube-playback-plox.user.js#L23945) |
| `fn` | [`removeErrorListener`](../youtube-playback-plox.user.js#L23946) | [23946](../youtube-playback-plox.user.js#L23946) |
| `fn` | [`finish`](../youtube-playback-plox.user.js#L23952) | [23952](../youtube-playback-plox.user.js#L23952) |
| `fn` | [`loadCandidate`](../youtube-playback-plox.user.js#L23967) | [23967](../youtube-playback-plox.user.js#L23967) |
| `fn` | [`createVideoGridRow`](../youtube-playback-plox.user.js#L24002) | [24002](../youtube-playback-plox.user.js#L24002) |
| `fn` | [`thumbClass`](../youtube-playback-plox.user.js#L24019) | [24019](../youtube-playback-plox.user.js#L24019) |
| `fn` | [`scheduleHeightUpdate`](../youtube-playback-plox.user.js#L24068) | [24068](../youtube-playback-plox.user.js#L24068) |
| `fn` | [`rowItemsElements`](../youtube-playback-plox.user.js#L24115) | [24115](../youtube-playback-plox.user.js#L24115) |
| `fn` | [`createVideoEntry`](../youtube-playback-plox.user.js#L24129) | [24129](../youtube-playback-plox.user.js#L24129) |
| `fn` | [`createButtonForId`](../youtube-playback-plox.user.js#L24358) | [24358](../youtube-playback-plox.user.js#L24358) |
| `fn` | [`qaButtons`](../youtube-playback-plox.user.js#L24381) | [24381](../youtube-playback-plox.user.js#L24381) |
| `fn` | [`actButtons`](../youtube-playback-plox.user.js#L24382) | [24382](../youtube-playback-plox.user.js#L24382) |

## [🗑️ Clear All Data](../youtube-playback-plox.user.js#L24440)
> [Line 24440](../youtube-playback-plox.user.js#L24440)

| Type | Name | Line |
|---|---|---|
| `fn` | [`restoreDeletedRecordIfUnchanged`](../youtube-playback-plox.user.js#L24459) | [24459](../youtube-playback-plox.user.js#L24459) |
| `fn` | [`canCommit`](../youtube-playback-plox.user.js#L24460) | [24460](../youtube-playback-plox.user.js#L24460) |
| `fn` | [`clearAllData`](../youtube-playback-plox.user.js#L24489) | [24489](../youtube-playback-plox.user.js#L24489) |
| `fn` | [`clearCommitGuard`](../youtube-playback-plox.user.js#L24504) | [24504](../youtube-playback-plox.user.js#L24504) |
| `fn` | [`performClearAllData`](../youtube-playback-plox.user.js#L24524) | [24524](../youtube-playback-plox.user.js#L24524) |
| `fn` | [`undoClearAll`](../youtube-playback-plox.user.js#L24708) | [24708](../youtube-playback-plox.user.js#L24708) |
| `fn` | [`undoCommitGuard`](../youtube-playback-plox.user.js#L24711) | [24711](../youtube-playback-plox.user.js#L24711) |
| `fn` | [`performUndoClearAll`](../youtube-playback-plox.user.js#L24724) | [24724](../youtube-playback-plox.user.js#L24724) |

## [⚙️ Menu Commands](../youtube-playback-plox.user.js#L24792)
> [Line 24792](../youtube-playback-plox.user.js#L24792)

| Type | Name | Line |
|---|---|---|
| `fn` | [`registerOwnedMenuCommand`](../youtube-playback-plox.user.js#L24801) | [24801](../youtube-playback-plox.user.js#L24801) |
| `fn` | [`unregisterOwnedMenuCommands`](../youtube-playback-plox.user.js#L24811) | [24811](../youtube-playback-plox.user.js#L24811) |
| `fn` | [`registerMenuCommands`](../youtube-playback-plox.user.js#L24824) | [24824](../youtube-playback-plox.user.js#L24824) |

## [🔄 Data Migration](../youtube-playback-plox.user.js#L24850)
> [Line 24850](../youtube-playback-plox.user.js#L24850)

| Type | Name | Line |
|---|---|---|
| `fn` | [`normalizeVideoType`](../youtube-playback-plox.user.js#L24859) | [24859](../youtube-playback-plox.user.js#L24859) |
| `fn` | [`cleanupNonVideoData`](../youtube-playback-plox.user.js#L24881) | [24881](../youtube-playback-plox.user.js#L24881) |
| `fn` | [`videoKeysGM`](../youtube-playback-plox.user.js#L24908) | [24908](../youtube-playback-plox.user.js#L24908) |
| `fn` | [`runAutoCleanup`](../youtube-playback-plox.user.js#L25129) | [25129](../youtube-playback-plox.user.js#L25129) |
| `fn` | [`cleanupCommitGuard`](../youtube-playback-plox.user.js#L25149) | [25149](../youtube-playback-plox.user.js#L25149) |

## [🚀 Init](../youtube-playback-plox.user.js#L25353)
> [Line 25353](../youtube-playback-plox.user.js#L25353)

| Type | Name | Line |
|---|---|---|
| `fn` | [`initializeGlobal`](../youtube-playback-plox.user.js#L25366) | [25366](../youtube-playback-plox.user.js#L25366) |
| `fn` | [`handleNavigation`](../youtube-playback-plox.user.js#L25390) | [25390](../youtube-playback-plox.user.js#L25390) |
| `fn` | [`init`](../youtube-playback-plox.user.js#L25798) | [25798](../youtube-playback-plox.user.js#L25798) |

