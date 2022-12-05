**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0074-readyAnimationName)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Screen display and key Controls](dos_header#screen-display-and-key-controls)

| [<- readyAnimationFrame](dos-h0073-readyAnimationFrame) | **readyAnimationName** | [readyColor ->](dos-h0075-readyColor) |

## readyAnimationName
- "Ready?" text animation

### Usage
```
|readyAnimationName=upToDownFade|
```
### Overview
Specifies the name of the "Ready" display animation. The default is `leftToRightFade`.  
*The animation with the specified name must be specified separately in CSS.

### 関連項目
- [readyDelayFrame](dos-h0052-readyDelayFrame) [:pencil:](dos-h0052-readyDelayFrame/_edit) Number of delayed frames until "Ready?" text
- [readyAnimationFrame](dos-h0073-readyAnimationFrame) [:pencil:](dos-h0073-readyAnimationFrame/_edit) Number of animation frames for "Ready?" text
- [readyColor](dos-h0075-readyColor) [:pencil:](dos-h0075-readyColor/_edit) First color setting for "Ready?" text
- [readyHtml](dos-h0080-readyHtml) [:pencil:](dos-h0080-readyHtml/_edit) Text setting for "Ready?" text

### Changelog

|Version|Change details|
|----|----|
|[v16.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v16.3.0)|- Initial implementation|

| [<- readyAnimationFrame](dos-h0073-readyAnimationFrame) | **readyAnimationName** | [readyColor ->](dos-h0075-readyColor) |
