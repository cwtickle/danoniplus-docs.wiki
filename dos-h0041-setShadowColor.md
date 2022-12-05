**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0041-setShadowColor)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Arrow and freeze arrow color settings](dos_header#arrow-and-freeze-arrow-color-settings)

| [<- frzColor](dos-h0004-frzColor) | **setShadowColor** | [frzShadowColor ->](dos-h0062-frzShadowColor) |

## setShadowColor
- Fill settings and color settings for the inside of the arrow

### Usage
```
|setShadowColor=#000000|
|setShadowColor=Default|
|setShadowColor=#ffcccc:#ffffff@radial-gradient,#ff9999:#ffff99@conic-gradient,#ffffff,#ffff99,#ff9966|
```

### Overview
Sets whether the inside of the arrow is to be filled or not. 
To specify, specify the color code or set `Default`. 
Default (unspecified) does not fill the inside of the arrow.

If `Default` is specified, it can be the same color as the base arrow color. 
(Transparency is automatically adjusted at 0.5)

The gradient description method is supported as well as "setColor". 
It supports individual setting for the second and later levels, as well as "setColor".

### Related pages
- [**setColor**](dos-h0003-setColor) [:pencil:](dos-h0003-setColor/_edit) Initial color setting of arrows (frames) for each color group
- [**frzColor**](dos-h0004-frzColor) [:pencil:](dos-h0004-frzColor/_edit) Initial color settings for freeze-arrows for each color group
- [frzShadowColor](dos-h0062-frzShadowColor) [:pencil:](dos-h0062-frzShadowColor/_edit) Fill and color settings for the inside of the freeze-arrow
- [Gradation specification](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### Changelog

|Version|Change details|
|----|----|
|[v21.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.1.0)|- Supports individual settings for the second and subsequent charts (when splitting chart files and variable chart numbering)|
|[v21.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.0.0)|- Supports individual settings for the second and subsequent charts|
|[v13.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.0.0)|- Supports gradient descriptions|
|[v5.12.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.12.0)|- Initial implementation|

| [<- frzColor](dos-h0004-frzColor) | **setShadowColor** | [frzShadowColor ->](dos-h0062-frzShadowColor) |
