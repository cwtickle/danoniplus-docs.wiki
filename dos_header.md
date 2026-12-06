**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos_header)** 

| [< Structure of Release Information](./AboutReleaseInfo) || **Chart settings specification** | [Chart body specification >](./dos_score) |

# Chart settings specification
(🔧)[Common setting](dos_setting) available / (🌎)Multilingual support / (◇)Setting by chart / (◆)Split format by chart  
Settings that are frequently used or may be used at key points are bolded. 

## 🎶 Music &amp; chart information
- [**musicTitle**](dos-h0001-musicTitle) (🌎) [:pencil:](dos-h0001-musicTitle/_edit) Music and artist information
- [**difData**](dos-h0002-difData) ([🔧](dos-s0003-initialGauge), ◇) [:pencil:](dos-h0002-difData/_edit) Chart information 
- [packageName](dos-h0101-packageName) [:pencil:](dos-h0101-packageName/_edit) Setting music selection mode and package name
- [dosNo](dos-h0098-dosNo) (◇) [:pencil:](dos-h0098-dosNo/_edit) Set chart file number and chart number assigned to chart
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) Music file locations setting
- [musicNo](dos-h0012-musicNo) (◇) [:pencil:](dos-h0012-musicNo/_edit) Associating music files with charts
- [musicGroup](dos-h0102-musicGroup) [:pencil:](dos-h0102-musicGroup/_edit) Music group setting in music selection mode
- [musicFolder](dos-h0013-musicFolder) [:pencil:](dos-h0013-musicFolder/_edit) Music file directory location
- [ringSound](dos-h0107-ringSound) [:pencil:](dos-h0107-ringSound/_edit) Settings for sound effects applied to ring sounds (overriding the default sounds)
- [dummyId](dos-h0042-dummyId) (◇) [:pencil:](dos-h0042-dummyId/_edit) Specify chart number to assign to dummy chart
- [scoreIdOrder](dos-h0108-scoreIdOrder) (◇) [:pencil:](dos-h0108-scoreIdOrder/_edit) Display order setting of charts
- [difColor](./dos-h0104-difColor) [:pencil:](./dos-h0104-difColor/_edit) Color settings by difficulty level for the music selection screen
- [difCustomLink](./dos-h0105-difCustomLink) [:pencil:](./dos-h0105-difCustomLink/_edit) Configuring the URL linked from the chart on the music selection screen

## ⏳ Play time control &amp; music position adjustment
- [startFrame](dos-h0005-startFrame) (◇) [:pencil:](dos-h0005-startFrame/_edit) Number of frames to start playing
- [blankFrame](dos-h0006-blankFrame) [:pencil:](dos-h0006-blankFrame/_edit) Number of blank frames until the start of the music
- [**endFrame**](dos-h0007-endFrame) (◇) [:pencil:](dos-h0007-endFrame/_edit) Number of frames out of play
- [**fadeFrame**](dos-h0008-fadeFrame) (◇) [:pencil:](dos-h0008-fadeFrame/_edit) Number of fade-out start frames
- [**adjustment**](dos-h0009-adjustment) (◇) [:pencil:](dos-h0009-adjustment/_edit) Initial adjustment of chart position
- [**playbackRate**](dos-h0010-playbackRate) [:pencil:](dos-h0010-playbackRate/_edit) Music playback speed (mainly for test play)
- [unStockCategory](dos-h0084-unStockCategory) ([🔧](dos-s0007-viewControl)) [:pencil:](dos-h0084-unStockCategory/_edit) List of types that do not retain data before fade-in
- [word/back/maskStockForceDel](dos-h0085-stockForceDel) ([🔧](dos-s0007-viewControl)) [:pencil:](dos-h0085-stockForceDel/_edit) Set pattern to not retain data before fade-in

