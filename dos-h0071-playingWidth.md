**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0071-playingWidth)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- playingX / playingY](dos-h0070-playingX) | **playingWidth / playingHeight** | [customCreditWidth ->](dos-h0083-customCreditWidth) |

## playingWidth / playingHeight
- Width or height of game display area
- **Common settings -> [g_presetObj.playingWidth, playingHeight](dos-s0007-viewControl)**

### Usage
```
|playingWidth=600|
|playingHeight=570|
```

### Overview
Specifies the width or height of the game display area of the play screen. Default is the width or height size of the play screen.

<img src="https://user-images.githubusercontent.com/44026291/199850377-f4516af7-d8c4-452e-8561-4f6f4eade429.png" width="100%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/bdf3d1a8-f951-485b-9d71-e7ab7c2fe757" width="50%">

### Related pages
- [playingX / playingY](dos-h0070-playingX) [:pencil:](dos-h0070-playingX/_edit) X, Y coordinate of game display area
- [customCreditWidth](dos-h0083-customCreditWidth) [:pencil:](dos-h0071-playingWidth/_edit) Width of custom credit area

### Changelog

|Version|Change details|
|----|----|
|[v33.6.0](Changelog-latest#v3360-2023-09-07)|- Initial implementation (playingHeight)|
|[v16.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v16.0.0)|- Initial implementation (playingWidth)|

| [<- playingX / playingY](dos-h0070-playingX) | **playingWidth / playingHeight** | [customCreditWidth ->](dos-h0083-customCreditWidth) |
