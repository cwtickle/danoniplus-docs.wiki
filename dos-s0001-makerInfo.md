[^ Return to Common Setting File Specifications](dos_setting)

[ < Custom key definition ](dos-s0010-customKeys) || Maker credits and basic settings | [Custom file settings > ](dos-s0002-customFile)

## Maker credits and basic settings
### g_presetObj.tuning - Charts maker
-> Priority chart header if specified : [tuning](dos-h0017-tuning)
- Sets the value to be specified for the default creator name. 
If set together with the chart creator URI below, you can omit the score header: [tuning](dos-h0017-tuning).
```javascript
g_presetObj.tuning = `name`;

g_presetObj.tuningEn = `name`; // 言語が英語のときに表示
g_presetObj.tuningJa = `名前`; // 言語が日本語のときに表示
```

### g_presetObj.tuningUrl - Charts maker's URI
-> Priority chart header if specified : [tuning](dos-h0017-tuning)
- Set the default creator name URI. 
```javascript
g_presetObj.tuningUrl = `https://www.google.co.jp/`;
```

### g_presetObj.autoSpread - Automatic width expansion setting
-> Priority chart header if specified : [autoSpread](dos-h0089-autoSpread)
- Sets whether or not the width is adjusted to take into account the minimum width by key.  
Default is `true` (enabled). 
```javascript
g_presetObj.autoSpread = false;
```

### g_presetObj.autoMinWidth - Minimum width setting
-> Priority chart header if specified : [windowWidth](dos-h0090-windowWidth)
- Sets the minimum width common to all works. The default value is `500px`. 
This setting does not work when the automatic width extension setting is disabled.
```javascript
g_presetObj.autoMinWidth = 600;
```

### g_presetObj.windowAlign - Window position
-> Priority chart header if specified : [windowAlign](dos-h0091-windowAlign)
- Select the window position of the work section from `left`, `center`, or `right`. 
The default is `center`.
```javascript
g_presetObj.windowAlign = `left`;
```

## Changelog

|Version|Change details|
|----|----|
|[v29.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.2.0)|- Added language-specific settings for chart maker name (g_presetObj.tuning)|
|[v27.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.1.0)|- Added automatic width expansion setting (g_presetObj.autoSpread), minimum width setting (g_presetObj.autoMinWidth), window position (g_presetObj.windowAlign)|
|[v26.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v26.3.1)|<< Variable name change >><br>    - g_presetTuning -> g_presetObj.tuning<br>   - g_presetTuningUrl -> g_presetObj.tuningUrl|
|[v3.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.0.0)|- Initial Implementation|

[ < Custom key definition ](dos-s0010-customKeys) || Maker credits and basic settings | [Custom file settings > ](dos-s0002-customFile)
