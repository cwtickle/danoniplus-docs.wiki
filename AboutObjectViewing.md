
**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AboutObjectViewing)**

| [< Object hierarchy](./DOM) | **Object viewing specification** | [Pseudo-frame processing specification >](./AboutFrameProcessing) |

# Object viewing specification

- This is the specification of the object display (`formatObject` function) that is displayed on the precondition screen and data management screen.
- Basically, it is formatted and displayed in JSON format, but decorated when displayed on the screen.

## Common

- The list of objects to be displayed on the preconditions screen is managed in `g_settings.preconditions`.
- The list as of ver40.6.0 is as follows. You can also add your own custom JS.

```javascript
g_settings.preconditions = [
    `g_rootObj`, `g_headerObj`, `g_keyObj`, `g_scoreObj`, `g_workObj`,
    `g_detailObj`, `g_stateObj`, `g_attrObj`, `g_editorTmp`,
];
```

### Objects

- Display in the form `"property name": {content}`.
- If there are objects in the property, they are nested.

<img src="https://github.com/user-attachments/assets/96c05ab2-11cf-4dfa-a4b2-bb4e7c3ca691" width="50%">

### Arrays

- Arrays are specified to be formatted only once when there are two or more arrays of two dimensions.

<img src="https://github.com/user-attachments/assets/484f5e8d-113f-4673-9f65-857e6368a53f" width="60%">

### Color code (when decoration is enabled)

- Detects color codes (6 or 8 digits) and writes actual colors together.

<img src="https://github.com/user-attachments/assets/8024918a-bb39-4b14-a466-fabfe60f1159" width="70%">

### Bool value (when decoration is enabled)

- Detects true/false and ON values for decoration.

<img src="https://github.com/user-attachments/assets/08dba19d-86b2-45b8-9b5d-1eecbf8df56d" width="60%">

### Display assigned keys (when decoration is enabled, limited to properties)

- Target properties: keyCtrl*X*, keyRetry*X*, keyTitleBack*X*
- Converts internally stored key codes into actual assigned keys and displays them.
- It is switched according to the language setting.

<img src="https://github.com/user-attachments/assets/be446ccf-6dc4-48f6-8134-c97515106a48" width="60%">

### Show scroll direction (when decoration is enabled, limited to properties)

- Target property: scrollDir*X*
- Scroll direction is indicated with a color.

<img src="https://github.com/user-attachments/assets/d500c109-8bd8-4b47-adc8-8c8f6c3dfcd7" width="60%">

### Array set display (when decoration is enabled, limited to properties)

