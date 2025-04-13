**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0007-endFrame)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- blankFrame](dos-h0006-blankFrame) | **endFrame** | [fadeFrame ->](dos-h0008-fadeFrame) |

## endFrame
- Number of frames out of play (by chart)

### Usage
```
|endFrame=6000$7800|
|endFrame=2:40$3:10.20| <- Pseudo timer notation
```

### Overview
The number of frames at the end of the music. 
Normally, this setting is not necessary since it is obtained from the music data, but it is used when the length of the music is too short.  
It can be set for each chart with "$" delimiter. 
If "endFrame" is used, the chart will continue to play after the end of the result screen if the chart is left over.  

The pseudo-timer notation (`min:sec.difference frames`) is supported. 

### Relationship between "fadeFrame", "endFrame", and result screen entry time
![dos-h0008-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0008-01.png)

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information 
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) Number of frames to start playing
- [**fadeFrame**](dos-h0008-fadeFrame) [:pencil:](dos-h0008-fadeFrame/_edit) Number of fade-out start frames

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-latest#v4100-2025-04-12)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v13.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.6.0)|- Supports pseudo timer notation|
|[v1.10.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.10.0)|- Changed to be able to specify by chart with "$" delimiters.|
|[v1.0.0<br>(v0.42.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- blankFrame](dos-h0006-blankFrame) | **endFrame** | [fadeFrame ->](dos-h0008-fadeFrame) |