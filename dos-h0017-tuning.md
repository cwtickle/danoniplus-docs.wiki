**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0017-tuning)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Game window and credits](dos_header#-credit-related-common-settings)

| [<- windowAlign](dos-h0091-windowAlign) | **tuning** | [makerView ->](dos-h0050-makerView) |

## tuning
- Maker Credits
- **Common settings -> [g_presetObj.tuning](dos-s0001-makerInfo), [g_presetObj.tuningUrl](dos-s0001-makerInfo)**

### Usage
```
|tuning=ティックル,https://cw7.sakura.ne.jp/|
|tuningEn=tickle,https://cw7.sakura.ne.jp/|

|tuning=
ティックル,https://...
製作者A,https://...
|
```
### Overview
Specifies the name of the maker and the maker's home page. 

#### Language-specific settings (Since ver29.2.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|tuning|tuning**En**|tuning**Ja**|

### Additional information
Default values can be specified by making the following entry in "danoni_setting.js".

### Related pages
- [**makerView**](dos-h0050-makerView) [:pencil:](dos-h0050-makerView/_edit) Display setting of maker's name by chart
- [releaseDate](dos-h0036-releaseDate) [:pencil:](dos-h0036-releaseDate/_edit) Work release date
- [Common setting file](dos_setting) &gt; [Maker credits and basic settings](dos-s0001-makerInfo)

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](Changelog-latest#v4100-2025-04-12)|- Changed to be able to specify by producer with “$” or new line separator|
|[v29.2.0](Changelog-v29#v2920-2022-11-09)|- Support for language-specific settings|
|[v1.0.0<br>(v0.40.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- windowAlign](dos-h0091-windowAlign) | **tuning** | [makerView ->](dos-h0050-makerView) |