- Target properties: colorData, scrollchData, etc. (Defined by g_dataSetObj)
- Display a pair of arrays, such as one set of three, divided into rows.
- Number of frames: display1, display2` format.

<img src="https://github.com/user-attachments/assets/821783cd-153a-4660-bf84-af5a43c95fb1" width="60%">

- The target is defined in g_dataSetObj and as of ver40.6.0 is as follows. Specify the number per set in the property name.

```javascript
const g_dataSetObj = {
    2: [`speedData`, `boostData`],
    4: [`colorData`, `arrowCssMotionData`, `frzCssMotionData`,
        `dummyArrowCssMotionData`, `dummyFrzCssMotionData`],
    5: [`ncolorData`, `scrollchData`],
}
```

### Arrays of 100 or more (when decorations are enabled)

- If the array length is 100 or more, it is displayed in the format `array number: contents`.

<img src="https://github.com/user-attachments/assets/5cb1e038-7b7e-4522-8676-eefb92d06e84" width="50%">


## Custom key type definitions for Dancing☆Onigiri editor (CW Edition compatible)

- The g_editorTmp object automatically generates a definition format that can be used with the Dancing☆Onigiri editor (CW Edition compatible).

### Basic Specifications

- In the editor, up, down, left, right, "B" and "Space" are reserved, so they are substituted by other keys.
- It does not look to see if there is the same one at the substitution destination. If so, please adjust them individually.
- As for the id value, it is defined as `keyCtrlX number of lists x 100 + (random number from 0 to 99)`.
We cannot check if this is also the same as the existing editor's id value, so please change it if necessary.

|Original key|Alternate key|
|----|----|
|ArrowLeft|KeyU|
|ArrowDown|KeyI|
|ArrowUp|Digit8|
|ArrowRight|KeyO|
|Space|KeyG|
|KeyB|KeyH|
|Enter|BackSlash|
|ShiftLeft|KeyZ|
|ShiftRight|Slash|
|Tab|KeyQ|

<img src="https://github.com/user-attachments/assets/1329dbb4-6885-4905-977a-846671049387" width="90%">

### If there is a keyGroup definition (mainly transkey type)

- If there is a keyGroup*X* definition, split the definition by keyGroup.
- Property names are displayed as `keytype_1, keytype_2, ... `.

<img src="https://github.com/user-attachments/assets/1e7fefe0-3695-486e-a702-a481e961d05a" width="90%">

## Custom key type definitions for Dan-Oni chart editor ver3

- The g_editorTmp2 object automatically generates a definition format that can be used in Dan-Oni chart editor ver3.

### Basic Specifications

- If there are multiple custom key types, the output will be for multiple keys, so it is assumed that they will be cut out and used.

|Items|Auto-generated specifications|
|----|----|
|\$key|Key name in the custom key type definition, not the name set in keyNameX.|
|\$map|Color for each lane. Up to 7 can be specified, so if more than 7 are specified, the number is reassigned from 0. Also, unlike CW Edition, rice balls are equivalent to 0 (2 for CW Editon), so only 0 to 2 are assigned in the order 1, 2, 0. |
|\$pos|Column width. Defaults to 24, set to 28 if non-arrow is specified.<br>\* Determined by reference to the value of stepRtnX.|
|\$txt|The text to display at the top of the column. Displays the name of the assigned key; even if there are multiple keys for one key, only one type is displayed. Also, commas are removed because commas cannot be used due to delimiters.|
|\$conv1|Routine for performing in-range note position transformations. Only mirror placement is automatically generated. Use existing shuffle groups to set up mirrors between shuffle groups. If there is more than one, it will be auto-generated for more than one.|

<img src="https://github.com/user-attachments/assets/a2d92a93-e04a-4305-b4b0-5a44d4a1f99f" width="80%">

## Changelog

|Version|Change details|
|----|----|
|[v40.7.0](./Changelog-latest#v4070-2025-03-22)|- Added the ability to automatically generate custom key type definitions for Dan-Oni Chart Editor ver3.<br>- Supported for automatic generation of orderGroups for custom key type definitions for Dancing☆Onigiri Editor (CW Edition compatible).|
|[v40.6.0](./Changelog-latest#v4060-2025-03-16)|- Added setting to display actual assigned keys for keyRetryX and keyTitleBackX.<br>- Added a setting that detects when the value is "ON" and decorates it.|
|[v40.3.1](./Changelog-latest#v4031-2025-03-10)|- Added settings for array set display.|
|[v40.3.0](./Changelog-latest#v4030-2025-03-08)|- Added the ability to automatically generate custom key definitions for Dancing☆Onigiri Editor (CW Edition compatible).|
|[v40.2.0](./Changelog-latest#v4020-2025-03-07)|- Added setting to detect and decorate Boolean values.<br>- Added scroll direction display decoration setting.|
|[v40.0.0](./Changelog-latest#v4000-2025-03-01)|- Added a setting to display each array element when the array length is 100 or greater.|
|[v39.7.0](./Changelog-v39#v3970-2025-02-20)|- Added setting to display actual color in the color code section.<br>- Added setting to display actual assigned keys in key code.|
|[v39.5.0](./Changelog-v39#v3950-2025-02-15)|- Initial implementation|


| [< Object hierarchy](./DOM) | **Object Viewing Specification** | [Pseudo-frame processing specification >](./AboutFrameProcessing) |
