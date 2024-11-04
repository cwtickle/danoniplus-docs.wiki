**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0035-settingUse)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- scoreDetailUse](dos-h0060-scoreDetailUse) | **settingUse** | [displayUse ->](dos-h0057-displayUse) |

## motionUse / scrollUse / reverseUse / shuffleUse / autoPlayUse / gaugeUse / excessiveUse / appearanceUse

- Availability of configuration items
- **Common settings -> [g_presetObj.settingUse](dos-s0006-settingUse)**

### Usage

```
|motionUse=false|
|scrollUse=false|
|reverseUse=false|
|shuffleUse=false|
|autoPlayUse=false|
|gaugeUse=false|
|excessiveUse=false|
|appearanceUse=false|
```

### Overview

- This is used when the items "Motion", "Scroll", "reverse", "Shuffle", "AutoPlay", "Gauge" and "Appearance" on the settings screen are not to be used for the convenience of the work.
  For "scrollUse", Reverse can be set even if it is set to "false".
  Reverse can also be disabled by setting “reverseUse” to false. (ver 37.5.0 or later)
- For "shuffleUse" only, you can change the setting to exclude "Random+", "S-Random+" and "Scatter+" by specifying `|shuffleUse=group|`.
  This setting is for chart settings only and cannot be used in danoni_setting.js.

| Value | Default | Description               |
| ----- | ------- | ------------------------- |
| false |         | Setting cannot be changed |
| true  | \*      | Configuration changeable  |

### Examples of Use

- When all options listed in "Usage" above are applied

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
| [v37.5.0](Changelog-v37#v3750-2024-09-04)                              | - Added "Reverse" availability setting.                                                      |
| [v32.5.0](Changelog-v32#v3250-2023-06-24)                              | - Added "Excessive" availability setting with the implementation of excessive miss judgment. |
| [v22.1.0](Changelog-v22#v2210-2021-05-03)                              | - Added an option to partially apply "Shuffle" settings.                                     |
| [v10.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.2.1) | - Added "Scroll" availability setting with the implementation of scroll extensions.          |
| [v9.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.0.0)   | - Added "Appearance" availability setting with the implementation of "Appearance".           |
| [v3.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.1.0)   | - Initial implementation                                                                     |

| [<- scoreDetailUse](dos-h0060-scoreDetailUse) | **settingUse** | [displayUse ->](dos-h0057-displayUse) |
