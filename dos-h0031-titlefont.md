**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0031-titlefont)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Title text effect (default design)](dos_header#-title-text-effect-default-design)

| [<- titleSize](dos-h0030-titlesize) | **titleFont** | [titlegrd / titleArrowgrd ->](dos-h0032-titlegrd) |

## titleFont (titlefont)
- Font setting for title character

### Usage
```
|titleFont=Century,Meiryo UI|
|titleFont=Century,Meiryo UI$Century Gothic,Meiryo UI|
```

### Overview
Specifies the font for music titles when the default music title display is used.
Multiple fonts can be specified, separated by commas. The one set previously has priority.
If not specified, "Meiryo", sans-serif is automatically specified.  

Starting from ver17.3.0, it is possible to specify a font limited to the second line with a $ separator.

#### Language-specific settings (Since ver29.3.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|titleFont|titleFont**En**|titleFont**Ja**|
|titlefont|titlefont**En**|titlefont**Ja**|

### About music title text (default design)
![dos-h0030-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0030-01.png)

### Related pages
- [**customFont**](dos-h0020-customFont) [:pencil:](dos-h0020-customFont/_edit) General screen fonts
- [**titlesize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) Title character's font size
- [titlegrd](dos-h0032-titlegrd) [:pencil:](dos-h0032-titlegrd/_edit) Gradient settings for title text and background arrows in title screen
- [titlePos](dos-h0033-titlepos) [:pencil:](dos-h0033-titlepos/_edit) Set X, Y coordinate position of title character
- [**titleLineHeight**](dos-h0034-titlelineheight) [:pencil:](dos-h0034-titlelineheight/_edit) Line spacing size for multiple lines of title text

### Changelog

|Version|Change details|
|----|----|
|[v32.7.0](Changelog-v32#v3270-2023-07-17)|- Supports for camel notation designation.|
|[v29.3.0](Changelog-v29#v2930-2022-11-15)|- Support for language-specific settings|
|[v17.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v17.3.0)|- Add second line font setting|
|[v2.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.1.0)|- Initial implementation|

| [<- titleSize](dos-h0030-titlesize) | **titleFont** | [titlegrd / titleArrowgrd ->](dos-h0032-titlegrd) |