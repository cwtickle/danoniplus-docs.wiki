**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/MigrationGuide)** 

| [< How to upgrade](./HowToUpdate) | **Migration Guide** | [Update Info >](./UpdateInfo) |

# Migration Guide
- For the latest information, please visit [Changelog](./Changelog-v46) for the latest information.
- See also [UpdateInfo](./UpdateInfo) for an overview of updates.

## ⭐ v53 -> v54

See the "Files Changed" section of the "Changelog".

## ⭐ v52 -> v53

See the "Files Changed" section of the "Changelog".

## ⭐ v51 -> v52

See the "Files Changed" section of the "Changelog".

### 1. Changes to Explanatory Text Due to the Addition of the Settings Preview Screen

- With the implementation of the settings preview screen, the messages for each setting in `g_msgObj` (`g_lang_msgObj`) have become more detailed.
- If you have simply overwritten the files, the explanatory text on the settings preview screen will also be replaced with this new content.

#### 🛠 Required Fixes

- If you have made custom modifications based on the content of `g_lang_msgObj` defined in `danoni_constants.js`, please review them.
- If a message is three lines or longer, or exceeds 120 characters, it will be subject to the setting preview screen’s line-breaking mechanism.

### 2. Introduction of Custom Judgment Functions for Ring Notes (ver52.2.1 and later)

- With the implementation of ring notes, custom JavaScript functions for judgments specific to ring notes have been added.
  - judg_ring_ii / judg_ring_shakin / judg_ring_matari / judg_ring_shobon / judg_ring_uwan
- While the judgment logic reuses the same one as arrows, please note that the custom functions are different. The arguments are the same. The lane number is fixed to -1.

#### 🛠 Required Fixes

- When creating charts with ring notes and using custom judgment functions, please insert the above custom JavaScript as needed.

## ⭐ v50 -> v51

See the "Files Changed" section of the "Changelog".

### 1. Specification Changes for Gauge Settings (`g_gaugeOptionObj`)

- The role of `g_gaugeOptionObj`, which stores gauge settings, has changed starting from v51.

| Object | Role |
|----|----|
| g_gaugeOptionObj | Default definition order for Life / Norm-based gauges |
| g_gaugeDefObj | Default values when nothing is defined (all fallback to default values except for maximum life) |
| g_gaugeHeaderObj | Chart-specific definitions originating from chart headers (`difData`) and `g_presetObj.gauge` (Target is dynamic; replaces gauge settings in earlier display order that have `headerOverridable = true` in `g_gaugeDefObj`) |
| g_gaugeSelObj.default | Definitions originating from custom gauge configurations and `g_presetObj.gaugeCustom` |
| g_gaugeSelObj[scoreId] | Chart-specific gauge definitions (has the highest priority) |
| g_gaugeResolvedObj[scoreId] | Chart-specific gauge definitions (final resolved version) |

#### 1-1. Default Order Settings for Life / Norm-based Gauges
- No changes.

```js
const g_gaugeOptionObj = {
    survival: [`Original`, `Heavy`, `NoRecovery`, `SuddenDeath`, `Practice`, `Light`],
    border: [`Normal`, `Hard`, `SuddenDeath`, `Easy`],
}
```

#### 1-2. Order Settings for Custom Gauges
- The corresponding object has changed to `g_gaugeSelObj`.
- In `g_gaugeSelObj`, chart-specific display orders and recovery/damage settings are configured together.

##### Before
```js
const g_gaugeOptionObj = {
    // Created dynamically in custom gauge definition processing

    // Common
    custom: [`Original`, `Escape`, `NoRecovery`],

    // Chart-specific
    custom0: [`Original`, `Escape`, `NoRecovery`],
    custom1: [`Normal`, `Hard`, `ExHard`],
    custom2: [`Normal`, `Hard`, `ExHard`],
}
```

##### After
```js
const g_gaugeSelObj = {
    // Created dynamically in custom gauge definition processing

    // Common (Settings specified by customGauge)
    default: {
        __order: [`Original`, `Escape`, `NoRecovery`],
        Original: { Variable: "OFF" },
        Escape: { Variable: "ON" },
        NoRecovery: { Variable: "OFF" },
    },

    // Chart-specific
    0: {
        __order: [`Original`, `Escape`, `NoRecovery`],
        Original: {
            Border: `x`, Recovery: 2, Damage: 20, Init: 25, Variable: "OFF",
        },
        Escape: {
            Border: 0, Recovery: 2, Damage: 100, Init: 100, Variable: "ON",
        },
        NoRecovery: {
            Variable: "OFF",
        },
    },
    1: {},
    2: {},
}
```

#### 1-3. Default Values for Gauge Types (Recovery, Damage, etc.)
- The corresponding object has changed to `g_gaugeDefObj`.
- Data structure has changed from order-based to item-based property lookup.

##### Before
```js
const g_gaugeOptionObj = {
    initSurvival: [25, 50, 100, 100, 50, 25],
    rcvSurvival: [6, 2, 0, 0, 0, 12],
    dmgSurvival: [40, 50, 50, C_LFE_MAXLIFE, 0, 40],
    typeSurvival: [C_LFE_SURVIVAL, C_LFE_SURVIVAL, C_LFE_SURVIVAL, C_LFE_SURVIVAL, C_LFE_SURVIVAL, C_LFE_SURVIVAL],
    varSurvival: [C_FLG_OFF, C_FLG_OFF, C_FLG_OFF, C_FLG_OFF, C_FLG_OFF, C_FLG_OFF],
    clearSurvival: [0, 0, 0, 0, 0, 0],

    initBorder: [25, 100, 100, 25],
    rcvBorder: [2, 1, 0, 4],
    dmgBorder: [7, 50, C_LFE_MAXLIFE, 7],
    typeBorder: [C_LFE_BORDER, C_LFE_BORDER, C_LFE_SURVIVAL, C_LFE_BORDER],
    varBorder: [C_FLG_ON, C_FLG_ON, C_FLG_OFF, C_FLG_ON],
    clearBorder: [70, 0, 0, 70],
```

##### After
```js
const g_gaugeDefObj = {
    Original: { Border: `x`, Recovery: 6, Damage: 40, Init: 25, Variable: C_FLG_OFF, headerOverridable: true },
    Heavy: { Border: `x`, Recovery: 2, Damage: 50, Init: 50, Variable: C_FLG_OFF },
    NoRecovery: { Border: `x`, Recovery: 0, Damage: 50, Init: 100, Variable: C_FLG_OFF },
    SuddenDeath: { Border: `x`, Recovery: 0, Damage: C_LFE_MAXLIFE, Init: 100, Variable: C_FLG_OFF },
    Practice: { Border: `x`, Recovery: 0, Damage: 0, Init: 50, Variable: C_FLG_OFF },
    Light: { Border: `x`, Recovery: 12, Damage: 40, Init: 25, Variable: C_FLG_OFF, headerOverridable: true, deriveRecoveryFrom: `Original` },

    Normal: { Border: 70, Recovery: 2, Damage: 7, Init: 25, Variable: C_FLG_ON, headerOverridable: true },
    Hard: { Border: 0, Recovery: 1, Damage: 50, Init: 100, Variable: C_FLG_ON },
    Easy: { Border: 70, Recovery: 4, Damage: 7, Init: 25, Variable: C_FLG_ON, headerOverridable: true, deriveRecoveryFrom: `Normal` },
};
```

#### 1-4. Gauge Settings in Chart Headers (`difData`) and `g_presetObj.gauge`
- The corresponding object has changed to `g_gaugeHeaderObj`.
- As with other configurations, the structure has changed from "gauge type array → chart array" to "chart ID → gauge type object."

##### Before
```js
g_headerObj.lifeBorders = [`x`, 70, 80];
g_headerObj.lifeRecoverys = [4, 2, 1];
g_headerObj.lifeDamages = [40, 10, 8];
g_headerObj.lifeInits = [25, 25, 25];
```

##### After
```js
g_gaugeHeaderObj = {
    0: { Border: `x`, Recovery: 4, Damage: 40, Init: 25 },
    1: { Border: 70, Recovery: 2, Damage: 10, Init: 25 },
    2: { Border: 80, Recovery: 1, Damage: 8, Init: 25 },
};
```

#### 1-5. Chart-Specific Settings for Recovery and Damage per Gauge Type
- The corresponding object has changed to `g_gaugeSelObj`.
- Each setting in `g_gaugeSelObj` should now specify values to be overridden.
- If unspecified, values are applied following the traditional precedence order using sources such as `g_presetObj.gauge/gaugeCustom` or `difData`.  
If none of these apply, values in `g_gaugeDefObj` are used as fallbacks.

