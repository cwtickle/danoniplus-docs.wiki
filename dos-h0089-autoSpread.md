**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0089-autoSpread)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Game window and credits](dos_header#-credit-related-common-settings)

| [<- titleanimationclass](dos-h0079-titleanimationclass) || **autoSpread** | [windowWidth ->](dos-h0090-windowWidth) |

## autoSpread
- Automatic width expansion setting
- **Common settings -> [g_presetObj.autoSpread](dos-s0001-makerInfo)**

### Usage
```
|autoSpread=false|
```

### Overview
Sets whether or not the width is adjusted to take into account the minimum width by key. 
Default is `true` (enabled).

|Value|Default|Description|
|----|----|----|
|false||Specify width by work, without considering minimum width by key|
|true|*|Automatic adjustment of width to take into account minimum width by key|

### Related pages
- [**windowWidth**](dos-h0090-windowWidth) [:pencil:](dos-h0090-windowWidth/_edit) Screen window width
- [**windowAlign**](dos-h0091-windowAlign) [:pencil:](dos-h0091-windowAlign/_edit) Screen window position
- [Common setting file](dos_setting) &gt; [Maker credits and basic settings](dos-s0001-makerInfo)

### Changelog

|Version|Change details|
|----|----|
|[v27.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.1.0)|- Initial implementation|

| [<- titleanimationclass](dos-h0079-titleanimationclass) || **autoSpread** | [windowWidth ->](dos-h0090-windowWidth) |
