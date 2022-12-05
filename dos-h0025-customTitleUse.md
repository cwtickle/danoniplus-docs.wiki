**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0025-customTitleUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Use of default design](dos_header#-use-of-default-design)

| [<- syncBackPath](dos-h0087-syncBackPath) || **customTitleUse** | [customTitleArrowUse ->](dos-h0026-customTitleArrowUse) |

## customTitleUse
- Setting the use of default music title characters in the title screen
- **Common settings -> [g_presetObj.customDesignUse](dos-s0005-defaultDesign)**

### Usages
```
|customTitleUse=false|
```

### Overview
Specify whether to set the format of the music title characters on the title screen individually or use the default. 

|Value|Default|Description|
|----|----|----|
|false|*|Adopt default format|
|true||Individual setting (no text displayed)|

### Scope of "customTitleUse
![dos-h0025-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0025-01.png)

### Related pages
- [customTitleArrowUse](dos-h0026-customTitleArrowUse) [:pencil:](dos-h0026-customTitleArrowUse/_edit) Title background arrow
- [customBackUse](dos-h0027-customBackUse) [:pencil:](dos-h0027-customBackUse/_edit) Background (except for play screen)
- [Background and mask motion (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

### Changelog

|Version|Change details|
|----|----|
|[v3.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.6.0)|- Change default value (true -> false)|
|[v2.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.1.0)|- Initial implementation|

| [<- syncBackPath](dos-h0087-syncBackPath) || **customTitleUse** | [customTitleArrowUse ->](dos-h0026-customTitleArrowUse) |
