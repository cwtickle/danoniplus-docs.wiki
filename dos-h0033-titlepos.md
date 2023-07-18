**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0033-titlepos)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- titlegrd / titleArrowgrd](dos-h0032-titlegrd) | **titlePos** | [titleLineHeight ->](dos-h0034-titlelineheight) |

## titlePos (titlepos)
- Set X, Y coordinate position of title character

### Usage
```
|titlePos=-5,10|
|titlePos=5,10$30,0|
```

### Overview
When using the default music title display, the position of the title text can be adjusted in the order of X coordinate, Y coordinate. 
The unit is px. This value is ignored when "customTitleUse" is set to "false".  

Starting from ver17.3.0, the position of the second line can be adjusted by separating by "$". 
The x and y coordinates are specified in order of the center position of the first line. 
The y-coordinate can be applied simultaneously with the "titleLineHeight".

#### Language-specific settings (Since ver29.3.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|titlePos|titlePos**En**|titlePos**Ja**|
|titlepos|titlepos**En**|titlepos**Ja**|

### About music title text (default design)
![dos-h0030-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0030-01.png)

### Related pages
- [**titleSize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) Title character's font size
- [**titleFont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) Font setting for title character
- [**titleLineHeight**](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) Line spacing size for multiple lines of title text

### Changelog

|Version|Change details|
|----|----|
|[v32.7.0](Changelog-latest#v3270-2023-07-17)|- Supports for camel notation designation.|
|[v29.3.0](Changelog-v29#v2930-2022-11-15)|- Support for language-specific settings|
|[v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0)|- Add position setting for the second line|
|[v3.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.2.0)|- Initial implementation|

| [<- titlegrd / titleArrowgrd](dos-h0032-titlegrd) | **titlePos** | [titleLineHeight ->](dos-h0034-titlelineheight) |
