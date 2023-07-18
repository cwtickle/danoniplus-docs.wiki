**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0032-titlegrd)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- titleFont](dos-h0031-titlefont) | **titlegrd / titleArrowgrd** | [titlePos ->](dos-h0033-titlepos) |

## titlegrd / titleArrowgrd (titlearrowgrd)
- Gradient settings for title text and background arrows in title screen

### Usage
```
|titlegrd=#ff0000,#ff4500,#ffff00,#008000,#00ffff,#0000ff,#800080|
|titlegrd=to top right,#DDDD99,#ffff00|
|titlegrd=45deg,#DDDD99,#ffff00|
|titlegrd=0xffff99,0xffffff|
|titlegrd=180deg,#9999ff,#ffffff$180deg,#ffff66,#888888,#ff9999|
|titlegrd=90deg:#ffff99:#ffffff|
|titleArrowgrd=#ffff99:#ffffff@radial-gradient|
```

### Overview

|Chart settings|Description|
|----|----|
|titlegrd|Gradation of music title letters|
|titleArrowgrd|Gradation of background arrows|

You can set the gradation of the title text (background arrow) when the default music title display is used. 
You can specify any number of them separated by commas. 
You can specify the gradation of the second line with "$" delimiter. 
[Gradation separated by a colon (:)](dos-c0001-gradation) is supported.

If no color is specified, the first and third values of "setColor" are applied as before. 
If only one color is specified, "#ffffff" is automatically completed as the second color.  

When "customTitleUse" is set to `false`, this value is ignored.

#### Language-specific settings (Since ver32.7.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|titlegrd|titlegrd**En**|titlegrd**Ja**|
|titleArrowgrd|titleArrowgrd**En**|titleArrowgrd**Ja**|
|titlearrowgrd|titlearrowgrd**En**|titlearrowgrd**Ja**|

### About music title text (default design)
![dos-h0030-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0030-01.png)

### Related pages
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) Music and artist information
- [defaultColorgrd](dos-h0061-defaultColorgrd) [:pencil:](dos-h0061-defaultColorgrd/_edit) Automatic gradient setting
- [**titleSize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) Title character's font size
- [**titleFont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) Font setting for title character
- [titlePos](dos-h0033-titlepos) [:pencil:](dos-h0033-titlepos/_edit) Set X, Y coordinate position of title character
- [**titleLineHeight**](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) Line spacing size for multiple lines of title text
- [titleAnimation](dos-h0077-titleanimation) [:pencil:](dos-h0077-titleanimation/_edit) Title animation setting
- [Gradation specification](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### Changelog

|Version|Change details|
|----|----|
|[v32.7.0](Changelog-latest#v3270-2023-07-17)|- Supports for camel notation designation.<br>- Support for language-specific settings.|
|[v19.2.0](Changelog-v19#v1920-2021-01-20)|- Supported RGBA color code for "titlelearrowgrd"|
|[v12.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.0.0)|- Supports gradient description|
|[v5.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.1.0)|- Implemented two-line support for music title display. Changed so that each gradient can be specified with a "$" separator|
|[v3.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.2.0)|- Initial implementation|

| [<- titleFont](dos-h0031-titlefont) | **titlegrd / titleArrowgrd** | [titlePos ->](dos-h0033-titlepos) |
