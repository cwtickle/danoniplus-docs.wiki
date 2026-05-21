**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AboutSkin)** 

| [< Common setting file specification](./dos_setting) | **CSS skin specification** | [Base directory specification >](./AboutBaseDirectory) |

# CSS skin specification  
- The following is a list of items that can be set in "danoni_skin_XXX.css" (where XXX is the skin name) in the "skin" folder.
- The configured skins will be stored in [Common setting file specification](./dos_setting) and the chart settings: [skinType](./dos-h0054-skinType).

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b2e01d41-9bca-4766-a7b4-f8bb078318ce" width="50%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/78b896f9-2108-4652-8dd9-e3c3d7b74391" width="50%">

## List of Configurable Items
- Starting from ver33, it can be changed by specifying the custom property name directly.
In addition to specifying the property name in the skin css file, it is also possible to change it directly by specifying the custom property name in the chart settings.
- If the setting attribute is "background" or "border-image", gradient or image files can be used for color specification.
Gradient notation cannot be used for custom property names ending in "-x".

### Background and title screen
```
|--background=45deg:#333399:#000000:#993333|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/27e41b6c-9df8-40dc-a0de-51d7ec513469" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--back-border-x|#canvas-frame|border-color|Default is `#666666`|
|--background|#divBack|background||
|--back-chartDetail|#scoreDetail|background|Chart detail child screen<br>Default is `--background`|
|--back-difListL|#difCover|background|Chart selector screen (left side)<br>Default is `--background`|
|--back-difListR|#difList|background|Chart selector screen (right side)<br>Default is `--back-difListL`|
|--title-base|.title_base|color||
|--title-dancing|.settings_Title::first-letter|**background**|Before v32, color|
|--title-onigiri|.settings_Title2::first-letter|**background**|Before v32, color|
|--title-star|.settings_TitleStar::first-letter|**background**|Before v32, color|
|--title-display|.settings_Display::first-letter|**background**|Before v32, color|
|--title-siz-x|.settings_Title::first-letter<br>.settings_Title2::first-letter<br>.settings_TitleStar::first-letter<br>.settings_Display::first-letter|font-size||

### Settings
```
|--settings-lifeVal-x=#ff6666|
|--settings-fadeinBar-x=#9999ff|
|--settings-bc-gaugeTable=#ffff99:#ff9999|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/64cd7cfc-e7f3-42bf-9468-0abb4f801106" width="70%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--settings-difficulty-x|.settings_Difficulty::first-letter|color||
|--settings-speed-x|.settings_Speed::first-letter|color||
|--settings-motion-x|.settings_Motion::first-letter|color||
|--settings-scroll-x|.settings_Reverse::first-letter<br>.settings_Scroll::first-letter|color||
|--settings-shuffle-x|.settings_Shuffle::first-letter|color||
|--settings-autoPlay-x|.settings_AutoPlay::first-letter|color||
|--settings-gauge-x|.settings_Gauge::first-letter|color||
|--settings-adjustment-x|.settings_Adjustment::first-letter|color||
|--settings-fadein-x|.settings_Fadein::first-letter|color||
|--settings-volume-x|.settings_Volume::first-letter|color||
|--settings-appearance-x|.settings_Appearance::first-letter|color||
|--settings-opacity-x|.settings_Opacity::first-letter|color||
|--settings-hitPosition-x|.settings_HitPosition::first-letter|color||
|--settings-playWindow-x|.settings_PlayWindow::first-letter|color||
|--settings-stepArea-x|.settings_StepArea::first-letter|color||
|--settings-frzReturn-x|.settings_FrzReturn::first-letter|color||
|--settings-shaking-x|.settings_Shaking::first-letter|color||
|--settings-effect-x|.settings_Effect::first-letter|color||
|--settings-camoufrage-x|.settings_Camoufrage::first-letter|color||
|--settings-swapping-x|.settings_Swapping::first-letter|color||
|--settings-judgRange-x|.settings_JudgRange::first-letter|color||
|--settings-autoRetry-x|.settings_AutoRetry::first-letter|color||
|--settings-difSelector|.settings_DifSelector|background|(Not available)|
|--settings-disabled-x|.settings_Disabled|color||
|--settings-fadeinBar-x|.settings_FadeinBar|color|Fade-in setting character|
|--settings-lifeVal-x|.settings_lifeVal|color|Variable display portion of gauge details|
|--settings-bc-gaugeTable|.settings_gaugeDivCover|border-image|Border color of gauge details (gradation possible)|
|--settings-slice-gaugeTable|.settings_gaugeDivCover|border-image|Border usage range for gauge details (border-image-slice)|
|--settings-border-gaugeTable-x|.settings_gaugeDivCover|border-image|Setting of gauge details other than frame color and border-image-slice|
|--settings-maxArrowCnts-x|.settings_maxArrowCnts|color|Color of the maximum number of arrows by lane in the chart details screen (DifLevel)<br>(If not specified, colors of `--common-uwan` are applied.)|
|--settings-minArrowCnts-x|.settings_minArrowCnts|color|Color of the minimum number of arrows by lane in the chart details screen (DifLevel)<br>(If not specified, colors of `--common-ii` are applied.)|
|--settings-assist-x|.common_assist|color|Color of the assist type of the Autoplay in the chart details screen (HighScore)<br>(If not specified, colors of `--common-kita` are applied.)|
|--settings-another-x|.common_another|color|Color of the another key type mode in the chart details screen (HighScore)<br>(If not specified, colors of `--common-ii` are applied.)|

### KeyConfig
```
|--keyconfig-defaultkey-x=#ff99cc|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/8edc546a-3fc2-42c7-8e33-689e0a0e1297" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--keyconfig-warning-x|.keyconfig_warning|color||
|--keyconfig-imgType-x|.keyconfig_ConfigType::first-letter|color||
|--keyconfig-colorType-x|.keyconfig_ColorType::first-letter|color||
|--keyconfig-changekey-x|.keyconfig_Changekey|color||
|--keyconfig-defaultkey-x|.keyconfig_Defaultkey|color||
|--keyconfig-colorGr-x|.keyconfig_ColorGr::first-letter|color|If not specified, colors of `--keyconfig-colorType-x` are applied.|
|--keyconfig-shuffleGr-x|.keyconfig_ShuffleGr::first-letter|color|If not specified, colors of `--settings-shuffle-x` are applied.|
|--keyconfig-stepRtnGr-x|.keyconfig_StepRtnGr::first-letter|color|If not specified, colors of `--settings-adjustment-x` are applied.|

