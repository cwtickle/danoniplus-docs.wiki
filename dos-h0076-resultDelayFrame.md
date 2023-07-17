**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0076-resultDelayFrame)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- masktitleButton](dos-h0043-masktitleButton) | **resultDelayFrame** | [maskresultButton ->](dos-h0044-maskresultButton) |

## resultDelayFrame
- Number of delay frames until CLEARED/FAILED is displayed

### Usage
```
|resultDelayFrame=1000|
```
### Overview
Specifies the number of frames to delay the display of "CLEARED" and "FAILED" in the results display. 
The default is 0 frames. 
Like "readyDelayFrame", it uses the CSS `animationDelay` attribute, but if this is not specified, the attribute is not assigned.  
Also, if the animation ends in the middle of a frame, it is treated as a 0 frame regardless of whether this setting is present or not.

### Related pages
- [readyDelayFrame](dos-h0052-readyDelayFrame) [:pencil:](dos-h0052-readyDelayFrame/_edit) Number of delayed frames until "Ready?" text
- [**customJs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) Specify custom js file

### Changelog

|Version|変更内容|
|----|----|
|[v16.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v16.4.0)|- Initial implementation|

| [<- masktitleButton](dos-h0043-masktitleButton) | **resultDelayFrame** | [maskresultButton ->](dos-h0044-maskresultButton) |
