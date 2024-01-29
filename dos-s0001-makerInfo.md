**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-s0001-makerInfo)**

[^ Return to Common setting file specification](dos_setting)

[ < Definition of custom key types ](dos-s0010-customKeys) || **Maker credits and basic settings** | [Custom file settings > ](dos-s0002-customFile)

## Maker credits and basic settings
### g_presetObj.tuning - Charts maker
-> Priority chart settings if specified : [tuning](dos-h0017-tuning)
- Sets the value to be specified for the default creator name. 
If set together with the chart creator URI below, you can omit the chart settings: [tuning](dos-h0017-tuning).
```javascript
g_presetObj.tuning = `name`;

g_presetObj.tuningEn = `name`; // 言語が英語のときに表示
g_presetObj.tuningJa = `名前`; // 言語が日本語のときに表示
```

### g_presetObj.tuningUrl - Charts maker's URI
-> Priority chart settings if specified : [tuning](dos-h0017-tuning)
- Set the default creator name URI. 
```javascript
g_presetObj.tuningUrl = `https://www.google.co.jp/`;
```

### g_presetObj.autoSpread - Automatic width expansion setting
-> Priority chart settings if specified : [autoSpread](dos-h0089-autoSpread)
- Sets whether or not the width is adjusted to take into account the minimum width by key.  
Default is `true` (enabled). 
```javascript
g_presetObj.autoSpread = false;
```

### g_presetObj.autoMinWidth - Minimum width setting
-> Priority chart settings if specified : [windowWidth](dos-h0090-windowWidth)
- Sets the minimum width common to all works. The default value is `500px`. 
This setting does not work when the automatic width extension setting is disabled.
```javascript
g_presetObj.autoMinWidth = 600;
```

### g_presetObj.autoMinHeight - Minimum height setting
-> Priority chart settings if specified : [windowHeight](dos-h0097-windowHeight)
- Sets the minimum height common to all works. The default value is `500px`. 
```javascript
g_presetObj.autoMinHeight = 500;
```

### g_presetObj.heightVariable - Variable screen window height setting
-> Priority chart settings if specified : [heightVariable](dos-h0100-heightVariable)
- Sets whether the height of the screen window for this work can be controlled with the parameter `h`. The default is `false` (no control).   
The control range of parameter `h` is from 400px to 1000px.
If less than 500px is specified, the height will be 500px and the size of the play screen will be reduced to the specified value.
```javascript
g_presetObj.heightVariable = true;
```

### g_presetObj.windowAlign - Window position
-> Priority chart settings if specified : [windowAlign](dos-h0091-windowAlign)
- Select the window position of the work section from `left`, `center`, or `right`. 
The default is `center`.
```javascript
g_presetObj.windowAlign = `left`;
```

## Changelog

|Version|Change details|
|----|----|
|[v35.0.0](Changelog-latest#v3500-2024-01-29)|- Added variable screen window height setting (g_presetObj.heightVariable)|
|[v33.7.0](Changelog-v33#v3370-2023-09-08)|- Added minimum height setting (g_presetObj.autoMinHeight)|
|[v29.2.0](Changelog-v29#v2920-2022-11-09)|- Added language-specific settings for chart maker name (g_presetObj.tuning)|
|[v27.1.0](Changelog-v27#v2710-2022-03-25)|- Added automatic width expansion setting (g_presetObj.autoSpread), minimum width setting (g_presetObj.autoMinWidth), window position (g_presetObj.windowAlign)|
|[v26.3.1](Changelog-v26#v2631-2022-02-23)|<< Variable name change >><br>    - g_presetTuning -> g_presetObj.tuning<br>   - g_presetTuningUrl -> g_presetObj.tuningUrl|
|[v3.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.0.0)|- Initial Implementation|

[ < Definition of custom key types ](dos-s0010-customKeys) || **Maker credits and basic settings** | [Custom file settings > ](dos-s0002-customFile)