### Stepzone
```
|--main-stepKeyDown=#ff9999:#ffff99:#99ffff|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/0549c266-e0e5-4832-a4b0-a36e4fe88bcf" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--main-stepKeyDown|.main_stepKeyDown|background||
|--main-stepDefault|.main_stepDefault|background||
|--main-stepDummy|.main_stepDummy|background||
|--main-stepIi|.main_stepIi|background|At `:D Perfect!!`|
|--main-stepShakin|.main_stepShakin|background|At `:) Great!`|
|--main-stepMatari|.main_stepMatari|background|At `:\| Good`|
|--main-stepShobon|.main_stepShobon|background|At `:( Bad`|
|--main-stepExcessive|.main_stepExcessive|background||
|--main-objStepShadow|.main_objStepShadow|background||
|--main-objFrzShadow|.main_objShadow|background||
|--main-frzHitTop|.main_frzHitTop|background||

### Life gauge
```
|--life-failed=#333333:#ff9999|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/aff58f0b-cfb5-4991-9a0c-3008e3dbcb4b" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--life-max|.life_Max|background||
|--life-cleared|.life_Cleared|background||
|--life-failed|.life_Failed|background||
|--life-background|.life_Background|background||
|--life-bg-border|.life_BorderColor|background||
|--life-color-border-x|.life_BorderColor|color||

### Gauge for FrzReturn settings

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/c1a4d3d1-2b6d-49d6-89e9-88bfe4398b25" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/03f8b246-b793-49a2-8a48-ff3bc4842453" />

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--life-frz-normal|.life_frzNormal|background|If not specified, colors of `--main-stepShobon` are applied.|
|--life-frz-active|.life_frzActive|background|If not specified, colors of `--main-stepMatari` are applied.|

### Judgment and Result
```
|--common-ii=pink|
|--result-bc-playwindow=#666666:#ffff99:#6666ff|
|--result-failed=180deg:#ff9999:#666666|
```

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/bb9bb4b3-62ba-4c53-bac9-074428a19d62" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--result-lbl-x|.result_lbl|color||
|--result-style-x|.result_style|color||
|--common-ii|.common_ii|**color**|Judgment display on result screen<br>At `:D Perfect!!`|
|--common-shakin|.common_shakin|**color**|At `:) Great!`|
|--common-matari|.common_matari|**color**|At `:\| Good`|
|--common-shobon|.common_shobon|**color**|At `:( Bad`|
|--common-uwan|.common_uwan|**color**|At `:_( Miss...`|
|--common-kita|.common_kita|**color**|At `:) O.K.`|
|--common-iknai|.common_iknai|**color**|At `:( N.G.`|
|--common-combo|.common_combo|**color**||
|--common-score-x|.common_score|color||
|--common-comboJ|.common_comboJ|color|Default is `--common-kita`|
|--common-comboFJ|.common_comboFJ|color|Default is `--common-ii`|
|--common-diffFast|.common_diffFast|color|Default is `--common-matari`|
|--common-diffSlow|.common_diffSlow|color|Default is `--common-shobon`|
|--common-estAdj|.common_estAdj|color|Default is `--common-shakin`|
|--common-excessive|.common_excessive|color|Default is `--common-kita`|
|--result-bc-playwindow|.result_PlayDataWindow|border-image|Color of play setting display frame on results screen (gradient possible)|
|--result-slice-playwindow-x|.result_PlayDataWindow|border-image|Range of use of the play setting display frame on the results screen (border-image-slice)|
|--result-border-playwindow-x|.result_PlayDataWindow|border-image|Play settings display frame color on the results screen, settings other than border-image-slice|
|--result-score-x|.result_score|color||
|--result-scoreHiBracket-x|.result_scoreHiBlanket|color|High score difference (brackets)|
|--result-scoreHi-x|.result_scoreHi|color|High score difference|
|--result-scoreHiPlus-x|.result_scoreHiPlus|color|High score difference (at update)|
|--result-allPerfect|.result_AllPerfect|**background**|Before v32, color|
|--result-perfect|.result_Perfect|**background**|Before v32, color|
|--result-fullCombo|.result_FullCombo|**background**|Before v32, color|
|--result-cleared|.result_Cleared|**background**|Before v32, color|
|--result-failed|.result_Failed|**background**|Before v32, color|
|--result-siz-window-x|.result_Window::first-letter|color||

### Button (for Click Here)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b978ca97-d37a-457f-b106-b78a32a1f57f" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-start-x|.button_Start|color||
|--button-bg-start|.button_Start|background||
|--button-colorHover-start-x|.button_Start:hover|color|for hover|
|--button-bgHover-start|.button_Start:hover|background|for hover|

### Button (for common)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/3f9c99e5-4c71-4a07-b63e-ba4e9e94fef6" width="70%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-default-x|.button_Default|color||
|--button-bg-default|.button_Default|background||
|--button-colorHover-default-x|.button_Default:hover|color|for hover|
|--button-bgHover-default|.button_Default:hover|background|for hover|

### Button (for common, but default background is transparent)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/25b0f2a9-4e9a-4212-8c37-5b317ad56500" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-bg-defaultNo|.button_Default_NoColor|background||
|--button-bgHover-defaultNo|.button_Default_NoColor:hover|background|for hover|

### Button (for settings cursor)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/f1e9d206-305e-4351-85ae-3760e8cd850a" width="20%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-mini-x|.button_Mini|color||
|--button-bg-mini|.button_Mini|background||
|--button-colorHover-mini-x|.button_Mini:hover|color|for hover|
|--button-bgHover-mini|.button_Mini:hover|background|for hover|

### Button (for back button)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/fdfb58c2-eb14-41ac-8b61-c88df3ab0012" width="20%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/be71f51e-1364-4dd7-b16f-64a3a19647aa" width="20%">


|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-back-x|.button_Back|color||
|--button-bg-back|.button_Back|background||
|--button-colorHover-back-x|.button_Back:hover|color|for hover|
|--button-bgHover-back|.button_Back:hover|background|for hover|

### Button (for settings button)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/eb98bdc7-dafd-4d3b-9146-5d5d9bc86e8f" width="20%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/1b482268-c2ae-42e0-bc8b-af583e350a2e" width="20%">


|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-setting-x|.button_Setting|color||
|--button-bg-setting|.button_Setting|background||
|--button-colorHover-setting-x|.button_Setting:hover|color|for hover|
|--button-bgHover-setting|.button_Setting:hover|background|for hover|

### Button (for next button)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/05d2a9b3-db31-40eb-9a53-a1394743f5db" width="20%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/f0cc2530-d88a-4811-b775-3ab459213d3c" width="20%">


|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-next-x|.button_Next|color||
|--button-bg-next|.button_Next|background||
|--button-colorHover-next-x|.button_Next:hover|color|for hover|
|--button-bgHover-next|.button_Next:hover|background|for hover|

### Button (for reset button)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/b6ac51bc-69b8-4ebe-82ab-81b20a3864a7" width="20%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/bfeca1bf-f0a4-4141-94d5-9daadb0767dd" width="20%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-reset-x|.button_Reset|color||
|--button-bg-reset|.button_Reset|background||
|--button-colorHover-reset-x|.button_Reset:hover|color|for hover|
|--button-bgHover-reset|.button_Reset:hover|background|for hover|

### Button (SNS link button)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/540586b7-c918-4f9e-b9e8-883a16280295" width="20%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/0959b929-223c-46ca-bc5a-ca71b1279583" width="20%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-sns-x|.button_Tweet|color||
|--button-bg-sns|.button_Tweet|background||
|--button-colorHover-sns-x|.button_Tweet:hover|color|for hover|
|--button-bgHover-sns|.button_Tweet:hover|background|for hover|
|--button-bgHover-discord|.button_Discord:hover|background|for hover (Discord link only)|

### Button (for ON/OFF switch button)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/6f6b6135-b863-4ba4-89bd-3024bdcae8fa" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-off-x|.button_OFF|color||
|--button-border-off-x|.button_OFF|border-color||
|--button-color-on-x|.button_ON|color||
|--button-border-on-x|.button_ON|border-color||

### Button (for ON/OFF switch button, reverse or excessive settings)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/f33e966d-8efc-48a4-8464-bf807482b929" width="20%">
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/ec7f31dd-8b8e-43ec-a451-191b35fedcab" width="20%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-offRev-x|.button_RevOFF|color||
|--button-border-offRev-x|.button_RevOFF|border-color||
|--button-color-onRev-x|.button_RevON|color||
|--button-border-onRev-x|.button_RevON|border-color||

### Button (for ON/OFF switch button, disabled button)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/c56ce773-c9e6-4cca-86f6-d6e53b05a20b" width="50%">

|Custom property name|CSS style application destination|Setting attribute|Remarks|
|----|----|----|----|
|--button-color-offDisabled-x|.button_DisabledOFF|color||
|--button-border-offDisabled-x|.button_DisabledOFF|border-color||
|--button-color-onDisabled-x|.button_DisabledON|color||
|--button-border-onDisabled-x|.button_DisabledON|border-color||

## Related pages 
- [CSS skin change (style_data)](./dos-e0008-styleData)
- [Gradation specification](./dos-c0001-gradation)
- [Using CSS custom properties (variables) [MDN]🔗](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
- [border-image [MDN]🔗](https://developer.mozilla.org/en-US/docs/Web/CSS/border-image)

## Changelog

|Version|Change details|
|----|----|
|[v48.0.0](./Changelog-latest#v4800-2026-05-17)|- Added colors for the FrzReturn gauge and the chart details sub-screen (High Score).|
|[v39.0.0](./Changelog-v39#v3900-2025-02-01)|- Added first character color for PlayWindow, StepArea, FrzReturn, Shaking, Effect, Camoufrage, Swapping, JudgeRange, AutoRetry settings|
|[v36.4.1](./Changelog-v36#v3641-2024-05-18)|- Added color (`--button-bgHover-discord`) when hovering Discord links.|
|[v36.4.0](./Changelog-v36#v3640-2024-05-12)|- Added keyconfig ColorGr./ShuffleGr./StepRtnGr. colors. (`--keyconfig-colorGr-x`, `--keyconfig-shuffleGr-x`, `--keyconfig-stepRtnGr-x`)|
|[v34.5.1](./Changelog-v34#v3451-2023-11-05)|- Added colors (`--settings-maxArrowCnts-x`, `--settings-minArrowCnts-x`) for maximum and minimum number of arrows by lane in chart detail screen (DifLevel).|
|[v33.2.0](./Changelog-v33#v3320-2023-08-20)|- Added overall screen border setting (`--back-border-x`).|
|[v33.1.1](./Changelog-v33#v3311-2023-08-04)|- The gradient designation has been dropped in the notation of the judgment system.|
|[v33.0.0](./Changelog-v33#v3300-2023-07-29)|- Implemented custom property name settings|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|- Initial implementation|

| [< Common setting file specification](./dos_setting) | **CSS skin specification** | [Base directory specification >](./AboutBaseDirectory) |
