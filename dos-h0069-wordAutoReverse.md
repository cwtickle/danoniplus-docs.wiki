[Home](./) &gt; [Chart Header Specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- bottomWordSet](dos-h0059-bottomWordSet) | **wordAutoReverse** || [maxLifeVal ->](dos-h0045-maxLifeVal) |

## wordAutoReverse
- Setting for conditional reversal of lyrics display at reverse
- **Common settings -> [g_presetObj.wordAutoReverse](dos-s0007-viewControl)**

### Usage
```
|wordAutoReverse=OFF|
```

### Overview
Since ver 15.3.0, the function to conditionally reverse the lyrics display when reverse is enabled has been implemented. However, there are cases where lyrics are inverted unintentionally due to a combination of back/mask_data and usage of word_data other than lyrics. For this reason, this automatic control is now available for individual works.

|Value|Default|Description|
|----|----|----|
|auto|*|Conditional reversal of lyrics display on reverse|
|OFF||Do not invert lyrics display when reverse|
|ON||Reverse the lyrics even if the condition is not met during Reverse.*|

* If scroll extensions (Cross, Split, etc.) are set, or if "wordRev_data" is included, it will not be invertible. keys that are not originally applied, such as 11key, or cases where lyrics are in two rows can be invertible.

### Additional information
- If you want to apply it to the whole work, you can also set it in `danoni_setting.js`.  
In that case, the setting value is `g_presetObj.wordAutoReverse`. (The applicable values are the same)

### Related pages
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) Difference from the current Y coordinate position of the step zone (bottom)
- [bottomWordSet](dos-h0059-bottomWordSet) [:pencil:](dos-h0059-bottomWordSet/_edit) Setting to link the bottom lyric display position to the step zone position
- [Lyrics display (word_data)](dos-e0003-wordData) [:pencil:](dos-e0003-wordData/_edit) 
- [Common settings](dos_setting) &gt; [Play screen control](dos-s0007-viewControl)

### Changelog

|Version|Change details|
|----|----|
|[v15.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.4.0)|- Initial implementation|

| [<- bottomWordSet](dos-h0059-bottomWordSet) | **wordAutoReverse** || [maxLifeVal ->](dos-h0045-maxLifeVal) |
