**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0053-customGauge)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- customFont](dos-h0020-customFont) | **customGauge** | [gaugeX ->](dos-h0022-gaugeX) |

## customGauge
- Custom Gauge Settings
- **Common settings -> [g_presetObj.gaugeList](dos-s0003-initialGauge)**

### Usage
```
|customGauge=Original::F,Normal::V,Escape::V|
|customGauge2=Original::F,Normal::V,Escape::V,SuddenDeath::F|
|customGauge3=customDefault| // Inherits the list set in "g_presetObj.gaugeList" from the common settings file
|customGauge4=survival|      // Inherits life-based gauge settings
|customGauge5=border|        // Inherits quota-based gauge settings

|gaugeOriginal=x,4,60,25$x,3,20,25|
|gaugeNormal=50,70,1,25$x,3,25,25|
|gaugeEscape=0,1,50,100$x,5,30,25|
```

### Overview
- Used in conjunction with [gaugeX](dos-h0022-gaugeX).
- Comma-separated settings for each gauge setting. 
Set up by combination of "gauge name::recovery/damage amount setting". 
The recovery/damage amount setting is fixed regardless of the number of arrows for "F" and varies depending on the number of arrows for "V".  
- The distinction between life-based and quota-based is made in each individual gauge setting ([gaugeX](dos-h0022-gaugeX)).  
This makes it possible to set a fixed amount of recovery/damage while using a quota system.  

#### Special designation methods
- It is possible to set up a gauge that inherits the existing gauge setting list.

|Type|Inheritance list|
|----|----|
|survival|Life-based gauge settings<br>[`Original`, `Heavy`, `NoRecovery`, `SuddenDeath`, `Practice`, `Light`]|
|border|Quota-based gauge settings<br>[`Normal`, `Hard`, `SuddenDeath`, `Easy`]|
|customDefault|List defined in "g_presetObj.gaugeList" in the common configuration file|

### Additional information
- If you specify a custom gauge, you must specify [gaugeX](dos-h0022-gaugeX) or set `g_presetObj.gaugeCustom` in `danoni_setting.js`. 
Also, if "Original" and "Normal" are not the default gauges, they must also be set. Please note that the life setting is required for all gauges. 
- As a rule, use [gaugeX](dos-h0022-gaugeX) instead of [difData](dos-h0002-difData) for life settings, and set the automatic gauge settings individually.
- If you set a custom gauge, the gauge setting will be shared throughout the work. 
If you want to set individual gauge settings for each score, use customGauge2, customGauge3, ... .
- You can apply custom gauges to any piece by describing the gauge settings to be added to `g_presetObj.gaugeCustom` in `danoni_setting.js`.

```javascript
// Gauge setting (non-default)
g_presetObj.gaugeCustom = {
	// (省略)
	Escape: {
		Border: 70,
		Recovery: 1,
		Damage: 50,
		Init: 70,
	},
};
```

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information
- [**gaugeX**](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) Gauge Setting Details
- [maxLifeVal](dos-h0045-maxLifeVal) [:pencil:](dos-h0045-maxLifeVal/_edit) Maximum life value
- [frzStartjdgUse](dos-h0037-frzStartjdgUse) [:pencil:](dos-h0037-frzStartjdgUse/_edit) Freeze-arrow starting point judgment setting
- [frzAttempt](dos-h0038-frzAttempt) [:pencil:](dos-h0038-frzAttempt/_edit) Number of frames allowed for freeze-arrow hit
- [Common settings](dos_setting) &gt; [Gauge settings](dos-s0003-initialGauge)

### Changelog

|Version|Change details|
|----|----|
|[v21.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.1.0)|- Supports individual settings for the second chart and beyond, and settings for inheritance from existing lists|
|[v9.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.4.0)|- Initial implementation|

| [<- customFont](dos-h0020-customFont) | **customGauge** | [gaugeX ->](dos-h0022-gaugeX) |
