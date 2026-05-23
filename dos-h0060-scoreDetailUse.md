**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0060-scoreDetailUse)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |

## scoreDetailUse (chartDetailUse)
- Enable/disable chart details display

### Usage
```
|scoreDetailUse=false|             // Hide all
|scoreDetailUse=Density,DifLevel|  // Display chart density and chart level information only
```

### Overview
Enable/disable chart details display, such as transition graph of speed change and density distribution of chart. 
If not specified, all are displayed.
Select from "Density", "Velocity", or "DifLevel" and separate multiple items with a comma.

|Value|Default|Description|
|----|----|----|
|false||Do not show the chart details display|
|Density||Display chart density graph|
|Velocity||Display velocity change graph|
|DifLevel||Display density level information|
|HighScore||Display high score data|
|MiniMap||Display chart mini map|

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/d2cd2d6b-a031-4590-bbb3-d055ddefa8b9" width="60%">

### Related pages
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) Number of frames to start playing

### Changelog

|Version|Change details|
|----|----|
|[v47.0.0](./Changelog-v47#v3620-2026-04-19)|- Chart minimap display (MiniMap) added.|
|[v36.2.0](./Changelog-v36#v3620-2024-05-01)|- HighScore display (HighScore) added.|
|[v32.7.0](./Changelog-v32#v3270-2023-07-17)|- Supports for "chartDetailUse" spcification (usage is the same as "scoreDetailUse").|
|[v32.5.0](./Changelog-v32#v3250-2023-06-24)|- Added velocity change graph and chart information setting names (Velocity, DifLevel)|
|[v32.2.0](./Changelog-v32#v3220-2023-05-21)|- Added settings to show/hide chart details by child screens|
|[v11.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.3.0)|- Initial implementation|

| [<- difSelectorUse](dos-h0051-difSelectorUse) | **scoreDetailUse** | [settingUse ->](dos-h0035-settingUse) |