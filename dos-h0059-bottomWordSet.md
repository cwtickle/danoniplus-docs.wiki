**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0059-bottomWordSet)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- jdgPosReset](dos-h0065-jdgPosReset) | **bottomWordSet** | [wordAutoReverse ->](dos-h0069-wordAutoReverse) |

## bottomWordSet
- Setting to link the bottom lyric display position to the step zone position

### Usage
```
|bottomWordSet=true|
```

### Overview
Sets whether the lower lyric display position is linked to the step zone position. 
This setting is effective when "stepY" or "stepYR" is changed.  

Default is `false` (not linked).

|Value|Default|Description|
|----|----|----|
|false|*|Not linked to lower step zone position|
|true||Linked to lower step zone position|

### Difference in lyrics display position
![dos-h0059-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0059-01.png)

### Related pages
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) Y coordinate position of step zone
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) Difference from the current Y coordinate position of the step zone (bottom)

### Changelog

|Version|Change details|
|----|----|
|[v11.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v11.1.1)|- Initial implementation|

| [<- jdgPosReset](dos-h0065-jdgPosReset) | **bottomWordSet** | [wordAutoReverse ->](dos-h0069-wordAutoReverse) |
