**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AboutCustomFunction)**

| [< Interrupt processing by custom js (skin js)](./AboutCustomJs) | **Custom functions specification** | [Colored objects specification >](./AboutColorObject) |

# Custom functions specification

<img width="100%" alt="danoniplus_hook_map_en" src="https://github.com/user-attachments/assets/65973faa-cb72-4d40-8ad5-f7fa66c485a8" />

## How to add a custom function (optional)
```javascript
function anotherCustomFunction() {

}
// Add anotherCustomFunction to the main frame-by-frame process
g_customJsObj.mainEnterFrame.push(anotherCustomFunction); 
```

## Overview
- Please see [Interrupt processing by custom js (skin js)](AboutCustomJs).  
We create a customizable range by interrupting an existing function.
- The custom function object has properties defined for each insertion location,  
function as an element of an array and executes that group of functions together when the insertion location is reached.
- The custom function object has properties defined for each insertion location, and the function is made to have the function as an element of an array, and when the insertion location is reached, the group of functions is executed together.

### Example of execution in the main program
```javascript
g_customJsObj.title.forEach(func => func());
// g_customJsObj.title = [customTitleInit, customTitleInit2];
```

## g_customJsObj
- This object stores functions defined in custom js.
Introduced in ver25.3.0, existing functions are also defined here.

|Property name|Description|Conventional function|Specifiable arguments|
|----|----|----|----|
|preTitle|Before displaying the title screen (initial)|-||
|title|After displaying the title screen (initial)|customTitleInit||
|titleEnterFrame|Title screen (process per frame)|customTitleInitEnterFrame||
|musicSelect|When changing music selection (only in music selection mode)|-|_musicIdxNum|
|dataMgt|Data management screen (initial)|-||
|precondition|Precondition screen (initial)|-||
|option|Setup screen (initial)|customOptionInit||
|difficulty|Setup screen (when selecting charts)|customSetDifficulty|_initFlg, _canLoadDifInfoFlg|
|settingsDisplay|Display screen (initial)|customSettingsDisplayInit||
|displayPreview|Display Preview|-|_parent, _playingWidth, _playingHeight|
|exSetting|Ex-Settings screen (initial)|-||
|helpOverlay|Initial Display of Detailed Help|-||
|helpPreview|Toggle Detailed Help Preview|-|_key, selected, { pvFrame, mainSprite, stepSprites, arrowSprites, playW, playH }|
|settingSummary|Settings Summary Display|-||
|keyconfig|Key configuration screen (initial)|customKeyConfigInit||
|preloading|At the start of loading|customPreloadingInit||
|loading|Loading screen|customLoadingInit||
|progress|Operation during sound source loading|customLoadingProgress|_event|
|main|Playing screen (initial)|customMainInit||
|preMakeArrow|Before the arrow is generated (after `g_attrObj` is defined)|-|_attrs, _arrowName, _name, _arrowCnt|
|preMakeFrzArrow|Before the freeze-arrow is generated (after `g_attrObj` is defined)|-|_attrs, _arrowName, _name, _arrowCnt|
|makeArrow|When generating arrows|-|_attrs, _arrowName, _name, _arrowCnt|
|makeFrzArrow|When generating freeze arrows|-|_attrs, _arrowName, _name, _arrowCnt|
|dummyArrow|When judging dummy arrows|customJudgeDummyArrow||
|dummyFrz|When judging dummy freeze-arrows|customJudgeDummyFrz||
|appearanceFilter|When the Appearance filter is active|-|_topNum, _bottomNum|
|judg_ii|When judging "Perfect"|customJudgeIi|_difFrame, _j|
|judg_shakin|When judging "Great"|customJudgeShakin|_difFrame, _j|
|judg_matari|When judging "Good"|customJudgeMatari|_difFrame, _j|
|judg_shobon|When judging "Bad"|customJudgeShobon|_difFrame, _j|
|judg_uwan|When judging "Miss"|customJudgeUwan|_difFrame, _j|
|judg_ring_ii|When judging "Perfect" (for ring notes)||_difFrame, _j|
|judg_ring_shakin|When judging "Great" (for ring notes)||_difFrame, _j|
|judg_ring_matari|When judging "Good" (for ring notes)||_difFrame, _j|
|judg_ring_shobon|When judging "Bad" (for ring notes)||_difFrame, _j|
|judg_ring_uwan|When judging "Miss" (for ring notes)||_difFrame, _j|
|judg_kita|When judging "O.K."|customJudgeKita|_difFrame, _j|
|judg_iknai|When judging "N.G."|customJudgeIknai|_difFrame, _j|
|judg_excessive|When judging "Excessive"|-|_difFrame, _j|
|judg_frzHit|When hitting normal freeze-arrows|-|_difFrame, _j|
|judg_dummyFrzHit|When hitting dummy freeze-arrows|-|_difFrame, _j|
|mainEnterFrame|Playing screen (process per frame)|customMainEnterFrame||
|mainBeforeFrameTimer|Playing screen (process per frame) \* Just before the timer goes off||{arrowCnts, frzCnts. dummyArrowCnts, dummyFrzCnts}|
|result|Result screen (initial)|customResultInit||
|resultEnterFrame|Result screen (process per frame)|customResultEnterFrame||

### Arguments that can be used at the time of judgment

|Argument name|Description|
|----|----|
|_difFrame|Number of frames from just timing (positive or negative)|
|_j|Lane number|

### Arguments available for g_customJsObj.musicSelect (When changing music selection)

|Argument name|Description|
|----|----|
|_musicIdxNum|Music id|

### Arguments available for g_customJsObj.difficulty (when selecting difficulty)

|Argument name|Description|
|----|----|
|_initFlg|Initial display flag|
|_canLoadDifInfoFlg|Flag to allow loading of initial chart information. If you don't want to initialize, set to `false`.|

