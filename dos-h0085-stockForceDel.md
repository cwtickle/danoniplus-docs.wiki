**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0085-stockForceDel)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Play time control & music position adjustment](dos_header#-play-time-control--music-position-adjustment)

| [<- unStockCategory](dos-h0084-unStockCategory) | **stockForceDel** || [minSpeed ->](dos-h0015-minSpeed) |

## wordStockForceDel / backStockForceDel / maskStockForceDel
- Set pattern to not retain data before fade-in
- **Common settings -> [g_presetObj.stockForceDelList](dos-s0007-viewControl)**

### Usage
```
|wordStockForceDel=|         // Unspecified, no exclusion criteria
|backStockForceDel=fade|     // Animations such as "leftToRightFade" and "fadeout" are excluded
|maskStockForceDel=fade,disappear|
```
- Alphabetic characters must be specified in lowercase.

### Overview
Starting with ver 25.0.0, the format has been changed to a format that, in principle, retains the data before the fade-in when the fade-in occurs, and displays that data at the same time when play begins. 
However, depending on the work, there may be cases where you do not want to display the fade-out as it is, such as when a CSS animation is used for the fade-out. 
The [unStockCategory](dos-h0084-unStockCategory) disables all settings, but this setting allows you to specify which patterns are excluded for each type.

|Type|Disable Pattern Target|
|----|----|
|word|Lyrics display unit|
|back, mask|Animation name|

In the above example, if back_data or mask_data contains strings such as "fade", "Fade", or "FADE" in the animation name immediately before the fade-in, the entire hierarchy is excluded from the display.
(Other parts of the animation will be displayed as is.)

It is possible to overlay with common setting files.

### Related pages
- [unStockCategory](dos-h0084-unStockCategory) [:pencil:](dos-h0084-unStockCategory/_edit) List of types that do not retain data before fade-in
- [Common setting file specification](dos_setting) > [Play screen control](dos-s0007-viewControl)

### Changelog

|Version|Change details|
|----|----|
|[v25.0.0](Changelog-v25#v2500-2022-01-04)|- Initial implementation|

| [<- unStockCategory](dos-h0084-unStockCategory) | **stockForceDel** || [minSpeed ->](dos-h0015-minSpeed) |
