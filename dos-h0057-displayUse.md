**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0057-displayUse)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- settingUse](dos-h0035-settingUse) | **displayUse** | [displayWindowUse / exSettingWindowUse ->](dos-h0106-displayWindowUse) |

## displayUse<br>(stepZone, judgment, lifeGauge, score, musicInfo, filterLine, velocity, color, background, arrowEffect, special)
- Availability of Display item, initial value setting
- **Common settings -> [g_presetObj.settingUse](dos-s0006-settingUse)**

### Usage
```
|stepZoneUse=false|
|judgmentUse=false|
|fastSlowUse=false| <- Deprecated as of v48.1.0
|lifeGaugeUse=true,OFF| <- Button enabled, initial value "OFF"
|scoreUse=false|
|musicInfoUse=false,ON| <- Button enabled, initial value "ON"
|filterLineUse=false|
|velocityUse=false|
|colorUse=false|
|lyricsUse=false| <- Deprecated as of v48.1.0
|backgroundUse=false|
|arrowEffectUse=false|
|specialUse=false|
```

### Overview
This is used when you do not want the Display option item on the Settings screen to be used for the convenience of the work. 
Setting `false` will not only turn it "OFF", but also disable the "ON/OFF" setting itself.

Starting with v14, a comma-separated second element can be specified.  
This allows for settings such as enabling the "ON/OFF" setting but turning the default "OFF".

|No|Example|Description|Default|
|----|----|----|----|
|1|false|Configuration can be changed or not (`true`: configuration can be changed, `false`: configuration cannot be changed)|true|
|2|OFF|Default Display setting (ON, OFF)|OFF|

### Example of Use

<img width="100%" alt="image" src="https://github.com/user-attachments/assets/c31224a6-31f3-4bb0-b01c-80543b55311d" />

### Additional information
- You can specify the same setting for all works in `g_presetObj.settingUse` in "danoni_setting.js". 
If both are specified, the chart settings side (displayUse) takes precedence.  

### Related pages
- [**settingUse**](dos-h0035-settingUse) [:pencil:](dos-h0035-settingUse/_edit) Availability of configuration items
   - motionUse, scrollUse, shuffleUse, ... etc
- [displayChainOFF](dos-h0064-displayChainOFF) [:pencil:](dos-h0064-displayChainOFF/_edit) Linkage OFF setting of Display item
   - backgroundChainOFF, arrowEffectChainOFF, specialChainOFF, ... etc
- [transKeyUse](dos-h0024-transKeyUse) [:pencil:](dos-h0024-transKeyUse/_edit) Availability of another key mode
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) Y coordinate position of step zone
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) Difference from the current Y coordinate position of the step zone (bottom)
- [arrowJdgY / frzJdgY](dos-h0058-jdgY) [:pencil:](dos-h0058-jdgY/_edit) Y coordinate position of judgment character
- [Common settings](dos_setting) &gt; [Option Enable](dos-s0006-settingUse)

### Changelog

|Version|Change details|
|----|----|
|[v48.1.0](./Changelog-v48#v4810-2026-05-20)|- Due to feature integration, fastSlowUse and lyricsUse have been discontinued.|
|[v45.0.0](./Changelog-v45#v4500-2026-02-26)|- Due to duplicate names, speedUse has been changed to velocityUse.|
|[v14.0.2](https://github.com/cwtickle/danoniplus/releases/tag/v14.0.2)|- Added second element of displayUse (initial value setting of button)|
|[v13.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.5.0)|- Added "filterLineUse"|
|[v13.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.4.0)|- Addition of items due to subdivision of "Judgment"|
|[v11.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.0.0)|- Initial implementation|

| [<- settingUse](dos-h0035-settingUse) | **displayUse** | [displayWindowUse / exSettingWindowUse ->](dos-h0106-displayWindowUse) |