## 🛠 Initial settings in settings screen
- [minSpeed](dos-h0015-minSpeed) [:pencil:](dos-h0015-minSpeed/_edit) Minimum speed that can be set
- [maxSpeed](dos-h0016-maxSpeed) [:pencil:](dos-h0016-maxSpeed/_edit) Maximum speed that can be set
- [difSelectorUse](dos-h0051-difSelectorUse) [:pencil:](dos-h0051-difSelectorUse/_edit) Enable/disable chart selection selector
- [scoreDetailUse (chartDetailUse)](dos-h0060-scoreDetailUse) (🌎) [:pencil:](dos-h0060-scoreDetailUse/_edit) Enable/disable chart details display
- [**settingUse**](dos-h0035-settingUse) ([🔧](dos-s0006-settingUse)) [:pencil:](dos-h0035-settingUse/_edit) Availability of configuration items
   - motionUse, scrollUse, shuffleUse, ... etc
- [displayUse](dos-h0057-displayUse) ([🔧](dos-s0006-settingUse)) [:pencil:](dos-h0057-displayUse/_edit) Availability of Display item, initial value setting
   - stepZoneUse, judgmentUse, fastSlowUse, ... etc
- [displayWindowUse / exSettingWindowUse](./dos-h0106-displayWindowUse) [:pencil:](./dos-h0106-displayWindowUse/_edit) Settings to hide the Display screen and Ex-Settings screen
- [displayChainOFF](dos-h0064-displayChainOFF) [:pencil:](dos-h0064-displayChainOFF/_edit) Linkage OFF setting of Display item
   - backgroundChainOFF, arrowEffectChainOFF, specialChainOFF, ... etc
- [transKeyUse](dos-h0024-transKeyUse) (◇) [:pencil:](dos-h0024-transKeyUse/_edit) Availability of another key mode
- [keyGroupOrder](dos-h0092-keyGroupOrder) (◇) [:pencil:](dos-h0092-keyGroupOrder/_edit) Setting of partial key type groups that can be configured in Key Config
- [**customFont**](dos-h0020-customFont) [:pencil:](dos-h0020-customFont/_edit) General screen fonts
- [**customGauge**](dos-h0053-customGauge) ([🔧](dos-s0003-initialGauge), ◆) [:pencil:](dos-h0053-customGauge/_edit) Custom Gauge Settings
- [**gaugeX**](dos-h0022-gaugeX) ([🔧](dos-s0003-initialGauge), ◇, ◆) [:pencil:](dos-h0022-gaugeX/_edit) Gauge Setting Details
   - gaugeEasy, gaugeHard, gaugeLight, ... etc
- [colorDataType](dos-h0046-colorDataType) [:pencil:](dos-h0046-colorDataType/_edit) Color change past compatibility setting
- [colorCdPaddingUse](dos-h0047-colorCdPaddingUse) [:pencil:](dos-h0047-colorCdPaddingUse/_edit) Zero padding for initial arrow color and freeze-arrow color

## ⏯ Initial settings during play
### Arrow and freeze arrow color settings
- [**setColor**](dos-h0003-setColor) (◆) [:pencil:](dos-h0003-setColor/_edit) Initial color setting of arrows (frames) for each color group
- [**frzColor**](dos-h0004-frzColor) (◆) [:pencil:](dos-h0004-frzColor/_edit) Initial color settings for freeze-arrows for each color group
- [setShadowColor](dos-h0041-setShadowColor) (◆) [:pencil:](dos-h0041-setShadowColor/_edit) Fill settings and color settings for the inside of the arrow
- [frzShadowColor](dos-h0062-frzShadowColor) (◆) [:pencil:](dos-h0062-frzShadowColor/_edit) Fill and color settings for the inside of the freeze-arrow
- [**defaultColorgrd**](dos-h0061-defaultColorgrd) [:pencil:](dos-h0061-defaultColorgrd/_edit) Automatic gradient setting
- [defaultFrzColorUse](dos-h0063-defaultFrzColorUse) ([🔧](dos-s0004-frzArrow)) [:pencil:](dos-h0063-defaultFrzColorUse/_edit) Whether to use the default set when the initial color of the freeze arrow is unspecified
- [frzScopeFromAC](dos-h0088-frzScopeFromAC) ([🔧](dos-s0004-frzArrow)) [:pencil:](dos-h0088-frzScopeFromAC/_edit) Setting the range within which the arrow color change is automatically applied to the freeze-arrow color change

