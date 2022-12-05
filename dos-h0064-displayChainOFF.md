**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0064-displayChainOFF)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- displayUse](dos-h0057-displayUse) | **displayChainOFF** | [transKeyUse ->](dos-h0024-transKeyUse) |

## displayChainOFF<br>(stepZone, judgment, fastSlow, lifeGauge, score, musicInfo, filterLine, speed, color, lyrics, background, arrowEffect, special)
- Linkage "OFF" setting of Display item

### Usage
```
|stepZoneChainOFF=|
|judgmentChainOFF=|
|fastSlowChainOFF=|
|lifeGaugeChainOFF=|
|scoreChainOFF=|
|musicInfoChainOFF=|
|filterLineChainOFF=|
|speedChainOFF=|
|colorChainOFF=|
|lyricsChainOFF=|
|backgroundChainOFF=judgment,fastSlow|
|arrowEffectChainOFF=|
|specialChainOFF=judgment,fastSlow|
```

### Overview
Specify other Display options to be turned off in conjunction when the Display option setting is turned on. 
In the above case, if "Background" is turned ON, "Judgment" and "FastSlow" will be turned OFF. 
Conversely, if OFF, in the above example, "Judgment" and "FastSlow" will be turned ON if both "Background" and "Special" are turned OFF.  

The buttons are not set to disabled. 
In addition, settings that cancel each other or specify identical ones as shown below cannot be performed.

```
|stepZoneChainOFF=judgment|
|judgmentChainOFF=stepZone| <- Settings that cancel each other out cannot be performed.
|fastSlowChainOFF=fastSlow| <- Specifying the same value is also NG
```
### Related pages
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0057-displayUse/_edit) Availability of Display item, initial value setting
   - stepZoneUse, judgmentUse, fastSlowUse, ... etc

### Changelog

|Version|Change details|
|----|----|
|[v14.0.2](https://github.com/cwtickle/danoniplus/releases/tag/v14.0.2)|- Initial implementation|

| [<- displayUse](dos-h0057-displayUse) | **displayChainOFF** | [transKeyUse ->](dos-h0024-transKeyUse) |
