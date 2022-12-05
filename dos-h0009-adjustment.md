**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0009-adjustment)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- fadeFrame](dos-h0008-fadeFrame) | **adjustment** | [playbackRate ->](dos-h0010-playbackRate) |

## adjustment
- Initial correction frame for chart start position (by chart)

### Usage
```
|adjustment=3$0$0|
```

### Overview
This value sets the timing of the music by a specified number of frames slower (faster). 
It can be set for each chart with "$" delimiter, and can be applied to all charts by specifying a single value. 
Default is 0 (no timing adjustment).  

### Relationship between the music starting position, "blankFrame", and "adjustment"
![dos-h0006-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0006-01.png)

- It is possible to handle pseudo fractional frames by adjusting the sound playback position.

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0008-02.png" width="90%"> 

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) Number of frames to start playing
- [blankFrame](dos-h0006-blankFrame) [:pencil:](dos-h0006-blankFrame/_edit) Number of blank frames until the start of the music
- [**playbackRate**](dos-h0010-playbackRate) [:pencil:](dos-h0010-playbackRate/_edit) Music playback speed (mainly for test play)

### Changelog

|Version|Change details|
|----|----|
|[v23.0.0](Changelog-v23#v2300-2021-09-04)|- Decimal notation supported|
|[v2.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v2.2.0)|- Initial implementation|

| [<- fadeFrame](dos-h0008-fadeFrame) | **adjustment** | [playbackRate ->](dos-h0010-playbackRate) |