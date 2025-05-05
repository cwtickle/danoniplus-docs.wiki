**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0013-musicFolder)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- musicGroup](./dos-h0102-musicGroup) | **musicFolder** | [dummyId ->](dos-h0042-dummyId) |

## musicFolder
- Music file directory location

### Usage
```
|musicFolder=music123|
|musicFolder=(..)music|  // "music" subdirectory in the same location as the works directory
```

### Overview
Specify the name of the directory where the music files will be stored. The default is the "music" directory. 

### Related pages
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) Music file locations setting

### Changelog

|Version|Change details|
|----|----|
|[v19.3.0](Changelog-v19#v1930-2021-01-30)|- Support for specifying the current directory|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- musicGroup](./dos-h0102-musicGroup) | **musicFolder** | [dummyId ->](dos-h0042-dummyId) |
