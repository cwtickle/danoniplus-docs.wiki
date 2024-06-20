**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/Changelog-latest)** 

[^ Back to All Version List (Security Policy)](./SecurityPolicy)  
[^ Back to Update Info](./UpdateInfo#-v36-changelog)

| **v37** | [**v36 ->**](./Changelog-v35)  
(**🔖 [2 Releases](https://github.com/cwtickle/danoniplus/releases?q=tag%3Av37)** )

## 🔃 Files changed (v37)

|Directory|FileName||Last Updated|
|----|----|----|----|
|/js|danoni_main.js|[📥](https://github.com/cwtickle/danoniplus/releases/download/v37.0.1/danoni_main.js)|**v37.0.1**|
|/js/lib|danoni_constants.js|[📥](https://github.com/cwtickle/danoniplus/releases/download/v37.0.0/danoni_constants.js)|[v37.0.0](./Changelog-latest#v3700-2024-06-15)|

<details>
<summary>Changed file list before v36</summary>

|Directory|FileName||Last Updated|
|----|----|----|----|
|/js/lib|danoni_localbinary.js|[📥](https://github.com/cwtickle/danoniplus/releases/download/v15.1.0/danoni_localbinary.js)|[v15.1.0](./Changelog-v15#v1510-2020-05-21)|
|/css|danoni_main.css|[📥](https://github.com/cwtickle/danoniplus/releases/download/v36.4.1/danoni_main.css)|[v36.4.1](./Changelog-latest#v3641-2024-05-18)|
|/skin|danoni_skin_default.css<br>danoni_skin_light.css<br>danoni_skin_skyblue.css|[📥](https://github.com/cwtickle/danoniplus/releases/download/v36.4.1/skin_css.zip)|[v36.4.1](./Changelog-latest#v3641-2024-05-18)|
|/img|aaShadow.svg<br>arrow.svg<br>arrowShadow.svg<br>borderline.svg<br>c.svg<br>cursor.svg<br>giko.svg<br>iyo.svg<br>monar.svg<br>morara.svg<br>onigiri.svg|[📥](https://github.com/cwtickle/danoniplus/releases/download/v15.1.0/img.zip)|[v15.1.0](./Changelog-v15#v1510-2020-05-21)|

</details>

⭐ New Features / 🛠️ Improvements / 🐞 Bug Fixes  
( Files changed: ⚪ danoni_main.js / 🔵 danoni_constants.js / 🔴 css files )

## v37.0.1 ([2024-06-20](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1))
[![GitHub Releases (by Release)](https://img.shields.io/github/downloads/cwtickle/danoniplus/v37.0.1/total)](https://github.com/cwtickle/danoniplus/archive/v37.0.1.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v37.0.1/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v37.0.1...master#files_bucket)
- 🐞 **C)** Fixed an issue with lyrics display auto-reversal not working when reverse. ( PR [#1679](https://github.com/cwtickle/danoniplus/pull/1679), [#1681](https://github.com/cwtickle/danoniplus/pull/1681) ) <- :boom: [**v30.0.1**](./Changelog-v30#v3001-2023-02-11)
- 🐞 **B)** Fixed an issue with screen stoppage when generating dummy freeze arrow (partial auto-notes). ( PR [#1680](https://github.com/cwtickle/danoniplus/pull/1680) ) <- :boom: [**v36.0.0**](./Changelog-v36#v3600-2024-04-15)
- 🐞 **C)** Fixed an issue with start arrow fill color disappearing when dummy freeze arrow hit. ( PR [#1680](https://github.com/cwtickle/danoniplus/pull/1680) ) <- :boom: [**v31.0.0**](./Changelog-v31#v3100-2023-03-20)
- 🐞 **C)** Fixed an issue where the arrow fill color of the dummy freeze arrow was the same as the arrow border color when the skin was the default. ( PR [#1680](https://github.com/cwtickle/danoniplus/pull/1680) ) <- :boom: [**v36.0.0**](./Changelog-v36#v3600-2024-04-15)

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v37.0.1)
/ ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v37.0.0...v37.0.1#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v37.0.1)
/ 📥 **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v37.0.1.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v37.0.1.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v37.0.1/js/danoni_main.js)<br>❤️ すずめ ( @suzme )

## v37.0.0 ([2024-06-15](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.0))
[![GitHub Releases (by Release)](https://img.shields.io/github/downloads/cwtickle/danoniplus/v37.0.0/total)](https://github.com/cwtickle/danoniplus/archive/v37.0.0.zip) [![GitHub commits since tagged version (branch)](https://img.shields.io/github/commits-since/cwtickle/danoniplus/v37.0.0/master?style=social)](https://github.com/cwtickle/danoniplus/compare/v37.0.0...master#files_bucket)
- ⭐ Implemented the ability to have multiple key types coexist at the same time with key types change (keych_data). ( PR [#1676](https://github.com/cwtickle/danoniplus/pull/1676) )
- 🛠️ Added the ability to cut tabs and half-width spaces at the specified partial key types of the key types change. ( PR [#1676](https://github.com/cwtickle/danoniplus/pull/1676) )
- 🛠️ Stoped loading unused constants and "danoni_legacy_function.js". ( PR [#1677](https://github.com/cwtickle/danoniplus/pull/1677) )

> 📁 [**Tree**](https://github.com/cwtickle/danoniplus/tree/v37.0.0)
/ ↕️ [**Diffs**](https://github.com/cwtickle/danoniplus/compare/v36.6.0...v37.0.0#files_bucket) / ▶️ [**Preview**](https://danonicw.skr.jp/?v=v37.0.0)
/ 📥 **Download** ( [zip](https://github.com/cwtickle/danoniplus/archive/refs/tags/v37.0.0.zip) / [tar.gz](https://github.com/cwtickle/danoniplus/archive/refs/tags/v37.0.0.tar.gz) ) [⚪](https://github.com/cwtickle/danoniplus/blob/v37.0.0/js/danoni_main.js)[🔵](https://github.com/cwtickle/danoniplus/blob/v37.0.0/js/lib/danoni_constants.js)

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/91fc2d75-9317-411d-92ac-361873d2a58d" width="60%">

## 📔 Documentation
- [Key types change (keych_data)](./dos-e0006-keychData)

| **v37** | [**v36 ->**](./Changelog-v36)   
