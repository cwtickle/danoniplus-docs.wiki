**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0061-defaultColorgrd)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Arrow and freeze arrow color settings](dos_header#arrow-and-freeze-arrow-color-settings)

| [<- frzShadowColor](dos-h0062-frzShadowColor) | **defaultColorgrd** | [defaultFrzColorUse ->](dos-h0063-defaultFrzColorUse) |

## defaultColorgrd
- Automatic gradient setting for arrow and freeze-arrow color

### Usage
```
|defaultColorgrd=true|
|defaultColorgrd=true,#000066|
```

### Overview
For color codes specified in chart settings: "setColor", "frzColor", and "color_data", "acolor_data", set whether a linear gradation is automatically applied when a single color code is specified. 

This setting does not apply to "titlegrd" and "titlearrowgrd".

The relay color of the automatic gradient can be set. 
The default value of the relay color of the automatic gradient is changed according to [backBright](dos-h0081-backBright) and background conditions. 
If it is determined to be for light colors, the default value changes to `#111111`.

|No|Example|Description|
|----|----|----|
|1|true|Enable/disable automatic linear gradient (default: false)|
|2|#000066|Set relay color for automatic gradient (default: #eeeeee [dark], #111111 [light])|

#### Example of Use
```
|setColor=#ffff99| // stand alone color code
|setColor=to right:#ffff99:#eeeeee:#ffff99@linear-gradient| // set to true to equal this effect
````

### Related pages
- [**setColor**](dos-h0003-setColor) [:pencil:](dos-h0003-setColor/_edit) Initial color setting of arrows (frames) for each color group
- [**frzColor**](dos-h0004-frzColor) [:pencil:](dos-h0004-frzColor/_edit) Initial color settings for freeze-arrows for each color group
- [backBright](dos-h0081-backBright) [:pencil:](dos-h0081-backBright/_edit) Lightness/darkness status of background
- [Color change (acolor_data, color_data)](dos-e0002-colorData) [:pencil:](dos-e0002-colorData/_edit) 
- [Gradation specification](dos-c0001-gradation) [:pencil:](dos-c0001-gradation/_edit)

### Changelog

|Version|Change details|
|----|----|
|[v21.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.2.0)|- Changed conditions for applying default values for relay colors when using automatic gradients.|
|[v18.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.2.0)|- Implemented relay color for automatic gradient|
|[v12.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v12.0.0)|- Initial implementation|

| [<- frzShadowColor](dos-h0062-frzShadowColor) | **defaultColorgrd** | [defaultFrzColorUse ->](dos-h0063-defaultFrzColorUse) |