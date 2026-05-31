**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0058-jdgY)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- stepYR](dos-h0049-stepYR) | **arrowJdgX/Y, frzJdgX/Y, shortcutX/Y** | [jdgPosReset ->](dos-h0065-jdgPosReset) |

## arrowJdgX, arrowJdgY, frzJdgX, frzJdgY, shortcutX, shortcutY
- X/Y coordinate position of judgment character and shortcut area

### Usage
```
|arrowJdgY=10|
|frzJdgY=10|
|shortcutX=-300|
|shortcutY=-30|
```

### Overview
Changes the X/Y coordinate position of the decision characters (arrow and freeze arrow) and shortcut area with respect to the current position. 
Default is `0px` for each.

<img src="https://user-images.githubusercontent.com/44026291/168832182-bbcaef19-da10-4852-9c41-d7358d3978ac.png" width="70%">


### Related pages
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0057-displayUse/_edit) Availability of Display item, initial value setting
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) Y coordinate position of step zone
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) Difference from the current Y coordinate position of the step zone (bottom)
- [jdgPosReset](dos-h0065-jdgPosReset) [:pencil:](dos-h0065-jdgPosReset/_edit) Reset judgment character position setting (when Background:OFF)

### Changelog

|Version|Change details|
|----|----|
|[v48.3.0](./Changelog-latest#v4830-2026-05-31)|- Implemented arrowJdgX, frzJdgX, shortcutX and shortcutY.|
|[v11.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v11.0.0)|- Initial implementation (arrowJdgY, frzJdgY)|

| [<- stepYR](dos-h0049-stepYR) | **arrowJdgX/Y, frzJdgX/Y, shortcutX/Y** | [jdgPosReset ->](dos-h0065-jdgPosReset) |
