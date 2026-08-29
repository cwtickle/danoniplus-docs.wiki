**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0039-keyRetry)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Screen display and key Controls](dos_header#screen-display-and-key-controls)

| [<- finishView](dos-h0023-finishView) | **keyRetry / keyPause** | [keyTitleBack ->](dos-h0040-keyTitleBack) |

## keyRetry / keyPause
- Set shortcut keys for retries or pause

### Usage
```
|keyRetry=9|
|keyRetry=Tab|

|keyPause=17|
|keyPause=AltLeft|
```
### Overview

#### keyRetry

Specifies the key code or key name of the key to be assigned to retry in the in-play shortcut. Default is 8 (BackSpace). 
It takes precedence over [keyRetryX_Y](./keys), which is a per-key setting.

#### keyPause

Specifies the key code or key name of the key to be assigned to pause and resume in the in-play shortcut. Default is 19 (Pause). 
It takes precedence over [keyPauseX_Y](./keys), which is a per-key setting.

### Related pages
- [keyTitleBack](./dos-h0040-keyTitleBack) [:pencil:](./dos-h0040-keyTitleBack/_edit) Set shortcut key to return to title screen
- [Key type's specification](./keys)
- [Key code used in "KeyCtrl" attribute](./KeyCtrlCodeList)

### Changelog

|Version|Change details|
|----|----|
|[v50.1.0](./Changelog-latest#v5010-2026-08-29)|- Initial implementation (keyPause)|
|[v31.4.0](./Changelog-v31#v3140-2023-04-08)|- Support for specifying with [KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code) and abbreviations.|
|[v5.10.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.10.0)|- Initial implementation (keyRetry)|

| [<- finishView](dos-h0023-finishView) | **keyRetry / keyPause** | [keyTitleBack ->](dos-h0040-keyTitleBack) |
