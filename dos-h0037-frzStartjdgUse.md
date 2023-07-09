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

### Screen differences when starting point determination is enabled
- The right side is the display when the starting point judgment is valid. 
In the DifLevel (difficulty level display), "All Arrows" shows to the number of decisions.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/81701427-25b2-481e-b270-a14fda704ed2" width="40%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/591cde8d-b0d9-48e4-9de3-bda292742a34" width="40%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/5b842b75-e0ea-411f-926f-51f0d3605267" width="40%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/8e576240-d135-4a70-b6aa-a256a8dd06b7" width="40%"> 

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
