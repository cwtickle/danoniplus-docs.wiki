[Home](./) &gt; [Chart Header Specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- customjs](dos-h0019-customjs) | **customcss** | [preloadImages ->](dos-h0021-preloadImages) |

## customcss
- Specify custom css file
- **Common settings -> [g_presetObj.customCss](dos-s0002-customFile)**

### Usage
```
|customcss=danoni_custom.css,(..)special.css| // The second refers to the same directory as the work page
|customcss=*,special.css|  // The first applies the file specified in "g_presetObj.customCss"
```
### Overview
Specify a css file to be loaded separately from the existing css file. 
The way to specify is the same as "customjs". 
The default is to refer to the css file in the "css" directory. 
As with other score headers, relative paths and same-path specifications `(..)` is supported.

Since ver 27.1.0, the contents specified in [g_presetObj.customCss](dos-s0002-customFile) can be applied by specifying "*".  
When the following is specified,
```javascript
g_presetObj.customCss = `init.css`;
```
and if you specify the following in the chart header,
```
|customcss=*,special.css|
```
it has the same meaning as the following definition.
```
|customcss=init.css,special.css|
```
### Related pages
- [**customjs**](dos-h0019-customjs) [:pencil:](dos-h0019-customjs/_edit) Specify custom js file
- [Common settings](dos_setting) &gt; [Custom file settings](dos-s0002-customFile)

### Changelog

|Version|Change details|
|----|----|
|[v27.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.1.0)|- Implemented the ability to specify abbreviations for contents specified in the common settings file.|
|[v25.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.3.0)|- Initial implementation|

| [<- customjs](dos-h0019-customjs) | **customcss** | [preloadImages ->](dos-h0021-preloadImages) |