##### Before
```js
const g_gaugeOptionObj = {
    gaugeNormals = {
        lifeBorders: [50, 70, 80],
        lifeRecoverys: [2, 1, 0.5],
        lifeDamages: [10, 10, 20],
        lifeInits: [25, 25, 0],
    },
    gaugeHards: {},
    gaugeNoRecoverys: {},
}
```
##### After
```js
const g_gaugeSelObj = {
    // Created dynamically in custom gauge definition processing

    // Common (Settings specified by customGauge)
    default: {
        __order: [`Original`, `Escape`, `NoRecovery`],
        Original: { Variable: "OFF" },
        Escape: { Variable: "ON" },
        NoRecovery: { Variable: "OFF" },
    },

    // Chart-specific
    0: {
        __order: [`Original`, `Escape`, `NoRecovery`],
        Original: {
            Border: `x`, Recovery: 2, Damage: 20, Init: 25, Variable: "OFF",
        },
        Escape: {
            Border: 0, Recovery: 2, Damage: 100, Init: 100, Variable: "ON",
        },
        NoRecovery: {
            ...,
        },
    },
    1: {},
    2: {},
}
```
#### 🛠 Required Fixes

- If your existing custom JS directly rewrites values, update it to align with the specification above or handle it using compatibility functions.
- There are three compatibility functions in total: `restoreLegacyGaugeReference` and `restoreLegacyGaugeHeaderReference` for reading reference values, and `applyLegacyGaugeOverride` for applying updates.
- The intended usage pattern is as follows:
```js
g_customJsObj.preTitle.push(() => {
    // Expand default values of initXXX/rcvXXX/dmgXXX/clearXXX/typeXXX/varXXX into g_gaugeOptionObj
    restoreLegacyGaugeReference();

    // Expand lifeBorders/lifeRecoverys/lifeDamages/lifeInits into g_headerObj * Available in v51.0.2 and later
    restoreLegacyGaugeHeaderReference();

    // Insert script logic for gauge calculation here
    // Finally set recovery and damage amounts per gauge name, such as g_gaugeOptionObj.gaugeNormals/gaugeHards

    // Through this process, values are exported to the new format (g_gaugeSelObj[scoreId][_name])
    applyLegacyGaugeOverrides();
});
```
- Note that properties like `custom/custom0/custom1/...` previously created dynamically will no longer be generated.  
If your code retrieves data from `custom/custom0/custom1/...`, please replace references with `g_gaugeSelObj.default` or `g_gaugeSelObj[scoreId]`.

## ⭐ v49 -> v50

See the "Files Changed" section of the "Changelog".

## ⭐ v48 -> v49

See the "Files Changed" section of the "Changelog".

## ⭐ v47 -> v48

See the "Files Changed" section of the "Changelog".

### 1. Adding Lane Numbers as Arguments to Decision-Making Custom Functions

- Lane numbers have been added as arguments to decision-making custom functions.

### Arguments that can be used at the time of judgment

|Argument name|Description|
|----|----|
|_difFrame|Number of frames from just timing (positive or negative)|
|_j|Lane number|

|Property name|Description|Conventional function|Specifiable arguments|
|----|----|----|----|
|judg_ii|When judging "Perfect"|customJudgeIi|_difFrame, _j|
|judg_shakin|When judging "Great"|customJudgeShakin|_difFrame, _j|
|judg_matari|When judging "Good"|customJudgeMatari|_difFrame, _j|
|judg_shobon|When judging "Bad"|customJudgeShobon|_difFrame, _j|
|judg_uwan|When judging "Miss"|customJudgeUwan|_difFrame, _j|
|judg_kita|When judging "O.K."|customJudgeKita|_difFrame, _j|
|judg_iknai|When judging "N.G."|customJudgeIknai|_difFrame, _j|
|judg_frzHit|When hitting normal freeze-arrows|-|_difFrame, _j|
|judg_dummyFrzHit|When hitting dummy freeze-arrows|-|_difFrame, _j|

#### 🛠 Corrections

- The program will work fine even if you don't add the additional arguments, but please add them if necessary.

### 2. Separated the CSS custom properties for the FrzReturn gauge in the score details sub-screen

- The following CSS classes have been added.

```css
.life_frzNormal {
	background: var(--life-frz-normal, var(--main-stepShobon, #ccccff));
}
.life_frzActive {
	background: var(--life-frz-active, var(--main-stepMatari, #ff9966));
}
.common_auto {
	color: var(--common-auto, var(--common-kita, #ffff99));
}
.common_shuffle {
	color: var(--settings-shuffle-x, var(--common-iknai, #99ff66));
}
.common_assist {
	color: var(--settings-assist-x, var(--common-kita, #ffff99));
}
.common_another {
	color: var(--settings-another-x, var(--common-ii, #66ffff));
}
```

#### 🛠 Corrections

- It works as is. If you're using a custom skin, you can change the color by defining the added custom properties in the skin file.

### 3. Changing the height of Display Settings buttons (ver 48.1.0 and later)

- Starting with ver 48.1.0, the layout has changed due to adjustments to the height of buttons in the general Display settings and the consolidation of settings.
- If you have added custom skins or features, you may need to review your coordinate settings.

#### 🛠 Corrections

- The height of Display settings (StepZone, LifeGauge, etc.) has been changed from 22px to 20px.
- If the layout appears misaligned after applying the update, please adjust as necessary.

## ⭐ v46 -> v47

See the "Files Changed" section of the "Changelog".

### 1. Addition of "MiniMap" to the Chart Details Screen

- A "MiniMap" feature has been added to the Chart Details screen to display score content.
- If you have restricted the display area by setting `scoreDetailUse` (`chartDetailUse`), you can now view chart content by specifying "MiniMap".

#### 🛠 Corrections

- If you have set `scoreDetailUse` (`chartDetailUse`) to restrict the display range but still want to allow the display of chart content, please add "MiniMap".
```
|scoreDetailUse=Density,MiniMap|
```

## ⭐ v45 -> v46

See the "Files Changed" section of the "Changelog".

### 1. Changes to setSetting Function Argument Specifications

- The argument specifications for setSetting (controls setting item changes) have been updated: "unitName" and "roundNum" are now object arguments.
- The argument order has changed, so direct usage requires modification.
- A new object argument, `maxSiz`, has been added to specify the maximum font size for text displayed on buttons.
Text will now automatically shrink if it overflows the frame.

```javascript
// Before modification
setSetting(0, `speed`, ` ${g_lblNameObj.multi}`);
// After modification
setSetting(0, `speed`, { unitName: ` ${g_lblNameObj.multi}` });
```

#### 🛠 Corrections

- If you directly use the `setSetting` function in custom JS and utilize either `unitName` and `roundNum` or the existing object arguments, please make the necessary changes as described above.


## ⭐ v44 -> v45

See the "Files Changed" section of the "Changelog".

### 1. ID Change for the Velocity Item in Display Settings

- To avoid duplication of settings for disabling the Speed setting and the Velocity item in Display settings, we modified the ID structure on the Display settings side.

#### ID

|Old id name|New id name|Description|
|----|----|----|
|lnkspeed|lnkvelocity|Velocity Settings button in the Display settings|
|lnkspeedR|lnkvelocityR|Velocity Extension Settings button within the Display settings|
|scspeed|scvelocity|Display settings: Show Velocity shortcut|

#### g_lblNameObj

|Old id name|New id name|Description|
|----|----|----|
|u_Speed|u_Velocity|Name of the Velocity setting within the Display settings|
|rd_Speed|rd_Velocity|The value of the Velocity setting within the Display settings shown on the results screen|

#### g_stateObj

|Old id name|New id name|Description|
|----|----|----|
|d_speed|d_velocity|Velocity Settings (State Control) in Display Settings|

#### g_settings

|Old id name|New id name|Description|
|----|----|----|
|d_speeds|d_velocitys|Array for managing Velocity extension settings within Display settings|
|displayNum.speed|displayNum.velocity|Array index position in the Velocity extension settings within Display settings|

#### g_presetObj.settingUse

|Old id name|New id name|Description|
|----|----|----|
|speed|velocity|Initial settings for the Velocity extension in Display settings (danoni_setting.js)|

#### Chart settings

