**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0019-customjs)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- resultValsView](dos-h0095-resultValsView) || **customJs** | [customCss ->](dos-h0086-customcss) |

## customJs (customjs)
- Specify custom js file
- **Common settings -> [g_presetObj.customJs](dos-s0002-customFile)**

### Usage
```
|customJs=danoni_custom.js,danoni_custom-0190.js|
|customJs=danoni_custom.js,(..)special.js|  // The second refers to the same directory as the works page
|customJs=*,special.js|  // The first applies the file specified in "g_presetObj.customJs"
|customJs=https://cdn.jsdelivr.net/gh/cwtickle/kirizma-cw@v2/js/kstyle.js|  // CDN site
```

### Overview
Specify a custom js file that can perform interrupt processing for each work.  
By default, "danoni_custom.js" is loaded. 
You can specify up to two files separated by commas. 
The limit of two files has been removed in ver25.3.0 and later, and more than three files can be specified.

Since ver 27.1.0, the contents specified in [g_presetObj.customJs](dos-s0002-customFile) can be applied by specifying "*".  
When the following is specified,
```javascript
g_presetObj.customJs = `init.js,initX.js`;
```
and if you specify the following in the chart settings,
```
|customJs=*,special.js|
```
it has the same meaning as the following definition.
```
|customJs=init.js,initX.js,special.js|
```

#### Language-specific settings (Since ver32.7.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|customJs|customJs**En**|customJs**Ja**|
|customjs|customjs**En**|customjs**Ja**|

### Related pages
- [masktitleButton](dos-h0043-masktitleButton) [:pencil:](dos-h0043-masktitleButton/_edit) Enable/disable a set of buttons on the title screen
- [maskresultButton](dos-h0044-maskresultButton) [:pencil:](dos-h0044-maskresultButton/_edit) Enable/disable a group of buttons on result screen
- [**skinType**](dos-h0054-skinType) [:pencil:](dos-h0054-skinType/_edit) Skin setting
- [**settingType**](dos-h0056-settingType) [:pencil:](dos-h0056-settingType/_edit) Common setting name
- [customcss](dos-h0086-customcss) [:pencil:](dos-h0086-customcss/_edit) Specify custom css file
- [Common settings](dos_setting) &gt; [Custom file settings](dos-s0002-customFile)

### Changelog

|Version|Change details|
|----|----|
|[v40.6.0](./Changelog-v40#v4060-2025-03-16)|- Full URL display is supported exclusively on CDN sites (jsdelivr, unpkg).|
|[v32.7.0](Changelog-v32#v3270-2023-07-17)|- Supports for camel notation designation.<br>- Support for language-specific settings.|
|[v27.1.0](Changelog-v27#v2710-2022-03-25)|- Implemented the ability to specify abbreviations for contents specified in the common settings file.|
|[v25.3.0](Changelog-v25#v2530-2022-01-16)|- Eliminate the maximum 2-file limit|
|[v19.3.0](Changelog-v19#v1930-2021-01-30)|- Supports combination of current directory specification and subdirectories|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|- Change to refer to the same directory as the work page by specifying `(..)` at the beginning|
|[v1.0.0<br>(v0.40.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- resultValsView](dos-h0095-resultValsView) || **customJs** | [customCss ->](dos-h0086-customcss) |
