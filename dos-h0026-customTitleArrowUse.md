**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0026-customTitleArrowUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Use of default design](dos_header#-use-of-default-design)

| [<- customTitleUse](dos-h0025-customTitleUse) | **customTitleArrowUse** | [customTitleAnimationUse ->](dos-h0078-customTitleAnimationUse) |

## customTitleArrowUse
- Setting the use of the background arrow in the title screen
- **Common settings -> [g_presetObj.customDesignUse](dos-s0005-defaultDesign)**

### Usages
```
|customTitleArrowUse=false|
```

### Overview
Specify whether the background arrows on the title screen should be set individually or use the defaults. 

|Value|Default|Description|
|----|----|----|
|false|*|Adopt default format|
|true||Individual setting (no arrow object displayed)|

### Scope of "customTitleArrowUse
![dos-h0026-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0026-01.png)

### Related pages
- [**customTitleUse**](dos-h0025-customTitleUse) [:pencil:](dos-h0025-customTitleUse/_edit) Title characters
- [customBackUse](dos-h0027-customBackUse) [:pencil:](dos-h0027-customBackUse/_edit) Background (except for play screen)
- [titlegrd / titlearrowgrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) Gradient settings for title text and background arrows in title screen
- [Background and mask motion (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

### Changelog

|Version|Change details|
|----|----|
|[v3.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.6.0)|- Change default value (true -> false)|
|[v2.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.1.0)|- Initial implementation|

| [<- customTitleUse](dos-h0025-customTitleUse) | **customTitleArrowUse** | [customTitleAnimationUse ->](dos-h0078-customTitleAnimationUse) |
