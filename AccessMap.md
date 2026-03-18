**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AccessMap)** 

| [< Top page](./home) || **Access Map by Usage** | [About game system >](./AboutGameSystem) |

# Access Map by Usage

## Playing Dancing☆Onigiri
### Learn how to play
- [About game system](./AboutGameSystem) / [Shortcuts](./Shortcut)

### Learn about Dancing☆Onigiri's key types

|Type|Corresponding key types|
|----|----|
|[Fingering](AboutKeys-fingering)|[5key](AboutKeys-fingering#5key) / [12key](AboutKeys-fingering#12key) / [14key](AboutKeys-fingering#14key) / [11ikey](AboutKeys-fingering#11ikey) / [17key](AboutKeys-fingering#17key) / [23key](AboutKeys-fingering#23key)|
|[Balance](AboutKeys-balance)|[7key](AboutKeys-balance#7key) / [9Akey[DoublePlay]](AboutKeys-balance#9akey-DoublePlay) / [9Bkey](AboutKeys-balance#9bkey) / [7ikey](AboutKeys-balance#7ikey) / [9ikey](AboutKeys-balance#9ikey)|
|[Finger-moving](AboutKeys-finger-movement)|[11key](AboutKeys-finger-movement#11key) / [11Lkey](AboutKeys-finger-movement#11lkey) / [13key[TriplePlay]](AboutKeys-finger-movement#13key-TriplePlay) / [15Akey](AboutKeys-finger-movement#15akey) / [15Bkey](AboutKeys-finger-movement#15Bkey) / [14ikey](AboutKeys-finger-movement#14ikey) / [16ikey](AboutKeys-finger-movement#16ikey)|
|[Scratch](AboutKeys-scratch)|[8key](AboutKeys-scratch#8key) / [11Wkey](AboutKeys-scratch#11wkey)|
|[Original](AboutKeys-customKeys)|(Various Keys)|
|excepting *Dancing Onigiri*|[Punching◇Panels](https://github.com/cwtickle/punching-panels) / Kirizma|
|Others|[Another key mode](AnotherKeysMode)|

### Playing Works (external website)
- [Dancing☆Onigiri Site List](https://cw7.sakura.ne.jp/danonidb/) / [Dancing☆Onigiri Works List](https://cw7.sakura.ne.jp/lst/)  
- [Dancing☆Onigiri difficulty level chart for.js](http://dodl4.g3.xrea.com/) / [Key types database for *Taken*](https://apoi108.sakura.ne.jp/danoni/ta/)

## Learn and update the latest features
### Learn the status of recent updates
- [Changelog](./Changelog-latest) / [Security Policy](./SecurityPolicy)

### Learn how to upgrade
- [How to upgrade](./HowToUpdate) / [Migration Guide](./MigrationGuide)

### Learn about defects in past versions
- [Defect information for unsupported versions](./DeprecatedVersionBugs)

## Making Dancing☆Onigiri
### Learn how to make and publish
- How to make chart overview ([Original](./HowtoMake) / [Use Preview site](./HowToUsePreview-Example))
- [Overview of creating charts (Using Editor)](https://github.com/superkuppabros/danoni-editor/wiki/Overview) / [Quick Guide to Operation](https://github.com/superkuppabros/danoni-editor/wiki/Quick-Guide-to-Operation)
- [How to publish your work data on the Web](./HowToFileUpload)
- [Source hierarchy](./AboutSource) / [How to use "Dancing☆Onigiri Preview"](./HowToUsePreview)

### Learn about the playback delay of sound sources
- [Audio Specification](./Audio) / [The Dan-Oni-Js music data conversion tool](https://github.com/suzme/danoni-base64)

### Learn how to add effects, lyrics, and backgrounds to your work
- [Screen effects specification](dos_effect)
    - [Speed change](./dos-e0001-speedData) / [Color change](./dos-e0002-ncolorData) / [Lyrics display](./dos-e0003-wordData)
    - [Background and mask motion](./dos-e0004-animationData) / [Arrow and freeze-arrow motion](./dos-e0005-motionData)

### Learn about prohibited characters
- [Special characters specification](./SpecialCharacters)

### Learn about customizing various settings in the work
- [Chart settings specification](dos_header) / [Common setting file specification](dos_setting) / [CSS skin specification](AboutSkin)

|Type of use|Main settings|
|----|----|
|Music &amp; chart information|[musicTitle](dos-h0001-musicTitle) (Music and artist information)<br>[difData](dos-h0002-difData) (Chart information)<br>[musicUrl](dos-h0011-musicUrl) (Music file locations setting)|
|Play time control &amp; music position adjustment|[endFrame](dos-h0007-endFrame) (Number of frames out of play)<br>[fadeFrame](dos-h0008-fadeFrame) (Number of fade-out start frames)<br>[adjustment](dos-h0009-adjustment) (Initial adjustment of chart position)<br>[playbackRate](dos-h0010-playbackRate) (Music playback speed (mainly for test play))|
|Initial settings in settings screen|[settingUse](dos-h0035-settingUse) / [displayUse](dos-h0057-displayUse) (Availability of configuration items)<br>[customGauge](dos-h0053-customGauge) (Custom gauge settings)<br>[gaugeX](dos-h0022-gaugeX) (Gauge setting details)|
|Initial settings during play<br>(Arrow and freeze arrow color settings)|[setColor](dos-h0003-setColor) (Initial color setting of arrows (frames) for each color group)<br>[frzColor](dos-h0004-frzColor) (Initial color settings for freeze-arrows for each color group)<br>[defaultColorgrd](dos-h0061-defaultColorgrd) (Automatic gradient setting)<br>[Gradation specification](dos-c0001-gradation)<br>[defaultFrzColorUse](dos-h0063-defaultFrzColorUse) (Whether to use the default set when the initial color of the freeze arrow is unspecified)|
|(Setting the play screen position)|[stepY](dos-h0014-stepY) / [stepYR](dos-h0049-stepYR) (Position of step zone)<br>[arrowJdgY / frzJdgY](dos-h0058-jdgY) (Y coordinate position of judgment character)<br> [jdgPosReset](dos-h0065-jdgPosReset) (Reset judgment character position setting (when Background:OFF))<br>[bottomWordSet](dos-h0059-bottomWordSet) (Setting to link the bottom lyric display position to the step zone position)|
|(Judgment related settings)|[frzStartjdgUse](dos-h0037-frzStartjdgUse) (Freeze-arrow starting point judgment setting)<br>[frzAttempt](dos-h0038-frzAttempt) (Number of frames allowed for freeze-arrow hit)|
|(Screen display)|[readyDelayFrame](dos-h0052-readyDelayFrame) / [readyAnimationFrame](dos-h0073-readyAnimationFrame) / [readyAnimationName](dos-h0074-readyAnimationName) / <br>[readyColor](dos-h0075-readyColor) / [readyHtml](dos-h0080-readyHtml) (Various settings for characters at the start of play)<br>[finishView](dos-h0023-finishView) (Full combo staging)|
|Initial settings for title and result screens|[commentVal / commentValJa / commentValEn](dos-h0066-commentVal) (Setting comments)<br>[commentExternal](dos-h0068-commentExternal) (Setting to place comments outside of the body)<br>[resultDelayFrame](dos-h0076-resultDelayFrame) (Number of delay frames until CLEARED/FAILED is displayed)<br>[resultFormat](dos-h0072-resultFormat) (Result data format setting)|
|Title text effect (default design)|[titleSize](dos-h0030-titlesize) (Title character's font size)<br>[titleFont](dos-h0031-titlefont) (Font setting for title character)<br>[titlegrd / titleArrowgrd](dos-h0032-titlegrd) (Gradient settings for title text and background arrows in title screen)<br>[titlePos](dos-h0033-titlepos) (Set X, Y coordinate position of title character)<br>[titleAnimation](dos-h0077-titleanimation) (Title animation setting)|
|Credits|[tuning](dos-h0017-tuning) (Maker Credits)<br>[makerView](dos-h0050-makerView) (Display setting of maker's name by chart)<br>[hashTag](dos-h0018-hashTag) (Hash tag) / [releaseDate](dos-h0036-releaseDate) (Work release date)|

### Create your own custom key type
- [Key type's specification](keys) / [Custom key types template](tips-0004-extrakeys) / [Colored object specifications](AboutColorObject)
- [Key types change](./dos-e0006-keychData) / [Example of implementation of a key types change work](./tips-0009-key-types-change)

### Create tricks that cannot be done in the normal setup (for advanced users, concept only)
- [Interrupt processing by custom js (skin js)](./AboutCustomJs) / [Custom functions specification](./AboutCustomFunction)
- [Get started the custom-JS](tips-0020-firststep-customjs) / [Object hierarchy and insertion of labels and buttons](tips-0021-object-layer)
- [Object hierarchy](./DOM) / [Pseudo-frame processing specification](./AboutFrameProcessing) / [Judgment specification](./AboutJudgment)
- [Local storage specification](LocalStorage) / [Velocity change &amp; Motions](SpeedChange)
- [ID Reference](IdReferenceIndex)

### Learn how to deal with warnings
- [Runtime Error List](./ErrorList)

| [< Top page](./home) || **Access Map by Usage** | [About game system >](./AboutGameSystem) |