### Setting the play screen position
- [playingX / playingY](dos-h0070-playingX) ([🔧](dos-s0007-viewControl)) [:pencil:](dos-h0070-playingX/_edit) X, Y coordinate of game display area
- [playingWidth / playingHeight / ringWidth](dos-h0071-playingWidth) ([🔧](dos-s0007-viewControl)) [:pencil:](dos-h0071-playingWidth/_edit) Width or height of game display area, and the width of the ring drawing area
- [customCreditWidth](dos-h0083-customCreditWidth) [:pencil:](dos-h0071-playingWidth/_edit) Width of custom credit area
- [scArea](dos-h0096-scArea) ([🔧](./dos-s0007-viewControl)) [:pencil:](dos-h0096-scArea/_edit) Shortcut key display width expansion setting
- [stepY](dos-h0014-stepY) [:pencil:](dos-h0014-stepY/_edit) Y coordinate position of step zone
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) Difference from the current Y coordinate position of the step zone (bottom)
- [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](dos-h0058-jdgY) [:pencil:](dos-h0058-jdgY/_edit) X/Y coordinate position of judgment character and shortcut area
- [jdgPosReset](dos-h0065-jdgPosReset) [:pencil:](dos-h0065-jdgPosReset/_edit) Reset judgment character position setting (when Background:OFF)
- [bottomWordSet](dos-h0059-bottomWordSet) [:pencil:](dos-h0059-bottomWordSet/_edit) Setting to link the bottom lyric display position to the step zone position
- [wordAutoReverse](dos-h0069-wordAutoReverse) ([🔧](dos-s0007-viewControl)) [:pencil:](dos-h0069-wordAutoReverse/_edit) Setting for conditional reversal of lyrics display at reverse
- [stretchYRate](dos-h0103-stretchYRate) [:pencil:](dos-h0103-stretchYRate/_edit) Arrow Drawing Time Extension Settings

### Life gauge and judgment related settings
- [maxLifeVal](dos-h0045-maxLifeVal) [:pencil:](dos-h0045-maxLifeVal/_edit) Maximum life value
- [frzStartjdgUse](dos-h0037-frzStartjdgUse) ([🔧](dos-s0004-frzArrow)) [:pencil:](dos-h0037-frzStartjdgUse/_edit) Freeze-arrow starting point judgment setting
- [frzAttempt](dos-h0038-frzAttempt) [:pencil:](dos-h0038-frzAttempt/_edit) Number of frames allowed for freeze-arrow hit
- [excessiveJdgUse](dos-h0093-excessiveJdgUse) ([🔧](dos-s0003-initialGauge)) [:pencil:](dos-h0093-excessiveJdgUse/_edit) Excessive miss judgment setting

### Screen display and key Controls
- [readyDelayFrame](dos-h0052-readyDelayFrame) [:pencil:](dos-h0052-readyDelayFrame/_edit) Number of delayed frames until "Ready?" text
- [readyAnimationFrame](dos-h0073-readyAnimationFrame) [:pencil:](dos-h0073-readyAnimationFrame/_edit) Number of animation frames for "Ready?" text
- [readyAnimationName](dos-h0074-readyAnimationName) [:pencil:](dos-h0074-readyAnimationName/_edit) "Ready?" text animation
- [readyColor](dos-h0075-readyColor) [:pencil:](dos-h0075-readyColor/_edit) First color setting for "Ready?" text
- [readyHtml](dos-h0080-readyHtml) [:pencil:](dos-h0080-readyHtml/_edit) Text setting for "Ready?" text
- [finishView](dos-h0023-finishView) [:pencil:](dos-h0023-finishView/_edit) Full Combo Staging
- [keyRetry / keyPause](dos-h0039-keyRetry) [:pencil:](dos-h0039-keyRetry/_edit) Setting shortcut keys for retries or pause
- [keyTitleBack](dos-h0040-keyTitleBack) [:pencil:](dos-h0040-keyTitleBack/_edit) Setting shortcut key to return to title screen

