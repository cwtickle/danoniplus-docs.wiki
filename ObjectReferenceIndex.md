**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/ObjectReferenceIndex)**

| [< ID Reference](./IdReferenceIndex) | **Object Reference** | [Object hierarchy >](./DOM) |

# Object Reference

* Base Version: **[v48.5.1](./Changelog-latest#v4851-2026-06-15)**

> This document covers the major objects and functions available via custom JS (through `g_customJsObj`). In principle, internal-only processes are omitted.

-> Click [[here](ObjectReferenceIndex-v41)](./ObjectReferenceIndex-v41) for older page versions.

---

## Key Objects

### Game Data

* [[g_rootObj](./obj-v0001-g_rootObj)](./obj-v0001-g_rootObj) — Raw chart data (dos data)
* **[[g_headerObj](./obj-v0002-g_headerObj)](./obj-v0002-g_headerObj)** — Configuration values after parsing the chart header
* **[[g_keyObj](./obj-v0003-g_keyObj)](./obj-v0003-g_keyObj)** — Key definitions (patterns, placements, colors, shuffle groups, etc.)
* **[[g_stateObj](./obj-v0004-g_stateObj)](./obj-v0004-g_stateObj)** — Various states during gameplay (speed, gauge, options, etc.)
* [[g_scoreObj](./obj-v0005-g_scoreObj)](./obj-v0005-g_scoreObj) — Chart placement data (arrows, freeze arrows, motions, etc.)
* [[g_detailObj](./obj-v0008-g_detailObj)](./obj-v0008-g_detailObj) — Detailed chart information (density, speed data, etc.)
* [[g_wordObj](./obj-v0009-g_wordObj)](./obj-v0009-g_wordObj) — Lyrics display state management
* **[[g_attrObj](./obj-v0010-g_attrObj)](./obj-v0010-g_attrObj)** — Attributes for individual arrows and freeze arrows (position, color, counters, etc.)
* [[g_workObj](./obj-v0027-g_workObj)](./obj-v0027-g_workObj) — Dynamic work variables for the main screen (step zone position, scroll direction, etc.)
* [[g_resultObj](./obj-v0011-g_resultObj)](./obj-v0011-g_resultObj) — Result data including judgment counters, score, and combo
* [[g_presetObj](./dos_setting)](./dos_setting) — Configuration values from the common settings file (`danoni_setting.js`)
* [[g_loadObj](./obj-v0006-g_loadObj)](./obj-v0006-g_loadObj) — File loading state management

### Settings & Options

* **[[g_settings](./obj-v0025-g_settings)](./obj-v0025-g_settings)** — Management of various lists and cursor positions on the settings screen
* [[g_gaugeOptionObj](./obj-v0007-g_gaugeOptionObj)](./obj-v0007-g_gaugeOptionObj) — Gauge configuration options
* [[g_rankObj](./obj-v0013-g_rankObj)](./obj-v0013-g_rankObj) — Rank conditions and color definitions
* [[g_judgObj](./obj-v0028-g_judgObj)](./obj-v0028-g_judgObj) — Configuration values for judgment windows

### UI & Display

* [**g_lblNameObj** / g_lang_lblNameObj](./obj-v0015-g_lblNameObj) — Label string definitions (multilingual support)
* [**g_msgObj** / g_lang_msgObj](./obj-v0016-g_msgObj) — Mouse-over and confirmation message definitions
* [[g_msgInfoObj](./obj-v0024-g_msgInfoObj)](./obj-v0024-g_msgInfoObj) — Warning and information message definitions
* [[g_errMsgObj](./obj-v0026-g_errMsgObj)](./obj-v0026-g_errMsgObj) — Error message management by screen
* [[g_cssObj](./fnc-c0004-createCss2Button)](./fnc-c0004-createCss2Button) — CSS class name constants
* [[g_hidSudObj / g_hidSudFunc](./obj-v0014-g_hidSudObj)](./obj-v0014-g_hidSudObj) — State and display management for Hidden+ / Sudden+
* g_graphColorObj — Color definitions for graphs and gauges
* g_emojiObj — Emoji constants

### Shortcuts & Button Control

* **[[g_shortcutObj](./obj-v0017-g_shortcutObj)](./obj-v0017-g_shortcutObj)** — Shortcut key definitions by screen
* **[[g_btnWaitFrame](./obj-v0020-g_btnWaitFrame)](./obj-v0020-g_btnWaitFrame)** — Timing validation for enabling buttons and shortcuts
* [[g_btnPatterns](./obj-v0021-g_btnPatterns)](./obj-v0021-g_btnPatterns) — Major button lists by screen
* [**g_btnAddFunc** / **g_cxtAddFunc](./obj-v0018-g_btnAddFunc)** — Adding logic/processes to buttons
* [**g_btnDeleteFlg** / **g_cxtDeleteFlg](./obj-v0019-g_btnDeleteFlg)** — Disable flags for button logic

### Custom Function Hooks

* **[[g_customJsObj](./AboutCustomFunction)](./AboutCustomFunction)** — Insertion points for Custom JS (Title, Main, Results, etc.)
* **[[g_skinJsObj](./AboutCustomFunction)](./AboutCustomFunction)** — Insertion points for Skin JS

### Animation & Motion

* g_animationData — Animation type lists (`back`, `mask`, `style`)
* g_animationFunc — Animation creation and drawing functions (`.make`, `.draw`, `.drawMain`)
* g_shuffleFunc — Map of shuffle processing functions (`Mirror`, `Random`, etc.)
* g_motionFunc — Map of motion option processing functions
* g_playWindowFunc — Map of PlayWindow option processing functions
* g_stepAreaFunc — Map of StepArea option processing functions
* g_shakingFunc — Map of Shaking option processing functions
* g_effectFunc — Map of Effect option processing functions
* g_frzReturnFunc — Map of FrzReturn option processing functions

### Conversions & Constants

* g_escapeStr — Definition collection of string replacement pairs
* g_kCd — KeyCode to display name mapping
* g_kCdN — KeyCode to `KeyboardEvent.code` mapping
* g_posObj — Step zone position and travel distance
* g_diffObj — Correction values for judgment positions and shortcut display locations
* g_imgObj — Image path management
* g_typeLists — Constants for arrow types, color changes, etc.
* g_limitObj — Constants for sizes and font sizes
* g_templateObj — Default definitions for result formats
* g_pointAllocation — Score point allocation definitions

---

## Key Functions

### Element & Attribute Manipulation

* [**$id** (_id)](./fnc-c0014-id) — Returns `document.getElementById(_id).style`
* [**multiAppend** (_baseObj, ...rest)](./fnc-c0042-multiAppend) — Appends multiple child elements at once
* setAttrs (_baseObj, { ...rest }) — Sets multiple attributes at once
* convertStrToVal (_str) — Expands `{variableName}` within strings
* wUnit (_val, _unitName=`px`) — Returns a string appended with the specified unit

### Value & Type Conversion

* [**hasVal** (_data, ...strs)](./fnc-c0017-hasVal) — Checks if a value exists (excluding `undefined` and empty strings)
* **hasValN** (_data, ...strs) — Checks existence while also excluding `null`
* [**setVal** (_checkStr, _default, _type)](./fnc-c0001-setVal) — Gets a value with type conversion applied
* setBoolVal (_val, _defaultVal) — Converts to a boolean type
* setIntVal (_val, _defaultVal) — Converts to an integer
* boolToSwitch (_condition) — Converts `true/false` to `"ON"/"OFF"`
* [[toCapitalize (_str)](./fnc-c0015-toCapitalize)](./fnc-c0015-toCapitalize) — Capitalizes only the first letter
* [[roundZero (_num, _init)](./fnc-c0016-roundZero)](./fnc-c0016-roundZero) — Rounds values less than 0 up to `_init`
* nextPos (_basePos, _num, _length) — Calculates a circular index
* **sumData** (_array) — Returns the sum total of an array
* fillArray (_length, _val=0) — Creates an array filled with the specified value
* makeDedupliArray (_array1, ..._arrays) — Creates a deduplicated array
* [[checkDuplicatedObjects (_obj)](./fnc-c0038-checkDuplicatedObjects)](./fnc-c0038-checkDuplicatedObjects) — Creates a nested array if it doesn't exist; prevents duplicates if it does
* makeBaseArray (_array, _minLength, _defaultVal) — Creates an array ensuring a minimum length
* [**listMatching** (_str, _list, { prefix, suffix })](./fnc-c0006-listMatching) — Partial match search
* [**fuzzyListMatching** (_str, _headerList, _footerList)](./fnc-c0039-fuzzyListMatching) — Combined prefix and suffix match search
* [**replaceStr** (_str, _pairs)](./fnc-c0046-replaceStr) — Performs batch string replacement
* [**escapeHtml** (_str, _escapeList)](./fnc-c0032-escapeHtml) — Escapes HTML characters
* [**escapeHtmlForEnabledTag** (_str)](./fnc-c0032-escapeHtml) — Escapes HTML while allowing specific tags
* [**unEscapeHtml** (_str)](./fnc-c0033-unEscapeHtml) — Unescapes escaped HTML strings
* [**splitLF** (_str)](./fnc-c0045-splitLF) — Converts a string into an array split by line feeds
* [**splitLF2** (_str, _delim)](./fnc-c0045-splitLF#splitlf2) — Converts line feeds into delimiters and outputs an array
* getCurrentNo (_list, _target) — Returns the position within an array (returns 0 if not found)

### Files & Links

* [**openLink** (_url)](./fnc-c0018-openLink) — Opens an external link in a new tab
* [**loadScript2** (_url, _requiredFlg, _charset)](./fnc-c0010-loadScript) — Asynchronously loads a JavaScript file
* [[importCssFile2 (_href)](./fnc-c0020-importCssFile)](./fnc-c0020-importCssFile) — Loads a CSS file
* [[preloadFile (_as, _href, _type, _crossOrigin)](./fnc-c0019-preloadFile)](./fnc-c0019-preloadFile) — Preloads resources
* [**getFilePath** (_fileName, _directory)](./fnc-c0037-getFilePath) — Deconstructs a string into file paths and directories
* [**checkImage** (_str)](./fnc-c0026-checkImage) — Checks image file extensions

### Colors & Gradients

* [**makeColorGradation** (_colorStr, { _defaultColorgrd, _colorCdPaddingUse, _objType, _shadowFlg })](./fnc-c0036-makeColorGradation) — Generates gradient CSS/strings
* [[colorToHex (_color)](./fnc-c0027-colorToHex)](./fnc-c0027-colorToHex) — Converts color names to color codes
* [[colorNameToCode (_color)](./fnc-c0040-colorNameToCode)](./fnc-c0040-colorNameToCode) — Converts color names via Canvas
* [**checkLightOrDark** (_colorStr)](./fnc-c0041-checkLightOrDark) — Determines if a color is light or dark
* isColorCd (_str) — Validates whether a string is a hex color code (starting with `#`)

### Fonts & Text

* [[getBasicFont (_priorityFont)](./fnc-c0029-getBasicFont)](./fnc-c0029-getBasicFont) — Generates the basic game font string
* [**getFontSize2** (_str, _maxWidth, { font, maxSiz, minSiz })](./fnc-c0009-getFontSize) — Returns the maximum font size that fits the width
* getStrWidth (_str, _fontsize, _font) — Gets the rendering width of a string
* getStrHeight (_str, _fontsize, _font) — Gets the rendering height of a string

### UI Element Creation

* [**createDivCss2Label** (_id, _text, { x, y, w, h, siz, align, ...rest }, ..._classes)](./fnc-c0002-createDivCss2Label) — Creates a div element with text
* [**createColorObject2** (_id, { x, y, w, h, rotate, styleName, ...rest }, ..._classes)](./fnc-c0003-createColorObject2) — Creates a div element with arrows or mask images
* [**createEmptySprite** (_parentObj, _newObjId, { x, y, w, h, title, ...rest }, ..._classes)](./fnc-c0043-createEmptySprite) — Creates an empty sprite (div)
* [**createCss2Button** (_id, _text, _func, { x, y, w, h, siz, align, title, resetFunc, cxtFunc, ...rest }, ..._classes)](./fnc-c0004-createCss2Button) — Creates a button element
* [**changeStyle** (_id, { x, y, w, h, siz, align, title, ...rest })](./fnc-c0005-changeStyle) — Mass updates styles of an existing element
* [**deleteChildspriteAll** (_parentObjName)](./fnc-c0022-deleteChildspriteAll) — Deletes all child elements (and clears event listeners)
* deleteDiv (_parentId, _idName) — Deletes a specified element
* createImg (_id, _imgPath, _x, _y, _width, _height) — Creates a div containing an img element
* createColorPicker (_parentObj, _id, _func, { x, y }) — Generates a color picker
* getTitleDivLabel (_id, _titlename, _x, _y) — Generates a title text label
* createDescDiv (_id, _str, { altId, siz }) — Generates a supplemental description label
* makePlayButton (_func) — Generates the PLAY button

### Screen & Sprite Management

* [**clearWindow** (_redrawFlg, _customDisplayName)](./fnc-c0021-clearWindow) — Clears screens and redraws backgrounds
* createMultipleSprite (_baseName, _num) — Generates layered sprites (e.g., back/maskSprite)
* makeBgCanvas (_ctx, { w, h }) — Draws the Canvas background

### Transform & Coordinate Management

* [**addTransform** (_id, _transformId, _transform, _priority)](./fnc-c0047-addTransform) — Adds or modifies an element's transform
* delTransform (_id, _transformId) — Deletes a specified transform
* getTransform (_id, _transformId) — Gets the value of a specified transform
* [**addX** (_id, _typeId, _x, { overwrite, priority })](./fnc-c0048-addXY) — Adds coordinates in the X direction
* [**addY** (_id, _typeId, _y, { overwrite, priority })](./fnc-c0048-addXY) — Adds coordinates in the Y direction
* [**addXY** (_id, _typeId, _x, _y, { overwrite, priority })](./fnc-c0048-addXY) — Adds coordinates in both X and Y directions
* delX / delY / delXY (_id, _typeId) — Deletes added coordinates
* rotateXY (_x, _y, _angleDeg) — Rotates coordinate positions

### Shortcuts & Key Operations

* [**setShortcutEvent** (_displayName, _func, { displayFlg, dfEvtFlg })](./fnc-c0035-setShortcutEvent) — Enables a shortcut key
* [**createScText** (_obj, _settingLabel, { displayName, dfLabel, targetLabel, x, y, w, siz })](./fnc-c0008-createScText) — Creates a shortcut key display label
* [**commonKeyDown** (_evt, _displayName, _func, _dfEvtFlg)](./fnc-c0007-commonKeyDown) — Generic processing on keydown events
* [**keyIsDown** (_keyCode)](./fnc-c0023-keyIsDown) — Checks the pressed state of a key
* keyIsShift () — Checks if the Shift key is pressed

### Notifications & Messages

* [**makeWarningWindow** (_text, { resetFlg, backBtnUse })](./fnc-c0013-makeWarningWindow) — Displays a warning window
* [[makeInfoWindow (_text, _animationName, { _backColor, _textColor, _pointerEvents })](./fnc-c0012-makeInfoWindow)](./fnc-c0012-makeInfoWindow) — Displays an info/notice window
* [**copyTextToClipboard** (_textVal, _msg)](./fnc-c0028-copyTextToClipboard) — Copies text to the clipboard

### Time & Frame Conversion

* [[transFrameToTimer (_frame)](./fnc-c0030-transFrameToTimer)](./fnc-c0030-transFrameToTimer) — Converts frames to a `"MM:SS"` string
* [[transTimerToFrame (_str)](./fnc-c0031-transTimerToFrame)](./fnc-c0031-transTimerToFrame) — Converts a timer string to a frame count
* [[getQueryParamVal (_name)](./fnc-c0025-getQueryParamVal)](./fnc-c0025-getQueryParamVal) — Fetches URL query parameters

### Settings Screen Assistance

* g_moveSettingWindow (_changePageFlg, _direction) — Navigates between setting screens
* **setDifficulty** (_initFlg) — Reconfigures settings when a chart is selected
* setSetting (_scrollNum, _settingName, { func, unitName, roundNum }) — Updates configuration values
* setGauge (_scrollNum, _gaugeInitFlg) — Switches gauge configurations
* gaugeFormat (_mode, _border, _rcv, _dmg, _init, _lifeValFlg) — Formats detailed gauge text
* getStgDetailName (_name) — Converts settings names for display (references `g_lblNameObj.u_*`)
* getKeyName (_key) — Gets the display name for a key label
* getKeyUnitName (_key) — Gets the key unit name (e.g., `"key"`)
* makeHighScore (_scoreId) — Updates the high score display
* changeAppearanceFilter (_num) — Redraws the Appearance filter
* drawSpeedGraph (_scoreId) — Renders the speed change graph
* drawDensityGraph (_scoreId) — Renders the density graph
* makeDifInfo (_scoreId) — Updates the difficulty information label
* getScoreBaseData (_scoreId) — Fetches base chart data (arrow count, APM, etc.)
* updateSettingSummary () — Updates the configuration summary display

### Judgment & Scoring (Main Screen)

* **judgeArrow** (_j) — Processes arrow hit judgments
* lifeRecovery () — Increases the gauge life
* lifeDamage (_excessive) — Decreases the gauge life from damage
* changeLifeColor (_state) — Updates the gauge bar's color and numeric value
* displayDiff (_difFrame, _fjdg, _justFrames) — Displays Fast/Slow indicators
* quickRetry (_retryCondition) — Evaluates automatic retry conditions
* judgeIi / judgeShakin / judgeMatari / judgeShobon / judgeUwan (_difFrame, _j) — Processes individual criteria judgments
* judgeKita / judgeIknai (_difFrame, _j) — Processes freeze arrow judgments
* **changeHitFrz** (_j, _k, _name, _difFrame) — Updates graphics when hitting a freeze arrow
* **changeFailedFrz** (_j, _k) — Updates graphics when failing a freeze arrow
* makeFinishView (_text) — Displays Full Combo / Perfect animations
* finishViewing () — Checks state when all arrows have reached the target

### Sprites & Color Changes (Main Screen)

* **makeArrow** (_attrs, _arrowCnt, _name, _color, _shadowColor) — Generates arrows
* **makeFrzArrow** (_attrs, _arrowCnt, _name, _normalColor, _barColor, _shadowColor) — Generates freeze arrows
* makeStepZone (_j, _keyCtrlPtn) — Generates the step zone
* appearStepZone (_j, _display, _alpha) — Toggles step zone visibility
* appearKeyTypes (_j, _targets, _alphas) — Controls partial key step zone visibility
* **changeColors** (_mkColor, _mkColorCd, _header, _name) — Applies individual or global color changes
* changeAppearanceBar (_num, _dirPlus) — Updates the appearance filter bar display
* safeExecuteCustomHooks (_hookName, _funcArray, ...args) — Safely executes custom function hooks

### Results

* makeResultText (_format, { hashTag, musicTitle, ... }) — Formats result text output
* getSelectedSettingList (_orgShuffleFlg) — Fetches information on currently selected options

### General Utilities

* [**safeExecuteCustomHooks** (_hookName, _funcArray, ...args)](./AboutCustomFunction) — Safely executes functions within `g_customJsObj` sequentially
* **getHeader** (_obj, ..._params) — Fetches header values with priority given to locales
* **getShadowColor** (_colorPos, _arrowColor) — Fetches the shadow color for arrows
* getKeyInfo () — Gets basic configuration info for the current key pattern (`keyCtrlPtn`, `keyNum`, etc.)
* setPlayingShortcut () — Updates shortcut keys active during gameplay
* getShuffleName () — Gets the active shuffle display name
* getOrgShuffleFlg () — Checks if shuffle options are set to default
* getTransKeyName (_spaceFlg) — Gets the display name for alternative key modes
* getStorageKeyName (_key, _transName, _assistFlg, _mirrorName, _scoreId) — Gets the storage key name for high scores
* parseStorageData (_keyName, _default) — Parses LocalStorage data
* getQueryParamVal (_name) — Fetches URL query parameters

---

| [< ID Reference](./IdReferenceIndex) | **Object Reference** | [Object hierarchy >](./DOM) |