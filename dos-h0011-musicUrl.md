**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0011-musicUrl)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- dosNo](dos-h0098-dosNo) | **musicUrl** | [musicNo ->](dos-h0012-musicNo) |

## musicUrl
- Music file locations setting

### Usage
```
|musicUrl=PetitMagie.mp3|
|musicUrl=PetitMagie.js|
|musicUrl=rainbow.mp3$rainbow2.js|
|musicUrl=(..)PetitMagie.mp3|  // Browse to the same directory as the work page

|musicUrl=
0001_rainbow.mp3,0:50-1:00
0002_destiny.ogg,1:12-1:40
0003_J219.js
|
```

### Overview
1. When specifying the main body of the music file (mp3/wav/ogg)
   - Enter the name of the music file (mp3/wav/ogg). The actual file should be placed in the "music" directory.  
   - If you are uploading mp3/wav/ogg files and your server supports ".htaccess", save the following as a ".htaccess" file and put it in the "music" directory. Specify the following.
   - Bolded text should be read according to the server. "\." should be replaced by "\\\.".
<pre>
SetEnvIf Request_URI "\.(mp3|wav|ogg)$" deny_ref
SetEnvIf Referer <b>"cw7\.sakura\.ne\.jp"</b> !deny_ref
Order Allow,Deny
Allow from all
Deny from env=deny_ref
</pre>

2. using base64-converted music data
   - First, prepare base64 encoded data of mp3 data.
Specify the value of "musicUrl" as a "js file" or "txt file". 
In this case, the file should be saved in the following format and placed in the "music" directory.

```javascript
function musicInit(){
  g_musicdata='base64-converted music data';
}
```
- The name of the "music" directory can be changed using the "musicFolder" variable described below. 
- It is convenient to convert the music files to text using [the Dan-Oni-Js music data conversion tool](https://github.com/suzme/danoni-base64).

### Additional information
Multiple musics can be specified by "$" or newline delimiter.  
The "$" or newline delimiter in "musicTitle" is linked to the "musicNo" number.

When in music selection mode (packageName is set), you can specify the section of BGM to play by connecting them with commas. Specify in the format of `x:xx-x:xx`. The default is `0:00-0:20`. If you specify only the start time, it is automatically set to 20 seconds from the start time.

### Related pages
- [**musicTitle**](dos-h0001-musicTitle) [:pencil:](dos-h0001-musicTitle/_edit) Music and artist information
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information
- [musicNo](dos-h0012-musicNo) [:pencil:](dos-h0012-musicNo/_edit) Associating music files with charts
- [musicFolder](dos-h0013-musicFolder) [:pencil:](dos-h0013-musicFolder/_edit) Music file directory location
- [**playbackRate**](dos-h0010-playbackRate) [:pencil:](dos-h0010-playbackRate/_edit) Music playback speed (mainly for test play)

### Changelog

|Version|Change details|
|----|----|
|[v42.1.1](./Changelog-latest#v4211-2025-06-08)|- Changed the reference directory when specifying the current path for music data to be obtained strictly like other JS or CSS files.|
|[v41.2.0](Changelog-v41#v4120-2025-05-09)|- Support for specifying a section of BGM in music selection mode (second element separated by a comma).|
|[v27.5.0](Changelog-v27#v2750-2022-05-21)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v10.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v10.0.0)|- Changed to refer to the same directory as the work page by specifying `(..)` at the beginning.|
|[v4.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.0.0)|- Changed so that multiple songs can be specified by separating them with "$".|
|[v1.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.7.0)|- Changed so that base64-converted mp3 data (js files) can be specified|
|[v1.0.0<br>(v0.40.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- dosNo](dos-h0098-dosNo) | **musicUrl** | [musicNo ->](dos-h0012-musicNo) |
