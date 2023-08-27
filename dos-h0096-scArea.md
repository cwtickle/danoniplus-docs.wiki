**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0096-scArea)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- customCreditWidth](dos-h0083-customCreditWidth) | **scArea** | [stepY ->](dos-h0014-stepY) |

## scArea
- Shortcut key display width expansion setting
- **Common Settings -> [g_presetObj.scAreaWidth](./dos-s0007-viewControl), [g_presetObj.playingLayout](./dos-s0007-viewControl)**

### Usage
````
|scArea=80| // Extend left and right by 80px only during play screen (=160px extension)
|scArea=80,center| // same setting as above (official)
|scArea=80,left| // extends 80px to the right only during play screen (=80px extension, for left-aligned layout)
````

### Overview
You can specify the **extended width** in px for the shortcut key display on the play screen.  
The default is 0px.
Shortcut key display if different from default (Retry: BackSpace, Go to title: Delete). 
The second setting allows you to specify whether the extension width should extend to the left or right, or only to the right side.

|No|Example<br>(Default)|Description|
|----|----|----|
|1|80<br>(0)|Extended width for shortcut key display (in px)|
|2|left<br>(center)|Play screen layout<br> left: left-aligned (extends to right side only)<br> center: centered (extends to both left and right)|

#### Extended layout in center view (extended to left and right)  
```
|scArea=80|
```
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/81dff85c-1c74-488b-b670-6ccc26c429b1" width="70%">

#### Extended layout in left-justified view (extended only to the right)  
```
|scArea=80,left|
```
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/c24c3c77-20a2-4069-b59e-2806a3ad5fb4" width="60%">

#### Sample of lyrics display when left and right extended  
- In this example, `|scArea=40|` is specified to extend the area by 40px to the left and right.
- Note that only the play screen is expanded, and other screens are not affected.
- The play screen will not change its width except for the position of the life gauge, lyrics, background, mask, etc., and the background color setting (`--background`).

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/8bf2e98d-854f-4052-b51e-0882ba817e8e" width="50%">

### Related pages
- [playingX](dos-h0070-playingX) [:pencil:](dos-h0070-playingX/_edit) X coordinate of game display area
- [playingWidth](dos-h0071-playingWidth) [:pencil:](dos-h0071-playingWidth/_edit) Width of game display area

### Changelog

|Version|Change details|
|----|----|
|[v33.4.0](Changelog-latest#v3340-2023-08-27)|- Initial implementation|

| [<- customCreditWidth](dos-h0083-customCreditWidth) | **scArea** | [stepY ->](dos-h0014-stepY) |