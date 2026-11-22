**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0042-dummyId)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- musicFolder](./dos-h0013-musicFolder) | **dummyId** | [scoreIdOrder ->](./dos-h0108-scoreIdOrder) |

## dummyId
- Specify chart number to assign to dummy chart

### Usage
```
|dummyId=101$102|
```

### Overview
Specifies the chart number where always-automatic dummy arrows are defined for use in staging. 
You can set this for each chart, separated by "$".  

In the above case, the following chart is played at the same time as the first chart as a dummy chart. 
```
|left101_data=380,389|down101_data=360,389|
```

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information 

### Changelog

|Version|Change details|
|----|----|
|[v6.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v6.0.0)|- Initial implementation|

| [<- musicFolder](./dos-h0013-musicFolder) | **dummyId** | [scoreIdOrder ->](./dos-h0108-scoreIdOrder) |
