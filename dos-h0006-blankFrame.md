**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0006-blankFrame)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- startFrame](dos-h0005-startFrame) | **blankFrame** | [endFrame ->](dos-h0007-endFrame) |

## blankFrame
- Number of blank frames until the start of the music

### Usage
```
|blankFrame=200|
|blankFrame=200$300|
```
### Overview
Specifies the number of frames before the music starts. The default is "200"(frames).  
If the time until the music starts is long, a small adjustment can be made by decreasing this value.  

### Relationship between the music starting position, "blankFrame", and "adjustment"
![dos-h0006-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0006-01.png)

### Related pages
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) Number of frames to start playing
- [**adjustment**](dos-h0009-adjustment) [:pencil:](dos-h0009-adjustment/_edit) Initial adjustment of chart position

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-latest#v4100-2025-04-12)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v32.1.0](./Changelog-v32#v3210-2023-05-13)|- Changed to be able to specify by chart with "$" delimiters.|
|[v1.0.0<br>(v0.42.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- startFrame](dos-h0005-startFrame) | **blankFrame** | [endFrame ->](dos-h0007-endFrame) |