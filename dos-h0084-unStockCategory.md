**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0084-unStockCategory)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- playbackRate](dos-h0010-playbackRate) | **unStockCategory** | [stockForceDel ->](dos-h0085-stockForceDel) |

## unStockCategory
- List of types that do not retain data before fade-in
- **Common settings -> [g_presetObj.unStockCategories](dos-s0007-viewControl)**

### Usage
```
|unStockCategory=back,mask|
```

### Overview
Starting with ver 25.0.0, the format has been changed to one in which, in principle, the data before the fade-in is retained during the fade-in, and this data is displayed at the same time when play begins. 
However, since it is expected to cause inconvenience in some works, this setting can be used to collectively set the data not to be retained as before.

The values that can be specified are "word" (lyrics display), "back" (background display/motion), and "mask" (mask display/motion).  
Multiple specifications can be specified by separating them with commas.

Overlapping with the common setting file is possible.

### Related pages
- [word/back/maskStockForceDel](dos-h0085-stockForceDel) [:pencil:](dos-h0085-stockForceDel/_edit) Set pattern to not retain data before fade-in
- [Common setting file specification](dos_setting) &gt; [Play screen control](dos-s0007-viewControl)

### Changelog

|Version|Change details|
|----|----|
|[v25.0.0](Changelog-v25#v2500-2022-01-04)|- Initial implementation|

| [<- playbackRate](dos-h0010-playbackRate) | **unStockCategory** | [stockForceDel ->](dos-h0085-stockForceDel) |
