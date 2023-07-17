**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0054-skinType)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- autoPreload](dos-h0055-autoPreload) | **skinType** | [settingType ->](dos-h0056-settingType) |

## skinType
- Set the skin to be applied to the work
- **Common setting -> [g_presetObj.skinType](dos-s0002-customFile)**

### Usage
```
|skinType=skyblue|
|skinType=skyblue,background|
|skinType=skyblue,(..)background|
|skinType=(..)skin/|
```

### Overview
Specify the name of the skin to be applied. Up to two skins may be specified, separated by commas. 
If not specified, the `default` skin will be applied. 
You can use the first one as a common skin and the second one as an individual skin for each work.

Since ver25.3.0, the limit of 2 skins has been removed, and more than 3 skins can be specified.

### Additional information
If the same style is specified for both, it is applied with the following priority. 
This does not apply if `!important` is specified.

Second skin > First skin > Page direct specification > danoni_main.css

### 関連項目
- [**setColor**](dos-h0003-setColor) [:pencil:](dos-h0003-setColor/_edit) Initial color setting of arrows (frames) for each color group
- [**frzColor**](dos-h0004-frzColor) [:pencil:](dos-h0004-frzColor/_edit) Freeze arrow colors
- [setShadowColor](dos-h0041-setShadowColor) [:pencil:](dos-h0041-setShadowColor/_edit) Fill settings and color settings for the inside of the arrow
- [**customJs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) Specify custom js file
- [customCss](dos-h0086-customcss) [:pencil:](dos-h0086-customcss/_edit) Specify custom css file
- [**settingType**](dos-h0056-settingType) [:pencil:](dos-h0056-settingType/_edit) Common setting name

### Changelog

|Version|Change details|
|----|----|
|[v25.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.3.0)|- Eliminate the maximum 2-file limit|
|[v19.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v19.3.0)|- Supports combination of current directory specification and subdirectories|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|- Initial implementation|

| [<- autoPreload](dos-h0055-autoPreload) | **skinType** | [settingType ->](dos-h0056-settingType) |
