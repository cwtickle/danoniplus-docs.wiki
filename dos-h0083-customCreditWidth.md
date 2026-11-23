**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0083-customCreditWidth)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- playingWidth / playingHeight / ringWidth](dos-h0071-playingWidth) | **customCreditWidth** | [scArea ->](dos-h0096-scArea) |

## customCreditWidth (customViewWidth)
- Width of custom credit area

### Usage
```
|customCreditWidth=150|
```

### Overview
Of the credit display on the play screen, you can specify the width in "px" that you do not want the credit display to **cover** for custom reasons, such as score or speed change display.

The default is 0px.
Before ver32.2.2, please set as "customViewWidth" due to misconfiguration.

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0083-01.png" width="80%">

### Related pages
- [playingX](dos-h0070-playingX) [:pencil:](dos-h0070-playingX/_edit) X coordinate of game display area
- [playingWidth](dos-h0071-playingWidth) [:pencil:](dos-h0071-playingWidth/_edit) Width of game display area

### Changelog

|Version|Change details|
|----|----|
|[v23.4.0](Changelog-v23#v2340-2021-10-02)|- Initial implementation|

| [<- playingWidth / playingHeight / ringWidth](dos-h0071-playingWidth) | **customCreditWidth** | [scArea ->](dos-h0096-scArea) |