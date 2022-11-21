[^ Return to Chart effect specification](dos_effect)

| [< Color change](dos-e0002-colorData) | **Lyrics display** | [Background and mask motion >](https://github.com/cwtickle/danoniplus-docs/wiki/dos-e0004-animationData) |

## Lyrics display (word_data)
### Usage
```
|word_data=
1436,0,[fadein]
1436,0,Twinkle*comma* twinkle*comma* little star
1638,0,How I wonder what you are!
1852,0,Up above the world so high*comma*
2028,0,Like a diamond in the sky.
2242,0,[fadeout]
9000,0,[center]
9000,0,Thank You For Playing!
9120,0,[fadeout],120
|
```
One set of three. Line breaks are allowed, but a comma is required at the end of each line. 
Since ver 3.10.0, the comma at the end of a line is optional, subject to line break.

If you use commas in your lyrics, please write `*comma*`.

### Data Name Type
- The usage is the same, just in different situations. 
Reverse is for Reverse only. If not specified, the normal one is used. 
Cross, Split, etc. are for when Scroll is specified other than `---` (usually when the step zone is both up and down).

|Type|Lyrics display<br>(language not specified)|Lyrics display<br>(En)|Lyrics display<br>(Ja)|
|----|----|----|----|
|Normal|word_data, <br>word2_data, <br>...|word**En**_data, <br>word**En**2_data, <br>...|word**Ja**_data, <br>word**Ja**2_data, <br>...|
|Reverse|wordRev_data, <br>wordRev2_data, <br>...|wordRev**En**_data, <br>wordRev**En**2_data, <br>...|wordRev**Ja**_data, <br>wordRev**Ja**2_data, <br>...|
|Cross, Split etc.|wordAlt_data, <br>wordAlt2_data, <br>...|wordAlt**En**_data, <br>wordAlt**En**2_data, <br>...|wordAlt**Ja**_data, <br>wordAlt**Ja**2_data, <br>...|

For instance, the following order is applied for the second chart and reverse.

|Priority|Applicable data|Meaning|
|----|----|----|
|1|wordRevEn2_data / wordRevJa2_data|Second chart of lyrics display (in reverse, Language specified)|
|2|wordRevEn_data / wordRevJa_data|First chart of lyrics display (in reverse, Language specified)|
|3|wordRev2_data|Second chart of lyrics display (in reverse, language **not** specified)|
|4|wordRev_data|First chart of lyrics display (in reverse, language **not** specified)|
|5|wordEn2_data / wordJa2_data|Second chart of lyrics display (in normal, Language specified)|
|6|wordEn_data / wordJa_data|First chart of lyrics display (in normal, Language specified)|
|7|word2_data|Second chart of lyrics display (in normal, Language **not** specified)|
|8|word_data|First chart of lyrics display (in normal, Language **not** specified)|

### Usual notation

|No|Logical name|Example|Description|
|----|----|----|----|
|1|Frame|1436|Specifies the number of frames at which to display the lyrics.|
|2|Position|0|Position at which lyrics are to be displayed." 0", "2", ... (even numbers) are in the upper row, and "1", "3", ...(odd numbers) are in the lower row. (odd numbers) are in the lower row.|
|3|Lyrics|Twinkle\*comma\* twinkle\*comma\* little star|Lyrics display. Tags such as text color are available. If you use commas in your lyrics, please write `*comma*`.|

### Fade in/out, change display position

|No|Logical name|Example|Description|
|----|----|----|----|
|1|Frame|1436|Specifies the number of timing frames to be changed.|
|2|Position|0|Position at which lyrics are to be displayed." 0", "2", ... (even numbers) are in the upper row, and "1", "3", ...(odd numbers) are in the lower row. (odd numbers) are in the lower row.|
|3|Fadein/Out|[fadein]|Keyword Designation.<br>[fadein] Lyrics fade-in (gradual display)<br>[fadeout] Lyrics fade out (gradually hidden)<br>[left] Left-align lyrics display<br>[center] Center the lyrics display<br>[right] Right-align lyrics display<br>[fontSize=XX] Change font size to XXpx|
|4|FadeFrame|60|Specifies the number of frames to fade in and out of lyrics. Effective only when "[fadein]" or "[fadeout]" is specified as a keyword. Default is 30 frames.|

#### Comments
|No|Logical name|Example|Description|
|----|----|----|----|
|1|Frame|200|Specify the number of frames. Specification is optional.|
|2|Position|-|Hyphen fixed.|
|3|Comment|<Comment input>|Comment text can be freely entered.|

#### Supplementation
- Starting from ver15.3.0, the lyrics display is reversed up and down only when all of the following conditions are met.  
This control setting can be configured in [chart header or danoni_setting.js](dos-h0069-wordAutoReverse).
  - Limited to keys that do not interrupt up/down scrolling (5key, 7key, 7ikey, 9A/9Bkey, etc.)
  - Works for which the lyric display (wordRev_data / wordAlt_data) for reverse scroll extension is not set
  - When playback is started with Reverse: ON and Scroll: --- (not specified) on the SETTINGS screen
  - When all lyrics are displayed in a single-level display (because the letters may overlap when reversed in a two-level display)

### Related pages
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0035-displayUse/_edit) Use or not of Display item, initial value setting
- [wordAutoReverse](dos-h0069-wordAutoReverse) [:pencil:](dos-h0069-wordAutoReverse/_edit) Setting for conditional reversal of lyrics display at reverse
- [Background and mask motion (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

### Changelog

|Version|Change details|
|----|----|
|[v24.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v24.2.1)|- Multi-language support for lyrics display|
|[v15.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.5.0)|- Support for changing the font size of lyrics display|
|[v15.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.3.0)|- Changed to conditionally display lyrics in upside-down position when reverse|
|[v15.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.1.0)|- Supports mathematical notation in terms of number of frames and depth|
|[v10.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v10.2.1)|- Implementation of lyrics display for scroll extension setting (wordAlt_data)|
|[v9.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.3.0)|- Implementation of lyrics display for reverse (wordRev_data)|
|[v7.9.0](https://github.com/cwtickle/danoniplus/releases/tag/v7.9.0)|- Implement comment line|
|[v5.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v5.6.0)|- Changed so that the number of frames to fade in and out of lyrics can be specified only for each set of line breaks (added a fourth item for lyric changes).|
|[v3.10.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.10.0)|- Supports line break separations for each set, and arbitrarily changes the comma at the end of lines when line breaks are used.|
|[v1.0.0<br>(v0.46.0)](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [< Color change](dos-e0002-colorData) | **Lyrics display** | [Background and mask motion >](https://github.com/cwtickle/danoniplus-docs/wiki/dos-e0004-animationData) |
