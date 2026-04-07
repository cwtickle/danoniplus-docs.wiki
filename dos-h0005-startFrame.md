**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0005-startFrame)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- difCustomLink](dos-h0105-difCustomLink) || **startFrame** | [blankFrame ->](dos-h0006-blankFrame) |

## startFrame
- Number of frames to start playing (by chart)

### Usage
```
|startFrame=0|
```

### Overview
Specifies the number of frames at the start. For normal release, specify "0". 
This can be used when you want to start in the middle of a test play. 
The unit is the number of frames, so 60 seconds is 60 seconds x 60 fps = 3600 frames.  

It is possible to set this value for each chart with "$" delimiter. 
(See "fadeFrame", "endFrame" for details.)

The pseudo-timer notation (`min:sec.difference frames`) is supported.
```
|startFrame=0:15.20| <- Starts at 15 seconds + 20 frame timing
```
### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information
- [blankFrame](dos-h0006-blankFrame) [:pencil:](dos-h0006-blankFrame/_edit) Number of blank frames until the start of the music
- [**endFrame**](dos-h0007-endFrame) [:pencil:](dos-h0007-endFrame/_edit) Number of frames out of play
- [**fadeFrame**](dos-h0008-fadeFrame) [:pencil:](dos-h0008-fadeFrame/_edit) Number of fade-out start frames

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-v41#v4100-2025-04-12)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v13.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v13.6.0)|- Supports pseudo timer notation|
|[v3.11.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.11.0)|- Changed so that startFrame can be set for each chart separated by "$".|
|[v1.0.0<br>(v0.42.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- difCustomLink](dos-h0105-difCustomLink) || **startFrame** | [blankFrame ->](dos-h0006-blankFrame) |
