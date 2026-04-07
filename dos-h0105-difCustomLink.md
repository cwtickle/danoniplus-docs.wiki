**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0105-difCustomLink)** 

[Home](./) &gt; [Chart settings specification](./dos_header) &gt; [Music & chart information](./dos_header#-music--chart-information)

| [<- difColor](./dos-h0104-difColor) | **difCustomLink** || [startFrame ->](dos-h0005-startFrame) |

## difCustomLink
- Configuring the URL linked from the sheet music on the song selection screen

### Overview
```
|difCustomLink=
4,https://xxxx.ne.jp/danonitest/x003_musicSelectTest.html?scoreId=4
5,https://xxxx.ne.jp/danonitest/x003_musicSelectTest.html?scoreId=5
|
```
### Usage
You can set URLs that link to scores on the song selection screen.  
Enter each chart ID (scoreId) and its corresponding URL on a separate line.  
You do not need to specify every score; you can specify specific scores by skipping numbers.

<img width="60%" alt="image" src="https://github.com/user-attachments/assets/66cf48e4-b0f7-4f0e-8540-dfe5690ee3e1" />

### Related pages
- [**difData**](./dos-h0002-difData) [:pencil:](./dos-h0002-difData/_edit) Chart information 

### Related pages

|Version|Change details|
|----|----|
|[v46.6.0](./Changelog-latest#v4660-2026-04-07)|- initial implementation|

| [<- difColor](./dos-h0104-difColor) | **difCustomLink** || [startFrame ->](dos-h0005-startFrame) |
