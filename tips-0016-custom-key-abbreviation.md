**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/tips-0016-custom-key-abbreviation)** 

| [< Set your own Reverse with custom key types](./tips-0011-original-reverse) | **Abbreviated notation for custom key type's definitions** || [Branches Policy >](./BranchesPolicy) |

# Abbreviated notation for custom key type's definitions
- Custom key type's definitions will reflect correctly if defined correctly, but there is an abbreviated notation to avoid writing the same definition over and over again.

## 1. Adopt defaults
- The easiest way to omit it is to not list it. Default values are automatically applied.
- However, only **keyCtrlX** needs to be specified.

#### Default value

|Configuration name|Description|Default value|
|----|----|----|
|keyNameX|Key type's name and unit name|X,key|
|minWidthX|Minimum width of target key type|600(px)|
|movLockX|Movement Control|false (**Enable** scrolling based on speed settings, etc.)|
|initManualX|Initial Position Control|false (**Enable** position specification based on the initial position corresponding to the step zone)|
|charaX|Prefix of chart variable|1a,2a,3a, ... |
|colorX|Arrow color group|0,0,0,... (all in the same group)|
|stepRtnX|Angle/AA type|0,0,0,... (all in the same direction)|
|posX|Step zone position|0,1,2,... |
|divX|Fold position|last number of **posX**+1,last number of **posX**+1|
|blankX|Step zone spacing(X coordinate)|55(px)|
|scaleX|Scale the arrow drawing area|1(1x)|
|shuffleX|Shuffle group|0,0,0,... (all in the same group)|
|scrollX|Extended scroll setting|(no extended scroll setting)|
|assistX|Assist key settings|(no additional assist settings)|
|keyGroupX|Specify where to assign partial key types|0,0,0,... (all in the same group)|
|keyGroupOrderX|Control display order of subkey groups|(display all groups)|
|transKeyX|Set another key mode|(no another key mode)|
|flatModeX|Configuration to always Flatten the step zone|false (not flattened)|
|keyRetryX|RetryKey|BackSpace|
|keyTitleBackX|Back to title key|Delete|
|appendX|Pattern append setting for existing key types|false (not to be appended)|
|layerGroupX|Layer group number to be assigned to each lane|0|
|layerTransX|CSS Transition settings by layer|(Empty)|

### 1-1. Partially unspecified
#### Custom-defined variables
- **All except keyCtrlX**.

#### Usage
- Use this variable to specify the default value for Pattern 2 only.
<pre>
|pos7n=0,1,2,4,5,6,7$<b>0,1,2,3,4,5,6</b>|
-> |pos7n=0,1,2,4,5,6,7$|
</pre>

## 2. Diversion of another pattern
### 2-1. `(key type's number)_(pattern number-1)`
#### Custom-defined variables
- **All except keyNameX, minWidthX, appendX**.

#### Substitution Patterns
- Since all patterns are too many, we will focus on some of the 7key pattern 1.
    - keyCtrl: `7_0` -> `S, D, F, Space, J, K, L`
    - chara: `7_0` -> `left, leftdia, down, up, rightdia, right`

#### Usage 1: Quoting the same key pattern in its entirety
- In different patterns where only the key configurations are changed, most of the settings are often the same.
- The setting `(target key type)_0` can be used in many places as a setting to divert the settings of pattern 1.
<pre>
|chara9g=left,down,up,right,sleft,sdown,sup,sright,space$<b>left,down,up,right,sleft,sdown,sup,sright,space</b>|
-> |chara9g=left,down,up,right,sleft,sdown,sup,sright,space$<b>9g_0</b>|
</pre>

#### Usage 2: Adding a new setting by quoting a different key pattern
- Since 10key is a key type with an additional space added to 9Akey, this is an example of quoting the settings of 9Akey as is.
- When citing the definition of another key type, the key type must have been defined prior to the definition.
<pre>
|chara10=<b>left,down,up,right,space,sleft,sdown,sup,sright</b>,sspace|
-> |chara10=<b>9A_0</b>,sspace|

|scroll10=Cross::<b>1,1,-1,-1,-1,-1,-1,1,1</b>,1/Split::<b>1,1,1,1,-1,-1,-1,-1,-1</b>,-1/Alternate::<b>1,-1,1,-1,1,-1,1,-1,1</b>,-1|
-> |scroll10=Cross::<b>9A_0</b>,1/Split::<b>9A_0</b>,-1/Alternate::<b>9A_0</b>,-1|
</pre>