## ⚓️ Initial settings for title and result screens
- [**commentVal / commentVal*N***](dos-h0066-commentVal) (🌎) [:pencil:](dos-h0066-commentVal/_edit) Setting comments to be displayed on the title screen
- [commentAutoBr](dos-h0067-commentAutoBr) [:pencil:](dos-h0067-commentAutoBr/_edit) Setting to automatically insert line break tags when displaying comments
- [commentExternal](dos-h0068-commentExternal) [:pencil:](dos-h0068-commentExternal/_edit) Setting to place comments outside of the body
- [masktitleButton](dos-h0043-masktitleButton) [:pencil:](dos-h0043-masktitleButton/_edit) Enable/disable a set of buttons on the title screen
- [resultDelayFrame](dos-h0076-resultDelayFrame) [:pencil:](dos-h0076-readyDelayFrame/_edit) Number of delay frames until CLEARED/FAILED is displayed
- [maskresultButton](dos-h0044-maskresultButton) [:pencil:](dos-h0044-maskresultButton/_edit) Enable/disable a group of buttons on result screen
- [resultMotionSet](dos-h0048-resultMotionSet) [:pencil:](dos-h0048-resultMotionSet/_edit) ON/OFF setting of result motion
- [**resultFormat**](dos-h0072-resultFormat) ([🔧](dos-s0008-resultVals)) [:pencil:](dos-h0072-resultFormat/_edit) Result data Format setting
- [resultValsView](dos-h0095-resultValsView) ([🔧](dos-s0008-resultVals)) [:pencil:](dos-h0095-resultValsView/_edit) Custom variable image display settings for results data

## 🏙 Importing custom data
- [**customJs**](dos-h0019-customjs) ([🔧](dos-s0002-customFile), 🌎) [:pencil:](dos-h0019-customjs/_edit) Specify custom js file
- [customCss](dos-h0086-customcss) ([🔧](dos-s0002-customFile), 🌎) [:pencil:](dos-h0086-customcss/_edit) Specify custom css file
- [**preloadImages**](dos-h0021-preloadImages) [:pencil:](dos-h0021-preloadImages/_edit) Preload image file settings
- [**autoPreload**](dos-h0055-autoPreload) [:pencil:](dos-h0055-autoPreload/_edit) Auto loading settings for image files
- [**skinType**](dos-h0054-skinType) ([🔧](dos-s0002-customFile)) [:pencil:](dos-h0054-skinType/_edit) Skin setting
- [bgCanvasUse](dos-h0094-bgCanvasUse) ([🔧](dos-s0002-customFile)) [:pencil:](dos-h0094-bgCanvasUse/_edit) Setting whether to use Canvas data as background for default skin
- [**settingType**](dos-h0056-settingType) [:pencil:](dos-h0056-settingType/_edit) Common setting name
- [imgType](dos-h0082-imgType) ([🔧](dos-s0005-defaultDesign)) [:pencil:](dos-h0082-imgType/_edit) Basic image set names and settings for arrows, freeze arrows, etc.
- [baseBright](dos-h0081-baseBright) [:pencil:](dos-h0081-baseBright/_edit) Lightness/darkness status of background
- [syncBackPath](dos-h0087-syncBackPath) ([🔧](dos-s0002-customFile)) [:pencil:](dos-h0087-syncBackPath/_edit) Setting the reference basis directory for images used in background and mask motion

