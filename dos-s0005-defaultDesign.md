**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-s0005-defaultDesign)** 
---

[^ Return to Common setting file specification](dos_setting)

[ < Freeze arrow settings ](dos-s0004-frzArrow) | **Default design and image settings** | [Option Enable > ](dos-s0006-settingUse)

## Default design and image settings
### g_presetObj.customDesignUse - Default design usage settings
-> Priority chart settings if specified : [customTitleUse](dos-h0025-customTitleUse), [customTitleArrowUse](dos-h0026-customTitleArrowUse), [customTitleAnimationUse](dos-h0078-customTitleAnimationUse), [customBackUse](dos-h0027-customBackUse), [customBackMainUse](dos-h0028-customBackMainUse), [customReadyUse](dos-h0029-customReadyUse)
- Specifies whether to use the music title, background arrows, background, etc. displayed in the title. 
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
-> Priority chart settings if specified : [imgType](dos-h0082-imgType)
- Use this function if you want to change the basic images such as arrows, freeze arrows, etc. specified by default. 
Create a subdirectory in the [img] directory and store a set of images there before use. 
Specify `subdirectory name, extension, image rotation (true or false), and step interval at Flat` in this order. 
*Please also see [imgType](dos-h0082-imgType) for details.

```javascript
g_presetObj.imageSets = [`classic,png`, `classic-thin,png`, `note,svg,true,10`];
// First: A set of basic images in the "classic" directory with the "png" extension.
// Second: A set of basic images in the "classic-thin" directory, with the "png" extension
// Third: A set of basic images in the "notes" directory, with the "svg" extension.
```

|No|Example|Description|
|----|----|----|
|1|classic|The subdirectory name of the image set to use. Default is `blank` (use images directly under img directory).|
|2|png|Extension of the image set to be used. Default is svg format.|
|3|true|Rotate image or not. Default is true (rotate). This option is present because rotation is not necessary for objects that have no orientation relationship, such as arrows.|
|4|10|Step spacing when Flat. Default is 50 (arrow size). When Scroll is Flat, two bars are provided instead of a step zone, and the spacing between the two bars can be set in px.|

### g_presetObj.overrideExtension - Default image extension setting
-> Priority chart settings if specified : None
- Use `svg` images or other extensions (e.g. png images) for default images such as arrows, Onigiris, etc. (except for images added by the user).  
- If unspecified, the default is `svg` images. If you are using your own default image and it is not in `svg` format, set the extension in the setting below.
```javascript
g_presetObj.overrideExtension = `svg`;
```

### g_presetObj.customImageList - List of images to be additionally specified
-> Priority chart settings if specified : None
- The image set here can be used for the name set in stepRtnX_Y by storing it in the img directory with the specified name (i.e., available as a character).

For instance, if you specify `ball`, you need to prepare the following images.  
- ball.svg, ballShadow.svg, ballStepHit.svg (can be changed to png by setting g_presetOverrideExtension to png)

```javascript
g_presetObj.customImageList = [`ball`, `square`];
```

### g_presetObj.animationFillMode - Default value of "animationFillMode" used for background and mask motion
-> Priority chart settings if specified : None
- Sets the initial value of the setting corresponding to the "animation-fill-mode" css style.
    - none: Return to initial image
    - forwards : Apply "100%(to)" style of the last @keyframes at the end of the animation
    - backwards : Apply the style of the first @keyframes "0%(from)" after the animation is completed

```javascript
g_presetObj.animationFillMode = `forwards`;
```

## Changelog

|Version|Change details|
|----|----|
|[v30.1.1](Changelog-v30#v3011-2023-02-14)|- Added "Animation-Fill-Mode" default settings for background and mask motions.|
|[v27.4.0](Changelog-v27#v2740-2022-04-16)|- Rotation support for the list of images to be added (g_presetCustomImageList).|
|[v26.3.1](Changelog-v26#v2631-2022-02-23)|<< Variable name change >><br>　- g_presetCustomDesignUse -> g_presetObj.customDesignUse<br>　- g_presetImageSets -> g_presetObj.imageSets<br>　- g_presetOverrideExtension -> g_presetObj.overrideExtension<br>　- g_presetCustomImageList -> g_presetObj.customImageList|
|[v23.1.0](Changelog-v23#v2310-2021-09-11)|- Added third and fourth items to default image set settings (g_presetImageSets)|
|[v23.0.0](Changelog-v23#v2300-2021-09-04)|- Change default image set setting name and definition method<br> (g_presetImageSet -> g_presetImageSets)|
|[v22.5.1](Changelog-v22#v2251-2021-06-13)|- Implemented the setting of the default image set (g_presetImageSet) and the list of images to be additionally specified (g_presetCustomImageList).|
|[v18.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.5.0)|- Title character animation setting (g_presetCustomDesignUse.titleAnimation) is implemented|
|[v15.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.0)|- Implemented default image extension setting (g_presetOverrideExtension)|
|[v3.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.6.0)|- Implemented default design use setting (g_presetCustomDesignUse)|

[ < Freeze arrow settings ](dos-s0004-frzArrow) | **Default design and image settings** | [Option Enable > ](dos-s0006-settingUse)

