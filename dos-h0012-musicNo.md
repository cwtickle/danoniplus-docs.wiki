**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0012-musicNo)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- musicUrl](dos-h0011-musicUrl) | **musicNo** | [musicFolder ->](dos-h0013-musicFolder) |

## musicNo
- Associating music files with charts

### Usage
```
|musicNo=0$0$1|        // 1st and 2nd chart: 1st track(a.mp3), 3rd chart: 2nd track(b.mp3) 

|musicUrl=a.mp3$b.mp3| // 1st track: a.mp3, 2nd track: b.mp3

// Example of line break delimiter
|musicNo=
0
1
2$2$2$2$2
3$3$3$3$3$3$3$3$3
4
|
```
### Overview
- Specifies which musics are targeted for each chart with "$" delimiter. 
This is linked to "musicTitle" and "musicUrl". 1st track = 0, 2nd track = 1, 3rd track = 2, and so on.

### Related pages
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) Music and artist information
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) Music file locations setting

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-latest#v4100-2025-04-12)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v4.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.0.0)|- Initial implementation|

| [<- musicUrl](dos-h0011-musicUrl) | **musicNo** | [musicFolder ->](dos-h0013-musicFolder) |

