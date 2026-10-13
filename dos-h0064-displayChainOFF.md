**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0064-displayChainOFF)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- displayWindowUse / exSettingWindowUse](dos-h0106-displayWindowUse) | **displayChainOFF** | [transKeyUse ->](dos-h0024-transKeyUse) |

## displayChainOFF<br>(stepZone, judgment, lifeGauge, score, musicInfo, filterLine, velocity, color, background, arrowEffect, special)
- Linkage "OFF" setting of Display item

### Usage
```
|stepZoneChainOFF=|
|judgmentChainOFF=|
|lifeGaugeChainOFF=|
|scoreChainOFF=|
|musicInfoChainOFF=|
|filterLineChainOFF=|
|velocityChainOFF=|
|colorChainOFF=|
|backgroundChainOFF=judgment,fastSlow|
|arrowEffectChainOFF=|
|specialChainOFF=judgment,fastSlow|
```

### Overview
Specify other Display options to be turned off in conjunction when the Display option setting is turned on. 
In the above case, if "Background" is turned ON, "Judgment" will be turned OFF. 
Conversely, if OFF, in the above example, "Judgment" will be turned ON if both "Background" and "Special" are turned OFF.  

The buttons are not set to disabled. 
In addition, settings that cancel each other or specify identical ones as shown below cannot be performed.

```
|stepZoneChainOFF=judgment|
|judgmentChainOFF=stepZone| <- Settings that cancel each other out cannot be performed.
|colorChainOFF=color| <- Specifying the same value is also NG
```
### Related pages
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0057-displayUse/_edit) Availability of Display item, initial value setting
   - stepZoneUse, judgmentUse, fastSlowUse, ... etc

### Changelog

|Version|Change details|
|----|----|
|[v48.1.0](./Changelog-v48#v4810-2026-05-20)|- Due to the integration of the FastSlow and Lyrics features, fastSlowChainOFF and lyricsChainOFF have been removed.|
|[v45.0.0](./Changelog-v45#v4500-2026-02-26)|- Due to a name change, "speedChainOFF" has been changed to "velocityChainOFF".|
|[v14.0.2](https://github.com/cwtickle/danoniplus/releases/tag/v14.0.2)|- Initial implementation|

| [<- displayWindowUse / exSettingWindowUse](dos-h0106-displayWindowUse) | **displayChainOFF** | [transKeyUse ->](dos-h0024-transKeyUse) |
