**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0081-baseBright)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- imgType](dos-h0082-imgType) | **baseBright** | [syncBackPath ->](dos-h0087-syncBackPath) |

## baseBright
- Lightness/darkness status of background

### Usage
```
|baseBright=true|  // Treat the background as light
```
### Overview
Sets whether to force the background to be treated as light or dark. 
This is not used to actually change the background color, but rather to switch the associated ColorType between light and dark. 
The default is `false`, but the initial value changes depending on whether the color specified in the `.title_base` class in the CSS is light or not.

|Value|Default|Description|
|----|----|----|
|false|(*)|Treat the background as dark|
|true||Treat the background as light|

### Related pages
- [**defaultColorgrd**](dos-h0061-defaultColorgrd) [:pencil:](dos-h0061-defaultColorgrd/_edit) Automatic gradient setting
- [**skinType**](dos-h0054-skinType) [:pencil:](dos-h0054-skinType/_edit) Skin setting

### Changelog

|Version|Change details|
|----|----|
|[v21.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.2.0)|- Initial implementation|

| [<- imgType](dos-h0082-imgType) | **baseBright** | [syncBackPath ->](dos-h0087-syncBackPath) |
