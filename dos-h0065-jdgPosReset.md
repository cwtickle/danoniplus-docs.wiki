**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0065-jdgPosReset)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) | **jdgPosReset** | [bottomWordSet ->](dos-h0059-bottomWordSet) |

## jdgPosReset
- Reset judgment character position setting (when Background:OFF)

### Usage
```
|jdgPosReset=false|
```

### Overview
Sets whether [arrowJdgY / frzJdgY](dos-h0058-jdgY) is initialized when the Background display is OFF for the judgment character and combo display. 

|Value|Default|Description|
|----|----|----|
|false||Do not initialize (do not change the decision position regardless of the Background setting)|
|true|*|Initialize (Background: When OFF, return the judgment position to default)|

### Related pages
- [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) [:pencil:](dos-h0058-jdgY/_edit) X/Y coordinate position of judgment character

### Changelog

|Version|Change details|
|----|----|
|[v15.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.0)|- Initial implementation|

| [<- arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) | **jdgPosReset** | [bottomWordSet ->](dos-h0059-bottomWordSet) |
