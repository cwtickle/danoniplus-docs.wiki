**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0010-playbackRate)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- endFrame](dos-h0009-adjustment) | **playbackRate** | [unStockCategory ->](dos-h0084-unStockCategory) |

## playbackRate
- Music playback speed (mainly for test play)

### Usage
```
|playbackRate=0.5|
```

### Overview
This value allows you to change the playback speed of the music.  
Default is 1 (1x). The chart will be automatically adjusted to match the playback speed of the music.    
*If the timing is adjusted separately by "danoni_custom.js" or other means, it may be shifted. 

### Related pages
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) Music file locations setting
- [**adjustment**](dos-h0009-adjustment) [:pencil:](dos-h0009-adjustment/_edit) Initial adjustment of chart position

### Changelog

|Version|Change details|
|----|----|
|[v2.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.8.0)|- Initial implementation|

| [<- endFrame](dos-h0009-adjustment) | **playbackRate** | [unStockCategory ->](dos-h0084-unStockCategory) |
