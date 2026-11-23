**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos_setting)** 

| [< Gradation specification](./dos-c0001-gradation) | **Common setting file specification** | [CSS skin specification >](./AboutSkin) |

# Common setting file specification
- Common settings for works can be configured in `danoni_setting.js`.
- It is possible to separate common settings for each group. For details, please refer to the chart Header: [settingType](dos-h0056-settingType).
- If there is a corresponding chart settings, the value of the chart settings takes precedence.
- Since ver26.3.1, all items set here are defined as properties of g_presetObj.

## Configurable items

|Category|Settings|
|----|----|
|[Maker credits and basic settings](dos-s0001-makerInfo) [:pencil:](dos-s0001-makerInfo/_edit)|**tuning** (Charts maker)<br>**tuningUrl** (Charts maker's URI)<br>**autoSpread** (Automatic width expansion setting)<br>**autoMinWidth** (Minimum width setting)<br>**autoMinHeight** (Minimum height setting)<br>**heightVariable** (Variable screen window height setting)<br>**windowAlign** (window position)|
|[Custom file settings](dos-s0002-customFile) [:pencil:](dos-s0002-customFile/_edit)|**skinType** (Default skin)<br>**bgCanvasUse** (Setting whether to use Canvas data as background for default skin)<br>**customJs** (Default custom JS files)<br>**customCss** (Default custom CSS files)<br>**syncBackPath** (Setting the base directory for image paths used in background and mask motion)|
|[Gauge settings](dos-s0003-initialGauge) [:pencil:](dos-s0003-initialGauge/_edit)|**gauge** (Default Gauge Settings)<br>**gaugeCustom** (Default non-default gauge values)<br>**gaugeList** (Custom gauge list)<br>**excessiveJdgUse** (Default setting of excessive miss judgment)|
|[Freeze arrow setting](dos-s0004-frzArrow) [:pencil:](dos-s0004-frzArrow/_edit)|**frzColors** (Availability of freeze arrow default color set)<br>**frzScopeFromAC** (Setting the range of freeze-arrow colors to follow in response to arrow color change)<br>**frzStartjdgUse** (Freeze-arrow starting point determination setting)|
|[Default design and image settings](dos-s0005-defaultDesign) [:pencil:](dos-s0005-defaultDesign/_edit)|**customDesignUse** (Default design usage settings)<br>**imageSets** (Setting the default image set)<br>**overrideExtension** (Default image extension setting)<br>**customImageList** (List of images to be additionally specified)<br>**animationFillMode** (Default value of "animationFillMode" used for background and mask motion)|
|[Option Enable](dos-s0006-settingUse) [:pencil:](dos-s0006-settingUse/_edit)|**settingUse** (Option Enable Setting)|
|[Play screen control](dos-s0007-viewControl) [:pencil:](dos-s0007-viewControl/_edit)|**wordAutoReverse** (Automatic reversal control setting of lyrics during reverse)<br>**unStockCategories** (Set the type of data that is not retained before fade-in.)<br>**stockForceDelList** (Set pattern to not retain data before fade-in)<br>**scAreaWidth** (Shortcut key area width extension setting)<br>**playingLayout** (Play screen display layout)<br>**playingX / playingY** (X, Y coordinate of game display area)<br>**playingWidth / playingHeight** (Width or height of game display area)<br>**ringWidth** (Width of ring drawing area)|
|[Results data](dos-s0008-resultVals) [:pencil:](dos-s0008-resultVals/_edit)|**resultFormat** (Result data format settings)<br>**resultVals** (Custom group of variables for results data)<br>**resultValsView** (Custom variable image display settings for results data)|
|[Label text and message](dos-s0009-labelUpdate) [:pencil:](dos-s0009-labelUpdate/_edit)|**lblName** (Label text setting)<br>**msg** (On mouse text, confirmation message definition setting)<br> **lblRenames** (Setting whether or not the setting name can be overwritten)|
|[Definition of custom key types](dos-s0010-customKeys) [:pencil:](dos-s0010-customKeys/_edit)|**keysDataLocal** (Common definition of custom key types)<br>**keysDataLib** (Custom key definitions for libraries)|

## Changelog

|Version|Change details|
|----|----|
|[v26.3.1](Changelog-v26#v2631-2022-02-23)|- Integrate variable names used in the common configuration file into g_presetObj.|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|- Change common configuration files, implement split settings.（-> [settingType](dos-h0056-settingType)）|
|[v3.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.0.0)|- Initially implemented|

| [< Gradation specification](./dos-c0001-gradation) | **Common setting file specification** | [CSS skin specification >](./AboutSkin) |
