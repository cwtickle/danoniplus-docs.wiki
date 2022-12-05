**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0060-scoreDetailUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |

## scoreDetailUse
- Enable/disable chart details display

### Usage
```
|scoreDetailUse=false|
```

### Overview
Enable/disable chart details display, such as transition graph of speed change and density distribution of chart. 
If not specified, `true` (chart details are displayed). 

|Value|Default|Description|
|----|----|----|
|false||Do not show the chart details display|
|true|*|Show the chart details display<br>(A button will be added to display speed change graphs, chart density graphs, etc.)|

### Related pages
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) Number of frames to start playing

### Changelog

|Version|Change details|
|----|----|
|[v11.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.3.0)|- Initial implementation|

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |