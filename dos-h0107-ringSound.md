**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0107-ringSound)** 

[Home](./) &gt; [Chart settings specification](./dos_header) > [Music & chart information](./dos_header#-music--chart-information)

| [<- musicGroup](./dos-h0102-musicGroup) | **ringSound** | [musicFolder ->](./dos-h0013-musicFolder) |

## ringSound
- Settings for sound effects applied to ring sounds (overriding the default sounds)

### How to Use
```
|ringSound=1.mp3,2.mp3,(..)3.mp3|
|ringSound=,,,,5.wav|
```

### Description
- Used when you want to override the default sounds and assign custom sound effects instead.
- Specified using comma separation.
- Relative path specifications and other behaviors are similar to `musicUrl`.

### Related Items
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) Music file name

### Changelog

|Version|Change details|
|----|----|
|[v52.2.1](./Changelog-latest#v5221-2026-11-08)|・Initial implementation|

| [<- musicGroup](./dos-h0102-musicGroup) | **ringSound** | [musicFolder ->](./dos-h0013-musicFolder) |
