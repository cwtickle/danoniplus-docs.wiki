**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0050-makerView)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Game window and credits](dos_header#-credit-related-common-settings)

| [<- tuning](dos-h0017-tuning) | **makerView** | [hashTag ->](dos-h0018-hashTag) |

## makerView
- Display setting of maker's name by chart

### Usage
```
|makerView=true|
```

### Overview
You can set whether or not the creator of each chart is displayed on the settings screen and the result screen. 
If enabled (true), creator's name can be added to high score key entry in chart data (LocalStorage). 

Default is `false` (do not display).
In the music selection mode, if there is more than one creator in `difData`, it is automatically set to `true` even if it is `false`.

|Value|Default|Description|
|----|----|----|
|false|*|Maker display by chart only for result copy<br>High score key entry in LocalStorage: key type + chart name|
|true||Expand the display of creators by chart to the settings and results screen<br>High score key items in LocalStorage: key type + chart name + creator name|

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information 
- [difSelectorUse](dos-h0051-difSelectorUse) [:pencil:](dos-h0051-difSelectorUse/_edit) Enable/disable chart selection selector
- [**tuning**](dos-h0017-tuning) [:pencil:](dos-h0017-tuning/_edit) Maker Credits

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-latest#v4100-2025-04-12)|- Changed to automatically set `false` to `true` in `difData` when there are multiple creators in the music selection mode.|
|[v8.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.2.0)|- Initial implementation|

| [<- tuning](dos-h0017-tuning) | **makerView** | [hashTag ->](dos-h0018-hashTag) |