### Arguments available for g_customJsObj.displayPreview

|Argument name|Description|
|----|----|
|_parent|The parent element of the preview in the Display settings|
|_playingWidth|Width of the game screen|
|_playingHeight|Height of the game screen|

### Arguments available for g_customJsObj.helpPreview

|Argument Name|Description|
|----|----|
|_key|Setting Name|
|_selected|Option Name|
|options.pvFrame|Mini-game Screen|
|options.mainSprite|Main sprite in the mini-game screen|
|options.stepSprites|Step sprites in the mini-game screen|
|options.arrowSprites|Arrow sprites in the mini-game screen|
|options.playW|Width of the mini-game screen|
|options.playH|Height of the mini-game screen|

### Arguments available for g_customJsObj.makeArrow / makeFrzArrow / preMakeArrow / preMakeFrzArrow

|Argument name|Description|
|----|----|
|_attrs|Arrow attributes. It has the following properties in object format: <br>　pos: Arrow type<br>　arrivalFrame: Number of arrival frames <br>　initY: Initial display position<br>　initBoostY: Additional initial display position when Motion is enabled<br>　motionFrame: Number of active animation frames|
|_arrowName|Id name of arrow created|
|_name|The type of arrow, either arrow or dummyArrow.|
|_arrowCnt|Sequential number of arrows created|

### Arguments available for g_customJsObj.appearanceFilter

|Argument name|Description|
|----|----|
|_topNum|The number of the mainSprite corresponding to the filter at the top.|
|_bottomNum|The number of the mainSprite corresponding to the filter at the bottom.|

### Arguments available for g_customJsObj.mainBeforeFrameTimer

|Argument name|Description|
|----|----|
|(object)|arrowCnts (number[]): Current final arrow count by lane <br>frzCnts (number[]): Current final freeze arrow count by lane <br>dummyArrowCnts (number[]): Current final dummy arrow count by lane <br>dummyFrzCnts (number[]): Current final number of dummy freeze arrows per lane|

## g_skinJsObj
- This object stores functions defined in skinJs.
Introduced in ver25.3.0, existing functions are also defined here.　　

|Property name|Description|Conventional function|
|----|----|----|
|title|Title screen (initial)|skinTitleInit|
|dataMgt|Data management screen (initial)||
|precondition|Precondition screen (initial)||
|option|Setup screen (initial)|skinOptionInit|
|settingsDisplay|Display screen (initial)|skinSettingsDisplayInit|
|exSetting|Ex-Settings screen (initial)||
|keyconfig|Key configuration screen (initial)|skinKeyConfigInit|
|preloading|At the start of loading|skinPreloadingInit|
|main|Playing screen (initial)|skinMainInit|
|result|Result screen (initial)|skinResultInit|

## 更新履歴

|Version|変更内容|
|----|----|
|[v52.2.1](./Changelog-latest#v5221-2026-11-08)|- Added a custom judgment function for ring notes<br>　(g_customJsObj.judg_ring_ii / judg_ring_shakin / judg_ring_matari / judg_ring_shobon / judg_ring_uwan)|
|[v52.0.0](./Changelog-latest#v5200-2026-11-01)|- Added custom functions related to the detailed help screen <br> (g_customJsObj.helpOverlay, helpPreview)|
|[v50.3.0](./Changelog-v50#v5030-2026-09-08)|- Added custom functions to the second half of each frame and the first half of arrow and freeze arrow generation in the gameplay screen <br>　(g_customJsObj.mainBeforeFrameTimer, g_customJsObj.preMakeArrow, g_customJsObj.preMakeFrzArrow)|
|[v50.2.0](./Changelog-v50#v5020-2026-09-02)|- Added interrupt processing for excessive judgment.<br>　(g_customJsObj.judg_excessive)|
|[v48.2.0](./Changelog-v48#v4820-2026-05-30)|- Added interrupt processing for display preview.<br>　(g_customJsObj.displayPreview)|
|[v48.0.0](./Changelog-v48#v4800-2026-05-17)|- Added lane numbers to evaluation-type custom functions.|
|[v45.5.0](./Changelog-v45#v4550-2026-03-05)|- Added interrupt handling for setting summary display.<br>　(g_customJsObj.settingSummary)|
|[v44.4.0](./Changelog-v44#v4440-2026-02-21)|- Added interrupt handling when changing the Appearance filter.<br>　(g_customJsObj.appearanceFilter)|
|[v41.0.0](./Changelog-v41#v4100-2025-04-12)|- Added interrupt processing for processing when changing music selection in music selection mode<br>　(g_customJsObj.musicSelect)|
|[v40.0.0](./Changelog-v40#v4000-2025-03-01)|- Added interrupt processing for precondition screens.<br>　(g_customJsObj.precondition)|
|[v39.5.0](./Changelog-v39#v3950-2025-02-15)|- Added interrupt processing for data management screens.<br>　(g_customJsObj.dataMgt)|
|[v39.0.0](./Changelog-v39#v3900-2025-02-01)|- Added interrupt processing for ex-settings screens.<br>　(g_customJsObj.exSetting)<br>- Added interrupt processing when generating arrow or freeze arrow.<br>　(g_customJsObj.makeArrow, makeFrzArrow)|
|[v31.7.0](./Changelog-v31#v3170-2023-05-03)|- Added interrupt processing for freeze arrow hits<br>　(g_customJsObj.judg_frzHit, judg_dummyFrzHit)|
|[v26.3.1](./Changelog-v26#v2631-2022-02-23)|- Changed to allow custom functions to be inserted before the title screen is displayed.<br>　(g_customJsObj.preTitle)|
|[v25.3.0](./Changelog-v25#v2530-2022-01-16)|- Updated custom function definitions.|

