**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/Changelog-latest)**

[^ Back to All Version List (Security Policy)](./SecurityPolicy)  
[^ Back to Update Info](./UpdateInfo#-v54-changelog)

| **v54** | [**v53 ->**](./Changelog-v53)  
(**🔖 [5 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av54)** )

## 🔃 Files changed (v54)

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /js | danoni_main.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/danoni_main.js) | **v54.3.0** |
| /js/lib | dosConverter.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/dosConverter.js) | **v54.3.0** |
| /js/lib | settings.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/settings.js) | **v54.3.0** |
| /js/lib | keyconfig.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/keyconfig.js) | [v54.1.0](./Changelog-latest#v5410-2026-12-12) |
| /js/lib | mainWindow.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/mainWindow.js) | [v54.1.0](./Changelog-latest#v5410-2026-12-12) |
| /js/lib | result.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/result.js) | **v54.3.0** |
| /js/lib | danoni_constants.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/danoni_constants.js) | **v54.3.0** |
| /js/lib | title.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/title.js) | **v54.3.0** |
| /js/lib | dataLoader.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/dataLoader.js) | **v54.3.0** |
| /css | danoni_main.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/danoni_main.css) | **v54.3.0** |
| /skin | danoni_skin_default.css<br>danoni_skin_light.css<br>danoni_skin_skyblue.css<br>danoni_skin_sidemenu.css<br>danoni_skin_sidemenu.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/skin_css.zip) | **v54.3.0** |

