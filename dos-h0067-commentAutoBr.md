**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0067-commentAutoBr)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- commentVal / commentVal*N*](dos-h0066-commentVal) | **commentAutoBr** | [commentExternal ->](dos-h0068-commentExternal) |

## commentAutoBr
- Setting to automatically insert line break tags when displaying comments

### Usage
```
|commentAutoBr=false|
|commentVal=
<p>
If you want individual line break tags due to page formatting "commentAutoBr" should be set to "false".<br>
</p>
|
```
### Overview
The [commentVal](dos-h0066-commentVal) automatically inserts a line break tag by default, but if you do not want to insert a line break tag for some reason, you can use this item to control it.

|Value|Default|Description|
|----|----|----|
|false||No line break tag is inserted after "commentVal" line break.|
|true|*|Automatic insertion of a line break tag when a line break is made with "commentVal".|

### Related pages
- [commentVal](dos-h0066-commentVal) [:pencil:](dos-h0066-commentVal/_edit) Setting comments to be displayed on the title screen
- [commentExternal](dos-h0068-commentExternal) [:pencil:](dos-h0068-commentExternal/_edit) Setting to place comments outside of the body

### Changelog

|Version|Change details|
|----|----|
|[v15.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.0)|- Initial implementation|

| [<- commentVal / commentVal*N*](dos-h0066-commentVal) | **commentAutoBr** | [commentExternal ->](dos-h0068-commentExternal) |