|Old id name|New id name|Description|
|----|----|----|
|speedUse|velocityUse|Initial settings for Velocity Extension in Display Settings (per project)|

#### 🛠 Corrections

- If you are using any settings or variables related to the above, please replace them with the updated versions.


### 2. Arrow/Freeze Arrow Movement Methods and Hierarchy Changes

- The method for moving arrows and freeze arrows has changed from updating `#id.style.top` to updating `#id.style.transform`.
- An additional div layer has been added to align with the arrow/freeze arrow motion (Effect).
- The original ID names remain unchanged.

#### Before modification
```
arrowRoot
  - arrShadow (Shadowed portion of the arrow)

frzRoot
  - frzBarX_Y (Freeze Arrow Bar)
  - frzTopRootX_Y
    - frzTopShadowX_Y (The shadow portion of the leading arrowhead of the Freeze Arrow)
    - frzTopX_Y (Freeze Arrow's leading arrow)
  - frzBtmRootX_Y
    - frzBtmShadowX_Y (The shadow portion of the arrowhead after the Freeze Arrow)
    - frzBtmX_Y (Freeze Arrow's rear arrow)
```

#### After modification
```
arrowRoot (ID name: "arrow" + X_Y)
  - arrowSubRoot (For animation control, ID name: "sub" + "arrow" + X_Y)
    - arrShadow (Shadowed portion of the arrow)

frzRoot (ID name: "frz" + X_Y)
  - frzSubRoot (For animation control, ID name: "sub" + "frz" + X_Y)
    - frzBarX_Y (Freeze Arrow Bar)
    - frzTopRootX_Y
      - frzTopShadowX_Y (The shadow portion of the leading arrowhead of the Freeze Arrow)
      - frzTopX_Y (Freeze Arrow's leading arrow)
    - frzBtmRootX_Y
      - frzBtmShadowX_Y (The shadow portion of the arrowhead after the Freeze Arrow)
      - frzBtmX_Y (Freeze Arrow's rear arrow)
```

#### 🛠 Corrections

- If you are referencing parent-child relationships, modifications are required.
- Additionally, since the traditional `#id.style.top` cannot retrieve values when using `#id.style.transform`, you must instead retrieve them from `g_attrObj[arrowRoot or frzRoot's id name].y`.
- If you are overwriting coordinates, configure movLockX and initManualX, or the advanced settings for arrow/freeze arrow motions as needed (Section 6).

### 3. Changes to Custom JS for Kirizma

