**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/QueryParameter)** 

| [< Base directory specification](./AboutBaseDirectory) | **Query parameter specification for work URL** | [Special characters in chart data >](./SpecialCharacters) |

# Query parameter specification for work URL
- This is the query parameter specification to be given after the URL.
Specify like `http://localhost/danoniplus/danoni/dTemplate.html?dos=0001_ThrustUp`.

## dos
- Specifies the name of the chart file. If you specify this, you need to prepare a chart file named "dos" under the "dos" folder under the works folder. under the "dos" folder under the work folder.

## dosDivide
- If the chart data is set to an external file, this parameter determines whether the file is split into separate files for each chart or not.  
If "chart" is specified as the chart file name, the first score is created as "chart.txt", the second as "chart2.txt", the third as "chart3.txt", and so on.

|Value|Default|Description|
|----|----|----|
|false|*|Do not split chart files by chart|
|true||Split chart files by chart|

## dosLock
- Normally, the chart number is "2" for the second chart and "3" for the third chart, but if you do not want to change the chart number after splitting the file, you can make the chart number the same by enabling this setting.

|Value|Default|Description|
|----|----|----|
|false|*|Change the chart number according to the chart|
|true||Always fix the chart number at 1|

## scoreNo
- Specifies the number (0 or higher) of the chart to be initially displayed when accessed for the first time. Specify the number of the first chart: 0, the second chart: 1, the third chart: 2, ..., and so on.

## h
- Changes the height of the screen window on first access.
It can be specified between 400px and 1000px in px units.
The "[heightVariable](./dos-h0100-heightVariable)" in the chart settings or "[g_presetObj.heightVariable](./dos-s0001-makerInfo)" in the common settings file must be enabled.

## musicId
- For music selection mode only. Specifies the number (0 or higher) of the music to be initially displayed.
Specify the number of the first music: 0, the second music: 1, the third music: 2, ..., and so on. 

## debug
- Adds a screen that can be used for debugging. Specify "true" to display.

### Related pages
- [How to make chart overview &gt; Reference: Other settings](./HowtoMake#reference-other-settings)

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-latest#v4100-2025-04-12)|- Added "musicId" setting.|
|[v40.0.0](./Changelog-v40#v4000-2025-03-01)|- Added "debug" setting.|
|[v35.0.0](./Changelog-v35#v3500-2024-01-28)|- Added "h" (height) setting.|
|[v15.2.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v15#v1520-2020-06-13)|- Added "dos", "dosDivide", "dosLock" setting.|
|[v7.3.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v7#v730-2019-07-20)|- Initial implementation (scoreNo)|

| [< Base directory specification](./AboutBaseDirectory) | **Query parameter specification for work URL** | [Special characters in chart data >](./SpecialCharacters) |
