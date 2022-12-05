**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0028-customBackMainUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Use of default design](dos_header#-use-of-default-design)

| [<- customBackUse](dos-h0027-customBackUse) | **customBackMainUse** | [customReadyUse ->](dos-h0029-customReadyUse) |

## customBackMainUse
- Use of default backgrounds (play screen)
- **Common settings -> [g_presetObj.customDesignUse](dos-s0005-defaultDesign)**

### Usage
```
|customBackMainUse=false|
```

### Overview
Specifies whether the title screen background should be set individually or use the default. 
Unlike customBackUse, this setting is applied only to the main screen. 
Since v10 and later, it can be set on the skin side, so it is disabled when Canvas is not used.

|Value|Default|Description|
|----|----|----|
|false|*|Adopt default format|
|true||Individual setting (no displayed)|

### Related pages
- [customBackUse](dos-h0027-customBackUse) [:pencil:](dos-h0027-customBackUse/_edit) Background (except for play screen)
- [customReadyUse](dos-h0029-customReadyUse) [:pencil:](dos-h0029-customReadyUse/_edit) Play Direction at start
- [Background and mask motion (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

### Changelog

|Version|Change details|
|----|----|
|[v3.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.6.0)|- Change default value (true -> false)|
|[v2.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.1.0)|- Initial implementation|

| [<- customBackUse](dos-h0027-customBackUse) | **customBackMainUse** | [customReadyUse ->](dos-h0029-customReadyUse) |
