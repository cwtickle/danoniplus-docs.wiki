**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0097-windowHeight)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Game window and credits](dos_header#-credit-related-common-settings)

| [<- windowHeight](dos-h0097-windowHeight) | **heightVariable** | [windowAlign ->](dos-h0091-windowAlign) |

## heightVariable
- Variable screen window height setting
- **Common settings -> [g_presetObj.heightVariable](dos-s0001-makerInfo#高さ可変設定-g_presetobjheightvariable)**

### Usage
```
|heightVariable=true|
```
### Overview
Sets whether the height of the screen window for this work can be controlled with the parameter `h`. The default is `false` (no control).   
The control range of parameter `h` is from 400px to 1000px.
If less than 500px is specified, the height will be 500px and the size of the play screen will be reduced to the specified value.

|Value|Default|Description|
|----|----|----|
|false|*|Disable parameter `h`.|
|true||Enable parameter `h`<br>(the screen is stretched to the value specified by the parameter)|

### Related pages
- [**windowHeight**](dos-h0097-windowHeight) [:pencil:](dos-h0097-windowWidth/_edit) Screen window height
- [playingWidth / playingHeight](dos-h0071-playingWidth) [:pencil:](dos-h0071-playingWidth/_edit) Width or height of game display area

### Changelog

|Version|Change details|
|----|----|
|[v35.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v35.0.0)|- Initial implementation|

| [<- windowHeight](dos-h0097-windowHeight) | **heightVariable** | [windowAlign ->](dos-h0091-windowAlign) |