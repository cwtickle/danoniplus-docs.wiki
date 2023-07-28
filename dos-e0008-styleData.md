**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-e0008-styleData)** 

[^ Return to Screen effects specification](./dos_effect)

| [< Background and style motion](./dos-e0004-animationData) | **CSS skin change** | [Arrow and freeze-arrow motion >](./dos-e0005-motionData) |

## CSS skin change (style_data)
### Overview
- Change the color and style of skin-related areas of the screen.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/21473686-748a-4455-a1ce-2305eefdfb36" width="50%"><img src="https://github.com/cwtickle/danoniplus/assets/44026291/5fc00333-bfd3-4b3e-8e82-0c54d0b9b757" width="50%">

### Usage &amp; Specification
- One set of three. Newline delimiters.

#### 1. Normal Type
```
|style_data=
0,--background,-45deg:#993399:#000000:#993333
|
|styletitle_data=
100,--title-star,#9999ff
300,--background,#999999
500,--title-star,#ff9999
|
|styleresult_data=
0,--background,135deg:#339933:#000000:#999933
|
|stylefailedS_data=
0,--background,45deg:#339999:#000000:#999933
|
```

|No|Logical name|Example|Description|
|----|----|----|----|
|1|Frame|200|Specifies the number of timing frames to be changed.|
|2|CSS-CustomProperty|--background|Specify the name of the CSS custom property.|
|3|Style|-45deg:#993399:#000000:#993333|Specify the CSS style to be applied. Gradients can also be used.|

#### 2. Comments
```
|styletitle_data=
0,"This is a comment."
|
```
|No|Logical name|Example|Description|
|----|----|----|----|
|1|Frame|200|Specify the number of frames. Specification is optional.|
|2|Comment|<Comment input>|Comment text can be freely entered.|

#### 3. Redirection of other preferences (Except for "Title")
```
|styleCross_data=styleRev_data|
```

|No|Logical name|Example|Description|
|----|----|----|----|
|1|Data Name|styleRev_data|Specify the name of the CSS skin setting from which to copy.|

### Data Name Type
- [Background/style Motion](./dos-e0004-animationData) can be specified in the same way.
- Settings are divided by title, main, and result. Separate languages are also possible.

#### For normal usage

|Display/Type|CSS skin change<br>(language not specified)|CSS skin change<br>(En)|CSS skin change<br>(Ja)|
|----|----|----|----|
|Title|styletitle_data|styletitle_data|styletitle**En**_data|
|Main(Normal)|style_data, <br>style2_data, <br>...|style**En**_data, <br>style**En**2_data, <br>...|style**Ja**_data, <br>style**Ja**2_data, <br>...|
|Main(Reverse)|styleRev_data, <br>styleRev2_data, <br>...|styleRev**En**_data, <br>styleRev**En**2_data, <br>...|styleRev**Ja**_data, <br>styleRev**Ja**2_data, <br>...|
|Main(Cross, Split etc.)|styleAlt_data, <br>styleAlt2_data, <br>...<br>styleCross_data, <br>styleFlat_data, <br>...|styleAlt**En**_data, <br>styleAlt**En**2_data, <br>...<br>styleCross**En**_data, <br>styleFlat**En**_data, <br>...|styleAlt**Ja**_data, <br>styleAlt**Ja**2_data, <br>...<br>styleCross**Ja**_data, <br>styleFlat**Ja**_data, <br>...|
|Result(Cleared)|styleresult_data<br>styleresult2_data<br>...|styleresult**En**_data<br>styleresult**En**2_data<br>...|styleresult**Ja**_data<br>styleresult**Ja**2_data<br>...|
|Result(Terminate midway)|stylefailedS_data<br>stylefailedS2_data<br>...|stylefailedS**En**_data<br>stylefailedS**En**2_data<br>...|stylefailedS**Ja**_data<br>stylefailedS**Ja**2_data<br>...|
|Result(Quota failure)|stylefailedB_data<br>stylefailedB2_data<br>...|stylefailedB**En**_data<br>stylefailedB**En**2_data<br>...|stylefailedB**Ja**_data<br>stylefailedB**Ja**2_data<br>...|

#### For another key mode usage

|Display/Type|CSS skin change<br>(language not specified)|CSS skin change<br>(En)|CSS skin change<br>(Ja)|
|----|----|----|----|
|Main(Normal)|style**A**_data, <br>style**A**2_data, <br>...|style**A**En_data, <br>style**A**En2_data, <br>...|style**A**Ja_data, <br>style**A**Ja2_data, <br>...|
|Main(Reverse)|styleRev**A**_data, <br>styleRev**A**2_data, <br>...|styleRev**A**En_data, <br>styleRev**A**En2_data, <br>...|styleRev**A**Ja_data, <br>styleRev**A**Ja2_data, <br>...|
|Main(Cross, Split etc.)|styleAlt**A**_data, <br>styleAlt**A**2_data, <br>...<br>styleCross**A**_data, <br>styleFlat**A**_data, <br>...|styleAlt**A**En_data, <br>styleAlt**A**En2_data, <br>...<br>styleCross**A**En_data, <br>styleFlat**A**En_data, <br>...|styleAlt**A**Ja_data, <br>styleAlt**A**Ja2_data, <br>...<br>styleCross**A**Ja_data, <br>styleFlat**A**Ja_data, <br>...|

- If there is no specification for CSS skin change other than the title, for example, for the result of the second score (on quota failure), the following order is applied.

|Priority|Applicable data|Meaning|
|----|----|----|
|1|stylefailedBJa2_data<br>stylefailedBEn2_data|Second chart of result (quota failure, language specified)|
|2|stylefailedBJa_data<br>stylefailedBEn_data|First chart of result (quota failure, language specified)|
|3|stylefailedB2_data|Second chart of result (quota failure, language **not** specified)|
|4|stylefailedB_data|First chart of result (quota failure, language **not** specified)|
|5|styleresultJa2_data<br>styleresultEn2_data|Second chart of result (cleared, language specified)|
|6|styleresultJa_data<br>styleresultEn_data|First chart of result (cleared, language specified)|
|7|styleresult2_data|Second chart of result (cleared, language **not** specified)|
|8|styleresult_data|First chart of result (cleared, language **not** specified)|

### Related pages
- [Gradation specification](./dos-c0001-gradation)

### Changelog

|Version|Change details|
|----|----|
|[v33.0.0](Changelog-latest#v3300-2023-07-29)|- Initial implementation|

| [< Background and style motion](./dos-e0004-animationData) | **CSS skin change** | [Arrow and freeze-arrow motion >](./dos-e0005-motionData) |
