**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0043-masktitleButton)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- commentExternal](dos-h0068-commentExternal) | **masktitleButton** | [resultDelayFrame ->](dos-h0076-resultDelayFrame) |

## masktitleButton
- Enable/disable a set of buttons on the title screen

### Usage
```
|masktitleButton=false|
```
### Overview
Sets whether to disable (mask) the buttons on the title screen. 
Default is `false` (do not mask/enable buttons); `true` disables buttons. 

|値|既定|内容|
|----|----|----|
|false|*|No mask (button enabled)|
|true||Masking (button disabled)|

### Related pages
- [maskresultButton](dos-h0044-maskresultButton) [:pencil:](dos-h0044-maskresultButton/_edit) Enable/disable a group of buttons on result screen
- [**customJs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) Specify custom js file

### Changelog

|Version|Change details|
|----|----|
|[v6.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v6.4.0)|- Initial implementation|

| [<- commentExternal](dos-h0068-commentExternal) | **masktitleButton** | [resultDelayFrame ->](dos-h0076-resultDelayFrame) |
