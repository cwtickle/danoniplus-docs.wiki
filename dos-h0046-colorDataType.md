**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0046-colorDataType)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- gaugeX](dos-h0022-gaugeX) | **colorDataType** | [colorCdPaddingUse ->](dos-h0047-colorCdPaddingUse) |

## colorDataType
- Color change past compatibility setting  
\* This setting is not available since v36.1.0.

### Usage
```
|colorDataType=v6|
```

### Overview
Enable/disable compatibility setting for previous versions of color change. 
Default is unspecified (empty). Enable past versions with `v6`.

|Value|default|Description|
|----|----|----|
|(Unspecified)|*|Timing of individual color change on freeze arrow hit when step zone is reached.|
|v6||Make the timing of individual color changes when Freeze Arrow hits the same as during normal Freeze Arrow (compatible with past versions).|

### Related pages
- [Color change (acolor_data, color_data)](dos-e0002-colorData) [:pencil:](dos-e0002-colorData/_edit) 

### Changelog

|Version|Change details|
|----|----|
|[v36.1.0](./Changelog-latest#v3610-2024-04-18)|- Function discontinued|
|[v7.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v7.3.0)|- Initial implementation|

| [<- gaugeX](dos-h0022-gaugeX) | **colorDataType** | [colorCdPaddingUse ->](dos-h0047-colorCdPaddingUse) |
