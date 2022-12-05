**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0068-commentExternal)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- commentAutoBr](dos-h0067-commentAutoBr) | **commentExternal** | [masktitleButton ->](dos-h0043-masktitleButton) |

## commentExternal
- Setting to place comments outside of the body

### Usage
```
|commentExternal=true|
```
### Overview
Sets whether [commentVal](dos-h0066-commentVal) is displayed off-screen instead of in the title.
To display it off-screen, one of the following must be described in the html.
```html
<span id="commentArea"></span>
<div id="commentArea"></div>
<p id="commentArea"></p>
```

|Value|Default|Description|
|----|----|----|
|false|*|Place the work comment (commentVal) in the title screen|
|true||Display work comments (commentVal) off-screen|

### Related pages
- [commentVal](dos-h0066-commentVal) [:pencil:](dos-h0066-commentVal/_edit) Setting comments to be displayed on the title screen
- [commentAutoBr](dos-h0067-commentAutoBr) [:pencil:](dos-h0067-commentAutoBr/_edit) Setting to automatically insert line break tags when displaying comments

### Changelog

|Version|Change details|
|----|----|
|[v15.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.0)|- Initial implementation|

| [<- commentAutoBr](dos-h0067-commentAutoBr) | **commentExternal** | [masktitleButton ->](dos-h0043-masktitleButton) |
