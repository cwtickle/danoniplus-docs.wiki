**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AboutCustomJs)**

| [< Pseudo-frame processing specification](./AboutFrameProcessing) | **Interrupt processing by custom js (skin js)** | [Custom functions specification >](./AboutCustomFunction) |

# Interrupt processing by custom-JS (skin-JS)
In the Dancing☆Onigiri(CW Edition) source, you can change the information of objects in the screen without directly modifying `danoni_main.js` by interrupting the process with a custom js file or skin js file.    
Please refer to the pages of [ID List](idReferenceIndex) for more information about accessible objects.  

The functions for skins are intended for use when font size, color change, etc. cannot be controlled by CSS, but can be used in the same way as custom js.  

Some changes have been made to the definition of custom functions since ver25.3.0. See also [Defining Custom Functions](AboutCustomFunction).  
The following diagram assumes that the following settings have been made. The skin Js names are for convenience only. The actual skin Js name should be in the format "danoni_skin_(skin name).js".

### Example of specifying a function on the custom Js side
```javascript
function preTitle1 () {
    // processing
}
g_customJsObj.pretitle.push(preTitle1);
```
### Example of specifying a function on the skin Js side
```javascript
function skinTitle1 () {
    // processing
}
g_skinJsObj.title.push(skinTitle1);
```

## Interrupt processing flow by screen
- The names listed in the squares represent function names.
- The function names listed in custom1, custom2, skin1, skin2 do not exist from the beginning and must be defined according to the configuration example above.

### Title screen (titleInit)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/ddaeb8a0-6725-46ea-80e9-8f57b4006ed5" width="80%">

### Setup screen (optionInit)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/4ab981cb-727b-4268-bf73-9bb3dc02ab9c" width="80%">

### Display screen (settingsDisplayInit)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/f731affa-9731-4236-a5ff-fae14aa4e3bf" width="80%">

### Key configuration screen (keyConfigInit)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/7a7f2ad3-72b4-4f21-8f81-3bf20329cf75" width="80%">

### 読込画面 (loadingScoreInit)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/cb573630-0799-4b23-9e67-7572a2a4375d" width="80%">

### Play screen (mainInit)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/e88b4481-ac65-4bbe-9e2a-03f1e76ed9c1" width="80%">

### Result screen (resultInit)
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/99fd3d83-7e8e-43d6-9e8a-46c5c2e160d8" width="80%">

## Restrictions on interrupt functions
- Basically, within the same screen, the IDs defined in [ID List](./IDReferenceIndex) can be used as long as they are within the same screen.  
However, buttons that move to other screens cannot be accessed.
- The IDs defined in the Object List, the outer functions (not intra-function functions) can be used.

## Related pages
- [**customJs**](dos-h0019-customjs) Specify custom js file
- [**skinType**](dos-h0054-skinType) Skin setting

| [< Pseudo-frame processing specification](./AboutFrameProcessing) | **Interrupt processing by custom js (skin js)** | [Custom functions specification >](./AboutCustomFunction) |
