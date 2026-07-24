**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0082-imgType)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Importing custom data](dos_header#-importing-custom-data)

| [<- settingType](dos-h0056-settingType) | **imgType** | [baseBright ->](dos-h0081-baseBright) |

## imgType
- Basic image set names and settings for arrows, freeze arrows, etc.
- **Common settings -> [g_presetObj.imageSets](dos-s0005-defaultDesign)**

### Usage
```
|imgType=classic,png|
|imgType=classic,png$classic-thin,png|
|imgType=$classic,png$classic-thin,png$note,svg,false,10|
|imgType=kirizma,svg,true,0,https://cdn.jsdelivr.net/gh/cwtickle/kirizma-cw@v2/|
```

### Overview
This is a work-specific setting version of [Default Image Set Settings](dos-s0005-defaultDesign) in [Common Setting File Settings](dos_setting). 
You can change the basic images such as arrows, freeze arrows, etc. specified by default. 
Create a subdirectory in the [img] directory and store a set of images there before use. 

Since ver23.0.0, multiple images can be specified by $ separator (new line separator is also available since ver27.5.0).

To enable imgType locally, you need to set up a local server. 
For details, please refer to the Related Items page.

|No|Example|Description|
|----|----|----|
|1|classic|Subdirectory name of the image set to use. Default is `blank` (use images directly under "img" directory)|
|2|png|Extension of the image set to be used. Default is svg format.|
|3|true|Image rotation or not. Default is true (rotate). This option is present because rotation is not necessary for objects that have no orientation relationship, such as arrows.|
|4|10|Step interval for "Flat". When Scroll is set to "Flat", two bars are provided instead of a step zone, and the distance between the two bars can be set in "px" units.|

#### Example of setting with/without image rotation (left: false, right: true)
<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0082-01.png" width="50%"><img src="https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0082-02.png" width="50%">

#### Example of step interval setting at Flat (left: 10px, right: 50px)
<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0082-03.png" width="50%"><img src="https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0082-04.png" width="50%">

### Related pages
- [Common setting file specification](dos_setting)
- [Colored object specifications](AboutColorObject)
- [How to play locally (How to set up a local server using Xampp)](HowToLocalPlay)

### Changelog

|Version|Change details|
|----|----|
|[v40.6.0](./Changelog-v40#v4060-2025-03-16)|- Support for specifying CDN sites (jsdelivr, unpkg).|
|[v27.5.0](Changelog-v27#v2750-2022-05-21)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v23.1.0](Changelog-v23#v2310-2021-09-11)|- Supports unspecified (default) designation<br>- Add third and fourth items|
|[v23.0.0](Changelog-v23#v2300-2021-09-04)|- Supports multiple designations separated by $.|
|[v22.5.1](Changelog-v22#v2251-2021-06-13)|- Initial implementation|

| [<- settingType](dos-h0056-settingType) | **imgType** | [baseBright ->](dos-h0081-baseBright) |
