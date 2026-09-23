**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0022-gaugeX)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- customGauge](dos-h0053-customGauge) | **gaugeX** | [colorDataType ->](dos-h0046-colorDataType) |

## gaugeNormal / gaugeEasy / gaugeHard<br>(Quota-based gauge settings)
- **Common settings -> [g_presetObj.gaugeCustom](dos-s0003-initialGauge)**

### Usage
```
|gaugeEasy=70,2,5,40$70,5,7,30| // Description of 2 charts together
|gaugeHard=x,1,50,100|  // Common settings for all charts

|gaugeExHard=x,1,70,100| // 1st chart
|gaugeExHard2=x,1,80,100| // 2nd chart
```

### Overview
Describes the gauge parameter settings. 
 
"gaugeNormal", "gaugeEasy", and "gaugeHard" are settings for "Normal", "Easy", and "Hard" gauges, respectively. 
The settings are separated by "$" or newline for each chart, and comma-separated by the percentage of quota, percentage of life increase/decrease, and percentage of initial life. 
The contents of the comma delimiters are as follows.

|No|Example|Description|
|----|----|----|
|1|70|Specify the quota rate from 0 to 100 that the target chart must achieve; if 0 is specified, the game is over when the number of lives reaches 0.|
|2|2|Specify the percentage of life gauge increase for the target chart from 0 to 100.|
|3|5|Specify the percentage of life gauge reduction for the target chart from 0 to 100.|
|4|40|Specify the initial life gauge percentage of the target chart from 0 to 100.|

### About default values (Quota-based gauge)
If this parameter is not set, it refers to `danoni_setting.js`. 
If it is not defined there either, the following values are applied. 

|Type|Quota|Recovery rate|Damage rate|Initial life gauge rate|
|----|----|----|----|----|
|Normal|70%|2|7|25%|
|Easy|70%|4|7|25%|
|Hard|0|1|50|100%|

## gaugeOriginal / gaugeLight / gaugeHeavy / gaugeNoRecovery<br>(Life-based gauge settings)
- **Common settings -> [g_presetObj.gaugeCustom](dos-s0003-initialGauge)**

### Usage
```
|gaugeLight=x,20,70,30$x,30,40,30|
|gaugeNoRecovery=x,0,100,100$|
```
### Overview
Describes the gauge parameter settings. 

"gaugeOriginal", "gaugeLight", "gaugeHeavy", and "gaugeNoRecovery" are settings for "Original", "Light", "Heavy", and "NoRecovery" gauges, respectively. 
The "$" or newline delimiter is used to specify the settings for each chart, and the comma delimiter specifies the quota percentage, **life increase/decrease amount (fixed)**, and initial life gauge percentage. 
The comma-separated contents are as follows.

|No|Example|Description|
|----|----|----|
|1|x|x fixed.|
|2|30|Specify the **amounts of life gauge increase** for the target chart.|
|3|70|Specify the **amounts of life gauge decrease** for the target chart.|
|4|40|Specify the initial life gauge percentage of the target chart from 0 to 100.|

### About default values (Life-based gauge)
If this parameter is not set, it refers to `danoni_setting.js`. 
If it is not defined there either, the following values are applied. 

|Type|Quota|Recovery rate|Damage rate|Initial life gauge rate|
|----|----|----|----|----|
|Original|-|6|40|25%|
|Light|-|12|40|25%|
|Heavy|-|2|50|50%|
|NoRecovery|-|0|50|100%|

### How to specify using formulas, special variables
- From ver38, you can write mathematical expressions in the form of `{mathematical expression}`.
- Also, the following variables can be used only for gauge settings (difData, gaugeX, g_presetObj.gauge, g_presetObj.gaugeCustom).  
As for the number of arrows and freeze arrows, the values will change according to the set chart.

|Variable name|Summary|
|----|----|
|`arrow[]`|Total number of arrows for the set chart|
|`frz[]`|total number of freeze arrows in set chart|
|`all[]`|total arrows + total freeze arrows for set chart|
|`maxlife[]`|Life gauge limit (chart settings: "maxLifeVal" value)|

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information 
- [customGauge](dos-h0053-customGauge) [:pencil:](dos-h0053-customGauge/_edit) Custom Gauge Settings
- [maxLifeVal](dos-h0045-maxLifeVal) [:pencil:](dos-h0045-maxLifeVal/_edit) Maximum life value
- [frzStartjdgUse](dos-h0037-frzStartjdgUse) [:pencil:](dos-h0037-frzStartjdgUse/_edit) Freeze-arrow starting point judgment setting
- [frzAttempt](dos-h0038-frzAttempt) [:pencil:](dos-h0038-frzAttempt/_edit) Number of frames allowed for freeze-arrow hit

### Changelog

|Version|Change details|
|----|----|
|[v51.0.0](./Changelog-latest#v5100-2026-09-23)|- Changed so that gaugeXXX1 can be used as an individual setting for the first chart.|
|[v38.0.0](Changelog-v38#v3800-2024-11-04)|- Support for writing mathematical expressions and special variables.|
|[v27.5.0](Changelog-v27#v2750-2022-05-21)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v21.1.0](Changelog-v27#v2710-2022-03-25)|- Supports split formatting from the second chart onward|
|[v19.0.0](Changelog-v19#v1900-2021-01-17)|- Added a setting that completes with the setting of the first chart when the second and later charts are not specified.|
|[v18.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.6.0)|- Implemented "gaugeHeavy" (life-based gauge settings)|
|[v9.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.4.0)|- Implemented "gaugeXXX" (where XXX is an arbitrary custom gauge name)|
|[v6.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v6.5.0)|- Implemented "gaugeOriginal", "gaugeLight" and "gaugeNoRecovery" (life-based gauges). <br>- Default values can be set individually for each gauge setting.|
|[v1.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.5.0)|- Initial implementation|

| [<- customGauge](dos-h0053-customGauge) | **gaugeX** | [colorDataType ->](dos-h0046-colorDataType) |