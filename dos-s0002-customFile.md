**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-s0002-customFile)** 
---

[^ Return to Common setting file specification](dos_setting)

[ < Maker credits and basic settings ](dos-s0001-makerInfo) | **Custom file settings** | [Gauge settings > ](dos-s0003-initialGauge)

## Custom file settings
### g_presetObj.skinType - Default skin
-> Priority chart settings if specified : [skinType](dos-h0054-skinType)
- You can set **one** default skin. If a chart settings is specified, it will be overwritten. 
The method of specifying the current directory, etc. is the same as that of the chart settings.
```javascript
g_presetObj.skinType = `light`;
```

### g_presetObj.bgCanvasUse - Setting whether to use Canvas data as background for default skin
-> Priority chart settings if specified : [bgCanvasUse](dos-h0094-bgCanvasUse)
- Sets whether or not to use the Canvas data as background when there is a Canvas tag for the main div (canvas-frame) of *DanOni* in the default skin. See the page of the same name in the chart settings for details.
```javascript
g_presetObj.bgCanvasUse = false;
```

### g_presetObj.customJs - Default custom JS files
-> Priority chart settings if specified : [customJs](dos-h0019-customjs)
- Multiple default custom JS files can be set up, separated by commas. 
If a chart settings is specified, it will be overwritten. 
The method of specifying the current directory, etc. is the same as that of the chart settings.
```javascript
g_presetObj.customJs = `mainCustom.js,groupCustom.js`;
```

### g_presetObj.customCss - Default custom CSS files
-> Priority chart settings if specified : [customCss](dos-h0086-customcss)
- Multiple default custom CSS files can be set up, separated by commas. 
If a chart settings is specified, it will be overwritten. 
The method of specifying the current directory, etc. is the same as that of the chart settings.
```javascript
g_presetObj.customCss = `danoni_custom.css`;
```

### g_presetObj.syncBackPath - Setting the base directory for image paths used in background and mask motion
-> Priority chart settings if specified : [syncBackPath](dos-h0087-syncBackPath)
- The method of specifying the image path to be used for background/mask motion. This is a setting to match the current directory specification, such as *customjs* or *skinType*. Enable with `true`.
```javascript
g_presetObj.syncBackPath = true;
```

## Changelog

|Version|Change details|
|----|----|
|[v33.3.0](Changelog-latest#v3330-2023-08-22)|- Added Canvas enable setting (g_presetObj.bgCanvasUse) for default skin|
|[v26.3.1](Changelog-v26#v2631-2022-02-23)|<< Variable name change >><br>　- g_presetSkinType -> g_presetObj.skinType<br>　- g_presetCustomJs -> g_presetObj.customJs<br>　- g_presetCustomCss -> g_presetObj.customCss|
|[v25.4.0](Changelog-v25#v2540-2022-01-22)|- Added reference directory setting (g_presetSyncBackPath) for image paths used in background and mask motion|
|[v25.3.0](Changelog-v25#v2530-2022-01-16)|- Implemented default custom Css files setting (g_presetCustomCss)|
|[v19.3.0](Changelog-v19#v1930-2021-01-30)|- Implemented default skin/custom Js settings (g_presetSkinType, g_presetCustomJs)|

[ < Maker credits and basic settings ](dos-s0001-makerInfo) | **Custom file settings** | [Gauge settings > ](dos-s0003-initialGauge)
