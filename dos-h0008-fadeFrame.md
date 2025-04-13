**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0008-fadeFrame)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- endFrame](dos-h0007-endFrame) | **fadeFrame** | [adjustment ->](dos-h0009-adjustment) |

## fadeFrame
- Number of fade-out start frames

### Usage
```
|fadeFrame=3600,600$7200|
|fadeFrame=2:30| <- Pseudo timer notation
```

### Overview
The number of frames at which to start fade-out. 
It can be set for each chart with "$" delimiter. 
It can be used in combination with "endFrame" to shift to the result screen in time with the fade-out.  

The pseudo-timer notation (`min:sec.difference frames`) is supported.

|Items|Example|Description|
|----|----|----|
|1|3600|Fade-out start frame|
|2|1000|Fade-out length (frames). If omitted, 420 frames (7 seconds).|

### Relationship between "fadeFrame", "endFrame", and result screen entry time
![dos-h0008-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0008-01.png)

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information 
- [**endFrame**](dos-h0007-endFrame) [:pencil:](dos-h0007-endFrame/_edit) Number of frames out of play

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-latest#v4100-2025-04-12)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v13.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.6.0)|- Supports pseudo-timer notation for fade-out start frame|
|[v8.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.0)|- Changed to allow specifying the fade-out length of a music|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- endFrame](dos-h0007-endFrame) | **fadeFrame** | [adjustment ->](dos-h0009-adjustment) |
