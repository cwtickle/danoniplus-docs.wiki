**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0049-stepYR)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- stepY](dos-h0014-stepY) | **stepYR** | [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y ->](dos-h0058-jdgY) |

## stepYR
- Difference from the current Y coordinate position of the step zone (bottom)

### Usage
```
|stepYR=-100|
```

### Overview
Specifies the difference in Y-coordinates of the step zone (bottom). Unit is "px"; default is 0px.

### Example of Use
- Changing the value of stepYR changes only the Y-coordinate of the step zone (bottom). The step zone (top) remains unchanged.
- The "ready" position and the decision character combo position are also corrected.

![dos-h0049-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0049-01.png)

### Related pages
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) Y coordinate position of step zone
- [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) [:pencil:](dos-h0058-jdgY/_edit) Y coordinate position of judgment character
- [bottomWordSet](dos-h0059-bottomWordSet) [:pencil:](dos-h0059-buttomWordSet/_edit) Setting to link the bottom lyric display position to the step zone position

### Changelog

|Version|Change details|
|----|----|
|[v8.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.0)|- Initial implementation|

| [<- stepY](dos-h0014-stepY) | **stepYR** | [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y ->](dos-h0058-jdgY) |
