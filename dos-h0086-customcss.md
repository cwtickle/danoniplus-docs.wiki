**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0086-customcss)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- customJs](dos-h0019-customjs) | **customCss** | [preloadImages ->](dos-h0021-preloadImages) |

## customCss (customcss)
- Specify custom css file
- **Common settings -> [g_presetObj.customCss](dos-s0002-customFile)**

### Usage
```
|customCss=danoni_custom.css,(..)special.css| // The second refers to the same directory as the work page
|customCss=*,special.css|  // The first applies the file specified in "g_presetObj.customCss"
|customCss=https://cdn.jsdelivr.net/gh/cwtickle/kirizma-cw@v2/css/kstyle.css| // CDN site
```
### Overview
Specify a css file to be loaded separately from the existing css file. 
The way to specify is the same as "customjs". 
The default is to refer to the css file in the "css" directory. 
As with other chart settingss, relative paths and same-path specifications `(..)` is supported.

Since ver 27.1.0, the contents specified in [g_presetObj.customCss](dos-s0002-customFile) can be applied by specifying "*".  
When the following is specified,
```javascript
g_presetObj.customCss = `init.css`;
```
and if you specify the following in the chart settings,
```
|customCss=*,special.css|
```
it has the same meaning as the following definition.
```
|customCss=init.css,special.css|
```

#### Language-specific settings (Since ver32.7.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|customCss|customCss**En**|customCss**Ja**|
|customcss|customcss**En**|customcss**Ja**|

### Related pages
- [**customJs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) Specify custom js file
- [Common settings](dos_setting) &gt; [Custom file settings](dos-s0002-customFile)

### Changelog

|Version|Change details|
|----|----|
|[v40.6.0](./Changelog-v40#v4060-2025-03-16)|- Full URL display is supported exclusively on CDN sites (jsdelivr, unpkg).|
|[v32.7.0](Changelog-v32#v3270-2023-07-17)|- Supports for camel notation designation.<br>- Support for language-specific settings.|
|[v27.1.0](Changelog-v27#v2710-2022-03-25)|- Implemented the ability to specify abbreviations for contents specified in the common settings file.|
|[v25.3.0](Changelog-v25#v2530-2022-01-16)|- Initial implementation|

| [<- customjs](dos-h0019-customjs) | **customcss** | [preloadImages ->](dos-h0021-preloadImages) |
