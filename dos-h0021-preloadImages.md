**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0021-preloadImages)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- customcss](dos-h0086-customcss) | **preloadImages** | [autoPreload ->](dos-h0055-autoPreload) |

## preloadImages
- Preload image file settings

### Usage
```
|preloadImages=myimage.png,myImage2.png,../img/otherfile.jpg|
|preloadImages=file*.png@4|     // -> file1.png ~ file4.png
|preloadImages=file*.png@2-9|   // -> file2.png ~ file9.png
|preloadImages=file*.png@5-10|     // -> file05.png ~ file10.png
|preloadImages=file*.png@01-08|     // -> file01.png ~ file08.png
```

### Overview
- Specify the images you wish to preload, separated by commas. Relative paths are also acceptable.  
- Multiple files can be specified together by using the asterisk (\*) and atmark (@).  
`Filename*. extension@[start-number-]end-number` form, the asterisk (\*) is replaced by the number specified in the range.

### Related pages
- [**autoPreload**](dos-h0055-autoPreload) [:pencil:](dos-h0055-autoPreload/_edit) Auto loading settings for image files

### Changelog

|Version|Change details|
|----|----|
|[v7.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v7.5.0)|- Supports multiple file grouping by specifying sequential numbers|
|[v1.0.0<br>(v0.67.1)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- customcss](dos-h0086-customcss) | **preloadImages** | [autoPreload ->](dos-h0055-autoPreload) |