## 🍂 Use of default design
- [**customTitleUse**](dos-h0025-customTitleUse) ([🔧](dos-s0005-defaultDesign)) [:pencil:](dos-h0025-customTitleUse/_edit) Title characters
- [customTitleArrowUse](dos-h0026-customTitleArrowUse) ([🔧](dos-s0005-defaultDesign)) [:pencil:](dos-h0026-customTitleArrowUse/_edit) Title background arrow
- [customTitleAnimationUse](dos-h0078-customTitleAnimationUse) ([🔧](dos-s0005-defaultDesign)) [:pencil:](dos-h0078-customTitleAnimationUse/_edit) Title animation setting
- [customBackUse](dos-h0027-customBackUse) ([🔧](dos-s0005-defaultDesign)) [:pencil:](dos-h0027-customBackUse/_edit) Background (except for play screen)
- [customBackMainUse](dos-h0028-customBackMainUse) ([🔧](dos-s0005-defaultDesign)) [:pencil:](dos-h0028-customBackMainUse/_edit) Background (play screen)
- [customReadyUse](dos-h0029-customReadyUse) ([🔧](dos-s0005-defaultDesign)) [:pencil:](dos-h0029-customReadyUse/_edit) Play Direction at start

## 🌟 Title text effect (default design) 
- [**titleSize**](dos-h0030-titlesize) (🌎) [:pencil:](dos-h0030-titlesize/_edit) Title character's font size
- [**titleFont**](dos-h0031-titlefont) (🌎) [:pencil:](dos-h0031-titlefont/_edit) Font setting for title character
- [titlegrd / titleArrowgrd](dos-h0032-titlegrd) (🌎) [:pencil:](dos-h0032-titlegrd/_edit) Gradient settings for title text and background arrows in title screen
- [titlePos](dos-h0033-titlepos) (🌎) [:pencil:](dos-h0033-titlepos/_edit) Set X, Y coordinate position of title character
- [**titleLineHeight**](dos-h0034-titlelineheight) (🌎) [:pencil:](dos-h0034-titlelineheight/_edit) Line spacing size for multiple lines of title text
- [**titleAnimation**](dos-h0077-titleanimation)  (🌎)[:pencil:](dos-h0077-titleanimation/_edit) Title animation setting
- [titleAnimationClass](dos-h0079-titleanimationclass)  (🌎)[:pencil:](dos-h0079-titleanimationclass/_edit) Title animation class setting
- [titleArrowName](dos-h0099-titleArrowName) [:pencil:](dos-h0099-titleArrowName/_edit) Title background arrow's type

## 📋 Game window and credits
- [**autoSpread**](dos-h0089-autoSpread) ([🔧](dos-s0001-makerInfo)) [:pencil:](dos-h0089-autoSpread/_edit) Automatic width expansion setting
- [**windowWidth**](dos-h0090-windowWidth) ([🔧](dos-s0001-makerInfo)) [:pencil:](dos-h0090-windowWidth/_edit) Screen window width
- [windowHeight](dos-h0097-windowHeight) ([🔧](dos-s0001-makerInfo)) [:pencil:](dos-h0097-windowHeight/_edit) Screen window height
- [heightVariable](dos-h0100-heightVariable) ([🔧](dos-s0001-makerInfo)) [:pencil:](dos-h0100-heightVariable/_edit) Variable screen window height setting
- [**windowAlign**](dos-h0091-windowAlign) ([🔧](dos-s0001-makerInfo)) [:pencil:](dos-h0091-windowAlign/_edit) Screen window position
- [**tuning**](dos-h0017-tuning) ([🔧](dos-s0001-makerInfo), 🌎) [:pencil:](dos-h0017-tuning/_edit) Maker Credits
- [**makerView**](dos-h0050-makerView) [:pencil:](dos-h0050-makerView/_edit) Display setting of maker's name by chart 
- [**hashTag**](dos-h0018-hashTag) [:pencil:](dos-h0018-hashTag/_edit) Hash Tag
- [releaseDate](dos-h0036-releaseDate) [:pencil:](dos-h0036-releaseDate/_edit) Work release date


| [< Structure of Release Information](./AboutReleaseInfo) || **Chart settings specification** | [Chart body specification >](./dos_score) |
