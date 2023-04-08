**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0039-keyRetry)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Screen display and key Controls](dos_header#screen-display-and-key-controls)

| [<- frzStartjdgUse](dos-h0038-frzAttempt) | **keyRetry** | [keyTitleBack ->](dos-h0040-keyTitleBack) |

## keyRetry
- Set shortcut keys for retries

### Usage
```
|keyRetry=9|
|keyRetry=Tab|
```
### Overview
Specifies the key code or key name of the key to be assigned to retry in the in-play shortcut. Default is 8 (BackSpace). 
It takes precedence over [keyRetryX_Y](./keys), which is a per-key setting.

### Related pages
- [keyTitleBack](./dos-h0040-keyTitleBack) [:pencil:](./dos-h0040-keyTitleBack/_edit) Set shortcut key to return to title screen
- [Key type's specification](./keys)
- [Key code used in "KeyCtrl" attribute](./KeyCtrlCodeList)

### Changelog

|Version|Change details|
|----|----|
|[v31.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.4.0)|- Support for specifying with [KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code) and abbreviations.|
|[v5.10.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.10.0)|- Initial implementation|

| [<- frzStartjdgUse](dos-h0038-frzAttempt) | **keyRetry** | [keyTitleBack ->](dos-h0040-keyTitleBack) |
