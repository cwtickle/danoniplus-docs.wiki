**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AboutGameSystem)** 

# About Game System
- See also [the shortcuts page](Shortcut).

## GameTitle
- Press Click Here !! to start the game.

<img src="https://user-images.githubusercontent.com/44026291/203457315-b257cc81-4643-44d9-973e-bbdaa94bde94.png" width="70%">

## Settings
- You can change the charts (Difficulty) and the speed of the sequences. In *Dan Oni*, we call the sequences "arrows".  
- Press the PLAY button to start the game. If the timing of the score shifts, try moving the "Adjustment" setting up or down.

<img src="https://user-images.githubusercontent.com/44026291/203457619-8ebc7b0f-2f49-4780-bd98-bcd8dbb0360f.png" width="90%">

### Difficulty (Charts)
- Set the charts if the works have multiple charts.

### Speed (Initial Speed)
- Set the speed of the sequences between 1x and 10x.

### Motion (Arrow flow motion)
- Set the motion of sequences to make it faster or slower on the way.

|Paramater|Description|
|----|----|
|OFF|Same speed from beginning to end.|
|Boost|Initially initial speed, faster as it gets closer to the step zone.|
|Hi-Boost|Basically the same as Boost, but the termination speed is proportional to the initial speed.|
|Brake|Initially fast, and becomes initial speed as it gets closer to the step zone.|

### Reverse (Arrow flow direction)
- Set the flow direction of the sequences.

|Paramater|Description|
|----|----|
|OFF|Generally, it flows from bottom to top. If there are step zones in both, some flow from top to bottom as well.|
|ON|Reverses the scrolling for the "OFF" state.|

<img src="https://user-images.githubusercontent.com/44026291/193052561-235aa8b9-43a3-4045-a417-26fbced5beb0.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193052877-fc0b5dc6-307c-4311-befa-22ba29580413.png" width="45%">


### Scroll (Scroll direction setting for each lane)
- Set the scroll direction of each lane according to the pattern.

|Paramater|Description|
|----|----|
|---|All lanes flow in the same direction.|
|Cross|Generally, set the flow to be default, reverse, and default.|
|Split|Reverses the scroll direction with the center as the boundary.|
|Alternate|Set the scroll direction to be reversed alternately.|
|Twist|A variant of "Cross" that sets the scroll direction to be slightly more reversed.|
|Asymmetry|A variant of "Alternate" that basically sets the scroll direction to be alternately reversed, but sets it to be asymmetrical.|
|Flat|All lanes flow in the same direction regardless of arrow overlap. <br>Only some key types can be used.|

#### Availability of scroll function by key types

|Parameter|5, 17*key|7, 7i, 8, 9A, 9B, 9i*, 11ikey|12key|13key|11, 11L, 11W, 12, 14, 14i, 15A, 15B, 16ikey|23key|
|----|----|----|----|----|----|----|
|Reverse|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Cross|:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:||:heavy_check_mark:|
|Split|:heavy_check_mark:|:heavy_check_mark:|||||
|Alternate|:heavy_check_mark:|:heavy_check_mark:|||||
|Twist||:heavy_check_mark:|:heavy_check_mark:|||:heavy_check_mark:|
|Asymmetry||:heavy_check_mark:||||:heavy_check_mark:|
|Flat|||:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|

- 17key can use Cross, Split and Alternate for **KeyPattern: 1** only.
- 9ikey can use Cross, Split, Alternate, Twist, and Asymmetry for **KeyPattern: 2** only.

### Shuffle (Mirror, Random)
- Flip the sequences left or right or make it random. If you make it random, it will be treated as another sequences, and the high score will not be saved.

|Parameter|Description|
|----|----|
|OFF|No change|
|Mirror|Flip the sequences horizontally for each group lane.|
|Asym-Mirror|For Mirror, when the number of lanes in the group is a multiple of 4, only the 4n+2nd and 4n+3rd arrows (for example, for up/down and left/right arrows, only the up/down arrows are applicable) are further inverted. If there is no corresponding key, it is the same as for Mirror.|
|Random|Rearrange the sequences randomly for each group lane.|
|Random+|Rearrange the sequences randomly for each lane regardless of the group.|
|S-Random|Arrange the sequences randomly for each group by arrows.|
|S-Random+|Arrange the sequences randomly regardless of the groups and arrows individually.|

### AutoPlay
- Set whether some or all key types are assisted or not. High score is not saved during full auto play.

#### Availability of key assist function by key types

|Parameter|5key|9A, 11i, 17, 23key|Others|
|----|----|----|----|
|ALL|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Onigiri|:heavy_check_mark:|||
|Left||:heavy_check_mark:||
|Right||:heavy_check_mark:||

