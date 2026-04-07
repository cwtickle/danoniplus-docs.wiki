**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0101-packageName)** 

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- difData](./dos-h0002-difData) | **packageName** | [dosNo ->](./dos-h0098-dosNo) |

## packageName
- Setting music selection mode and package name

### Usage
```
|packageName=Package Name|
|packageName=Package Name,ON|  // Enable audio playback during music selection mode (ver. 46.6.0 and later)
```
### Overview
Set the name of the work if it is to be used as a package (selection) consisting of multiple pieces of music, rather than a single piece.
Setting this item will automatically treat the work as a music selection mode.  
Also, starting with version 46.6.0, audio playback does not occur by default in music selection mode; therefore, if you want to enable it, you must add ",ON" at the end.

#### Music selection mode overview 
- After the splash screen shown below is displayed, the mode changes to the music selection mode on the right.
- Use the up/down keys to select a music, and press Enter to move to the setting screen for the selected music. (Can also be operated with buttons)

<img src="https://github.com/user-attachments/assets/e7dc8f34-242e-476b-9226-4f9f7885a500" width="50%"><img src="https://github.com/user-attachments/assets/ae6a7c44-e36e-4da6-a6cb-5fc98d10b655" width="50%">

- Only when scoreId is specified in the URL query, the system enters music selection single item mode and the same screen as usual is displayed.
If you want to go back to the original mode, click the link in the message.

<img src="https://github.com/user-attachments/assets/07721ae2-d45a-4c53-ae1a-552d9383b60b" width="50%">

### Related pages
- [**musicTitle**](./dos-h0001-musicTitle) [:pencil:](./dos-h0001-musicTitle/_edit) Music and artist information
- [**difData**](./dos-h0002-difData) [:pencil:](./dos-h0002-difData/_edit) Chart information 
- [dosNo](./dos-h0098-dosNo) [:pencil:](./dos-h0098-dosNo/_edit) Set chart file number and chart number assigned to chart
- [**musicUrl**](./dos-h0011-musicUrl) [:pencil:](./dos-h0011-musicUrl/_edit) Music file locations setting
- [musicNo](./dos-h0012-musicNo) [:pencil:](./dos-h0012-musicNo/_edit) Associating music files with charts

### Changelog

|Version|Change details|
|----|----|
|[v46.6.0](./Changelog-latest#v4660-2026-04-07)|- Implemented background music feature.|
|[v41.0.0](./Changelog-v41#v4100-2025-04-12)|- initial implementation|

| [<- difData](./dos-h0002-difData) | **packageName** | [dosNo ->](./dos-h0098-dosNo) |