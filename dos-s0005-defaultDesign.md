[^ Return to Common Setting File Specifications](dos_setting)

[ < Freeze arrow settings ](dos-s0004-frzArrow) | Default design and image settings | [Option Enable > ](dos-s0006-settingUse)

## Default design and image settings
### g_presetObj.customDesignUse - Default design usage settings
-> Priority chart header if specified : [customTitleUse](dos-h0025-customTitleUse), [customTitleArrowUse](dos-h0026-customTitleArrowUse), [customTitleAnimationUse](dos-h0078-customTitleAnimationUse), [customBackUse](dos-h0027-customBackUse), [customBackMainUse](dos-h0028-customBackMainUse), [customReadyUse](dos-h0029-customReadyUse)
- Specifies whether to use the song title, background arrows, background, etc. displayed in the title. 
Set to `true` to not use them and use your own. The default is `false` for both.
```javascript
g_presetObj.customDesignUse = {
	title: false,           // Music title
	titleArrow: false,      // Title background arrow
	titleAnimation: false,  // Title animation
	back: false,            // Background (except for play screen)
	backMain: false,        // Background (play screen)
	ready: false,           // Play Direction at start
}
```

### g_presetObj.imageSets - Setting the default image set
-> Priority chart header if specified : [imgType](dos-h0082-imgType)
- Use this function if you want to change the basic images such as arrows, freeze arrows, etc. specified by default. 
Create a subfolder in the [img] folder and store a set of images there before use. 
Specify `subfolder name, extension, image rotation (true or false), and step interval at Flat` in this order. 
*Please also see [imgType](dos-h0082-imgType) for details.

```javascript
g_presetObj.imageSets = [`classic,png`, `classic-thin,png`, `note,svg,true,10`];
// First: A set of basic images in the "classic" folder with the "png" extension.
// Second: A set of basic images in the "classic-thin" folder, with the "png" extension
// Third: A set of basic images in the "notes" folder, with the "svg" extension.
```

|No|Example|Description|
|----|----|----|
|1|classic|The subfolder name of the image set to use. Default is `blank` (use images directly under img folder).|
|2|png|Extension of the image set to be used. Default is svg format.|
|3|true|Rotate image or not. Default is true (rotate). This option is present because rotation is not necessary for objects that have no orientation relationship, such as arrows.|
|4|10|Step spacing when Flat. Default is 50 (arrow size). When Scroll is Flat, two bars are provided instead of a step zone, and the spacing between the two bars can be set in px.|

### g_presetObj.overrideExtension - Default image extension setting
-> Priority chart header if specified : None
- Use `svg` images or other extensions (e.g. png images) for default images such as arrows, rice balls, etc. (except for images added by the user).  
- If unspecified, the default is `svg` images. If you are using your own default image and it is not in `svg` format, set the extension in the setting below.
```javascript
g_presetObj.overrideExtension = `svg`;
```

### g_presetObj.customImageList - List of images to be additionally specified
-> Priority chart header if specified : None
- The image set here can be used for the name set in stepRtnX_Y by storing it in the img folder with the specified name (i.e., available as a character).

For instance, if you specify `ball`, you need to prepare the following images.  
- ball.svg, ballShadow.svg, ballStepHit.svg (can be changed to png by setting g_presetOverrideExtension to png)

```javascript
g_presetObj.customImageList = [`ball`, `square`];
```

## Changelog

|Version|Change details|
|----|----|
|[v27.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.4.0)|- Rotation support for the list of images to be added (g_presetCustomImageList).|
|[v26.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v26.3.1)|<< Variable name change >><br>　- g_presetCustomDesignUse -> g_presetObj.customDesignUse<br>　- g_presetImageSets -> g_presetObj.imageSets<br>　- g_presetOverrideExtension -> g_presetObj.overrideExtension<br>　- g_presetCustomImageList -> g_presetObj.customImageList|
|[v23.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.0)|- Added third and fourth items to default image set settings (g_presetImageSets)|
|[v23.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.0.0)|- Change default image set setting name and definition method<br> (g_presetImageSet -> g_presetImageSets)|
|[v22.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v22.5.1)|- Implement the setting of the default image set (g_presetImageSet) and the list of images to be additionally specified (g_presetCustomImageList).|
|[v18.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.5.0)|- Title character animation setting (g_presetCustomDesignUse.titleAnimation) is implemented|
|[v15.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.0)|- Implement default image extension setting (g_presetOverrideExtension)|
|[v3.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.6.0)|- Implemented default design use setting (g_presetCustomDesignUse)|

[ < Freeze arrow settings ](dos-s0004-frzArrow) | Default design and image settings | [Option Enable > ](dos-s0006-settingUse)

