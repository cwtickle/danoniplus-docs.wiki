**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0037-frzStartjdgUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Life gauge and judgment related settings](dos_header#life-gauge-and-judgment-related-settings)

| [<- maxLifeVal](dos-h0045-maxLifeVal) | **frzStartjdgUse** | [frzAttempt ->](dos-h0038-frzAttempt) |

## frzStartjdgUse
- Freeze-arrow starting point judgment setting
- **Common settings -> [g_presetObj.frzStartjdgUse](dos-s0004-frzArrow)**

### Usage
```
|frzStartjdgUse=true|
```

### Overview
Specifies whether or not to take a decision when the freeze arrow is first pressed. 
If not specified, false.  

If the freeze arrow start judgment is used, the score will be modified accordingly. 
(because the total number of arrows changes).  

|Value|Default|Description|
|----|----|----|
|false|*|Do not use freeze arrow starting point determination|
|true||Use freeze arrow starting point determination|

### Related pages
- [customGauge](dos-h0053-customGauge) [:pencil:](dos-h0053-customGauge/_edit) Custom Gauge Settings
- [**gaugeX**](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) Gauge Setting Details
- [frzAttempt](dos-h0038-frzAttempt) [:pencil:](dos-h0038-frzAttempt/_edit) Number of frames allowed for freeze-arrow hit
- [Common settings](dos_setting) &gt; [Freeze arrow settings](dos-s0004-frzArrow)

### Changelog

|Version|Change details|
|----|----|
|[v5.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.7.0)|- Initial implementation|

| [<- maxLifeVal](dos-h0045-maxLifeVal) | **frzStartjdgUse** | [frzAttempt ->](dos-h0038-frzAttempt) |
