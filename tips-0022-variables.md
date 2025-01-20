**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/tips-0022-variables)**

[<- Back to Tips Index](./tips-index)

# Convenience Variable Groups

- This section summarizes a set of variables that are useful for handling custom JS.

## Length

- In Dancing☆Onigiri (CW Edition), various key types appear.
- It is often better not to use a fixed value when specifying the position, especially since the horizontal length changes depending on the key type.

<img src="https://github.com/user-attachments/assets/e55c7760-1edf-4723-835f-9dbbf91d87dc" width="80%">

<img src="https://github.com/user-attachments/assets/6ff7732d-fe20-4343-96c9-5e465185b9e2" width="60%">

|Variables|Values|
|----|----|
|g_sWidth|Width of screen|
|g_sHeight|Height of screen|
|g_btnX(dx)|Distance from the left edge of the screen when the width of the screen exceeds 900px and an object with a width of 900px is centered. The argument can specify the adjustment width in px. The argument defaults to zero.|
|g_btnWidth(multi)|The width of the screen (up to 900px). The argument can be a percentage, `1/2` will be half of the screen width. The argument defaults to 1.|
|g_headerObj.playingWidth|Width when playing<br>(chart setting: effective when playingWidth is specified)|
|g_headerObj.playingX|X-axis correction value at play<br>(chart setting: effective when playingX is specified)|
|g_headerObj.playingHeight|Height when playing<br>(chart setting: effective when playingHeight is specified)|
|g_headerObj.playingY|Y-axis correction value at play<br>(chart setting: effective when playingY is specified)|
|g_headerObj.scAreaWidth|Width of shortcut area if shortcut key is different from normal<br>(chart setting: effective when scArea is specified)|

## Time Lapse

|Variables|Values|
|----|----|
|g_scoreObj.baseFrame|Number of elapsed frames. This number is not affected by Adjustment.|

## Chart information

- "scoreId" is a chart number. 

|Variables|Values|
|----|----|
|g_detailObj.toolDif[scoreId]|Difficulty of the chart|
|g_detailObj.playingFrameWithBlank[scoreId]|Playing time|
|g_detailObj.playingFrame[scoreId]|Playing time (except until the first arrow appears)|

## Judgment range

- See also [g_judgObj](https://github.com/cwtickle/danoniplus/wiki/obj-v0028-g_judgObj).

|Variables|Values|
|----|----|
|g_judgObj.arrow|Judgment range of arrows|
|g_judgObj.frz|Judgment range of freeze arrows|

## Related pages
- [playingX / playingY](dos-h0070-playingX) ([🔧](dos-s0007-viewControl)) X, Y coordinate of game display area
- [playingWidth / playingHeight](dos-h0071-playingWidth) ([🔧](dos-s0007-viewControl)) Width or height of game display area
- [scArea](dos-h0096-scArea) ([🔧](./dos-s0007-viewControl)) Shortcut key display width expansion setting
