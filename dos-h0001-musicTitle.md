**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0001-musicTitle)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Music & chart information](dos_header#-music--chart-information)

| [<- releaseDate](dos-h0036-releaseDate) || **musicTitle** | [difData ->](dos-h0002-difData) |

## musicTitle
- Music and artist information

### Usage
```
|musicTitle=Petit Magie,Napi,https://github.com/|
|musicTitle=Long music title<br>-more more long time remix-,Artist Name,https://...|

|musicTitleEn=Cllema,Kinoshita Tamaki,https://...|
|musicTitleJa=クレマ,木下たまき,https://...|

|musicTitle=
Destiny,Silvia,https://cw7.sakura.ne.jp/rdart/?artistId=11,,120-145
Destiny -Precious memories-,,,,145
JEWELS -more brightness mix-<br>(radio edit),Y.W,https://cw7.sakura.ne.jp/rdart/?artistId=2,,190
R176,Cranky,https://cw7.sakura.ne.jp/rdart/?artistId=1,,190
Careless Prince Came Back<br>from the Adventure - Web Style -,ASK,https://cw7.sakura.ne.jp/rdart/?artistId=20,,180
|
```
### Overview
Describes music and artist information. 
Specify "music title", "artist name", and "artist's website URL" separated by commas. 
You can also specify the second and subsequent music names by separating them with "$" or newline delimiter.

If there are special characters such as commas in the music title name or artist name, you need to replace them according to [Special characters in chart data](./SpecialCharacters).  
Since ver34.1.0, only comma + half-width space is treated as a normal comma.
If only the music title name or artist name has a comma, as in the example below, "comma + half-width space" is fine, but if both include a comma, it is confusing and we recommend applying special characters (in this case `*comma*`).
```
|musicTitle=Hello*comma* world,artistA| // Example of using special characters
|musicTitle=Hello, world,artistA| // example of not using special characters with comma + half-width space.
-> music title name: Hello, world / artist name: artistA
````

#### Language-specific settings (Since ver29.1.0)

|Common Setting|Language (En)|Language (Ja)|
|----|----|----|
|musicTitle|musicTitle**En**|musicTitle**Ja**|

|Items|Example|Description|Default Setting|
|----|----|----|----|
|1|Cllema|Specify the music title. <br>It is possible to divide the text into two lines by adding &lt;br&gt; in the middle of the text.|MusicName|
|2|Kinoshita Tamaki|Specify the artist name. |ArtistName|
|3|https://github.com/|artist's website URL||
|4||Specify the music title. <br>This item is available only when `0` (first track) is specified in [musicNo](dos-h0012-musicNo).<br>Specify if you want to separate the display of the first music title from the music title displayed in the title display.<br>The music title specified here has priority outside of the title screen display.||
|5|180|BPM of music|----|

For the line break tags for the music titles in items 1 and 4, the tags differ depending on whether they are displayed on a single line.

#### The case of replacing by single-byte spaces (conventional method. Wrap with &lt;br&gt;)
```
|musicTitle=Long music title<br>with a one-byte space,Artist Name,https://...|
```
- If it is one line, it is written as "Long music title_with a one-byte space" ("_" is a one-byte space).

#### Cases not substituted with single-byte spaces (wrap with &lt;nbr&gt;)
```
|musicTitle=Long music title<nbr>without any one-byte space,Artist Name,https://|
```
- If it is one line, it is written as "Long music titlewithout any one-byte space".

#### Case of full-width space substitution (wrap with &lt;dbr&gt;)
```
|musicTitle=Long music title<dbr>with a full-width space,Artist Name,https://|
```
- If it is one line, it is written as "Long music title__with a full-width space" ("__" is a full-width space).

### Examples of Use
```
|musicTitle=Careless Prince Came Back<br>from the Adventure - Web Style -,ASK,https://cw7.sakura.ne.jp/rdart/?artistId=20|
```
![dos-h0001-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0001-01.png)

### Related pages
- [**difData**](dos-h0002-difData) [:pencil:](dos-h0002-difData/_edit) Chart information 
- [**musicUrl**](dos-h0011-musicUrl) [:pencil:](dos-h0011-musicUrl/_edit) Music file locations setting
- [musicNo](dos-h0012-musicNo) [:pencil:](dos-h0012-musicNo/_edit) Associating music files with charts
- [musicFolder](dos-h0013-musicFolder) [:pencil:](dos-h0013-musicFolder/_edit) Music file directory location
- [**customTitleUse**](dos-h0025-customTitleUse) [:pencil:](dos-h0025-customTitleUse/_edit) Title characters
- [**titleSize**](dos-h0030-titlesize) [:pencil:](dos-h0030-titlesize/_edit) Title character's font size
- [**titleFont**](dos-h0031-titlefont) [:pencil:](dos-h0031-titlefont/_edit) Font setting for title character
- [Special characters in chart data](./SpecialCharacters)

### Changelog

|Version|Change details|
|----|----|
|[v41.0.0](Changelog-latest#v4100-2025-04-12)|- BPM item added as a fifth item.|
|[v34.1.0](Changelog-v34#v3410-2023-09-27)|- Changed so that only music title name and artist names can use the normal comma instead of the comma + one-byte space combination as a delimiter.|
|[v29.1.0](Changelog-v29#v2910-2022-11-05)|- Support for language-specific settings|
|[v27.5.0](Changelog-v27#v2750-2022-05-21)|- Supports newline delimitation as an alternative to "$" delimitation|
|[v8.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.2.0)|- Added a setting to display a music title (multiple lines) on a single line with no spaces between them or with full-width spaces between them.|
|[v4.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.0.0)|- Changed so that the second and subsequent songs can be specified by separating them with "$".<br>- Add fourth item|
|[v3.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.5.0)|- Changed so that the music name display on the title and result screens can be two lines by inserting *&lt;br&gt;* in the music name specification section.|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- initial implementation|

| [<- releaseDate](dos-h0036-releaseDate) || **musicTitle** | [difData ->](dos-h0002-difData) |
