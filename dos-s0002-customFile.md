[^ Return to Common Setting File Specifications](dos_setting)

[ < Maker credits and basic settings ](dos-s0001-makerInfo) || Custom file settings | [Gauge settings > ](dos-s0003-initialGauge)

## Custom file settings
### g_presetObj.skinType - Default skin
-> Priority chart header if specified : [skinType](dos-h0054-skinType)
- You can set **one** default skin. If a chart header is specified, it will be overwritten. 
The method of specifying the current directory, etc. is the same as that of the chart header.
```javascript
g_presetObj.skinType = `light`;
```

### g_presetObj.customJs - Default custom JS files
-> Priority chart header if specified : [customjs](dos-h0019-customjs)
- Multiple default custom JS files can be set up, separated by commas. 
If a chart header is specified, it will be overwritten. 
The method of specifying the current directory, etc. is the same as that of the chart header.
```javascript
g_presetObj.customJs = `mainCustom.js,groupCustom.js`;
```

### g_presetObj.customCss - Default custom CSS files
-> Priority chart header if specified : [customcss](dos-h0086-customcss)
- Multiple default custom CSS files can be set up, separated by commas. 
If a chart header is specified, it will be overwritten. 
The method of specifying the current directory, etc. is the same as that of the chart header.
```javascript
g_presetObj.customCss = `danoni_custom.css`;
```

### g_presetObj.syncBackPath - Setting the base folder for image paths used in background and mask motion
-> Priority chart header if specified : [syncBackPath](dos-h0087-syncBackPath)
- The method of specifying the image path to be used for background/mask motion. This is a setting to match the current directory specification, such as *customjs* or *skinType*. Enable with `true`.
```javascript
g_presetObj.syncBackPath = true;
```

## Changelog

|Version|Change details|
|----|----|
|[v26.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v26.3.1)|<< Variable name change >><br>　- g_presetSkinType -> g_presetObj.skinType<br>　- g_presetCustomJs -> g_presetObj.customJs<br>　- g_presetCustomCss -> g_presetObj.customCss|
|[v25.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.4.0)|- Added reference folder setting (g_presetSyncBackPath) for image paths used in background and mask motion|
|[v25.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.3.0)|- Implement default custom Css files setting (g_presetCustomCss)|
|[v19.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v19.3.0)|- Implement default skin/custom Js settings (g_presetSkinType, g_presetCustomJs)|

[ < Maker credits and basic settings ](dos-s0001-makerInfo) || Custom file settings | [Gauge settings > ](dos-s0003-initialGauge)
