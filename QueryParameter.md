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

## scoreId
- Specifies the number (0 or higher) of the chart to be initially displayed when accessed for the first time. Specify the number of the first chart: 0, the second chart: 1, the third chart: 2, ..., and so on.  
If specified together with `dif`, `scoreId` takes precedence.

## dif
- Specifies the chart to be initially displayed by its name when accessed for the first time.  
Since the specification does not change even if charts are added, it is suitable for links from difficulty tables and the like.  
You can choose from the following formats. If multiple charts match, the first matching chart in the display order is selected.

|Format|Example|Description|
|----|----|----|
|Key name|`?dif=11`|Chart whose key name matches|
|Key name-Difficulty name|`?dif=11-Normal`|Chart whose key name and difficulty name match|
|Key name-Difficulty name-Creator name|`?dif=11-Normal-Creator`|Chart whose key name, difficulty name and creator name match|

- The value is matched starting from the lower row (the more specific format).
- Specify the key name without the key unit (`k`). For custom keys, specify only the key name such as `11i` or `9A`.
- Difficulty names and creator names that contain hyphens (`-`) can also be used.
- If no chart matches, it is treated the same as when nothing is specified.
- In music selection mode, only charts belonging to the music specified by `musicId` are searched.  
Specify like `?dif=11-Normal&musicId=2`.
- When `dif` is specified, as with `scoreId`, music selection mode becomes the single-music mode that displays only the specified music.
- If the chart name contains Japanese characters or symbols, it may be URL-encoded by the browser.
- URLs output for posting on the result screen or copying high scores from the chart details are, in principle, output in this `dif` format.  
The shortest format that can uniquely identify the chart within the same music (Key name → Key name-Difficulty name → Key name-Difficulty name-Creator name) is used. `scoreId` is used only when none of these formats is unique.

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
- [scoreIdOrder](./dos-h0105-scoreIdOrder) Display order setting of charts
- [How to make chart overview &gt; Reference: Other settings](./HowtoMake#reference-other-settings)

### Changelog

|Version|Change details|
|----|----|
|[v53.3.1](./Changelog-v53#v5331-2026-11-22)|- Added "dif" setting.<br>- Changed URLs for posting on the result screen, etc. to be output in the "dif" format in principle.|
|[v41.0.0](./Changelog-v41#v4100-2025-04-12)|- Added "musicId" setting.|
|[v40.0.0](./Changelog-v40#v4000-2025-03-01)|- Added "debug" setting.|
|[v35.0.0](./Changelog-v35#v3500-2024-01-28)|- Added "h" (height) setting.|
|[v15.2.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v15#v1520-2020-06-13)|- Added "dos", "dosDivide", "dosLock" setting.|
|[v7.3.0](https://github.com/cwtickle/danoniplus/wiki/Changelog-v7#v730-2019-07-20)|- Initial implementation (scoreNo)|

| [< Base directory specification](./AboutBaseDirectory) | **Query parameter specification for work URL** | [Special characters in chart data >](./SpecialCharacters) |