#### Usage 3: Relative pattern reference when appending a key pattern
- When `|appendX=true|` (overwrite existing key type) is used in the custom key type's specification, the first data of the custom pattern can be used by using `12_(0)` in the number reference of the custom part.
<pre>
|append12=true|
|keyCtrl12=F1,F2,F3,F4,F5,F6,F7,F8,F9,F10,F11,F12$Q,W,E,R,T,Y,U,I,O,P,Ja-@,Ja-[|
|chara12=oni,left,leftdia,down,sleft,sdown,sup,sright,space,up,rightdia,right$<b>12_(0)</b>|
|color12=1,0,1,0,3,3,3,3,0,1,0,1$<b>12_(0)</b>|
  ----> Same as |color12=1,0,1,0,3,3,3,3,0,1,0,1$1,0,1,0,3,3,3,3,0,1,0,1|

|stepRtn12=45,0,-45,-90,giko,onigiri,iyo,c,90,135,180,225$<b>12_(0)</b>|
  ----> Same as |stepRtn12=45,0,-45,-90,giko,onigiri,iyo,c,90,135,180,225$45,0,-45,-90,giko,onigiri,iyo,c,90,135,180,225|

|blank12=50$<b>12_(0)</b>|
  ----> Same as |blank12=50$50|

|shuffle12=0,0,0,0,1,1,1,1,2,2,2,2$<b>12_(0)</b>|
  ----> Same as |shuffle12=0,0,0,0,1,1,1,1,2,2,2,2$0,0,0,0,1,1,1,1,2,2,2,2|

|scroll12=Cross::1,1,1,1,-,-,-,-,1,1,1,1/Split::1,1,1,1,1,1,-,-,-,-,-,-$<b>12_(0)</b>|
  ----> Same as |scroll12=Cross::1,1,1,1,-,-,-,-,1,1,1,1/Split::1,1,1,1,1,1,-,-,-,-,-,-$Cross::1,1,1,1,-,-,-,-,1,1,1,1/Split::1,1,1,1,1,1,-,-,-,-,-,-|
</pre>

### 2-2.`(key type's name)_(pattern number-1)_(group number-1)`
#### Custom-defined variables
- colorX, shuffleX, stepRtnX

#### Usage
- **colorX, shuffleX, stepRtnX** holds multiple groups, so use this specification when you want to explicitly quote the settings for group 1.
<pre>
|stepRtn10=<b>0,-90,90,180,onigiri,0,-90,90,180</b>,onigiri|
-> |stepRtn10=<b>9A_0_0</b>,onigiri|
</pre>

### 2-3. `(prefix)>(key type's name or partial key type's name)`
#### Custom-defined variables
- charaX

#### Substitution Patterns

|Abbreviated name|Actual deployment name|
|----|----|
|7_0|left,leftdia,down,up,rightdia,right|
|a>7_0|<b>a</b>left,<b>a</b>leftdia,<b>a</b>down,<b>a</b>up,<b>a</b>rightdia,<b>a</b>right|
|4A|left,down,up,right|
|bt3>7_0|<b>bt3</b>left,<b>bt3</b>down,<b>bt3</b>up,<b>bt3</b>right|

#### Usage 1
<pre>
|charaXX=<b>left,down,up,right,space</b>,<b>sleft,sdown,sup,sright</b>|
-> |chara9a=<b>5_0</b>,<b>s>4A</b>|
</pre>

### 2-4. `(partial key type's name)`
#### Custom-defined variables
- keyCtrlX, charaX, stepRtnX

#### Substitution Patterns

|Configuration name|Abbreviated name|Actual deployment name|
|----|----|----|
|keyCtrlX|4A|Left,Down,Up,Right|
|keyCtrlX|4S|S,D,E/R,F|
|keyCtrlX|4J|J,K,I/O,L|
|keyCtrlX|4W|W,E,Digit3/Digit4,R|
|keyCtrlX|4U|U,I,Digit8/Digit9,O|
|keyCtrlX|4W|W,E,Digit3/Digit4,R|
|keyCtrlX|3S|S,D,F|
|keyCtrlX|3J|J,K,L|
|keyCtrlX|3W|W,E,R|
|keyCtrlX|3Z|Z,X,C|
|charaX|4A|left,down,up,right|
|charaX|3S|left,leftdia,down|
|charaX|3J|up,rightdia,right|
|charaX|7|left,leftdia,down,space,up,rightdia,right|
|stepRtnX|4A|0,-90,90,180|
|stepRtnX|3S|0,-45,-90|
|stepRtnX|3J|90,135,180|
|stepRtnX|3Z|giko,onigiri,iyo|

#### Usage 1
- Only charaX can be prefixed with `(partial key type's name)_(prefix)`.
<pre>
|chara9a=<b>left,down,up,right</b>,space,<b>sleft,sdown,sup,sright</b>|
-> |chara9a=<b>4A</b>,space,<b>s>4A</b>|
</pre>

#### Usage 2
- This is an example of use with 18key.
<pre>
|keyCtrl18=<b>W,E,D3/D4,R</b>,Space,<b>Left,Down,Up,Right</b>,<b>S,D,F</b>,<b>Z,X,C</b>,<b>J,K,L</b>|
-> |keyCtrl18=<b>4W</b>,Space,<b>4A</b>,<b>3S</b>,<b>3Z</b>,<b>3J</b>|

|chara18=<b>sleft,sdown,sup,sright</b>,space,<b>aleft,adown,aup,aright</b>,<b>left,leftdia,down</b>,gor,oni,iyo,<b>up,rightdia,right</b>|
->|chara18=<b>s>4A</b>,space,<b>a>4A</b>,<b>3S</b>,gor,oni,iyo,<b>3J</b>|

|stepRtn18=<b>0,-90,90,180</b>,onigiri,<b>0,-90,90,180</b>,<b>0,-45,-90</b>,<b>giko,onigiri,iyo</b>,<b>90,135,180</b>|
-> |stepRtn18=<b>4A</b>,onigiri,<b>4A</b>,<b>3S</b>,<b>3Z</b>,<b>3J</b>|
</pre>

## 3. Omission of `-1`
#### Custom-defined variables
- scrollX

#### Usage
<pre>
|scroll18=Flat::1,1,1,1,1,1,1,1,1,<b>-1,-1,-1,-1,-1,-1,-1,-1,-1</b>|
-> |scroll18=Flat::1,1,1,1,1,1,1,1,1,<b>-,-,-,-,-,-,-,-,-</b>|
</pre>

## 4. `(Start number)... (End number)`
- Creates a sequence of numbers based on the starting and ending numbers. Decimals can be used for the starting number.
- This function is mostly for **posX**, but it can be used in some other settings as well.

### 4-1. `(Start number)... (End number)`
#### Custom-defined variables
- keyCtrlX, colorX, posX, shuffleX, keyGroupOrderX

#### Usage
<pre>
|pos20=0,1,2,3,5,6,7,8,10,11,12,13,14,15,16,17,18,19,20,21|
-> |pos20=<b>0...3,5...8,10...21</b>|
</pre>

### 4-2. `(Start number)... (+Added number)`
#### Custom-defined variables
- keyCtrlX, colorX, posX, shuffleX, keyGroupOrderX

#### Usage
<pre>
|pos20=0,1,2,3,5,6,7,8,10,11,12,13,14,15,16,17,18,19,20,21|
-> |pos20=0...3,5...8,10...13,14...21</b>|
-> |pos20=0...</b>+3</b>,5...<b>+3<b>,10...<b>+3</b>,b0...<b>+11</b>|
</pre>

## 5. `(Target)@:(Number of iterations)`
- Can be used to repeat the same specification separated by commas.
Cannot be used for repetition across key patterns (separated by $).

### 5-1. `(Target)@:(Number of iterations)`
#### Custom-defined variables
- keyCtrlX, charaX, colorX, stepRtnX, posX, shuffleX, keyGroupX, keyGroupOrderX, scrollX, assistX

#### Usage 1
- This is an example of repeating the same setup 9 times each.
<pre>
|scroll18=Flat::1,1,1,1,1,1,1,1,1,-,-,-,-,-,-,-,-,-|
-> |scroll18=Flat::1<b>@:9</b>,-<b>@:9</b>|
</pre>

#### Usage 2
- This is an example of repeating the same setting 6 or 3 times. **keyGroupX** and **keyCtrlX** are a little special in the setting, and the part including the slash is one set.
<pre>
|keyGroup25=0/1,0/1,0/1,0/1,0/1,0/1,0/2,0/2,0/2,0/2,0/2,0/2,0/3,0/3,0/3,0/1/2/3/4,0/3,0/3,0/3,0/4,0/4,0/4,0/4,0/4,0/4|
-> |keyGroup25=0/1<b>@:6</b>,0/2<b>@:6</b>,0/3<b>@:3</b>,0/1/2/3/4,0/3<b>@:3</b>,0/4<b>@:6</b>|
|
</pre>

### 5-2. `(1st target!2nd target!...!nth target)@:(Number of iterations)`
#### Custom-defined variables
- keyCtrlX, charaX, colorX, stepRtnX, posX, shuffleX, keyGroupX, keyGroupOrderX, scrollX, assistX

#### Usage
- In the case of repeating a pattern of "0,-90,90,180" three times, it can be written as follows.
- The key point is to use `! ` instead of comma `,` in the repeating pattern.
<pre>
|stepRtnXX=0,-90,90,180,0,-90,90,180,0,-90,90,180|
-> |stepRtnXX=<b>0!-90!90!180@:3</b>|
</pre>

## Related pages
- [Key type's specification](./keys)
- [How to create a custom key type](./tips-0015-make-custom-key-types)

| [< Set your own Reverse with custom key types](./tips-0011-original-reverse) | **Abbreviated notation for custom key type's definitions** || [Branches Policy >](./BranchesPolicy) |
