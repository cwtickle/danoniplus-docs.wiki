**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0070-playingX)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- frzScopeFromAC](dos-h0088-frzScopeFromAC) || **playingX / playingY** | [playingWidth / playingHeight / ringWidth ->](dos-h0071-playingWidth) |

## playingX / playingY
- X, Y coordinate of game display area
- **Common settings -> [g_presetObj.playingX, playingY](dos-s0007-viewControl)**

### Usage
```
|playingX=50|
|playingY=20|
```

### Overview
Sets the X, Y coordinate of the game display area out of the play screen. Default is 0px.

#### Example (playingX)
<img src="https://user-images.githubusercontent.com/44026291/199850377-f4516af7-d8c4-452e-8561-4f6f4eade429.png" width="100%">

#### Example (playingY)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/bdf3d1a8-f951-485b-9d71-e7ab7c2fe757" width="50%">

### Related pages
- [playingWidth](dos-h0071-playingWidth) [:pencil:](dos-h0071-playingWidth/_edit) Width of game display area
- [playingHeight](dos-h0097-playingHeight) [:pencil:](dos-h0097-playingHeight/_edit) Height of game display area
- [customCreditWidth](dos-h0083-customCreditWidth) [:pencil:](dos-h0071-playingWidth/_edit) Width of custom credit area

### Changelog

|Version|Change details|
|----|----|
|[v33.6.0](Changelog-v33#v3360-2023-09-07)|- Initial implementation (playingY)|
|[v16.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v16.0.0)|- Initial implementation (playingX)|

| [<- frzScopeFromAC](dos-h0088-frzScopeFromAC) || **playingX / playingY** | [playingWidth / playingHeight / ringWidth ->](dos-h0071-playingWidth) |