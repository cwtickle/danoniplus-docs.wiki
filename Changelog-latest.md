**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/Changelog-latest)**

[^ Back to All Version List (Security Policy)](./SecurityPolicy)  
[^ Back to Update Info](./UpdateInfo#-v52-changelog)

| **v52** | [**v51 ->**](./Changelog-v51)  
(**🔖 [2 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av52)** )

## 🔃 Files changed (v52)

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /js | danoni_main.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.1.0/danoni_main.js) | **v52.1.0** |
| /js/lib | settings.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.1.0/settings.js) | **v52.1.0** |
| /js/lib | danoni_constants.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.1.0/danoni_constants.js) | **v52.1.0** |

<details>
<summary>Changed file list before v51</summary>

| Directory | FileName |  | Last Updated |
| :--- | :--- | :--- | :--- |
| /css | danoni_main.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v50.1.0/danoni_main.css) | [v50.1.0](./Changelog-v50#v5010-2026-08-29) |
| /js/lib | dosConverter.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v51.4.0/dosConverter.js) | [v51.4.0](./Changelog-v51#v5140-2026-10-13) |
| /js/lib | title.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v51.1.1/title.js) | [v51.1.1](./Changelog-v51#v5111-2026-09-29) |
| /js/lib | keyconfig.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v51.4.0/keyconfig.js) | [v51.4.0](./Changelog-v51#v5140-2026-10-13) |
| /js/lib | dataLoader.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v51.4.1/dataLoader.js) | [v51.4.1](./Changelog-v51#v5141-2026-10-21) |
| /js/lib | mainWindow.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v51.4.3/mainWindow.js) | [v51.4.3](./Changelog-v51#v5143-2026-10-25) |
| /js/lib | result.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v51.0.0/result.js) | [v51.0.0](./Changelog-v51#v5100-2026-09-23) |
| /js/lib | danoni_localbinary.js | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/danoni_localbinary.js) | [v15.1.0](./Changelog-v15#v1510-2020-05-21) |
| /skin | danoni_skin_default.css<br>danoni_skin_light.css<br>danoni_skin_skyblue.css | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v48.0.0/skin_css.zip) | [v48.0.0](./Changelog-v48#v4800-2026-05-17) |
| /img | aaShadow.svg<br>arrow.svg<br>arrowShadow.svg<br>borderline.svg<br>c.svg<br>cursor.svg<br>giko.svg<br>iyo.svg<br>monar.svg<br>morara.svg<br>onigiri.svg | [📥](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v15.1.0/img.zip) | [v15.1.0](./Changelog-v15#v1510-2020-05-21) |

</details>

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

## v52.1.0 ([2026-11-03](https://github.com/cwtickle/danoniplus/releases/tag/v52.1.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v52.1.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.1.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v52.1.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v52.1.0...master#files_bucket)

- ⭐ Added support for previewing the sub-settings of the PlayWindow and FrzReturn settings on the settings preview screen. ( PR [#2281](https://github.com/cwtickle/danoniplus/pull/2281) )
- 🛠️ Changed the Effect setting preview to scroll vertically using sample keys instead of the actual keys. ( PR [#2279](https://github.com/cwtickle/danoniplus/pull/2279) )
- 🛠️ Changed the settings preview screen to reflect the selected Reverse state. ( PR [#2280](https://github.com/cwtickle/danoniplus/pull/2280) )
- 🛠️ Moved the supplementary description to the settings preview when sub-settings exist. ( PR [#2281](https://github.com/cwtickle/danoniplus/pull/2281) )
- 🛠️ Made the description of the Camoufrage setting more detailed. ( PR [#2281](https://github.com/cwtickle/danoniplus/pull/2281) )
- 🛠️ Revised the help text for frzReturnType and others. ( PR [#2281](https://github.com/cwtickle/danoniplus/pull/2281) )
- 🛠️ Added `sub`, which indicates the selected sub-setting, as the 4th argument of the custom hook helpPreview. ( PR [#2281](https://github.com/cwtickle/danoniplus/pull/2281) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v52.1.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v52.0.0...v52.1.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v52.1.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.1.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.1.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v52.1.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v52.1.0/js/lib/danoni_constants.js)

## v52.0.0 ([2026-11-01](https://github.com/cwtickle/danoniplus/releases/tag/v52.0.0))

[![GitHub Releases (by Release)](https://dl-danoniplus.qu7-52m.workers.dev/badge/danoniplus/v52.0.0/)](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.0.0/archive.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v52.0.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v52.0.0...master#files_bucket)

- ⭐ Added a "settings preview screen" that shows a description for each setting item and a screen preview for some settings. ( PR [#2276](https://github.com/cwtickle/danoniplus/pull/2276) )
- ⭐ Added custom hooks (helpOverlay, helpPreview) to the settings preview screen. ( PR [#2276](https://github.com/cwtickle/danoniplus/pull/2276) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v52.0.0)
> / ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v51.4.3...v52.0.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v52.0.0)
> / 📥 **Download** ( [zip](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.0.0/archive.zip) / [tar.gz](https://dl-danoniplus.qu7-52m.workers.dev/danoniplus/v52.0.0/archive.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v52.0.0/js/danoni_main.js) [🔵](https://github.com/cwtickle/danoniplus/blob/v52.0.0/js/lib/danoni_constants.js)

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/5edbc931-8695-4319-987c-6e2bffb20318" /><img width="45%" alt="image" src="https://github.com/user-attachments/assets/d2344bbb-769b-4e8a-8fa8-5d96af970368" />

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/918ea833-92f2-4421-83e8-269f42bcabd8" /><img width="45%" alt="image" src="https://github.com/user-attachments/assets/db914372-954e-49ed-b508-056b7b9e34af" />

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/319eac22-f436-44c0-b70e-1f1285feeab1" />

## 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- [Custom functions specification](./AboutCustomFunction)
- [Migration Guide](./MigrationGuide)

| **v52** | [**v51 ->**](./Changelog-v51)  
