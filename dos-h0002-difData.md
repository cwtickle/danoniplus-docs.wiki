**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0002-difData)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- musicTitle](./dos-h0001-musicTitle) | **difData** | [packageName ->](./dos-h0101-packageName) |

## difData
- Chart information
- **Common settings -> [g_presetObj.gauge](dos-s0003-initialGauge)**

### Usage
```
|difData=11W,Normal,3.5,x,10,5$11W,Hard::tickle,3.5,70,2,7$11W,Extra::ティックル,3.5,70,2,7|
|difData=
11W,Normal,3.5,x,10,5
11W,Hard::tickle,3.5,70,2,7
11W,Extra::ティックル,3.5,70,2,7
|
|difData=
14,Normal::ティックル::9,3.5,70,2,10$14,Hard::tickle::17,3.5,70,2,14
9A,Hard::::7,3.5,70,2,10
|
```

### Overview
Describe chart information. First, specify each chart with "$" or newline delimiter. 
Then, specify the key type, chart name, etc., separated by commas. 
The comma delimiters are as follows. 
(You can also specify the key type, but it is better to specify at least the key type.) 

|Items|Example|Description|Default Setting|
|----|----|----|----|
|1|11W|Specifies the key type in the target chart.|7|
|2|Normal|Specify the name of the target chart. If you put the creator's name after two colons, the creator's name will be displayed in the result copy and other pages (the creator's name is optional).<br>On the music selection screen, if you enter two colons followed by the difficulty level, it will be displayed on the screen.|Normal|
|3|3.5|Specifies the initial speed of the target chart.|3.5|
|4|70|Specify the quota rate from 0 to 100 for the target chart. 0 means that the game is over when the number of lives reaches 0. If "x" is specified, the game is life-based and the amount of life increase/decrease is the same regardless of the number of arrows.|x|
|5|2|Specify the percentage of life increase for the target chart from 0 to 100.|6|
|6|7|Specify the percentage of life reduction for the target chart from 0 to 100.|40|
|7|40|Specify the initial life percentage of the target chart from 0 to 100.|25|

### Examples of Use
```
|difData=11,Moving::izkdic＆ティックル,2.5,70,1,5|
```
![dos-h0002-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0002-01.png)

### Related pages
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) Music and artist information
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) Music file locations setting
- [musicNo](dos-h0012-musicNo) [:pencil:](dos-h0012-musicNo/_edit) Associating music files with charts
- [dummyId](dos-h0042-dummyId) [:pencil:](dos-h0042-dummyId/_edit) Specify chart number to assign to dummy chart
- [startFrame](dos-h0005-startFrame) [:pencil:](dos-h0005-startFrame/_edit) Number of frames to start playing
- [**endFrame**](dos-h0007-endFrame) [:pencil:](dos-h0007-endFrame/_edit) Number of frames out of play
- [**fadeFrame**](dos-h0008-fadeFrame) [:pencil:](dos-h0008-fadeFrame/_edit) Number of fade-out start frames
- [**adjustment**](dos-h0009-adjustment) [:pencil:](dos-h0009-adjustment/_edit) Initial adjustment of chart position
- [customGauge](dos-h0053-customGauge) [:pencil:](dos-h0053-customGauge/_edit) Custom Gauge Settings
- [**gaugeX**](dos-h0022-gaugeX) [:pencil:](dos-h0022-gaugeX/_edit) Gauge Setting Details
- [**makerView**](dos-h0050-makerView) [:pencil:](dos-h0050-makerView/_edit) Display setting of maker's name by chart

### Changelog

|Version|Change details|
|----|----|
|[v46.6.0](Changelog-latest#v4660-2026-04-07)|- Expanded the specifications for song titles and added the ability to specify difficulty levels for the music selection screen.|
|[v27.5.0](Changelog-v27#v2750-2022-05-21)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v8.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.2.0)|- Support for displaying the creator of each chart|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- initial implementation|

| [<- musicTitle](./dos-h0001-musicTitle) | **difData** | [packageName ->](./dos-h0101-packageName) |
