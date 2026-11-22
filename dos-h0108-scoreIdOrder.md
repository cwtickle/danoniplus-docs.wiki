**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0108-scoreIdOrder)** 

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- dummyId](./dos-h0042-dummyId) | **scoreIdOrder** | [difColor ->](./dos-h0104-difColor) |

## scoreIdOrder
- Display order setting of charts

### Usage
```
|difData=
7,Normal,3.5
7,Hard,3.5
7,Another,3.5
7,Expired,3.5
7,Easy,3.5
|
|scoreIdOrder=1$2$3$Skip$0.5|
```

### Overview
Specifies the order in which charts are displayed on the chart selection screen (within the same song in music selection mode).  
Only the display order is changed; the chart number (scoreId) stays the same.  
Even if you add charts later, you can place them at any position while keeping the chart numbers (such as `scoreId` in URLs) of existing charts unchanged.

Specify the display order of each chart as a number, in the same order as `difData`.  
Separate values with `$` or a line break. Decimal values are also allowed.

- Charts with smaller values are displayed first.
- For a chart that is not specified, its own chart number (starting from 1) is used.
- If values are the same, the chart with the smaller chart number is displayed first.
- If you specify a string that does not contain any numbers, it will be treated as an invalid chart and will not appear in the list of chart options.
- If this header is omitted, charts are displayed in chart number order as before.

In the example above, the display order of the fourth chart (Expired) is skip, and the fifth chart (Easy) is set to 0.5, so charts are displayed in the order of Easy → Normal → Hard → Another.

To skip charts in the middle, leave the value empty. The following example changes the display order of the third chart only.
```
|scoreIdOrder=$$1.5|
```

If you access the page with the URL parameter `scoreId`, the chart with that chart number is selected as it is.  
If `scoreId` is not specified, the first chart after sorting is selected initially.

### Notes
- Only the display order is changed. Since chart numbers do not change, there is no need to change other headers tied to chart numbers, such as `dosNo`, `customGauge2` and `speed2_data`.
- If chart files are split (`dosDivide`), write this header in the first file.
- In music selection mode, only the order of charts within the same song can be changed. The order of songs cannot be changed.
- Sorting is applied among the charts treated as the same song (by `musicNo` / `musicGroup`). The song title, BGM, etc. may be displayed based on the first chart after sorting.

### Related pages
- [difData](dos-h0021-difData) [:pencil:](dos-h0021-difData/_edit) Chart information
- [musicGroup](dos-h0102-musicGroup) [:pencil:](dos-h0102-musicGroup/_edit) Music group setting in music selection mode
- [URL parameters](AboutGameSystem) URL parameters to specify a chart (`scoreId`, `dif`)

### Changelog

|Version|変更内容|
|----|----|
|[v53.3.1](./Changelog-v53#v5331-2026-11-22)|・初回実装|

| [<- dummyId](./dos-h0042-dummyId) | **scoreIdOrder** | [difColor ->](./dos-h0104-difColor) |