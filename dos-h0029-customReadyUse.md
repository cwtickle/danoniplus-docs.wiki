**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0029-customReadyUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Use of default design](dos_header#-use-of-default-design)

| [<- customBackMainUse](dos-h0028-customBackMainUse) | **customReadyUse** || [titlesize ->](dos-h0030-titlesize) |

## customReadyUse
- Play Direction at start
- **Common settings -> [g_presetObj.customDesignUse](dos-s0005-defaultDesign)**

### Usage
```
|customReadyUse=false|
```

### Overview
Specify whether the "Ready?" on the main screen should be set individually (or hidden) or use the default. 

|Value|Default|Description|
|----|----|----|
|false|*|Adopt default format|
|true||Individual setting (no text displayed)|

### Related pages
- [readyDelayFrame](dos-h0052-readyDelayFrame) [:pencil:](dos-h0052-readyDelayFrame/_edit) Number of delay frames until CLEARED/FAILED is displayed
- [customBackUse](dos-h0027-customBackUse) [:pencil:](dos-h0027-customBackUse/_edit) Background (except for play screen)

### Changelog

|Version|Change details|
|----|----|
|[v3.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.6.0)|- Change default value (true -> false)|
|[v2.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.1.0)|- Initial implementation|

| [<- customBackMainUse](dos-h0028-customBackMainUse) | **customReadyUse** || [titlesize ->](dos-h0030-titlesize) |
