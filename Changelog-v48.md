**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/Changelog-v48)**

[^ Back to All Version List (Security Policy)](./SecurityPolicy)  
[^ Back to Update Info](./UpdateInfo#-v48-changelog)

[**<- v49**](./Changelog-v49) | **v48** | [**v47 ->**](./Changelog-v47)  
(**🔖 [20 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av48)** )

## 🔃 Files changed (v48)

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /js | danoni_main.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/danoni_main.js) | **v48.5.10** |
| /js/lib | danoni_constants.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/danoni_constants.js) | [v48.5.9](./Changelog-v48#v4859-2026-09-13) |
| /css | danoni_main.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/danoni_main.css) | [v48.0.0](./Changelog-v48#v4800-2026-05-17) |
| /skin | danoni_skin_default.css<br>danoni_skin_light.css<br>danoni_skin_skyblue.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/skin_css.zip) | [v48.0.0](./Changelog-v48#v4800-2026-05-17) |

<details>
<summary>Changed file list before v47</summary>

| Directory | FileName                                                                                                                                               |                                                                                              | Last Updated                                   |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| /js/lib   | danoni_localbinary.js                                                                                                                                  | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/danoni_localbinary.js) | [v15.1.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v15#v1510-2020-05-21)    |
| /img      | aaShadow.svg<br>arrow.svg<br>arrowShadow.svg<br>borderline.svg<br>c.svg<br>cursor.svg<br>giko.svg<br>iyo.svg<br>monar.svg<br>morara.svg<br>onigiri.svg | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/img.zip)               | [v15.1.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v15#v1510-2020-05-21)    |

</details>

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

## [Warning] Defect information for unsupported versions
- See [Defect information for unsupported versions#v48](./DeprecatedVersionBugs#v48).

## v48.5.10 ([2026-09-23](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.10))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.10/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.10/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.10...support/v48#files_bucket)

- 🐞 **C)** Fixed an issue where, when Original and Normal were mixed in a custom gauge, Normal would still display even when ordered Original -> Normal ( PR [#2232](https://github.com/cwtickle/danoniplus/pull/2232), [#2235](https://github.com/cwtickle/danoniplus/pull/2235) ) <- :boom: [**v9.4.0**](https://github.com/cwtickle/danoniplus/wiki/Changelog-v9#v940-2019-10-20)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.10)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.9...v48.5.10#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.10)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.10/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.10/js/danoni_main.js)
> / 🎣 [**v51.0.0**](./Changelog-v51#v5100-2026-09-23)

## v48.5.9 ([2026-09-13](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.9))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.9/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.9/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.9...support/v48#files_bucket)

- 🛠️ Added a guard for cases where copying the result image on the result screen fails ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) )
- 🛠️ Changed so disposal happens explicitly when leaving the key configuration screen ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) )
- 🐞 **C)** Fixed an issue where the color picker creation process could error when the setColor input value exceeded 10 ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) ) <- :boom: [**v36.3.0**](./Changelog-v36#v3630-2024-05-08)
- 🐞 **C)** Fixed an issue where, because makeInfoWindow had no arguments, the message position during silence differed from what was intended ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224), [#2225](https://github.com/cwtickle/danoniplus/pull/2225) ) <- :boom: [**v33.4.0**](./Changelog-v33#v3340-2023-08-27) / [**v33.6.0**](./Changelog-v33#v3360-2023-09-07)
- 🐞 **C)** Fixed an issue on the song select screen where old music could temporarily keep playing when switching songs, and repeated key setting operations could leave detached preview resources behind ( PR [#2224](https://github.com/cwtickle/danoniplus/pull/2224) ) <- :boom: [**v41.2.0**](./Changelog-v41#v4120-2025-05-09)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.9)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.8...v48.5.9#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.9)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.9/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.9/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.9/js/lib/danoni_constants.js)
> / 🎣 [**v50.5.0**](./Changelog-v50#v5050-2026-09-13)

## v48.5.8 ([2026-08-20](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.8))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.8/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.8/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.8/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.8...support/v48#files_bucket)

- 🐞 **A)** Fixed an issue where an audio offset occurred during the first play, upon returning from another tab, and in similar cases ( PR [#2199](https://github.com/cwtickle/danoniplus/pull/2199) ) <- :boom: **initial**

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.8)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.7...v48.5.8#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.8)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.8/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.8/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.8/js/danoni_main.js)
> / 🎣 [**v49.6.1**](./Changelog-v49#v4961-2026-08-20)

## v48.5.7 ([2026-08-12](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.7))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.7/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.7/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.7/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.7...support/v48#files_bucket)

- 🐞 **C)** Fixed an issue where, when applying the layerTransX custom key definition, the sign conversion process was partially incorrect ( PR [#2189](https://github.com/cwtickle/danoniplus/pull/2189) ) <- :boom: [**v39.1.0**](./Changelog-v39#v3910-2025-02-04)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.7)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.6...v48.5.7#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.7)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.7/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.7/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.7/js/danoni_main.js)
> / 🎣 [**v49.4.2**](./Changelog-v49#v4942-2026-08-12)

## v48.5.6 ([2026-08-01](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.6))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.6/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.6/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.6/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.6...support/v48#files_bucket)

- 🐞 **B)** Fixed an issue where, in certain another key modes of the 11 key and 11L key key types, the assigned chart was incorrect ( PR [#2180](https://github.com/cwtickle/danoniplus/pull/2180), [#2181](https://github.com/cwtickle/danoniplus/pull/2181) ) <- :boom: [**v44.1.0**](./Changelog-v44#v4410-2026-02-08)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.6)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.5...v48.5.6#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.6)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.6/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.6/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.6/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.6/js/lib/danoni_constants.js)
> / 🎣 [**v49.3.3**](./Changelog-v49#v4933-2026-08-01)

## v48.5.5 ([2026-07-31](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.5))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.5/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.5/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.5/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.5...support/v48#files_bucket)

- 🐞 **B)** Fixed an issue where, for the layerTransX custom key definition, step zones and arrows were displayed in an unintended direction when the Reverse setting was applied. ( PR [#2178](https://github.com/cwtickle/danoniplus/pull/2178) ) <- :boom: [**v39.1.0**](./Changelog-v39#v3910-2025-02-04)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.5)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.4...v48.5.5#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.5)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.5/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.5/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.5/js/danoni_main.js)
> / 🎣 [**v49.3.2**](./Changelog-v49#v4932-2026-07-31)

## v48.5.4 ([2026-07-18](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.4))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.4/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.4/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.4/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.4...support/v48#files_bucket)

- 🐞 **C)** Fixed an issue on the Ex-Setting screen where, when the setting name was short, the font size failed to change depending on whether the extended button was present ( PR [#2174](https://github.com/cwtickle/danoniplus/pull/2174) ) <- :boom: [**v46.0.0**](./Changelog-v46#v4600-2026-03-12)
- 🐞 **C)** Fixed an issue where, when an extended setting button was present, a long setting name would not fit within the label width of the regular button ( PR [#2174](https://github.com/cwtickle/danoniplus/pull/2174) ) <- :boom: [**v46.0.0**](./Changelog-v46#v4600-2026-03-12)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.4)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.3...v48.5.4#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.4)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.4/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.4/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.4/js/danoni_main.js)
> / 🎣 [**v49.3.1**](./Changelog-v49#v4931-2026-07-18)

## v48.5.3 ([2026-07-04](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.3))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.3/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.3/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.3/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.3...support/v48#files_bucket)

- 🐞 **B)** Fixed an issue where sound did not play during gameplay only on iPadOS using Safari. ( PR [#2163](https://github.com/cwtickle/danoniplus/pull/2163) ) <- :boom: [**v10.1.0**](https://github.com/cwtickle/danoniplus/wiki/Changelog-v10#v1010-2019-11-10)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.3)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.2...v48.5.3#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.3)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.3/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.3/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.3/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.3/js/lib/danoni_constants.js)
> / 🎣 [**v49.1.1**](./Changelog-v49#v4911-2026-07-04)

## v48.5.2 ([2026-06-23](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.2))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.2/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.2/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.2/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.2...support/v48#files_bucket)

- 🐞 **C)** Fixed an issue where the chart name might overlap with the button when the Help button on the settings screen was pressed. ( PR [#2157](https://github.com/cwtickle/danoniplus/pull/2157) ) <- :boom: [**v48.5.0**](./Changelog-v48#v4850-2026-06-14)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.2)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.1...v48.5.2#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.2)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.2/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.2/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.2/js/danoni_main.js)

---

## v48.5.1 ([2026-06-15](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.1/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.1...support/v48#files_bucket)

- 🛠️ Added support for displaying different key modes in the keymode explanation link. ( PR [#2152](https://github.com/cwtickle/danoniplus/pull/2152) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.5.0...v48.5.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.1/js/danoni_main.js)

## v48.5.0 ([2026-06-14](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.5.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.5.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.5.0...support/v48#files_bucket)

- ⭐ Added a link explaining the key mode of the currently selected chart near the Difficulty setting in the settings screen. ( PR [#2149](https://github.com/cwtickle/danoniplus/pull/2149), [#2150](https://github.com/cwtickle/danoniplus/pull/2150) )
- 🛠️ Changed the positioning of label and message processing by language. ( PR [#2149](https://github.com/cwtickle/danoniplus/pull/2149) )
- 🛠️ Changed and splited HTML div elements that do not require direct configuration. ( PR [#2148](https://github.com/cwtickle/danoniplus/pull/2148) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.5.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.4.2...v48.5.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.5.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.5.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.5.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.5.0/js/lib/danoni_constants.js)

## v48.4.2 ([2026-06-06](https://github.com/cwtickle/danoniplus/releases/tag/v48.4.2))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.4.2/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.2/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.4.2/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.4.2...support/v48#files_bucket)

- 🛠️ Implemented code refactoring for the keyboard map preview in the key configuration. ( PR [#2144](https://github.com/cwtickle/danoniplus/pull/2144), [#2145](https://github.com/cwtickle/danoniplus/pull/2145) )
- 🛠️ Improved the display of the key configuration screen when there are no multiple Shape patterns for a given key type. ( PR [#2146](https://github.com/cwtickle/danoniplus/pull/2146) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.4.2)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.4.1...v48.4.2#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.4.2)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.2/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.2/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.4.2/js/danoni_main.js)

## v48.4.1 ([2026-06-05](https://github.com/cwtickle/danoniplus/releases/tag/v48.4.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.4.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.4.1/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.4.1...support/v48#files_bucket)

- 🛠️ Refactored the code related to the preview in the Display and Key Configuration screens. ( PR [#2141](https://github.com/cwtickle/danoniplus/pull/2141), [#2142](https://github.com/cwtickle/danoniplus/pull/2142) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.4.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.4.0...v48.4.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.4.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.4.1/js/danoni_main.js)

## v48.4.0 ([2026-06-02](https://github.com/cwtickle/danoniplus/releases/tag/v48.4.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.4.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.4.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.4.0...support/v48#files_bucket)

- ⭐ Changed the preview in the Display settings to visualize the Opacity and HitPosition values. ( PR [#2137](https://github.com/cwtickle/danoniplus/pull/2137) )
- ⭐ Changed the preview in the Display settings to adjust based on the brightness of the background. ( PR [#2138](https://github.com/cwtickle/danoniplus/pull/2138), [#2139](https://github.com/cwtickle/danoniplus/pull/2139) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.4.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.3.0...v48.4.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.4.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.4.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.4.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.4.0/js/lib/danoni_constants.js)

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/8ceafafa-66df-4ce3-9bf0-c7c5109c7347" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/30156c86-6dd7-46b1-bc79-fa1de726f597" />

## v48.3.0 ([2026-05-31](https://github.com/cwtickle/danoniplus/releases/tag/v48.3.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.3.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.3.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.3.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.3.0...support/v48#files_bucket)

- ⭐ Implemented a feature that allows users to adjust shortcut display settings in the Display settings preview. ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) )
- ⭐ Added a chart header to control the initial position of shortcut indicators and the X-coordinate of the target character. ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) )
- ⭐ Added the coordinates adjusted in the Display Settings preview to local storage. ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) )
- 🛠️ Refactored the code related to the preview feature in the Display settings. ( PR [#2134](https://github.com/cwtickle/danoniplus/pull/2134) )
- 🐞 **C)** Fixed an issue where the cursor did not follow the mouse exactly when dragging in the Display settings preview. ( PR [#2135](https://github.com/cwtickle/danoniplus/pull/2135) ) <- :boom: [**v48.0.0**](./Changelog-v48#v4800-2026-05-17)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.3.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.2.0...v48.3.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.3.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.3.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.3.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.3.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.3.0/js/lib/danoni_constants.js)

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/a67bd97e-ed1e-409e-89ea-d607f5d944bf" />

## v48.2.0 ([2026-05-30](https://github.com/cwtickle/danoniplus/releases/tag/v48.2.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.2.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.2.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.2.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.2.0...support/v48#files_bucket)

- ⭐ Added a custom function for previewing display settings. ( PR [#2130](https://github.com/cwtickle/danoniplus/pull/2130) )
- ⭐ Changed the display to show the gauge name on the gameplay screen. ( PR [#2129](https://github.com/cwtickle/danoniplus/pull/2129) )
- ⭐ Added gauge names and the FrzReturn gauge display to the Display settings preview. ( PR [#2130](https://github.com/cwtickle/danoniplus/pull/2130) )
- 🛠️ Changed the system to display a different message when nothing is selected on the data management screen. ( PR [#2128](https://github.com/cwtickle/danoniplus/pull/2128) )
- 🛠️ Refactored the handling of dragging in the Display settings preview. ( PR [#2130](https://github.com/cwtickle/danoniplus/pull/2130) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.2.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.1.2...v48.2.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.2.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.2.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.2.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.2.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.2.0/js/lib/danoni_constants.js)<br>:heart: chip

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/a937c626-4066-4ad9-9e5b-bd4f6c9f62fa" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/fa6e71f0-9275-4f47-8050-98beebf44610" />

## v48.1.2 ([2026-05-26](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.2))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.1.2/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.2/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.1.2/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.1.2...support/v48#files_bucket)

- 🐞 **C)** Fixed an issue where an infinite loop occurred when the partial key types specified in `keyGroupOrder` was empty. ( PR [#2126](https://github.com/cwtickle/danoniplus/pull/2126) ) <- :boom: [**v35.1.0**](./Changelog-v35#v3510-2024-02-03)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.1.2)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.1.1...v48.1.2#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.1.2)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.2/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.2/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.1.2/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.1.2/js/lib/danoni_constants.js)<br>:heart: MFV2 ( @MFV2 ), ★ぞろり★

## v48.1.1 ([2026-05-23](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.1.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.1.1/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.1.1...support/v48#files_bucket)

- 🛠️ Changed the keyboard shortcut assignments for Display settings. ( PR [#2124](https://github.com/cwtickle/danoniplus/pull/2124) )
- 🛠️ Partially updated the tooltip messages in the Display settings. ( PR [#2124](https://github.com/cwtickle/danoniplus/pull/2124) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.1.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.1.0...v48.1.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.1.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.1.1/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.1.1/js/lib/danoni_constants.js)

## v48.1.0 ([2026-05-20](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.1.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.1.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.1.0...support/v48#files_bucket)

- ⭐ Added a preview feature to the Display settings and implemented a function to change the detection position. ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- ⭐ Combined the "Judgment" and "FastSlow" settings, as well as the "Background" and "Lyrics" settings, which are part of the display settings. ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- ⭐ Regarding the Opacity setting, the filter bars for "Hidden+" and "Sudden+" have been excluded from the selection. ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- 🛠️ Changed the height and position of the buttons in the Display settings. ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )
- 🛠️ Refactored the code related to the configuration object. ( PR [#2121](https://github.com/cwtickle/danoniplus/pull/2121) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.1.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v48.0.0...v48.1.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.1.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.1.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.1.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.1.0/js/lib/danoni_constants.js)<br>:heart: ittn-exe (@ittn-exe)

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/ddb07542-76fa-4215-8e55-234afcfb6746" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/3a3f9eee-03ba-4108-934b-44d029d11564" />

## v48.0.0 ([2026-05-17](https://github.com/cwtickle/danoniplus/releases/tag/v48.0.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v48.0.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v48.0.0/support/v48?style=social)](https://github.com/cwtickle/danoniplus/compare/v48.0.0...support/v48#files_bucket)

- ⭐ Added lane number as an argument to custom functions in the evaluation system. ( PR [#2114](https://github.com/cwtickle/danoniplus/pull/2114) )
- ⭐ Added a feature to partially display the color at frame 0 of the color transition (ncolor_data) on the key configuration screen. ( PR [#2117](https://github.com/cwtickle/danoniplus/pull/2117), [#2118](https://github.com/cwtickle/danoniplus/pull/2118) )
- ⭐ Separate the CSS custom properties for the FrzReturn gauge in the score details sub-screen. ( PR [#2119](https://github.com/cwtickle/danoniplus/pull/2119) )
- 🛠️ The specification has been updated to display a warning message on the key configuration screen when the color palette is displayed in ColorType. ( PR [#2115](https://github.com/cwtickle/danoniplus/pull/2115), [#2116](https://github.com/cwtickle/danoniplus/pull/2116) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v48.0.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v47.6.4...v48.0.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v48.0.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v48.0.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v48.0.0/js/lib/danoni_constants.js)[🔴](https://github.com/cwtickle/danoniplus/blob/v48.0.0/css/danoni_main.css)<br>:heart: apoi, FUJI

## 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- [Shortcuts](./Shortcut)
- Chart settings specification ( [displayUse](./dos-h0057-displayUse) / [displayChainOFF](./dos-h0064-displayChainOFF) / [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](./dos-h0058-jdgY) )
- Common setting file specification ( [Option Enable](./dos-s0006-settingUse) )
- [Migration Guide](./MigrationGuide)
- [CSS skin specification](./AboutSkin)
- [Custom functions specification](./AboutCustomFunction)

[**<- v49**](./Changelog-v49) | **v48** | [**v47 ->**](./Changelog-v47)  
