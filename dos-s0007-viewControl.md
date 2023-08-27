**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-s0007-viewControl)** 
---

[^ Return to Common setting file specification](dos_setting)

[ < Option Enable ](dos-s0006-settingUse) | Play screen control | [Results data > ](dos-s0008-resultVals)

## Play screen control
### g_presetObj.wordAutoReverse - Automatic reversal control setting of lyrics during reverse
-> Priority chart settings if specified : [wordAutoReverse](dos-h0069-wordAutoReverse)
- Normally, the lyrics display is reversed when Reverse is specified under the following conditions. 
Set how this setting is controlled.
  - Limit to key types that do not interrupt up/down scrolling (5key, 7key, 7ikey, 9A/9Bkey, etc.)
  - Works for which the lyric display (wordRev_data / wordAlt_data) for reverse scroll extension is not set
  - When playback is started with Reverse: ON and Scroll: --- (not specified) on the SETTINGS screen
  - When all lyrics are displayed in single-level display

- Possible values are as follows  
(same as chart settings: [wordAutoReverse](dos-h0069-wordAutoReverse))

|Value|Default|Description|
|----|----|----|
|auto|*|Conditional reversal of lyrics display on reverse|
|OFF||Do not invert lyrics display when reverse|
|ON||Reverse the lyrics even if the condition is not met during Reverse [^1]|

[^1]: If scroll extensions (Cross, Split, etc.) are set, or if wordRev_data is included, it will not be invertible. 

```javascript
g_presetObj.wordAutoReverse = `auto`;
```

### g_presetObj.unStockCategories - Set the type of data that is not retained before fade-in
-> Priority chart settings if specified : [unStockCategory](dos-h0084-unStockCategory)
- Starting from ver25.0.0, the data before the fade-in is retained during the fade-in, and the data is displayed at the same time when playback starts.
- However, since it is expected to cause inconvenience in some works, you can use this setting to collectively make settings that do not retain the data as before.

```javascript
g_presetObj.unStockCategories = [`back`, `mask`];
```
- If specified at the same time as the chart settings, both settings are reflected.

### g_presetObj.stockForceDelList - Set pattern to not retain data before fade-in
-> Priority chart settings if specified : [word/back/maskStockForceDel](dos-h0085-stockForceDel)
- Starting from ver25.0.0, the data before the fade-in is retained during the fade-in, and the data is displayed at the same time when playback starts.
- Like g_presetObj.unStockCategories, this setting is intended to avoid inconvenience for some works. This setting allows you to specify which patterns to exclude for each type.

|Type|Disable Pattern Target|
|----|----|
|word|Lyrics display unit|
|back, mask|Animation name|

```javascript
g_presetObj.stockForceDelList = {
	word: [],
	back: [`fade`, `out`], // If the animation name contains "fade", "Fade", or "out", data before fade-in is not loaded.
	mask: [],
};
```
- Alphabetic characters must be specified in lowercase.
- If specified at the same time as the chart settings, both settings are reflected.

### g_presetObj.scAreaWidth - Shortcut key area width extension setting
-> Priority chart settings if specified: [scArea](dos-h0096-scArea)
- You can specify the width in px to extend for displaying shortcut keys on the play screen.  
Default is 0px. Shortcut key display is shown when different from the default (Retry: BackSpace, Title Back: Delete).

```javascript
g_presetObj.scAreaWidth = 80;
````

### g_presetObj.playingLayout - Play screen display layout
-> Priority chart settings if specified: [scArea](dos-h0096-scArea)
- Sets whether the shortcut key display on the play screen should extend to the left or right, or only to the right.

```javascript
g_presetObj.playingLayout = `left`;
```

|Value|Default|Description|
|----|----|----|
|left||left-aligned (extended only to the right)|
|center|*|centered (extends to both left and right)|

## Changelog

|Version|Change details|
|----|----|
|[v33.4.0](Changelog-latest#v3340-2023-08-27)|- Added shortcut key area width extension setting (g_presetObj.scAreaWidth) and play screen display layout setting (g_presetObj.playingLayout).|
|[v26.3.1](Changelog-v26#v2631-2022-02-23)|<< Variable name change >><br>　- g_presetWordAutoReverse -> g_presetObj.wordAutoReverse<br>　- g_presetUnStockCategories -> g_presetObj.unStockCategories<br>　- g_presetStockForceDelList -> g_presetObj.stockForceDelList|
|[v25.0.0](Changelog-v25#v2500-2022-01-04)|- Added settings to not keep data before fade-in (g_presetUnStockCategories, g_presetStockForceDelList).|
|[v15.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.4.0)|- Automatic reversal control setting of lyrics in reverse (g_presetWordAutoReverse) is implemented.|

[ < Option Enable ](dos-s0006-settingUse) | Play screen control | [Results data > ](dos-s0008-resultVals)
