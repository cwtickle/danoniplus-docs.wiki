**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0055-autoPreload)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- preloadImages](dos-h0021-preloadImages) | **autoPreload** | [skinType ->](dos-h0054-skinType) |

## autoPreload
- Auto loading settings for image files

### Usage
```
|autoPreload=true|
```
### Overview
If the background/mask motion* contains bmp, gif, png, or jpg extensions, this setting determines whether or not the image is automatically preloaded. 
If enabled, images to be automatically preloaded do not need to be specified to [preloadImages](dos-h0021-preloadImages).

*back/mask_data, back/masktitle_data, back/maskresult_data 

|Value|Default|Description|
|----|----|----|
|false||Do not preload images (must be specified individually in "preloadImages")|
|true|*|Preload images|

### Related pages
- [**preloadImages**](dos-h0021-preloadImages) [:pencil:](dos-h0021-preloadImages/_edit) Preload image file settings
- [Background and mask motion (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

### Changelog

|Version|Change details|
|----|----|
|[v24.4.0](Changelog-v24#v2440-2021-12-03)|- Change default value from `false` to `true`|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|- Initial implementation|

| [<- preloadImages](dos-h0021-preloadImages) | **autoPreload** | [skinType ->](dos-h0054-skinType) |
