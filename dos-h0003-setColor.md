**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0003-setColor)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Arrow and freeze arrow color settings](dos_header#arrow-and-freeze-arrow-color-settings)

| [<- colorCdPaddingUse](dos-h0047-colorCdPaddingUse) || **setColor** | [frzColor ->](dos-h0004-frzColor) |

## setColor
- Initial color setting of arrows (frames) for each color group

### Usage
```
|setColor=#9999ff,#ccffff,#ffffff,#ffff99,#ff9966| // Common
|setColor=#ffcccc:#ffffff@radial-gradient,#ff9999:#ffff99@conic-gradient,#ffffff,#ffff99,#ff9966|
|setColor1=#ff9999,#ccffff,#ffffff,#ffff99,#ff9966| // 1st chart
|setColor2=#ff9999,#ccffff,#ffffff,#ffff99,#ff9966| // 2nd chart
|setColor3=#ff9999,#ccffff,#ffffff,#ffff99,#ff9966| // 3rd chart

|setColor4=setColor2|  // The fourth chart is a copy of the data of the second chart
```

### Overview
Specifies the arrow color. The specification is in the form of "#ffffffff" or "0xffffffff". 
If you specify 5 colors separated by commas, the colors will be automatically assigned according to the key type. 
(It is not random, but determined by the key type.) 

Also, since ver12, [gradation by colon (:) delimitation](dos-c0001-gradation) is supported.

### Additional information 1: Color completion when omitted
- Color completion is performed as follows.

```
|setColor=#ff9999|                   (1) only    ⇒ Fill all with (1)
   -> #ffff99,#ffff99,#ffff99,#ffff99,#ffff99
|setColor=#ff3333,#99ffff|           (1),(2)     ⇒ Repetition of (1) and (2)
   -> #ff3333,#99ffff,#ff3333,#99ffff,#ff3333
|setColor=#ff3333,#99ffff,#ffffff|   (1),(2),(3) ⇒ Repetition of (1), (2), and (3)
   -> #ff3333,#99ffff,#ffffff,#ff3333,#99ffff
```

### Additional information 2: Individual settings for the second and later charts
- You can set individual settings for the second and later charts. 
You can specify like "setColor2", "setColor3", ... . The usage is the same as "setColor". The usage is the same as "setColor". 
If not specified, the value of "setColor" is used as before.

### Reference: About colors assigned by "setColor"
- Assigned colors can be checked on the key configuration screen.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/c1488d28-7afd-4438-b9ec-2ae19dd97603" width="60%">

### Related pages
- [colorCdPaddingUse](dos-h0047-colorCdPaddingUse) [:pencil:](dos-h0047-colorCdPaddingUse/_edit) Zero padding for initial arrow color and freeze-arrow color
- [**frzColor**](dos-h0004-frzColor) [:pencil:](dos-h0004-frzColor/_edit) Initial color settings for freeze-arrows for each color group
- [setShadowColor](dos-h0041-setShadowColor) [:pencil:](dos-h0041-setShadowColor/_edit) Fill settings and color settings for the inside of the arrow
- [defaultColorgrd](dos-h0061-defaultColorgrd) [:pencil:](dos-h0061-defaultColorgrd/_edit) Automatic gradient setting
- [titlegrd / titleArrowgrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) Gradient settings for title text and background arrows in title screen
- [Color change (ncolor_data)](dos-e0002-ncolorData) [:pencil:](dos-e0002-ncolorData/_edit) 
- [Gradation specification](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### Changelog

|Version|Change details|
|----|----|
|[v42.4.0](./Changelog-latest#v4240-2025-08-21)|- Changed so that setColor1 can be used as an individual setting for the first page.|
|[v36.3.0](./Changelog-v36#v3630-2024-05-08)|- Extended to specify up to 10 items.|
|[v31.2.0](Changelog-v31#v3120-2023-04-01)|- Added a function to refer to data of other chart by specifying `setColor` name of other chart.|
|[v21.1.0](Changelog-v21#v2110-2021-03-19)|- Supports individual settings for the second and subsequent charts (when splitting chart files and variable chart numbering)|
|[v21.0.0](Changelog-v21#v2100-2021-03-12)|- Supports individual settings for the second and subsequent charts|
|[v13.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.0.0)|- Changed color completion specification when omitted|
|[v12.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.0.0)|- Supports gradient descriptions|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- colorCdPaddingUse](dos-h0047-colorCdPaddingUse) || **setColor** | [frzColor ->](dos-h0004-frzColor) |
