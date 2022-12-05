**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0080-readyHtml)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Screen display and key Controls](dos_header#screen-display-and-key-controls)

| [<- readyColor](dos-h0075-readyColor) | **readyHtml** | [finishView ->](dos-h0023-finishView) |

## readyHtml
- Text setting for "Ready?" text

### Usage
```
|readyHtml=<span style="color:#ff9999">Start!</span>|
```
### Overview
This setting overrides the text and style of the "Ready?" display and allows HTML tags to be used.
This setting will remove the CSS style from the text over the "Ready?" text. 
Note that animation is a separate setting. Please refer to the related section.

### Related pages
- [readyDelayFrame](dos-h0052-readyDelayFrame) [:pencil:](dos-h0052-readyDelayFrame/_edit) Number of delayed frames until "Ready?" text
- [readyAnimationFrame](dos-h0073-readyAnimationFrame) [:pencil:](dos-h0073-readyAnimationFrame/_edit) Number of animation frames for "Ready?" text
- [readyAnimationName](dos-h0074-readyAnimationName) [:pencil:](dos-h0074-readyAnimationName/_edit) "Ready?" text animation
- [readyColor](dos-h0075-readyColor) [:pencil:](dos-h0075-readyColor/_edit) First color setting for "Ready?" text

### Changelog

|Version|Change details|
|----|----|
|[v19.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v19.3.0)|- Initial implementation|

| [<- readyColor](dos-h0075-readyColor) | **readyHtml** | [finishView ->](dos-h0023-finishView) |