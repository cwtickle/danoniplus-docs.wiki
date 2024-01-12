**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0079-titleanimationclass)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- titleAnimation](dos-h0077-titleanimation) | **titleAnimationClass** | [titleArrowName ->](dos-h0099-titleArrowName) |

## titleAnimationClass (titleanimationclass)
- Title character animation class setting

### Usage
```
|titleAnimationClass=title|
```

### Overview
Specify the class to be specified for title character animation, etc. 
Since the entity is only designated by the class attribute, use a space to separate multiple designations. 
You can specify the class name of the second line separated by "$". If you specify only the first one, the class specified in the first one is also applied to the second line.

#### Language-specific settings (Since ver32.7.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|titleAnimationClass|titleAnimationClass**En**|titleAnimationClass**Ja**|
|titleanimationclass|titleanimationclass**En**|titleanimationclass**Ja**|

### Related pages
- [customTitleAnimationUse](dos-h0078-customTitleAnimationUse) [:pencil:](dos-h0078-customTitleAnimationUse/_edit) Title animation setting
- [titleAnimation](dos-h0077-titleanimation) [:pencil:](dos-h0077-titleanimation/_edit) Title animation setting

### Changelog

|Version|Change details|
|----|----|
|[v32.7.0](Changelog-v32#v3270-2023-07-17)|- Supports for camel notation designation.<br>- Support for language-specific settings.|
|[v18.9.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.9.0)|- Initial implementation|

| [<- titleAnimation](dos-h0077-titleanimation) | **titleAnimationClass** | [titleArrowName ->](dos-h0099-titleArrowName) |
