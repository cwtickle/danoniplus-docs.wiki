**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-s0006-settingUse)**

[^ Return to Common setting file specification](dos_setting)

[ < Default design and image settings ](dos-s0005-defaultDesign) | **Option Enable** | [Play screen control > ](dos-s0007-viewControl)

## Option Enable

### g_presetObj.settingUse - Option Enable Setting

-> Priority chart settings if specified : [settingUse](dos-h0035-settingUse), [displayUse](dos-h0057-displayUse)

- Set to disable the option by default.
  Specify the option name and disable it with `false`.
  For Display options, specify `(disable setting),(default)` in that order.
  Please refer to the chart settings: [settingUse](dos-h0035-settingUse) and [displayUse](dos-h0057-displayUse) for usage.

```javascript
g_presetObj.settingUse = {
  speed: `true`,
  speedChange: `true`,
  motion: `true`,
  scroll: `true`,
  reverse: `true`,
  shuffle: `true`,
  autoPlay: `true`,
  gauge: `true`,
  excessive: `true`,
  appearance: `true`,
  ringSpeed: `true`,
  ringGuide: `true`,

  stepZone: `true`,
  judgment: `true`,
  lifeGauge: `true,OFF`, // For multiple designations, join them with a comma like this
  score: `true`,
  musicInfo: `false,ON`, // For multiple designations, join them with a comma like this
  filterLine: `true`,
  velocity: `true`,
  color: `true`,
  background: `true`,
  arrowEffect: `true`,
  special: `true`,

  playWindow: `true`,
  stepArea: `true`,
  frzReturn : `true`,
  shaking : `true`,
  effect : `true`,
  camoufrage : `true`,
  camoufrageType : `true`,
  swapping : `true`,
  judgRange : `true`,
  autoRetry : `true`,
};
```

## Changelog

| Version                                                                | Change details                                                                                                                      |
| ---------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| [v54.0.0](./Changelog-latest#v5400-2026-12-08)      | - Added an option to enable or disable in-play speed changes in the "Enable Option" setting (g_presetObj.settingUse).                                                    |
| [v52.2.1](./Changelog-v52#v5221-2026-11-08)      | - Added RingSpeed and RingGuide settings for option activation settings (g_presetObj.settingUse).                                                    |
| [v48.1.0](./Changelog-v48#v4810-2026-05-20)     | - Removed FastSlow and Lyrics setting (fastSlow, lyrics) for option activation settings (g_presetObj.settingUse).                                                    |
| [v46.0.0](./Changelog-v46#v4600-2026-03-12)     | - Added Camoufrage expanded setting (camoufrageType) for option activation settings (g_presetObj.settingUse).                                                    |
| [v45.0.0](./Changelog-v45#v4500-2026-02-26)     | - Added Speed and Velocity setting for option activation settings (g_presetObj.settingUse).                                                    |
| [v39.0.0](./Changelog-v39#v3900-2025-02-01)     | - Added PlayWindow, StepArea, FrzReturn, Shaking, Effect, Camoufrage, Swapping, JudgRange and AutoRetry setting for option activation settings (g_presetObj.settingUse).                                                    |
| [v37.5.0](Changelog-v37#v3750-2024-09-04)                              | - Added reverse setting for option activation settings (g_presetObj.settingUse).                                                    |
| [v32.5.0](Changelog-v32#v3250-2023-06-24)                              | - Added Excessive miss judgment setting for option activation settings (g_presetObj.settingUse).                                    |
| [v26.3.1](Changelog-v26#v2631-2022-02-23)                              | << Variable name change >><br>　- g_presetSettingUse -> g_presetObj.settingUse                                                      |
| [v14.0.2](https://github.com/cwtickle/danoniplus/releases/tag/v14.0.2) | - Default OFF and enable/disable settings are implemented for the Display option of the option enable setting (g_presetSettingUse). |
| [v13.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.4.0) | - Changed option activation setting (g_presetSettingUse) so that the Display option can also be specified.                          |
| [v9.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.0.0)   | - Added Appearance setting for option activation settings (g_presetSettingUse).                                                     |
| [v3.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v3.1.1)   | - Added Gauge setting for option activation settings (g_presetSettingUse).                                                          |
| [v3.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.1.0)   | - Option enable setting (g_presetSettingUse) is implemented.                                                                        |

[ < Default design and image settings ](dos-s0005-defaultDesign) | **Option Enable** | [Play screen control > ](dos-s0007-viewControl)
