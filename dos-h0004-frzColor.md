**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0004-frzColor)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Arrow and freeze arrow color settings](dos_header#arrow-and-freeze-arrow-color-settings)

| [<- setColor](dos-h0003-setColor) | **frzColor** | [setShadowColor ->](dos-h0041-setShadowColor) |

## frzColor
- Initial color settings for freeze-arrows for each color group

### Usage
```
|frzColor=#00ffff,#6600ff,#ffff66,#ffff66$#ff00ff,#ff6600,#ffff66,#ffff66| // Common
|frzColor=#00ffff:#00ff00,#6600ff:#9900ff,#ffff66:#ffff99,#ffff66$#ff00ff,#ff6600,#ffff66,#ffff66|
|frzColor1=#00ffff,#6666ff,#ffffcc,#ffffcc$#ff00ff,#ff6600,#ffff66,#ffff66| // 1st chart
|frzColor2=#00ffff,#6666ff,#ffffcc,#ffffcc$#ff00ff,#ff6600,#ffff66,#ffff66| // 2nd chart

|frzColor3=frzColor2|  // The third chart is a copy of the data of the second chart
```

### Overview
Specifies the freeze-arrow color. The specification is in the form of "#ffffffff" or "0xffffffff".
One set of four (separated by commas) represents "arrow (normal)", "bar (normal)", "arrow (hit)", and "bar (hit)" of the freeze arrow. 
In addition, you can change the freeze-arrow color for each arrow lane corresponding to "setColor" by listing four "$" followed by each "$".  
(Since ver 27.5.0, a newline can be used as a delimiter instead of "$".)  

Also, [gradation by colon (:) delimiter](dos-c0001-gradation) is supported since ver12.

### Additional information 1: Color completion when omitted
When [defaultFrzColorUse](dos-h0063-defaultFrzColorUse) is set to `false`, color completion is performed as follows.  
The default is as before, completion from the default freeze-arrow set.  

- If not specified: 
Assigns the color specified in `setColor` to "arrow (normal)", "bar (normal)", "arrow (hit)", and "bar (hit)".
- If a portion is omitted: 
If the first part is omitted, `setColor`, if the following (hit part) is omitted, the previous two are completed.
```
|setColor=#9999ff|
|frzColor=,,#ffff33,#ffff99| -> #9999ff,#9999ff,#ffff33,#ffff99
|frzColor=#66ffff,#8888ff|   -> #66ffff,#8888ff,#66ffff,#8888ff
```
### Additional information 2: Individual settings for the second and later charts
- You can set individual settings for the second and later charts.  
Specify as follows: "frzColor2", "frzColor3", ... The usage is like "frzColor2", "frzColor3", .... The usage is the same as "frzColor". 
If not specified, the value of "frzColor" is used as before.

### Related pages
- [colorCdPaddingUse](dos-h0047-colorCdPaddingUse) [:pencil:](dos-h0047-colorCdPaddingUse/_edit) Zero padding for initial arrow color and freeze-arrow color
- [**setColor**](dos-h0003-setColor) [:pencil:](dos-h0003-setColor/_edit) Initial color setting of arrows (frames) for each color group
- [setShadowColor](dos-h0041-setShadowColor) [:pencil:](dos-h0041-setShadowColor/_edit) Fill settings and color settings for the inside of the arrow
- [frzShadowColor](dos-h0062-frzShadowColor) [:pencil:](dos-h0062-frzShadowColor/_edit) Fill and color settings for the inside of the freeze-arrow
- [defaultColorgrd](dos-h0061-defaultColorgrd) [:pencil:](dos-h0061-defaultColorgrd/_edit) Automatic gradient setting
- [defaultFrzColorUse](dos-h0063-defaultFrzColorUse) [:pencil:](dos-h0063-defaultFrzColorUse/_edit) Whether to use the default set when the initial color of the freeze arrow is unspecified
- [titlegrd / titleArrowgrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) Gradient settings for title text and background arrows in title screen
- [Color change (ncolor_data)](dos-e0002-ncolorData) [:pencil:](dos-e0002-ncolorData/_edit) 
- [Gradation specification](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### Changelog

|Version|Change details|
|----|----|
|[v42.4.0](./Changelog-latest#v4240-2025-08-21)|- Changed so that setColor1 can be used as an individual setting for the first page.|
|[v36.3.0](./Changelog-v36#v3630-2024-05-08)|- Extended to specify up to 10 sets.|
|[v31.2.0](Changelog-v31#v3120-2023-04-01)|- Added a function to refer to data of other chart by specifying `frzColor` name of other chart.|
|[v27.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.0)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v21.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.1.0)|- Supports individual settings for the second and subsequent charts (when splitting chart files and variable chart numbering)|
|[v21.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.0.0)|- Supports individual settings for the second and subsequent charts|
|[v13.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.0.0)|- Added color completion specification from "setColor" when omitted.|
|[v12.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.0.0)|- Supports gradient descriptions|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- setColor](dos-h0003-setColor) | **frzColor** | [setShadowColor ->](dos-h0041-setShadowColor) |
