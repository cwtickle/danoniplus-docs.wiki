**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0030-titlesize)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- customReadyUse](dos-h0029-customReadyUse) || **titleSize** | [titlefont ->](dos-h0031-titlefont) |

## titleSize (titlesize)
- Title character's font size

### Usage
```
|titleSize=40|
|titleSize=40,20|
|titleSize=40$20|
```

### Overview
Specifies the font size of the music title when the default music title display is used. 
If not specified, the size is automatically determined according to the number of characters in the music title. 
Starting from ver 3.5.0, the music title display has a maximum of two lines, and the second line can be specified by separating it with a comma (or $).

#### Language-specific settings (Since ver29.3.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|titleSize|titleSize**En**|titleSize**Ja**|
|titlesize|titlesize**En**|titlesize**Ja**|

### About music title text (default design)
![dos-h0030-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0030-01.png)

### Related pages
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) Music and artist information
- [**customTitleUse**](dos-h0025-customTitleUse) [:pencil:](dos-h0025-customTitleUse/_edit) Title characters
- [customTitleArrowUse](dos-h0026-customTitleArrowUse) [:pencil:](dos-h0026-customTitleArrowUse/_edit) Title background arrow
- [**titleFont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) Font setting for title character
- [titlegrd / titleArrowgrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) Gradient settings for title text and background arrows in title screen
- [titlePos](dos-h0033-titlepos) [:pencil:](dos-h0033-titlepos/_edit) Set X, Y coordinate position of title character
- [**titleLineHeight**](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) Line spacing size for multiple lines of title text

### Changelog

|Version|Change details|
|----|----|
|[v32.7.0](Changelog-latest#v3270-2023-07-17)|- Supports for camel notation designation.|
|[v29.3.0](Changelog-v29#v2930-2022-11-15)|- Support for language-specific settings|
|[v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0)|- Support for two lines of title title display with $ separator|
|[v3.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.5.0)|- Implemented two-line support for music title display. Changed to be able to specify each line size by separating them with a comma.|
|[v2.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.1.0)|- Initial implementation|

| [<- customReadyUse](dos-h0029-customReadyUse) || **titleSize** | [titlefont ->](dos-h0031-titlefont) |
