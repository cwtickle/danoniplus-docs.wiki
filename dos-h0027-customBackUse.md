**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0027-customBackUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Use of default design](dos_header#-use-of-default-design)

| [<- customTitleAnimationUse](dos-h0078-customTitleAnimationUse) | **customBackUse** | [customBackMainUse ->](dos-h0028-customBackMainUse) |

## customBackUse
- Use of default backgrounds (except for play screen)
- **Common settings -> [g_presetObj.customDesignUse](dos-s0005-defaultDesign)**

### Usage
```
|customBackUse=false|
```

### Overview
Specify whether the background of the title screen should be set individually or use the default one. 
Since v10 and later, this setting can be set on the skin side, so it is disabled when Canvas is not used.

|Value|Default|Description|
|----|----|----|
|false|*|Adopt default format|
|true||Individual setting (no displayed)|

### Related pages
- [**customTitleUse**](dos-h0025-customTitleUse) [:pencil:](dos-h0025-customTitleUse/_edit) Title characters
- [customBackMainUse](dos-h0028-customBackMainUse) [:pencil:](dos-h0028-customBackMainUse/_edit) Background (play screen)
- [Background and mask motion (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

### Changelog

|Version|Change details|
|----|----|
|[v3.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.6.0)|- Change default value (true -> false)|
|[v2.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.1.0)|- Initial implementation|

| [<- customTitleAnimationUse](dos-h0078-customTitleAnimationUse) | **customBackUse** | [customBackMainUse ->](dos-h0028-customBackMainUse) |
