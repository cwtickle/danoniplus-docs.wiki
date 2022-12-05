**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0044-maskresultButton)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- masktitleButton](dos-h0076-resultDelayFrame) | **maskresultButton** | [resultMotionSet ->](dos-h0048-resultMotionSet) |

## maskresultButton
- Enable/disable a group of buttons on result screen

### Usage
```
|maskresultButton=false|
```
### Overview
Sets whether to disable (mask) the buttons on the result screen. 
Default is `false` (do not mask/enable buttons). `true` disables the buttons.

|Value|Default|Description|
|----|----|----|
|false|*|No mask (button enabled)|
|true||Masking (button disabled)|

### Related pages
- [masktitleButton](dos-h0043-masktitleButton) [:pencil:](dos-h0043-masktitleButton/_edit) Enable/disable a set of buttons on the title screen
- [resultMotionSet](dos-h0048-resultMotionSet) [:pencil:](dos-h0048-resultMotionSet/_edit) ON/OFF setting of result motion
- [**customjs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) Specify custom js file

### Changelog
|Version|変更内容|
|----|----|
|[v6.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v6.4.0)|- Initial implementation|

| [<- masktitleButton](dos-h0076-resultDelayFrame) | **maskresultButton** | [resultMotionSet ->](dos-h0048-resultMotionSet) |
