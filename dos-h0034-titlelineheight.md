[Home](./) &gt; [Chart Header Specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- titlepos](dos-h0033-titlepos) | **titlelineheight** | [titleanimation ->](dos-h0077-titleanimation) |

## titlelineheight
- Line spacing size for multiple lines of title text

### Usage
```
|titlelineheight=50|
```
### Overview
If the default music title display is used and the music title is on two lines, specify the line spacing. 
The default is the font size of the first line of the title + 10px. 
This value is ignored when "customTitleUse" is set to "false".

#### Language-specific settings (Since ver29.3.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|titlelineheight|titlelineheight**En**|titlelineheight**Ja**|

### About music title text (default design)
![dos-h0030-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0030-01.png)

### Related pages
- [**titlesize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) Font size
- [**titlefont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) Font name
- [titlepos](dos-h0033-titlepos) [:pencil:](dos-h0033-titlepos/_edit) X, Y coordinate position

### Changelog

|Version|Change details|
|----|----|
|[v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0)|- Support for language-specific settings|
|[v3.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.2.0)|- Initial implementation|

| [<- titlepos](dos-h0033-titlepos) | **titlelineheight** | [titleanimation ->](dos-h0077-titleanimation) |