### Gauge (Life Gauge Setting)
- Set the clear condition. The details are as follows.

#### Life-Left Mode (Fixed recovery and damage amount)
- It is clear if there is **one** life gauge left by the end of play. If the life gauge reaches 0, it will stop prematurely. The amount of recovery and damage is fixed regardless of the number of sequences.

|Paramater|Description|
|----|----|
|Original|Default gauge with fixed amount of recovery and damage.|
|Light|Same as "Original", but with greater recovery than "Original".|
|Heavy|The amount of recovery is smaller than "Original", and the damage is large.|
|NoRecovery|The gauge starts from the beginning in the state of MAX but does not recover.|
|SuddenDeath|It is a mode to end with 1 mistake.|
|Practice|This is a practice mode with no gauge fluctuation.|

#### Norm Mode (Variable recovery and damage amount)
- At the end of play, the life gauge needs to reach the norm. If the norm is 0, it is the same as a "Life-Left Mode". The amount of recovery and damage changes according to the number of sequences (Except SuddenDeath). The greater the number of sequences, the smaller the amount of recovery and damage.

|Paramater|Description|
|----|----|
|Normal|It is clear by reaching the target quota at the end of the play.|
|Easy|Same as Normal, but with greater recovery than Normal.|
|Hard|The gauge starts from the beginning in the state of MAX, but it is a mode with a small amount of recovery and a large amount of damage. It is clear if the gauge remains to the end.|
|SuddenDeath|It is a mode to end with 1 mistake.|

### Adjustment (Timing Adjustment)
- If you feel a gap in timing, you can correct the gap by changing the value.

### Fadein
- Play the music from the middle. High score is not saved if you start from the middle.

### Volume
- Set the in-game volume.

## Display Settings
<img src="https://user-images.githubusercontent.com/44026291/203457776-bd00c6bf-ad83-4448-936b-9fdcec2f5267.png" width="70%">

### Display (Show and hide objects, etc.)
- Switch between showing and hiding what exists on the play screen.

|Paramater|Description|
|----|----|
|StepZone|Display step zone|
|Judgment|Display judgment character and combo|
|FastSlow|Displays the number of difference frames by determining whether the timing of pressing is early or late|
|LifeGauge|Display life gauge|
|Score|Display the current number of judgments|
|MusicInfo|Display the music credits and current time|
|FilterLine|Filter border display when using "Hidden+" or "Sudden+"|
|Speed|Enable mid-shift and individual acceleration|
|Color|Enable color change|
|Lyrics|Enable lyrics display|
|Background|Enable background and mask motion|
|ArrowEffect|Enable arrow and freeze arrow motion|
|Special|Enable special productions specific to the work|

### Appearance (Flow arrow visibility)
- Controls the appearance of flowing sequences. For "Hidden+" and "Sudden+", you can adjust the viewable range by pressing "pageUp" or "pageDown" during play.

|Paramater|Description|
|----|----|
|Visible|Everything is visible.|
|Hidden|Visible up to the first 50%, then disappears.|
|Sudden|Not visible until first 40%, then visible.|
|Hidden+|Same as "Hidden", but the visibility of "Hidden" can be adjusted during play.|
|Sudden+|Same as "Sudden", but the visibility of "Sudden" can be adjusted during play.|
|Hid&Sud+|The combination of "Hidden+" and "Sudden+" is displayed.|

<img src="https://user-images.githubusercontent.com/44026291/193053461-47c77dc3-4509-4a6e-923f-1f8e1a440b16.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193053721-93c59089-daf0-47ed-9192-3c0ab0b21ff0.png" width="45%">

### Opacity (Transparency of judgment character)
- Set the transparency of the judgment character, the number of combos, Fast and Slow, and the border line display of "Hidden+" and "Sudden+".

## KeyConfig（Key assignments corresponding to arrows）
- While the screen is displayed, you can change the assigned key by pressing the corresponding key. The changed key is displayed in "yellow". If "Data Save" is set to "ON" in the setting screen, the set key configuration will be saved as an entire pattern from the next time. Saved keys will be displayed in "blue".

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/21game-keyconfig1-1_v23.png" width="90%">

### ConfigType
- Switches sequences for key configuration. *Dan Oni* may be able to assign more than one key per sequence, in this case, you can change it by setting "ConfigType" on the top left to "Replaced" or "ALL".

### ImgType
- You can change the skin of arrows, Onigiris, and other notes. Depending on the site, you may not be able to set them.

<img src="https://user-images.githubusercontent.com/44026291/193057740-8968cf40-bf88-4e01-8e93-f7e0de61f86d.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193057878-0f4a2c42-5c60-4733-8c74-b11f5e3bddb6.png" width="45%">

