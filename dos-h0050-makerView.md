[Home](./) &gt; [Chart Header Specification](dos_header) &gt; [Credit related, common settings](dos_header#-credit-related-common-settings)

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

|Value|Default|Description|
|----|----|----|
|false|*|Maker display by chart only for result copy<br>High score key entry in LocalStorage: number of keys + chart name|
|true||Expand the display of creators by chart to the settings and results screen<br>High score key items in LocalStorage: number of keys + chart name + creator name|

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information 
- [difSelectorUse](dos-h0051-difSelectorUse) [:pencil:](dos-h0051-difSelectorUse/_edit) Enable/disable chart selection selector
- [**tuning**](dos-h0017-tuning) [:pencil:](dos-h0017-tuning/_edit) Maker Credits

### Changelog

|Version|Change details|
|----|----|
|[v8.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.2.0)|- Initial implementation|

| [<- tuning](dos-h0017-tuning) | **makerView** | [hashTag ->](dos-h0018-hashTag) |
