**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0066-commentVal)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- keyTitleBack](dos-h0040-keyTitleBack) || **commentVal / commentVal*N*** | [commentAutoBr ->](dos-h0067-commentAutoBr) |

## commentVal / commentVal*N*
- Setting comments to be displayed on the title screen

### Usage
```
|commentVal=
Add comments like this.
<img src="image.png" alt="Image tags"><a href="index.html"> and links are also possible.</a>

Since ver 26.1.0, predefined variables can also be handled, such as {g_detailObj.toolDif[0].tool}.
|
```
### Overview
Display comments on the title screen or outside the main unit. 
Detailed settings are specified in the related chart settings. 
You can use html tags, but please replace single quotes and other special characters according to [Handling of special characters in chart data](SpecialCharacters). 
Note that double quotes are not required due to delimiters.

Predefined variables can be used since ver 26.1.0. Strings in braces are replaced with predefined variables.

With the introduction of the music selection mode from ver41.0.0, **comment*N,*** which allows you to enter comments for each music, has been added.
The "N" part is a number, and comments can be specified for the song corresponding to the song number specified in musicNo. The usage is the same as commentVal.

#### Language-specific settings (Since ver 24.2.1)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|commentVal|commentVal**En**|commentVal**Ja**|

### Related pages
- [commentAutoBr](dos-h0067-commentAutoBr) [:pencil:](dos-h0067-commentAutoBr/_edit) Setting to automatically insert line break tags when displaying comments
- [commentExternal](dos-h0068-commentExternal) [:pencil:](dos-h0068-commentExternal/_edit) Setting to place comments outside of the body
- [Special characters in chart data](SpecialCharacters)

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](./Changelog-latest#v4100-2025-04-12)|- Implemented **commentVal*N*** to set comments by music.|
|[v26.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.1.0)|- Changed to allow embedding of predefined variables|
|[v24.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v24.2.1)|- Support for language-specific settings|
|[v15.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.2.0)|- Initial implementation|

| [<- keyTitleBack](dos-h0040-keyTitleBack) || **commentVal / commentVal*N*** | [commentAutoBr ->](dos-h0067-commentAutoBr) |
