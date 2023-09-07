**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0088-frzScopeFromAC)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Arrow and freeze arrow color settings](dos_header#arrow-and-freeze-arrow-color-settings)

| [<- defaultFrzColorUse](dos-h0063-defaultFrzColorUse) | **frzScopeFromAC** || [playingX / playingY ->](dos-h0070-playingX) |

## frzScopeFromAC
- Setting the range within which the arrow color change is automatically applied to the freeze-arrow color change
- **Common settings -> [g_presetObj.frzScopeFromAC](dos-s0004-frzArrow)**

### Usage
```
|frzScopeFromAC=Normal|     // Freeze Arrow follows normal only
|frzScopeFromAC=Normal,Hit| // Freeze Arrow follows both normal and hit
|frzScopeFromAC=None|       // Not followed (specified only if you want to override the settings in "danoni_setting.js")
```

### Overview
- This setting is available when `g_presetObj.frzColors` or [defaultFrzColorUse](dos-h0063-defaultFrzColorUse) is false (arrow color priority).
- You can specify the range where the freeze arrow color follows the arrow color change by "Normal" or "Hit". 
If not specified, it will not follow either.
- To specify both, separate them with a comma.

|Specifiable value|Description|
|----|----|
|Normal|Apply to arrows and bars of freeze arrow (normal)|
|Hit|Apply to arrows and bars of freeze arrow (hit)|
|None|Do nothing. Normally you don't need to specify this, but if you don't want to apply it to this work with `g_presetObj.frzScopeFromAC` set, you can disable it by including it.|

### Related pages
- [**frzColor**](dos-h0004-frzColor) [:pencil:](dos-h0004-frzColor/_edit) Initial color settings for freeze-arrows for each color group
- [defaultFrzColorUse](dos-h0063-defaultFrzColorUse) [:pencil:](dos-h0063-defaultFrzColorUse/_edit) Whether to use the default set when the initial color of the freeze arrow is unspecified
- [Common settings](dos_setting) &gt; [Freeze arrow settings](dos-s0004-frzArrow)

### Changelog

|Version|Change details|
|----|----|
|[v25.5.1](Changelog-v25#v2551-2022-01-26)|- Initial implementation|

| [<- defaultFrzColorUse](dos-h0063-defaultFrzColorUse) | **frzScopeFromAC** || [playingX / playingY ->](dos-h0070-playingX) |