<details>
<summary>Changed file list before v53</summary>

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /js/lib | pseudoFullscreen.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v53.1.0/pseudoFullscreen.js) | [v53.1.0](./Changelog-v53#v5310-2026-11-19) |
| /js/lib | danoni_localbinary.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/danoni_localbinary.js) | [v15.1.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v15#v1510-2020-05-21) |
| /img | aaShadow.svg<br>arrow.svg<br>arrowShadow.svg<br>borderline.svg<br>c.svg<br>cursor.svg<br>giko.svg<br>iyo.svg<br>monar.svg<br>morara.svg<br>onigiri.svg | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/img.zip) | [v15.1.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v15#v1510-2020-05-21) |

</details>

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

## v54.3.0 ([2026-12-26](https://github.com/cwtickle/danoniplus/releases/tag/v54.3.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.3.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.3.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.3.0...master#files_bucket)

- ⭐ Added a layout adjustment hook (`g_skinJsObj.layout`) for skin JS. ( PR [#2405](https://github.com/cwtickle/danoniplus/pull/2405) )
- ⭐ Made it possible to specify the horizontal position, width, and visibility of setting items via `g_settingPos`. ( PR [#2405](https://github.com/cwtickle/danoniplus/pull/2405) )
- ⭐ Changed the options in the Display settings detail help into buttons that can be reflected in the settings. ( PR [#2404](https://github.com/cwtickle/danoniplus/pull/2404), [#2414](https://github.com/cwtickle/danoniplus/pull/2414) )
- ⭐ Added the setting list component `createSettingList`. ( PR [#2405](https://github.com/cwtickle/danoniplus/pull/2405), [#2407](https://github.com/cwtickle/danoniplus/pull/2407), [#2408](https://github.com/cwtickle/danoniplus/pull/2408), [#2411](https://github.com/cwtickle/danoniplus/pull/2411), [#2416](https://github.com/cwtickle/danoniplus/pull/2416), [#2417](https://github.com/cwtickle/danoniplus/pull/2417), [#2418](https://github.com/cwtickle/danoniplus/pull/2418), [#2420](https://github.com/cwtickle/danoniplus/pull/2420), [#2421](https://github.com/cwtickle/danoniplus/pull/2421) )
- ⭐ Added a side-menu style sample skin (sidemenu). ( PR [#2421](https://github.com/cwtickle/danoniplus/pull/2421) )
- ⭐ Made it possible to switch skins on the title screen. ( PR [#2421](https://github.com/cwtickle/danoniplus/pull/2421) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.3.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.2.0...v54.3.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.3.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.3.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.3.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.3.0/js/lib/danoni_constants.js) [🔴](https://github.com/cwtickle/danoniplus/blob/v54.3.0/css/danoni_main.css)

## v54.2.0 ([2026-12-18](https://github.com/cwtickle/danoniplus/releases/tag/v54.2.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.2.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.2.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.2.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.2.0...master#files_bucket)

- ⭐ Added detailed help for Velocity, Color, Background, and ArrowEffect in the Display settings. ( PR [#2392](https://github.com/cwtickle/danoniplus/pull/2392), [#2393](https://github.com/cwtickle/danoniplus/pull/2393), [#2395](https://github.com/cwtickle/danoniplus/pull/2395) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.2.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.1.1...v54.2.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.2.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.2.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.2.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.2.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.2.0/js/lib/danoni_constants.js) [🔴](https://github.com/cwtickle/danoniplus/blob/v54.2.0/css/danoni_main.css)

## v54.1.1 ([2026-12-14](https://github.com/cwtickle/danoniplus/releases/tag/v54.1.1))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.1.1/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.1/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.1.1/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.1.1...master#files_bucket)

- 🛠️ Modified the code to limit calls to `danoni_localbinary.js` to when the file is launched. ( PR [#2382](https://github.com/cwtickle/danoniplus/pull/2382) )
- 🛠️ Changed the speed notation on the results screen when only ring-bound notebooks are selected. ( PR [#2383](https://github.com/cwtickle/danoniplus/pull/2383) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.1.1)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.1.0...v54.1.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.1.1)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.1/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.1/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.1.1/js/danoni_main.js)

## v54.1.0 ([2026-12-12](https://github.com/cwtickle/danoniplus/releases/tag/v54.1.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.1.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.1.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.1.0...master#files_bucket)

- ⭐ Implemented a feature that allows users to adjust the display of real-time tempo changes in the Preview section of the Display settings. ( PR [#2371](https://github.com/cwtickle/danoniplus/pull/2371) )
- 🛠️ Accessibility Support for Common Buttons and Standardization of the "Disabled" State. ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) )
- 🛠️ Unifying the Display for Disabling Settings (xxxUse=false / Sheet Music with Rings Only). ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) )
- 🛠️ Help Preview: Organizing Speed Boundary Handling. ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) )
- 🐞 **C)** Fixed an issue where the sub-settings deactivation configuration was not being loaded from the header and was therefore not functioning. ( PR [#2372](https://github.com/cwtickle/danoniplus/pull/2372) ) <- :boom: [**v45.4.0**](./Changelog-v45#v4540-2026-03-04)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.1.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v54.0.0...v54.1.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.1.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.1.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.1.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.1.0/js/lib/danoni_constants.js)

## v54.0.0 ([2026-12-08](https://github.com/cwtickle/danoniplus/releases/tag/v54.0.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v54.0.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.0.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v54.0.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v54.0.0...master#files_bucket)

- ⭐ Added a feature that allows individual speed adjustments of up to 2x during gameplay (Home/End). ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )
- 🛠️ Implemented a detailed help screen for Speed settings. ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )
- 🛠️ Modified the keyboard map preview so that keys not actually used during gameplay are no longer displayed. ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )
- 🛠️ Improved the system so that when the PgUp, PgDown, Home, or End keys are in use as shortcut keys, they cannot be reassigned to existing key bindings. ( PR [#2367](https://github.com/cwtickle/danoniplus/pull/2367) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v54.0.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v53.6.0...v54.0.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v54.0.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.0.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v54.0.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v54.0.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v54.0.0/js/lib/danoni_constants.js)

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/099b696d-9bc5-4ddd-bf85-ce8f7d46e5d3" /><img width="45%" alt="image" src="https://github.com/user-attachments/assets/a854a7fb-280b-440e-8adf-1b4a53f622e3" />

| **v54** | [**v53 ->**](./Changelog-v53)  