### ColorType
- You can change the color scheme of the arrow color. For Types 1-4, the color palette on the left side can be used to temporarily set a favorite color for each group. At this time, the arrow color and freeze arrow color can be set to the same color by pressing the [↓] button.

<img src="https://user-images.githubusercontent.com/44026291/193058182-9c650be9-66b5-4d3c-8f9c-01c846f7ec08.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193058317-e9be7c26-5713-448f-88eb-8f453c7807e1.png" width="45%">

### ShuffleGr. / ColorGr.
- Some key types can be used to change the shuffle and color group patterns. These changes affect the Shuffle setting and color change, respectively.

<img src="https://user-images.githubusercontent.com/44026291/193059585-cef784d4-ebbf-4a04-8e96-b258844ef392.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193059780-8aed2aa3-11df-4e6c-b50f-795bccaa0dcf.png" width="45%">

#### Availability of shuffle group and color group change functions by key types

|Parameter|9A, 11, 11L, 11i, 15A, 15Bkey|9Bkey|17key|Others|
|----|----|----|----|----|
|ShuffleGr.|:heavy_check_mark:||:heavy_check_mark:||
|ColorGr.||:heavy_check_mark:|:heavy_check_mark:||

### KeyConfig pattern change (<< >> Button)
- Change the array pattern of key configuration. "Previous key configuration pattern" → "pattern 1" (→ "pattern 2" → ...) It changes in order of.

<img src="https://user-images.githubusercontent.com/44026291/193061429-c5bea01c-99d3-4e56-a5eb-fce55bf69681.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193061590-4b48f9b9-8799-4b3d-bd19-741de598031a.png" width="45%">

#### Another Key Mode
- Depending on the key type, you can play with another key type that has a similar shape. However, the key config and high score will not be saved because it is not a regular chart. See [this page](AnotherKeysMode) for details.

<img src="https://user-images.githubusercontent.com/44026291/193061901-cbc42b0c-8b96-4c19-a35b-584d203c84d8.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193062032-6f472daa-c266-44b8-a10d-19adf4ea7b71.png" width="45%">

|Key type|Another key type|
|----|----|
|7key|7ikey, 12key(lower column)|
|8key|12key(lower column)|
|9Akey|9Bkey, 11ikey|
|9Bkey|9Akey|
|11key|11Lkey, 12key|
|11Lkey|11key, 12key|
|11Wkey|12key|

### Reset (Reset KeyConfig)
- Restore key configuration key layout to default key pattern.

## Main (Playing window)
- The game starts after "Ready?".

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/31game-main1.png" width="70%">

- When you press the keyboard with good timing :D Perfect!!, :) O.K. and life will go up. On the other hand, if you remove the timing :( Bad, :_( Miss, :( N.G. will be, life falls. If the life of the life gauge remains by the end of the game or it is over the quota, the game is cleared.

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/howtoplay2.png" width="70%">

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/32game-main2.png" width="70%">

## Result
- When the game is over, the screen shifts to the result screen. The final judgment, rank, high score diffs, fast and slow values are displayed on the screen. You can post to Twitter by pressing the "Tweet" button.

<img src="https://user-images.githubusercontent.com/44026291/203458139-72b652e4-bc2d-4e19-8e23-e8bc98f727d3.png" width="70%">

### Rank
- Ranks will be determined based on the following criteria. Scores may contain unique specifications depending on the work.

|Rank|Rank Determination Conditions|
|----|----|
|AP|Clear with a score of 1,000,000 points|
|PF|Clear with only "perfect", "great", or "O.K."|
|SS|Clear with a score of 970,000 or more|
|S|Clear with a score of 900,000 or more|
|SA|Clear with a score of 850,000 or more|
|AAA|Clear with a score of 800,000 or more|
|AA|Clear with a score of 750,000 or more|
|A|Clear with a score of 700,000 or more|
|B|Clear with a score of 650,000 or more|
|C|Clear with a score of 600,000 or more|
|D|Clear with a score of less than 600,000 points|
|F|Clear Failure|

## Screen Transition Diagram

```mermaid
 graph LR;
   GameTitle--ClickHere-->Settings/Display;
   Settings/Display--Back-->GameTitle;
   Settings/Display--KeyConfig-->KeyConfig;
   Settings/Display--Play-->Main;
   KeyConfig--Play-->Main;
   KeyConfig--ToSettings-->Settings/Display;
   Main-->Result;
   Result--Retry-->Main;
   Result--Back-->GameTitle;
   Result--CopyResult-->Result;
```
