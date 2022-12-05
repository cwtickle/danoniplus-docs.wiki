**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0032-titlegrd)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- titlefont](dos-h0031-titlefont) | **titlegrd / titlearrowgrd** | [titlepos ->](dos-h0033-titlepos) |

## titlegrd / titlearrowgrd
- Gradient settings for title text and background arrows in title screen

### Usage
```
|titlegrd=#ff0000,#ff4500,#ffff00,#008000,#00ffff,#0000ff,#800080|
|titlegrd=to top right,#DDDD99,#ffff00|
|titlegrd=45deg,#DDDD99,#ffff00|
|titlegrd=0xffff99,0xffffff|
|titlegrd=180deg,#9999ff,#ffffff$180deg,#ffff66,#888888,#ff9999|
|titlegrd=90deg:#ffff99:#ffffff|
|titlearrowgrd=#ffff99:#ffffff@radial-gradient|
```

### Overview

|Chart settings|Description|
|----|----|
|titlegrd|Gradation of music title letters|
|titlearrowgrd|Gradation of background arrows|

You can set the gradation of the title text (background arrow) when the default music title display is used. 
You can specify any number of them separated by commas. 
You can specify the gradation of the second line with "$" delimiter. 
[Gradation separated by a colon (:)](dos-c0001-gradation) is supported.

If no color is specified, the first and third values of "setColor" are applied as before. 
If only one color is specified, "#ffffff" is automatically completed as the second color.  

When "customTitleUse" is set to `false`, this value is ignored.

### About music title text (default design)
![dos-h0030-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0030-01.png)

### Related pages
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) Music and artist information
- [defaultColorgrd](dos-h0061-defaultColorgrd) [:pencil:](dos-h0061-defaultColorgrd/_edit) Automatic gradient setting
- [**titlesize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) Title character's font size
- [**titlefont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) Font setting for title character
- [titlepos](dos-h0033-titlepos) [:pencil:](dos-h0033-titlepos/_edit) Set X, Y coordinate position of title character
- [**titlelineheight**](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) Line spacing size for multiple lines of title text
- [titleanimation](dos-h0077-titleanimation) [:pencil:](dos-h0077-titleanimation/_edit) Title animation setting
- [Gradation specification](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### Changelog

|Version|Change details|
|----|----|
|[v19.2.0](Changelog-v19#v1920-2021-01-20)|- Supported RGBA color code for "titlelearrowgrd"|
|[v12.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.0.0)|- Supports gradient description|
|[v5.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.1.0)|- Implemented two-line support for music title display. Changed so that each gradient can be specified with a "$" separator|
|[v3.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.2.0)|- Initial implementation|

| [<- titlefont](dos-h0031-titlefont) | **titlegrd / titlearrowgrd** | [titlepos ->](dos-h0033-titlepos) |
