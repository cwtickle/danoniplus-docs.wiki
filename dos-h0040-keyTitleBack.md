**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0040-keyTitleBack)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Screen display and key Controls](dos_header#screen-display-and-key-controls)

| [<- keyRetry / keyPause](dos-h0039-keyRetry) | **keyTitleBack** || [commentVal / commentVal*N* ->](dos-h0066-commentVal) |

## keyTitleBack
- Set shortcut key to return to title screen

### Usage
```
|keyTitleBack=46|
|keyTitleBack=Delete|
```
### Overview
Specifies the key code or key name of the key to be assigned to title back in the in-play shortcut. Default is 46 (Delete). 
It takes precedence over [keyRetryX_Y](./keys), which is a per-key setting.

### Related pages
- [keyRetry](./dos-h0039-keyRetry) [:pencil:](./dos-h0039-keyRetry/_edit) Set shortcut keys for retries
- [Key type's specification](./keys)
- [Key code used in "KeyCtrl" attribute](./KeyCtrlCodeList)

### Changelog

|Version|Change details|
|----|----|
|[v31.4.0](./Changelog-v31#v3140-2023-04-08)|- Support for specifying with [KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code) and abbreviations.|
|[v5.10.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.10.0)|- Initial implementation|

| [<- keyRetry / keyPause](dos-h0039-keyRetry) | **keyTitleBack** || [commentVal / commentVal*N* ->](dos-h0066-commentVal) |