- Due to the changes in section 2, there are also modifications to the custom JS for Kirizma.
- Applying [Kirizma (CW Edition)](https://github.com/cwtickle/kirizma-cw) version 2.3.0 or later will ensure compatibility.

#### 🛠 Corrections

- Users of Kirizma should apply the "kstyle.js" file from version 2.3.0 or later to the "js" directory.
- Users wishing to continue using the Kirizma Arrow motion edition should refer to item 6.

### 4. Changes to Custom JS for Punching◇Panels

- Due to the changes in section 2, there are also modifications to the custom JS for Punching◇Panels (PunPane).
- Applying [Punching◇Panels](https://github.com/cwtickle/punching-panels) version 1.6.0 or later will ensure compatibility.

#### 🛠 Corrections

- Users of Punching◇Panels (PanPane) should apply the "pstyle.js" file from version 1.6.0 or later to the "js" directory.

### 5. Function Specification Changes for addX, addY, and addXY

- The argument specifications for the functions managing the transform property of div elements have changed.
- Note that the _overwrite argument present in the addX, addY, and addXY functions has been changed to an object argument starting in v45.
- Additionally, while the addX, addY, and addXY functions previously applied changes to `#id.style.top`, they now apply to `#id.style.transform(translateX or translateY)` starting in v45. This is generally not an issue, but if rotation or other effects are applied, the position may change depending on the order in which the transform property is applied.

#### 🛠 Corrections

1. If you are using the _overwrite argument in the addX, addY, or addXY functions, please change it to object argument notation.
```javascript
addX(`mainSprite`, `test`, 50, true);                 // For addX, the fourth argument is the _overwrite argument. This has been deprecated (addXY uses the fifth argument).
addX(`mainSprite`, `test`, 50, { overwrite: true });  // In the above case, correct it like this.
```

2. If the position shifts, you must either reduce the priority value of the object argument to modify the coordinates before rotation, or change the coordinates to values that account for rotation. When performing coordinate transformation, it is convenient to use the rotateXY function provided for this purpose.

```javascript
// When the offset correction value is X=100 and it has been rotated 60 degrees beforehand
const [x, y] = rotateXY(100, 0, 60);  // X-axis: 100, Y-axis: 0, rotation: 60 degrees
// ⇒ x =50.000000000000014, y =86.60254037844386

// Apply the converted values to addX and addY.
addX(`mainSprite`, `testX`, x);
addY(`mainSprite`, `testY`, y);
```

### 6. Notes When Using Arrow/Freeze Arrow Motions

- Due to the hierarchy change in point 2, arrow/freeze arrow motions now use arrowSubRoot/frzSubRoot instead of arrowRoot/frzRoot.
- Since the motion now occurs within arrowSubRoot/frzSubRoot while maintaining the coordinates of arrowRoot/frzRoot, performing translateX/translateY within the animation of the arrow/freeze arrow motion will cause unintended deviations.
- To reset the coordinates of the parent arrowRoot/frzRoot, the current approach requires per-key configuration. However, a simple workaround is possible by utilizing the movLockX and initManualX defined in 2.

#### 🛠 Corrections

- If applicable works exist, "movLock" and "initManual" to the 5th and 6th positions of the arrow/freeze arrow motion (available since ver45.3.0).
```
|arrowMotion_data=
0,20,move,move-rev,movLock,initManual
|
```

- To apply this to all specific keymodes, you can use custom key type definitions (available since ver45.2.0).

|Setting|Description|
|----|----|
|movLockX|Sets to `true` to disable movement of arrows and freeze arrows|
|initManualX|Sets to `true` to reset the initial position of arrows and freeze arrows to (x=0, y=0)|

```
|movLock18p=true|
|initManual8p=true|
```

### 7. Defaulting Note Skins to "classic", "classic-thin", and "note"

- Using the common settings file (danoni_setting.js) as-is will work fine, but starting with the common settings file template from v45, "classic", "classic-thin", and "note" are now loaded by default.

#### 🛠 Corrections

- When using the template, simply upload the entire "img" folder like any other folder. If you encounter issues and wish to exclude it, you can modify it via `g_presetObj.imageSets`.

## ⭐ v43 -> v44
See the "Files Changed" section of the "Changelog".

## ⭐ v42 -> v43
See the "Files Changed" section of the "Changelog".

### 1. Specification change for the Excessive button

- The Excessive button in the settings screen was managed under the label `lnkExcessive` regardless of its enabled or disabled state.
- Starting with v43, the label when disabled is now distinguished as `lblExcessive`, and the button is managed under the ID `lnkExcessive`.
- The display attributes for these labels and buttons are as follows:

|id|Button disabled<br>and initial OFF|Button disabled<br>and initial ON|Button enabled|
|----|----|----|----|
|lblExcessive|**NONE**|INHERIT|INHERIT|
|lnkExcessive|**NONE**|**NONE**|INHERIT|

#### 🛠 Corrections

- If you are directly manipulating `lnkExcessive`, you may need to adjust your processing accordingly.

## ⭐ v41 -> v42
See the "Files Changed" section of the "Changelog".

### 1. Effect of the change of the another keymode for the 9key, 11key, and 12key series

- There is a change in the another keymode for the 9key (9A, 9B, 9i, 9d, 9h), 11key (11, 11L), and 12key (12, 12i) series.  
If you have appended a different keymode to these keymodes, you need to remove it and review it.
- For 9key and 11key series, the minimum width has been changed to 650px because 11ikey has been converted.
- For 12key, the minimum width is changed to 675px because 12ikey is now eligible for conversion.
- The following table shows the changes in ***italics***.

|Keymode|Minimum width|1|2|3|4|5|6|7|8|
|----|----|----|----|----|----|----|----|----|----|
|9Akey|650px|-|-|9B|11i|***9i***|***9i***|***9d***|***9h***|
|9Bkey|(600→)***650px***|-|9A|9A|***11i***|***9i***|***9i***|***9d***|***9h***|
|9ikey|(600→)***650px***|-|-|***9A***|***9A***|***9B***|***11i***|***9d***|***9h***|
|***9dkey***|***650px***|-|***9A***|***9A***|***9B***|***11i***|***9i***|***9i***|***9h***|
|***9hkey*** (himsiyauz)|***650px***|-|***9A***|***9A***|***9B***|***11i***|***9i***|***9i***|***9d***|
|11key|(600→)***650px***|-|11L|***11i***|***12***|***12***|***12***|***12***||
|11Lkey|(600→)***650px***|-|11|***11i***|***12***|***12***|***12***|***12***||
|12key|(600→)***675px***|-|-|-|***12i***|***12i***||||
|***12ikey***|***675px***|-|***12***|***12***|***12***|***12***||||

#### 🛠 Corrections

- If the keymode is already append to an existing keymodes, please refer to the table above to make the change.
- If the keymode changes the minimum width and the background or mask motion is set to the existing 600px, it may be necessary to change the coordinates. Please check your work and review the coordinate values as necessary.

### 2. Impact of adding 9hkey (previously named himsiyauz)

- 9hkey originally defined the custom keymode as himsiyauz.
- If the difData is himsiyauz, the internal conversion process in the source will automatically change it to "9h", but the abbreviation designation "himsiyauz_0" for the custom keymode will no longer be available.
- Also, the key mapping order has been changed to conform to other keymodes, so if you have it set in a different keymode, you will need to delete it or change the charaX definition.

#### 🛠 Corrections

- The abbreviated designation "himsiyauz_0" for the custom key must be changed to "9h_0" and the conventional mapping of charaX must be changed as follows (for 9key series).

|ー|Specify charaX in another keymode definition|
|----|----|
|Before change (HIMS1YAUZ)|space,sright,sup,right,left,sleft,down,sdown,up|
|After change  (1YUIAZSHM)|left,sleft,sdown,sright,down,up,right,space,sup|

### 3. Change function to get font size

- The `getFontSize` function has been updated and the `getFontSize2` function has been added.
- The old functions have been moved to `legacy_functions.js`.

#### 🛠 Corrections

- The new functions are defined as follows: 
```javascript
/**
 * Get the font size that matches the specified width
 * @param {string} _str 
 * @param {number} _maxWidth 
 * @param {string} [object.font=getBasicFont()]
 * @param {number} [object.maxSiz=14]
 * @param {number} [object.minSiz=5]
 * @returns {number}
 */
const getFontSize2 = (_str, _maxWidth, { font = getBasicFont(), maxSiz = 14, minSiz = 5 } = {})
```

- The _font of the previous function has been changed to an object argument, which is easier to specify than before.
- To replace the function, change as follows:
```javascript
// Before
getFontSize(`String`, 500, getBasicFont(), 30);

// After
getFontSize2(`String`, 500, {maxSiz: 30});
```
- If you wish to continue using the conventional functions, put `legacy_functions.js` in the `/js/lib/` directory.

## ⭐ v40 -> v41
See the "Files Changed" section of the "Changelog".

### 1. Dynamic deletion of g_scoreObj and g_workObj properties

- Starting from ver41.0.0, properties of functions that are not used in a work will be dynamically deleted.

#### Dynamic deletion properties of g_scoreObj

- acolorData
- acolorDummyData

#### Dynamic deletion properties of g_workObj (only when not used)

##### i) Color change

- mkColor
- mkColorCd
- mkColorShadow
- mkColorShadowCd
- mkFColorNormal
- mkFColorNormalCd
- mkFColorNormalBar
- mkFColorNormalBarCd
- mkFColorNormalShadow
- mkFColorNormalShadowCd
- mkFColorHit
- mkFColorHitCd
- mkFColorHitBar
- mkFColorHitBarCd
- mkFColorHitShadow
- mkFColorHitShadowCd
- mkArrowColorChangeAll
- mkFrzColorChangeAll

##### ii) scroll changed

- mkScrollchArrow
- mkScrollchStep
- mkScrollchArrowDir
- mkScrollchStepDir
- mkScrollchArrowLayer
- mkScrollchStepLayer

##### iii) Arrow and Freeze-arrow motion

- mkArrowCssMotion
- mkArrowCssMotionName
- mkFrzCssMotion
- mkFrzCssMotionName

##### iv) Dummy notes

- mkDummyArrow
- mkDummyFrzArrow
- mkDummyFrzLength
- mkDummyColor
- mkDummyColorCd
- mkDummyColorShadow
- mkDummyColorShadowCd
- mkDummyScrollchArrow
- mkDummyScrollchStep
- mkDummyScrollchArrowDir
- mkDummyScrollchStepDir
- mkDummyScrollchArrowLayer
- mkDummyScrollchStepLayer
- mkDummyFColorNormal
- mkDummyFColorNormalCd
- mkDummyFColorNormalBar
- mkDummyFColorNormalBarCd
- mkDummyFColorNormalShadow
- mkDummyFColorNormalShadowCd
- mkDummyFColorHit
- mkDummyFColorHitCd
- mkDummyFColorHitBar
- mkDummyFColorHitBarCd
- mkDummyFColorHitShadow
- mkDummyFColorHitShadowCd
- mkDummyArrowCssMotion
- mkDummyArrowCssMotionName
- mkDummyFrzCssMotion
- mkDummyFrzCssMotionName
- mkDummyArrowColorChangeAll
- mkDummyFrzColorChangeAll
- dummyArrowColors
- dummyArrowShadowColors
- dummyFrzNormalColors
- dummyFrzNormalBarColors
- dummyFrzHitColors
- dummyFrzHitBarColors
- dummyFrzNormalShadowColors
- dummyFrzHitShadowColors
- dummyArrowColorsAll
- dummyArrowShadowColorsAll
- dummyFrzNormalColorsAll
- dummyFrzNormalBarColorsAll
- dummyFrzHitColorsAll
- dummyFrzHitBarColorsAll
- dummyFrzNormalShadowColorsAll
- dummyFrzHitShadowColorsAll
- dummyArrowCssMotions
- dummyFrzCssMotions
- dummyFrzArrowCssMotions

#### 🛠 Corrections

- Basically, this will not affect you, but if you are using the above variables in your custom JS, it may be affected.
- Please make sure that you are not doing any for statements, etc. for the above properties.
- In the case of custom JS commonly used, it is possible to avoid this problem by performing the following checks.

```javascript
if (g_workObj.mkDummyArrow) {
    // Processing if present
}

// ?. can be used to terminate the process in case of undefined
g_workObj.mkDummyArrow?.forEach(val => {
    // Processing if present
});
```

## ⭐ v39 -> v40
See the "Files Changed" section of the "Changelog".

### 1. change of `g_keyObj` property specification

- Starting from ver40.0.0, the property information of keys not used in the chart is automatically deleted after the title screen is displayed.
- In the process of deleting, the `_` delimiter is used, so key types containing `_` are no longer available.

#### 🛠 Corrections

- Basically, this should not affect you, but if you have changed the key name in the difData of the chart settings directly from external sources,  
If you have changed the key name of difData in the chart settings directly from outside, please make sure to change it by the time the title screen is displayed at the latest.  
- We recommend to use g_customJsObj.preTitle to change it. g_customJsObj.title (old function: customTitleInit) is also fine.
- The decision is based on whether or not the target is in g_headerObj.keyLists. Be sure to put the necessary key types in this variable.
- If the key species contains `_`, change it to not use `_`.
If you want to include `_` in the name of a key species, you can use keyNameX.

## ⭐ v38 -> v39
See the "Files Changed" section of the "Changelog".

### 1. change in freeze-arrow hierarchical structure

- Starting with ver 39.0.0, the hierarchical structure of freeze-arrows has been changed as follows.
- If you are changing coordinates for individual id's with custom JS, etc., it may be affected.

#### Before modification

- X = arrow type (0-N), Y = the arrow's count number (_arrowCnt).
- If it is the first arrow of the 20th freeze arrow of a 5-key left arrow, it would be `frzTop0_20`.

```
frzRoot
  - frzBarX_Y (freeze arrow bar)
  - frzTopShadowX_Y (Shadow part of the top arrow of the freeze arrow)
  - frzTopX_Y (top arrow of freeze arrow)
  - frzBtmShadowX_Y (shadow part of the back arrow of the freeze arrow)
  - frzBtmX_Y (back arrow of the freeze arrow)
```

#### After modification

- frzTopRootX_Y, frzBtmRootX_Y are now in a group, making individual positioning easier.
- frzBtmShadowX_Y and frzBtmX_Y now change to relative to frzBtmRootX_Y, so the default Y coordinate is 0px.

```
frzRoot
  - frzBarX_Y (freeze-arrow bar)
  - frzTopRootX_Y
    - frzTopShadowX_Y (shadow part of the top arrow of the freeze arrow)
    - frzTopX_Y (top arrow of freeze arrow)
  - frzBtmRootX_Y
    - frzBtmShadowX_Y (shadow part of the back arrow of the freeze arrow) * id affected by coordinates
    - frzBtmX_Y (back arrow of freeze arrow) * id affected by coordinates
```

#### 🛠 Corrections

- If you are changing coordinates by custom JS or other means for individual ids, please rewrite them with reference to the above.  
If possible, we recommend using grouped frzTopRootX_Y, frzBtmRootX_Y for control.
- Also, since ver 39.0.0, it is possible to insert custom JS for individual arrows and freeze arrows, so please consider using that method.
- They are `g_customJsObj.makeArrow` and `g_customJsObj.makeFrzArrow`, respectively, and have arguments.  
See [Release Notes for v39.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v39.0.0) for details.

### 2. change in the hierarchical structure of the play screen

- Starting with ver 39.0.0, the hierarchical structure of the play screen has been changed as follows.
- If you specify it for each id, it will not be affected, but if you use relative parent-child reference in custom JS, it will be affected.

#### Before modification

```
mainSprite
  - stepRoot0 - stepRootN
  - arrowSprite0 / arrowSprite1
  - frzHit0 - frzHitN
```

#### After modification

- Grouped sprites are now created for the step zone and freeze arrow hit portion.  
(stepSprite*N*, frzHitSprite*N*)
- In addition, mainSprite*N* was created to handle the step zone, arrow/freeze arrow, and freeze arrow hit portions together.
- The *N* part currently changes depending on the scroll direction, with "0" for the normal side and "1" for the reverse side.  
The step zone/arrows located in the upper part of the step zone will be in "0" and the lower part will be in "1".

```
mainSprite
  - mainSpriteN
    - stepSpriteN
      - stepRoot0 ～ stepRootN　* Only those belonging to Group N
    - arrowSpriteN
    - frzHitSpriteN
      - frzHit0 ～ frzHitN　* Only those belonging to Group N
```

#### 🛠 Corrections

- If you are using relative parent-child references in custom JS, please review the above as it will change the parent-child relationship of the div.
- Also, if you are processing for individual arrows and freeze arrows, please consider that method as well, since it is possible to insert custom JS since ver 39.0.0.
- They are `g_customJsObj.makeArrow` and `g_customJsObj.makeFrzArrow`, respectively, and have arguments.  
See [Release Notes for v39.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v39.0.0) for details.

### 3. Obsolete variables and their replacements

- g_baseDisp
  - Moved to g_settings.settingWindows. It supports adding pages.
It is now used in the same way as other settings systems.

```javascript
g_settings.settingWindows = [optionInit, settingsDisplayInit, exSettingInit];
g_settings.settingWindowNum = 0;
```

- g_jumpSettingWindow
  - Moved to g_moveSettingWindow. Use as follows.

```javascript
g_moveSettingWindow(); // go to the previous setting window (assumed to be used with the ">" button on the setting window)
g_moveSettingWindow(true, -1); // go to the previous setting window (assumed to be used with the ">" button on the setting window)
g_moveSettingWindow(false); // stay in the same window (specified by the return destination from the KeyConfig window)
```

#### 🛠 Corrections

- If you have created custom setting screens, please review the above for reference.

### 4. Handling of cases where judgment (g_judgObj) is rewritten directly

- The JudgRange setting was added in ver 39.0.0, and the judgment range can be changed on the settings screen.
- This screen also displays the currently set judging range.
- Depending on how you define it in Custom JS, it may not be reflected properly.

#### 🛠 Corrections

- If you rewrite g_judgObj directly, please do it before the setting screen.
  - g_customJsObj.preTitle (default setting, recommended since it only goes through once)
  - g_customJsObj.title (after the title screen is displayed)
- If you do not want other judgment types to be set, you can set them in the common setting file (`danoni_setting.js`) as follows  
If you do not want other judgment types to be set, add `judgRange : false, ` in the `g_presetObj.setUse` section of the common settings file (`danoni_setting.js`).
- If you want to change other judgments as well, you can rewrite `g_judgRanges` itself.

```javascript
g_judgRanges.Normal = [[2, 4, 6, 8, 16], [2, 4, 8]];
g_judgRanges.Narrow = [[2, 3, 4, 8, 16], [2, 4, 8]];
g_judgRanges.Hard = [[1, 3, 5, 8, 16], [1, 3, 8]];
g_judgRanges.ExHard = [[1, 2, 3, 8, 16], [1, 2, 8]]; 
```

### 5. Handling of PlayWindow and StepArea settings

- There is no problem in operation, but depending on the production direction, settings that collapse the screen, such as PlayWindow and StepArea, may cause unintended behavior.

#### 🛠 Corrections

- If you have a problem with unintended behavior, please specify `|playWindowUse=false|` or `|stepAreaUse=false|` individually.  
(Or, specify this on the work page.)

## ⭐ v37 -> v38
See the "Files Changed" section of the "Changelog".

### 1. separation from `resetColorAndGauge` function to `resetColorSetting` and `resetGaugeSetting` function
- Starting from ver38.0.0, in order to be able to use mathematical expressions in gauge setting, we have changed not to have them calculated until the setGauge function is called.
- Because of this, the `resetColorAndGauge` function has been abolished and separated into two functions, `resetColorSetting` and `resetGaugeSetting`.
- The actual usage is as follows.
```js
for (let j = 0; j < g_headerObj.keyLabels.length; j++) {

	// If chart file is split, load chart to get chart details
	if (g_stateObj.dosDivideFlg) {
		await loadChartFile(j);
		resetColorSetting(j);
	}
	getScoreDetailData(j);
}
const loopCount = g_stateObj.dosDivideFlg ? g_headerObj.keyLabels.length : 1;
for (let j = 0; j < loopCount; j++) {
	resetGaugeSetting(j);
}
```

#### 🛠 Corrections
- If you are using custom JS for the `resetColorAndGauge` function, please rewrite it with reference to the above.

## ⭐ v36 -> v37
See the "Files Changed" section of the "Changelog".

### 1. Abolish `danoni_legacy_function.js` and introduce `legacy_functions.js`
- Starting from ver37.0.0, `danoni_legacy_function.js`, a set of functions for past compatibility, has been discontinued and `legacy_functions.js` has been introduced instead.
- Since these functions are for v16 or earlier (most of them are v9 or earlier), they do not affect you if you started using them after v16 or later.

#### 🛠 Corrections
- If possible, consider migrating to a new function.
- If you want to continue to use functions for past compatibility, please migrate only the functions you use to Custom JS.

### 2. Elimination of unused constants
- Starting from ver37.0.0, a group of constants that have been unused since v31.3.0 have been removed.
- The new constants are `g_limitObj` and `g_graphColorObj`.

#### 🛠 Corrections
- If necessary, migrate from constants to object variables.
- Alternatively, you can redefine the original constants on the customjs side (this is easier for the time being).

|Old constants|New object variables|
|----|----|
|C_BTN_HEIGHT|g_limitObj.btnHeight|
|C_LBL_BTNSIZE|g_limitObj.btnSiz|
|C_LNK_HEIGHT|g_limitObj.lnkHeight|
|C_LBL_LNKSIZE|g_limitObj.lnkSiz|
|C_LEN_SETLBL_LEFT|g_limitObj.setLblLeft|
|C_LEN_SETLBL_WIDTH|g_limitObj.setLblWidth|
|C_LEN_SETLBL_HEIGHT|g_limitObj.setLblHeight|
|C_SIZ_SETLBL|g_limitObj.setLblSiz|
|C_LEN_SETMINI_WIDTH|g_limitObj.setMiniWidth|
|C_SIZ_SETMINI|g_limitObj.setMiniSiz|
|C_LEN_DIFSELECTOR_WIDTH|g_limitObj.difSelectorWidth|
|C_SIZ_DIFSELECTOR|g_limitObj.difSelectorSiz|
|C_LEN_DIFCOVER_WIDTH|g_limitObj.difCoverWidth|
|C_LEN_JDGCHARA_WIDTH|g_limitObj.jdgCharaWidth|
|C_LEN_JDGCHARA_HEIGHT|g_limitObj.jdgCharaHeight|
|C_SIZ_JDGCHARA|g_limitObj.jdgCharaSiz|
|C_LEN_JDGCNTS_WIDTH|g_limitObj.jdgCntsWidth|
|C_LEN_JDGCNTS_HEIGHT|g_limitObj.jdgCntsHeight|
|C_SIZ_JDGCNTS|g_limitObj.jdgCntsSiz|
|C_LEN_GRAPH_WIDTH|g_limitObj.graphWidth|
|C_LEN_GRAPH_HEIGHT|g_limitObj.graphHeight|
|C_LBL_TITLESIZE|g_limitObj.titleSiz|
|C_SIZ_MAIN|g_limitObj.mainSiz|
|C_SIZ_MUSIC_TITLE|g_limitObj.musicTitleSiz|
|C_CLR_SPEEDGRAPH_SPEED|g_graphColorObj.speed|
|C_CLR_SPEEDGRAPH_BOOST|g_graphColorObj.boost|
|C_CLR_DENSITY_MAX|g_graphColorObj.max|
|C_CLR_DENSITY_DEFAULT|g_graphColorObj.default|
|C_LEN_DENSITY_DIVISION|g_limitObj.densityDivision|

## ⭐ v35 -> v36
See the "Files Changed" section of the "Changelog".

### 1. Introduction of new color change specification (ncolor_data)
- Starting from ver36.0.0, the description specification of color change has been renewed.
- The existing color change (acolor_data, color_data) can still be used, but the new function is implemented only for ncolor_data.

#### 🛠 Corrections
- The new specification (ncolor_data) and the old specification (acolor_data, color_data) can be used together.
- When replacing [color_change (ncolor_data)](./dos-e0002-ncolorData) page as a reference for replacement.

### 2. Chart setting: elimination of colorDataType (ver 36.1.0 or later)
- Due to operational problems, colorDataType in the chart settings has been eliminated.  
If you use it, you may need to change the number of frames for individual color changes on freeze-arrow hits.

#### 🛠 Corrections
- |colorDataType=v6| is not available, please revise the number of frames specified for individual color change on freeze arrow hit as necessary.

## ⭐ v34 -> v35
See the "Files Changed" section of the "Changelog".

### 1. Change due to introduction of height change parameter `h`
- Starting from ver35.0.0, a parameter `h` has been implemented to dynamically change the window height.
- This is disabled by default, but if you wish to enable it, please keep in mind the coordinates specified in the background and mask.

#### 🛠 Corrections
- In Background and Mask Motion, if you are setting up a background or mask that matches the position of the step zone (bottom), you need to make the coordinate specification variable.
- In the background and mask motion, the variable `{}` can be used to specify the coordinates, so we will use that functionality. Adjust the position so that `g_headerObj.playingY + g_headerObj.playingHeight` is at the bottom of the screen size.
- This setting is handled when the height change parameter `h` is enabled. If it is disabled, no action is required.
```
|back_data=
400,2,Flow test,,100,{g_headerObj.playingY + g_headerObj.playingHeight - 50},36,0,0,fromBig,100,forwards
|
```

## ⭐ v33 -> v34
See the "Files Changed" section of the "Changelog".

## ⭐ v32 -> v33
See the "Files Changed" section of the "Changelog".

### 1. skin file specification change
- Starting with ver33.0.0, the positioning of skin files has changed and they are now files for setting custom properties.
- If you have created your own skin file, you must either change to the new method or use the existing one.  
If you have created your own skin file, you must either change to the new method or use the old one.

#### 🛠 Corrections
- If changing to the new method, the skin file needs to be reworked.
- When using a background image, the reference path must be changed from when specifying CSS directly (./css) and the chart settings (./js).
- Reference: [CSS Skin specification](./AboutSkin), [CSS skin change](./dos-e0008-styleData)

## ⭐ v31 -> v32
See the "Files Changed" section of the "Changelog".

### 1. Change custom key definitions by separating left and right key assignments for Shift, Ctrl, and Alt keys
- Starting from ver32.0.0, the left and right keys for Shift, Ctrl, and Alt are now distinguished.
As a result, the conventional Shift, Ctrl, and Alt keys are assigned only to the left side.
If you want to assign them to the right keys, you will need to review the value of "keyCtrlX" in the custom key definition.

|KeyCode|KeyboardEvent.code|
|----|----|
|16|ShiftLeft|
|17|ControlLeft|
|18|AltLeft|
|256|ShiftRight|
|257|ControlRight|
|258|AltRight|

#### 🛠 Corrections
- Please revise the custom key definition "keyCtrlX" according to the table above when assigning it to the key on the right side.

## ⭐ v30 -> v31
See the "Files Changed" section of the "Changelog".

### 1. Items to be changed in skin files due to additional setting items
- Starting with ver 31.0.0, a new setting item "HitPosition" has been added. 
This change requires additional settings if you have defined your own skin files.

#### 🛠 Corrections
- Define colors for "HitPosition" and add them to "danoni_skin_XXX.css" with reference to the following.  
* `XXX` is the skin name.
```css
.settings_HitPosition::first-letter {
	color: #ff99ff;
}
```
- Also, the "Opacity" setting is also color-changed, so please change the color if necessary.
```css
.settings_Opacity::first-letter {
	color: #ee99ff;
}
```

### 2. Change the vertical size of buttons for settings on the settings screen (including Display settings)
- The vertical size of buttons for settings has been changed from "23px" to "22px". 
If you have your own design, you may need to adjust the vertical spacing between setting items as it will become narrower.
- Before the change is on the left side, and after the change is on the right side.

<img src="https://user-images.githubusercontent.com/44026291/226182004-8c0abcbf-9ad9-4e3d-9327-8045a91fb93d.png" width="50%"><img src="https://user-images.githubusercontent.com/44026291/226181963-30faddfd-36a8-4d19-8861-c6a01bbd99e1.png" width="50%">

#### 🛠 Corrections
- For unique designs, please adjust the vertical size of the setting item to fit within `22px`.

### 3. 11ikey pattern 2 abolished by adding "ShapeGroup", and "ConfigType" abolished
- "ShapeGroup" has been added since ver31, which eliminates 11ikey pattern 2.
- If you have specified 11ikey pattern 2 (`11i_1`) as an abbreviation in your custom key definition, you cannot use it from now on.
- From now on, Pattern 2 can be reproduced by changing the "ShapeGroup" in Pattern 1 of 11ikey.

<img src="https://user-images.githubusercontent.com/44026291/226166916-ff173fbc-b1a4-43ad-960a-b11d1fef179f.png" width="70%">

- In addition, the related buttons for "ConfigType" have been eliminated and the buttons for "ColorType," "ColorGr." and "ShuffleGr." have been rearranged accordingly.

#### 🛠 Corrections
- If you have specified the 11ikey pattern 2 (`11i_1`) as an abbreviation in the custom key definition, delete the specification.
- If the related button in "ConfigType" is specified as coordinates, modify it so that it does not refer to them.

### 4. Add button to skip key pattern (ver30.5.0 or later)
- Starting with ver 30.5.0, a button for skipping key patterns has been implemented in the key configuration screen. 
This has increased the number of buttons, so if you have a custom design, you will need to accommodate the additional buttons.
- The IDs corresponding to the skip buttons are "btnPtnChangeRR" and "btnPtnChangeLL".

#### 🛠 Corrections
- If you are specifying individual coordinates for each design, please modify the above as well.

## ⭐ v29 -> v30
See the "Files Changed" section of the "Changelog".

### 1. Change in Initial Display Method of Key Configuration Screen
- Starting with ver 30.0.1, the initial display method of the key configuration screen has been changed to always refer to partial key types groups.  
- If the "keyGroupX" setting is not used for custom key definitions, the behavior has been changed to force all keys to be displayed.
- If you have erased some step zones in a key change work, please check the behavior to be sure.

#### 🛠 Corrections
- If all keys are displayed in the above, a workaround is possible by using "keyGroupX" and "keyGroupOrder". 
Suppose you want to display only the first five arrows for the key configurations you want to initially display, and hide all other arrows.
In this case, the key group of the key configurations to be initially displayed is set to "5" and the key group for the overall display is set to "A" as shown below.
```
|keyExtraList=Tr|
|keyGroupTr=5/A,5/A,5/A,5/A,5/A,A,A,A,A,A,A,A,A,A,A,A,A,A,A,A|
|keyGroupOrder=5| <- Control to display only the arrow of key group "5" on the key config.
```
- If you are using customjs to control the display of keys, put the following settings in the chart. 
This way, only some of the arrows will be visible in the key configurations, and all the arrows will be visible in the play screen.
```
|keych_data=0,A| <- Make all arrows visible from the beginning (show/hide control is still done by "customjs" as before)
```
- Note that the fundamental response is to use **keyGroupX** and **keych_data** to control the proper display.
(since the amount of customjs writing can be greatly reduced)

## ⭐ v28 -> v29
See the "Files Changed" section of the "Changelog".

### 1. Mandatory use of "g_workObj.judgFrzHitCnt[]".
- Starting from ver. 29.0.0, with the start of getting Fast/Slow of freeze-arrow (starting point), "g_workObj.judgFrzHitCnt[]" is required to be used.  
Initialization of "g_workObj.judgFrzHitCnt[]" is now mandatory, regardless of whether or not the starting point of freeze arrow is determined.
- Although initialization is performed for the necessary key lanes in "getArrowSettings" before the play screen, it is not necessary to initialize "g_workObj.judgFrzHitCnt[]". 
However, if lanes are forced to be added later (e.g., by changing keys), the lanes must be initialized as well. 
(This case is considered to be limited).

#### 🛠 Corrections
- The actual source specifies the following.
If necessary, initialize with 1 for the additional lanes.
```javascript
g_workObj.judgFrzHitCnt = [...Array(keyNum)].fill(1);
```

### 2. Id: diffFJ
- With the implementation of Fast/Slow for freeze-arrow starting points, we now use "diffFJ", which was previously unused.  
If you are switching between displaying and not displaying "diffJ", Fast/Slow notation for arrows, you must also control "diffFJ", the Fast/Slow notation for freeze-arrow starting points.
- If you simply do not want to display Fast/Slow from the beginning, you can do so from [Display's chart settings](./dos-h0057-displayUse).

#### 🛠 Corrections
- If you want to dynamically switch the Fast/Slow notation in your work, make sure that `diffFJ`, Fast/Slow at the start of freeze-arrow, is also subject to change.

## ⭐ v27 -> v28
See the "Files Changed" section of the "Changelog".

### 1. Change of buttons on the chart details screen (only for users who migrated from ver27.7.0 or earlier)
- Starting from ver. 27.8.0, the button layout of the "chart Details" screen in the Settings screen has been changed. 
If you have changed the design externally, you need to review the id names.

#### 🛠 Corrections
- Please review the id names by referring to the following and [ID reference](./IdReferenceIndex), please review the id names.
    - Deleted: lnkScoreDetail, lnkScoreDetailB (due to abolishment of common button)
    - Add: lnkSpeedG, lnkDensityG, lnkToolDifG (to add individual buttons)


## ⭐ v26 -> v27
See the "Files Changed" section of the "Changelog".

### 1. Elimination of transition frame from play screen to result screen
- Eliminate 100 millisecond transition frame from play screen to results screen.

#### 🛠 Corrections
- If you are creating a result motion that transitions from the play screen to the results screen, please review the number of frames in the result motion. 
Please review the number of frames in the result motion. 
(backresult_data, maskresult_data)

### 2. Functions moved to "danoni_legacy_function.js"
- The following functions that are not used in the current source have been moved to "danoni_legacy_function.js". 
Target: loadScript, importCssFile, loadMultipleFiles  

#### 🛠 Corrections
- If you wish to use this function in the future, please upload "lib/danoni_legacy_function.js" to your server. 
We recommend commenting out any unused functions.

## ⭐ v25 -> v26
See the "Files Changed" section of the "Changelog".

### 1. Change arguments of some internal functions
- Due to code cleanup, some function arguments have been changed.
(Since these functions are for internal use, there are almost no cases of direct references to them.)

|Function name|Conventional|After change|
|----|----|----|
|mergeColorData|_header<br>(Default argument: `color`)|_header<br>(Default argument: ``)|
|changeColors|_mkColor, _mkColorCd, _objType|_mkColor, _mkColorCd, _header, _name|
|changeCssMotions|_mkCssMotion, _mkCssMotionName, _name|_header, _name, _frameNum|

#### 🛠 Corrections
- If you are using these functions on the custom side, review the arguments.

## ⭐ v24 -> v25
See the "Files Changed" section of the "Changelog".

### 1. Change in retention of data before fade-in
- Starting with v25.0.0, the data before fade-in is retained for lyrics and background/mask motion in principle. 
However, those on the same level are excluded, as they are not needed in principle.  
- Most of the changes are unaffected by this change, but if you are using CSS fade-out in the background/mask display a lot, you may find it difficult to use the fade-out in the background/mask display.
When playing with fade-ins, there is a possibility that the display will be incorrect. 
If you specify Hierarchy:"ALL" or empty in the hierarchy specification after fade-out, you will not be affected by this change.

#### Unaffected Examples
```
300,0,lyrics display
500,0      // contains a sentence that removes the display
```

#### 🛠 Corrections (Method 1)
- Pick out the names of the animations that are faded out by CSS and list them in the following variable names in "danoni_setting.js". 
Note that the following list will be searched for partial matches, so if some of the strings can be shared, it is better to group them together to reduce the number of descriptions.
```javascript
g_presetObj.stockForceDelList = {
	word: [],
	back: [`fade`, `out`, `disappear`],
	mask: [`fade`, `out`],
};
```

- [Designation by work](./dos-h0085-stockForceDel) is also possible. 

#### 🛠 Corrections (Method 2)
- The following statement in "danoni_setting.js" can be used to keep the existing settings. 
This is a method to disable all settings at once, and is useful for immediate countermeasures.
```javascript
const g_presetObj.unStockCategories = [`word`, `back`, `mask`];
```

### 2. Change in handling of internal variable names
- Starting with ver 25.1.0, the handling of internal variables has been changed so that individual and overall color changes are handled together.  
The handling of internal variables has been changed.

#### Variable names merged

|Variable name before|Variable name after change|Usage|
|----|----|----|
|g_workObj.mkColor<br>g_workObj.mkAColor|g_workObj.mkColor|Individual and overall color change (arrow type)|
|g_workObj.mkColorCd<br>g_workObj.mkAColorCd|g_workObj.mkColorCd|Individual and overall color change (color code for arrow)|
|g_workObj.mkFColor<br>g_workObj.mkFAColor|g_workObj.mkFColorNormal<br>g_workObj.mkFColorNormalBar<br>g_workObj.mkFColorHit<br>g_workObj.mkFColorHitBar|Individual and overall color change (freeze-arrow type)|
|g_workObj.mkFColorCd<br>g_workObj.mkFAColorCd|g_workObj.mkFColorNormalCd<br>g_workObj.mkFColorNormalBarCd<br>g_workObj.mkFColorHitCd<br>g_workObj.mkFColorHitBarCd|Individual and overall color change (color code for freeze-arrow)|

#### Variables with the same name but different array handling

|Target variables|Previous|After change|
|----|----|----|
|g_scoreObj.colorData|1 set of 3 (number of frames, color number, color code)|1 set of 4 (number of frames, color number, color code, overall color change flag)|

#### 🛠 Corrections
- If you are using these groups of variables, please revise the variable names as above.

## ⭐ v23 -> v24
See the "Files Changed" section of the "Changelog".

### 1. Partial change of label and message definition override specification (danoni_setting.js)
- Due to the multi-language support introduced in v24.0.0, there are changes in the definitions of g_local_msgObj and g_local_lblNameObj.

|Previous|After change|
|----|----|
|g_local_msgObj.(ID name)|g_local_msgObj.**Ja**.(ID name)|
|g_local_lblNameObj.(ID name)|g_local_lblNameObj.**Ja**.(ID name)|

#### 🛠 Corrections
- If you are using these variables, please revise the variable names as above.

### 2. Setting label override for main screen
- For `g_lblRenames` defined in "danoni_setting.js", if you want to apply the label override defined in 1. to the main screen as well, some additions are required.

#### 🛠 Corrections
- Please add the following settings to "danoni_setting.js".
```javascript
const g_lblRenames = {
	option: true,
	settingsDisplay: true,
	main: true, // Added this row
	keyConfig: true,
	result: true,
};
```

### 3. Note for modifying `g_msgObj, g_lblNameObj` directly
- With the multilingual support in v24.0.0, `g_msgObj` and `g_lblNameObj` are now overwritten once with data from `g_lang_msgObj.(lang)` and `g_lang_lblNameObj.(lang)`.
- This may cause the display name to change when directly changing `g_msgObj` or `g_lblNameObj`, there is a possibility that the display name will not be changed.

#### 🛠 Corrections
- Please stop modifying `g_msgObj`, `g_lblNameObj` directly and consider creating another `danoni_setting.js`.
- Using [settingType](./dos-h0056-settingType), you can create a common setting for a separate group. If you specify `|settingType=works|`, you can make `danoni_setting_works.js` the common setting for that work.
- Then you can use `g_local_msgObj.(lang)` and `g_local_lblNameObj.(lang)` instead of `g_msgObj` and `g_lblNameObj` to overwrite messages.

```javascript
// danoni_setting_works.js (defined in a separate configuration file)
g_local_msgObj.Ja = {
    difficulty: `Select a chart. Not used in this work`,
    shuffle: `Not available for this work`,
};
```

## ⭐ v22 -> v23
See the "Files Changed" section of the "Changelog".

### 1. Some variables in default image set (danoni_setting.js) changed
- The variable names for the default image set introduced in v22.5.1 have changed.

```javascript
// Previous variable setting
const g_presetImageSet = `classic,png`;

// New variable setting
const g_presetImageSets = [`classic,png`];
```
#### 🛠 Corrections
- If you are using the old variables, change to use the new variables.

## ⭐ v21 -> v22
See the "Files Changed" section of the "Changelog". 

### 1. Partial design change of the key configuration screen
- Buttons have been added along with the implementation of the shuffle group change function and the temporary initial arrow color change function.

|ID name|Change details|
|----|----|
|lblshuffleGroup|ShuffleGroup label|
|lnkShuffleGroup|ShuffleGroup button|
|sArrow*N*|Shuffle group number display label * *N* is numbered|

#### 🛠 Corrections
- If an overall design change is to be made, please modify the coordinates of the above ID name.

### 2. Functions moved to "danoni_legacy_function.js"
- The following functions that are not used in the current source have been moved to "danoni_legacy_function.js". 
Target: createSprite 

#### 🛠 Corrections
- If you wish to use this function in the future, please upload "lib/danoni_legacy_function.js" to your server. 

## ⭐ v20 -> v21
See the "Files Changed" section of the "Changelog". 

### 1. Specification change of some functions
- Some functions have been eliminated or their arguments have been changed.

|Function names|Change details|
|----|----|
|resetCursor|Deleted arguments|
|resetCursorMain|Eliminated|
|resetCursorReplaced|Eliminated|
|resetCursorALL|Eliminated|
|setKeyConfigCursor|Deleted arguments|

#### 🛠 Corrections
- Note that if you are using "customJs", etc.

### 2. Functions moved to "danoni_legacy_function.js"
- The following functions that are not used in the current source have been moved to "danoni_legacy_function.js". 
Target: checkArrayVal, getStrLength, paddingLeft, createDivCustomLabel  

#### 🛠 Corrections
- If you wish to use this function in the future, please upload "lib/danoni_legacy_function.js" to your server. 

## ⭐ v19 -> v20
See the "Files Changed" section of the "Changelog". 

### 1. variable renaming
- Variables that are not used in the current source code or that will cause problems in future enhancements were renamed.

<details>
<summary>List of variables to be changed (click to open/close)</summary>

#### Judgment characters

|Previous|After change|Default value|
|----|----|----|
|C_JCR_II|g_lblNameObj.j_ii|"(・∀・)ｲｲ!!"|
|C_JCR_SHAKIN|g_lblNameObj.j_shakin|"(`・ω・)ｼｬｷﾝ"|
|C_JCR_MATARI|g_lblNameObj.j_matari|"( ´∀`)ﾏﾀｰﾘ"|
|C_JCR_SHOBON|g_lblNameObj.j_shobon|"(´・ω・`)ｼｮﾎﾞｰﾝ"|
|C_JCR_UWAN|g_lblNameObj.j_uwan|"( `Д´)ｳﾜｧﾝ!!"|
|C_JCR_KITA|g_lblNameObj.j_kita|"(ﾟ∀ﾟ)ｷﾀ-!!"|
|C_JCR_IKNAI|g_lblNameObj.j_iknai|"(・A・)ｲｸﾅｲ"|

#### Position of judgment area in "g_judgObj"

|Previous|After change|Default value|
|----|----|----|
|C_JDG_II|g_judgPosObj.ii|0|
|C_JDG_SHAKIN|g_judgPosObj.shakin|1|
|C_JDG_MATARI|g_judgPosObj.matari|2|
|C_JDG_SHOBON|g_judgPosObj.shobon|3|
|C_JDG_UWAN|g_judgPosObj.uwan|4|
|C_JDG_KITA|g_judgPosObj.kita|0|
|C_JDG_SFSF|g_judgPosObj.sfsf|1|
|C_JDG_IKNAI|g_judgPosObj.iknai|2|

#### Configuration Variables

|Previous|After change|
|----|----|
|g_speeds|g_settings.speeds|
|g_speedNum|g_settings.speedNum|
|g_motions|g_settings.motions|
|g_motionNum|g_settings.motionNum|
|g_scrolls|g_settings.scrolls|
|g_scrollNum|g_settings.scrollNum|
|g_reverses|g_settings.reverses|
|g_reverseNum|g_settings.reverseNum|
|g_shuffles|g_settings.shuffles|
|g_shuffleNum|g_settings.shuffleNum|
|g_autoPlays|g_settings.autoPlays|
|g_autoPlayNum|g_settings.autoPlayNum|
|g_gauges|g_settings.gauges|
|g_gaugeNum|g_settings.gaugeNum|
|g_adjustments|g_settings.adjustments|
|g_adjustmentNum|g_settings.adjustmentNum|
|g_volumes|g_settings.volumes|
|g_volumeNum|g_settings.volumeNum|
|g_appearances|g_settings.appearances|
|g_appearanceNum|g_settings.appearanceNum|
|g_opacitys|g_settings.opacitys|
|g_opacityNum|g_settings.opacityNum|
|g_scoreDetails|g_settings.scoreDetails|
|g_scoreDetailNum|g_settings.scoreDetailNum|

#### Display position of button to advance to previous or next setting

|Previous|After change|
|----|----|
|C_LBL_SETMINIL|g_settingBtnObj.chara.L|
|C_LBL_SETMINILL|g_settingBtnObj.chara.LL|
|C_LBL_SETMINIR|g_settingBtnObj.chara.R|
|C_LBL_SETMINIRR|g_settingBtnObj.chara.RR|
|C_LBL_SETMINIL_LEFT|g_settingBtnObj.pos.L|
|C_LBL_SETMINILL_LEFT|g_settingBtnObj.pos.LL|
|C_LBL_SETMINIR_LEFT|g_settingBtnObj.pos.R|
|C_LBL_SETMINIRR_LEFT|g_settingBtnObj.pos.RR|

</details>

#### 🛠 Corrections
- If you have a custom group of applicable variables, please change them to the new variables.

### 2. Functions moved to "danoni_legacy_function.js"
- The following functions that are not used in the current source have been moved to "danoni_legacy_function.js". 
Target: createLabel  

#### 🛠 Corrections
- If you wish to use this function in the future, please upload "lib/danoni_legacy_function.js" to your server. 

### 3. `g_resultMsgObj` is obsolete (since ver19.5.1)
- g_resultMsgObj`, which manages the html part of the display part of "FULL COMBO" and "Perfect", is obsolete.

#### 🛠 Corrections
- If you are using this function, consider using the alternative function `resultViewText`.

### 4. Change the position of the button to go back to the Settings screen from the Display screen
- The button to move from the Settings screen to the Display screen has been unified with the button to move from the Settings screen to the Display screen. 
ID names remain the same, so individual settings can be made.

#### 🛠 Corrections
- If the button is custom made, please make sure that the appearance of the button is not affected.

### 5. Removal of old variables representing step zone positions
- Variables such as `g_stepY` and `g_distY` that used to represent the step zone position have been officially moved to g_posObj.

|Previous|After change|
|----|----|
|g_stepY|g_posObj.stepY|
|g_stepYR|g_posObj.stepYR|
|g_distY|g_posObj.distY|
|g_reverseStepY|g_posObj.reverseStepY|

#### 🛠 Corrections
- Old variables are no longer available after v20. 
If you are using them on the custom side, please replace the variables.

| [< How to upgrade](./HowToUpdate) | **Migration Guide** | [Update Info >](./UpdateInfo) |
