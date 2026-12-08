**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0035-settingUse)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- scoreDetailUse](dos-h0060-scoreDetailUse) | **settingUse** | [displayUse ->](dos-h0057-displayUse) |

## settingUse

- Availability of configuration items
- **Common settings -> [g_presetObj.settingUse](dos-s0006-settingUse)**

### Usage

```
|speedUse=false| * Available in v45.0.0 and later
|speedChangeUse=false|
|motionUse=false|
|scrollUse=false|
|reverseUse=false|
|shuffleUse=false|
|autoPlayUse=false|
|gaugeUse=false|
|excessiveUse=false|
|excessiveUse=false,ON$true,OFF| // Only Excessive allows per-chart and default settings (v43 and later)
|appearanceUse=false|
|ringSpeedUse=false|
|ringGuideUse=false|

|playWindowUse=false|
|stepAreaUse=false|
|frzReturnUse=false|
|shakingUse=false|
|effectUse=false|
|camoufrageUse=false|
|camoufrageTypeUse=false|
|swappingUse=false|
|judgRangeUse=false|
|autoRetryUse=false|
```

### Overview

- This is used when the items like "Motion", "Scroll", "reverse", etc. on the settings screen are not to be used for the convenience of the work. There is no settingUse, but actually a separate setting for each item.
- For "scrollUse", Reverse can be set even if it is set to "false".
  Reverse can also be disabled by setting “reverseUse” to false. (ver 37.5.0 or later)
- For "shuffleUse" only, you can change the setting to exclude "Random+", "S-Random+" and "Scatter+" by specifying `|shuffleUse=group|`.
  This setting is for chart settings only and cannot be used in danoni_setting.js.

|Chart setting name|Control settings|Value and description|
|----|----|----|
|speedUse|Speed|`true`: Enable Speed<br>`false`: Disable Speed|
|speedChangeUse|In-play|`true`: Enable In-play<br>`false`: Disable In-play|
|motionUse|Motion|`true`: Enable Motion<br>`false`: Disable Motion|
|scrollUse|Scroll|`true`: Enable Scroll<br>`false`: Disable Scroll (Reverse does not disable)|
|reverseUse|Reverse|`true`: Enable Reverse<br>`false`: Disable Reverse|
|shuffleUse|Shuffle|`true`: Enable Shuffle<br>`group`: Exclude "Random+", "S-Random+", and "Scatter+"<br>`false`: Disable Reverse|
|autoPlayUse|AutoPlay|`true`: Enable AutoPlay<br>`false`: Disable AutoPlay|
|gaugeUse|Gauge|`true`: Enable Gauge<br>`false`: Disable Gauge|
|excessiveUse|Excessive|`true`: Enable Excessive<br>`false`: Disable Excessive|
|appearanceUse|Appearance|`true`: Enable Appearance<br>`false`: Disable Appearance|
|ringSpeedUse|RingSpeed|`true`: Enable RingSpeed<br>`false`: Disable RingSpeed|
|ringGuideUse|RingGuide|`true`: Enable RingGuide<br>`false`: Disable RingGuide|
|playWindowUse|PlayWindow|`true`: Enable PlayWindow<br>`false`: Disable PlayWindow|
|stepAreaUse|StepArea|`true`: Enable StepArea<br>`false`: Disable StepArea|
|frzReturnUse|FrzReturn|`true`: Enable FrzReturn<br>`false`: Disable FrzReturn|
|shakingUse|Shaking|`true`: Enable Shaking<br>`false`: Disable Shaking|
|effectUse|Effect|`true`: Enable Effect<br>`false`: Disable Effect|
|camoufrageUse|Camoufrage|`true`: Enable Camoufrage<br>`false`: Disable Camoufrage|
|camoufrageTypeUse|Camoufrage<br>(Expanded setting)|`true`: Enable Camoufrage (Expanded setting)<br>`false`: Disable Camoufrage (Expanded setting)|
|swappingUse|Swapping|`true`: Enable Swapping<br>`false`: Disable Swapping|
|judgRangeUse|JudgRange|`true`: Enable JudgRange<br>`false`: Disable JudgRange|
|autoRetryUse|AutoRetry|`true`: Enable AutoRetry<br>`false`: Disable AutoRetry|

|No|Example|Description|Default|
|----|----|----|----|
|1|false|Configuration can be changed or not (`true`: configuration can be changed, `false`: configuration cannot be changed)|true|
|2|OFF|Default Display setting (ON, OFF) \* excessiveUse Only|OFF|

### Examples of Use

- Example of disabling some options

![dos-h0035-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0035-01.png)

### Related pages

- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0035-displayUse/_edit) Availability of Display item, initial value setting
  - stepZoneUse, judgmentUse, fastSlowUse, ... etc
- [transKeyUse](dos-h0024-transKeyUse) [:pencil:](dos-h0024-transKeyUse/_edit) Availability of another key mode
- [customGauge](dos-h0053-customGauge) [:pencil:](dos-h0053-customGauge/_edit) Custom Gauge Settings
- [**gaugeX**](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) Gauge Setting Details
- [excessiveJdgUse](dos-h0093-excessiveJdgUse) [:pencil:](dos-h0093-excessiveJdgUse/_edit) Excessive miss judgment setting
- [Common settings](dos_setting) &gt; [Option Enable](dos-s0006-settingUse)

### Changelog

| Version                                                                | Change details                                                                               |
| ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- |
| [v54.0.0](./Changelog-latest#v5400-2026-12-08) |- Added "Speed in-play" availability setting. |
| [v52.2.1](./Changelog-v52#v5221-2026-11-08) |- Added "RingSpeed" and "RingGuide" availability setting. |
| [v46.0.0](./Changelog-v46#v4600-2026-03-13) | - Added "Camoufrage" (Expanded setting) availability setting. |
| [v45.0.0](./Changelog-v45#v4500-2025-02-26) | - Added "Speed" availability setting. |
| [v43.0.0](./Changelog-v43#v4300-2025-09-15) | - Added extension settings in Excessive. |
| [v39.0.0](Changelog-v39#v3900-2025-02-01)                              | - Added "PlayWindow", "StepArea", "FrzReturn", "Shaking", "Effect", "Camoufrage", "Swapping", "JudgRange" and "AutoRetry" availability setting.                                                      |
| [v37.5.0](Changelog-v37#v3750-2024-09-04)                              | - Added "Reverse" availability setting.                                                      |
| [v32.5.0](Changelog-v32#v3250-2023-06-24)                              | - Added "Excessive" availability setting with the implementation of excessive miss judgment. |
| [v22.1.0](Changelog-v22#v2210-2021-05-03)                              | - Added an option to partially apply "Shuffle" settings.                                     |
| [v10.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.2.1) | - Added "Scroll" availability setting with the implementation of scroll extensions.          |
| [v9.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.0.0)   | - Added "Appearance" availability setting with the implementation of "Appearance".           |
| [v3.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.1.0)   | - Initial implementation                                                                     |

| [<- scoreDetailUse](dos-h0060-scoreDetailUse) | **settingUse** | [displayUse ->](dos-h0057-displayUse) |
