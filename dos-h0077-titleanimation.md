**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0077-titleanimation)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- titleLineHeight](dos-h0034-titlelineheight) | **titleAnimation** | [titleAnimationClass ->](dos-h0079-titleanimationclass) |

## titleAnimation (titleanimation)
- Title text animation settings

### Usage
```
|titleanimation=upToDown,120,0,linear$spinY,120,0|
```
### Overview
Sets the animation method for the title character. You can set the second line by separating by "$".  
Note that this title text animation is applied to child div elements of `lblmusicTitle`.  
Therefore, if you apply CSS animation directly to `lblmusicTitle`, both settings will be applied. 

|No|Example|Description|
|----|----|----|
|1|upToDown|Animation name|
|2|120|Animation frame counts|
|3|0|Delayed frames to start animation (default: 0 frames)|
|4|linear|Animation method (default: `ease`)|

#### Language-specific settings (Since ver32.7.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|titleAnimation|titleAnimation**En**|titleAnimation**Ja**|
|titleanimation|titleanimation**En**|titleanimation**Ja**|

### Related pages
- [customTitleAnimationUse](dos-h0078-customTitleAnimationUse) [:pencil:](dos-h0078-customTitleAnimationUse/_edit) Title animation setting
- [titlegrd / titleArrowgrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) Gradient settings for title text and background arrows in title screen
- [titleAnimationClass](dos-h0079-titleanimationclass) [:pencil:](dos-h0079-titleanimationclass/_edit) Title animation class setting

### Changelog

|Version|Change details|
|----|----|
|[v32.7.0](Changelog-latest#v3270-2023-07-17)|- Supports for camel notation designation.<br>- Support for language-specific settings.|
|[v18.9.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.9.0)|- Add a fourth element (animation method)|
|[v18.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.5.0)|- Initial implementation|

| [<- titleLineHeight](dos-h0034-titlelineheight) | **titleAnimation** | [titleAnimationClass ->](dos-h0079-titleanimationclass) |
