**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AboutGameSystem)** 

| [< Access Map by Usage](./AccessMap) | **About game system** | [Shortcuts >](./Shortcut) |

# About Game System
- See also [the shortcuts page](Shortcut).
- For more information on the key types, including multiple keys, see the [About key types](./AboutKeys-fingering) page.
- For information on the extended settings available from v39, see [About Game System (Expansion Settings)](./AboutGameSystem-ex).

## GameTitle
- Press Click Here !! to start the game.

<img src="https://user-images.githubusercontent.com/44026291/203457315-b257cc81-4643-44d9-973e-bbdaa94bde94.png" width="70%">

## Settings
- You can change the charts (Difficulty) and the speed of the sequences. In *Dan Oni*, we call the sequences "arrows".  
- Press the PLAY button to start the game. If the timing of the score shifts, try moving the "Adjustment" setting up or down.

<img src="https://github.com/cwtickle/danoniplus-docs/assets/44026291/4cca4e42-a696-4b00-947e-07aa92b7d8f5" width="90%">

### Difficulty (Charts)
- Set the charts if the works have multiple charts.
- If there are many charts, click on a chart name to bring up a list of charts to choose from, as shown below.  
- You can switch between the charts by pressing the up or down keys, narrow down the list by selecting the key types, or select a chart at random by pressing the "RANDOM" button.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/890922e7-6bcb-4299-b487-db8fb5bf52dc" width="90%">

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
|Compress|Initial speed at first, gradually slowing down as it approaches the step zone.|
|Fountain|Arrows and freeze arrows appear from the opposite direction of the flow, then turn around at the back of the screen and move toward the step zone.|
|Magnet|Similar to Fountain, but wraps at the center of the screen.|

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
|AA-Split|Reverses scrolling for ASCII art (AA) only.|
|Flat|All lanes flow in the same direction regardless of arrow overlap. <br>Only some key types can be used.|

#### Availability of scroll function by key types

|Parameter|5, 12i, 17*key|7, 7i, 8, 9A, 9B, 9i*, 9d, 11ikey|11jkey|12key|13key*|9h, 11*, 11L, 11W, 14, 14i, 15A, 15B, 16ikey|23key|
|----|----|----|----|----|----|----|----|
|Reverse|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|
|Cross|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:||:heavy_check_mark:|
|Split|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|||||
|Alternate|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|||||
|Twist||:heavy_check_mark:||:heavy_check_mark:|||:heavy_check_mark:|
|Asymmetry||:heavy_check_mark:|||||:heavy_check_mark:|
|AA-Split|||:heavy_check_mark:|||||
|Flat||||:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|:heavy_check_mark:|

- 17key can use Cross, Split and Alternate for **KeyPattern: 1** only.
- 9ikey, 11key and 13key can use Cross, Split, Alternate, Twist, and Asymmetry for **KeyPattern: 2** only.

### Shuffle (Mirror, Random)
- Flip the sequences left or right or make it random. If you make it random, it will be treated as another sequences, and the high score will not be saved.
- Since ver 31.5.0, only "OFF", "Mirror", and "X-Mirror" save high scores.

|Parameter|Description|
|----|----|
|OFF|No change|
|Mirror|Flip the sequences horizontally for each group lane.|
|X-Mirror|For Mirror, when the number of lanes in a group is a multiple of 4, 5, 6, or 7, only the center 2 or 3 lanes (for example, for up/down and left/right arrows, only the up/down arrows are applicable) are further inverted. If there is no corresponding key, it is the same as for Mirror.|
|Turning|Shift the sequences left or right by the appearance lane for each group lane. It may be flipped on top of it.|
|Random|Rearrange the sequences randomly for each group lane.|
|Random+|Rearrange the sequences randomly for each lane regardless of the group.|
|S-Random|Arrange the sequences randomly for each group by arrows.|
|S-Random+|Arrange the sequences randomly regardless of the groups and arrows individually.|
|Scatter|Rearrange the sequences by groups and arrows individually so that arrows and freeze arrows are scattered.|
|Scatter+|Rearrange the sequences so that the arrows/freeze arrows are scattered on the arrows individually, regardless of the group.|

### AutoPlay
- Set whether some or all key types are assisted or not. High score is not saved during full auto play.

#### Availability of key assist function by key types

|Parameter|5key|9A, 9d, 11i, 17, 23key|Others|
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
It can be adjusted in 0.5 frame (1/120 second) increments.
You can also check the amount of deviation by checking the "Estimated Adj" item on the results screen after playing.  
<img src="https://github.com/cwtickle/danoniplus-docs/assets/44026291/716c16ee-a436-4aac-91ff-b70451dc7cee" width="80%">


### Fadein
- Play the music from the middle. High score is not saved if you start from the middle.

### Volume
- Set the in-game volume.

## Chart Details
- Displays detailed chart information.

### Chart density graph
- Displays how much variation there is in density when the chart is divided by time.
The higher the bar in this bar graph, the higher the density of the notes.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/a0c757b0-8a49-46fc-aeed-bbdc9c2017f7" width="45%">

### Velocity change graph
- Displays the trend of speed change over time.  
Red represents "overall acceleration in a given frame" and yellow represents "individual arrow acceleration".

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/a16421c8-74d7-4b59-a782-a039fb4ffafc" width="45%">

### Difficulty level
- The difficulty (level) of the chart is indicated by a number from the chart information. 
A "*" indicates that there are three or more simultaneous presses.
- From "CopyData", you can copy the difficulty status of all charts to the clipboard.

<img src="https://github.com/cwtickle/danoniplus-docs/assets/44026291/04b15153-c17f-42e5-afff-94b9a5e5b747" width="45%">

### Highscore view
- Displays details of the high score.
- The high score by shuffle (Mirror/X-Mirror only), assist (other than AutoPlay:OFF/ALL), and another key mode can be toggled by setting "Shuffle" and "AutoPlay" or by switching key configuration patterns.
- "CopyResult" copies the high score result to the clipboard.
- "Reset" clears the currently displayed high score.

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/708c1cad-63f1-46d9-a1e6-ffb6ebc6a75e" width="50%">

### Chart minimap display

- Displays the sheet music content in editor format.
- Click the "MapScroll" button to flip the view vertically.
- The display position adjusts automatically based on the fade-in settings.

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/b254e764-8726-40ba-9687-46696692e636" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/1f130a48-c346-4320-a12b-790c83eee093" />

## Display Settings

<img width="50%" alt="image" src="https://github.com/user-attachments/assets/70e7934f-1bb2-41c9-bb45-a4390a981cb8" /><img width="50%" alt="image" src="https://github.com/user-attachments/assets/b751cf85-09ca-4d54-a324-84dee635f67d" />

### Display (Show and hide objects, etc.)
- Switch between showing and hiding what exists on the play screen.

|Paramater|Description|
|----|----|
|StepZone|Display step zone<br>(Flatten step zone with expansion button)|
|Judgment|Display judgment character and combo|
|FastSlow|Displays the number of difference frames by determining whether the timing of pressing is early or late|
|LifeGauge|Display life gauge|
|Score|Display the current number of judgments|
|MusicInfo|Display the music credits and current time|
|FilterLine|Filter border display when using "Hidden+" or "Sudden+"|
|Velocity|Enable mid-shift and individual acceleration|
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
|Hidden+|Same as "Hidden", but the visibility of "Hidden" can be adjusted during play. The initial value can be set between 10% and 100%. The "Lock" button disables adjustment of the visible range.|
|Sudden+|Same as "Sudden", but the visibility of "Sudden" can be adjusted during play. The initial value can be set between 0% and 90%. The "Lock" button disables adjustment of the visible range.|
|Hid&Sud+|The combination of "Hidden+" and "Sudden+" is displayed. The initial value can be set between 0% and 50%. The "Lock" button disables adjustment of the visible range.|

<img src="https://user-images.githubusercontent.com/44026291/193053461-47c77dc3-4509-4a6e-923f-1f8e1a440b16.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/193053721-93c59089-daf0-47ed-9192-3c0ab0b21ff0.png" width="45%">

### Opacity (Transparency of judgment character and the border line display of "Hidden+" and "Sudden+")
- Set the transparency of the judgment character, the number of combos, Fast and Slow, and the border line display of "Hidden+" and "Sudden+".

### HitPosition (Adjust hit position of arrows and freeze arrow)
- If you have a tendency to press the arrow or freeze arrow too early or too late, you can change the judgment position by changing this value.  
Positive values change the position to the front side, and negative values change it to the back side.

<img src="https://user-images.githubusercontent.com/44026291/227975934-35c202bc-90a0-4dec-89e2-49fce47e82d6.png" width="60%">

## KeyConfig（Key assignments corresponding to arrows）
- While the screen is displayed, you can change the assigned key by pressing the corresponding key. The changed key is displayed in "yellow". If "Data Save" is set to "ON" in the setting screen, the set key configuration will be saved as an entire pattern from the next time. Saved keys will be displayed in "blue".

<img src="https://user-images.githubusercontent.com/44026291/227970428-ad8d3fb1-6e32-43f5-b7f0-5dcbfecf8f40.png" width="70%">

### ColorType (Color scheme settings for arrows and freeze arrows)
- You can change the color scheme of the arrow color. For Types 1-4, the color palette on the left side can be used to temporarily set a favorite color for each group. At this time, the arrow color and freeze arrow color can be set to the same color by pressing the [↓] button.

<img src="https://user-images.githubusercontent.com/44026291/228387047-cb5e1585-5fee-4100-8def-c848b318ad17.png" width="95%">

<img src="https://user-images.githubusercontent.com/44026291/227936823-16fb4efe-05e4-4773-b290-1712d1cbaaef.png" width="95%">

### ImgType (Noteskins settings)
- You can change the skin of arrows, Onigiris, and other notes. Depending on the site, you may not be able to set them.

<img src="https://user-images.githubusercontent.com/44026291/226272111-6329f0fa-e2e5-491d-907d-36e73db95a58.png" width="45%"><img src="https://github.com/cwtickle/danoniplus-docs/assets/44026291/ef5fead6-bf6b-4204-a1cf-8f422c98ef99" width="45%">
<img src="https://github.com/cwtickle/danoniplus-docs/assets/44026291/5f364b81-ac23-43e9-a451-4a392d1b189d" width="45%"><img src="https://user-images.githubusercontent.com/44026291/226272230-32cd000d-5874-4ce3-87b7-158d0773e3e7.png" width="45%">

### ShuffleGr. / ColorGr. / ShapeGr.
- Some key types can be used to change the shuffle, color and shape group patterns. These changes affect the Shuffle setting and color change, respectively.

<img src="https://user-images.githubusercontent.com/44026291/227834597-ae036b16-9a99-4c70-99bc-cf7e0f3fcf80.png" width="95%">

<img src="https://user-images.githubusercontent.com/44026291/227834678-201e2d74-7f50-46bd-91ef-00ba0b2b20bb.png" width="95%">

<img src="https://user-images.githubusercontent.com/44026291/227974243-e4e466e9-3b7f-4a07-bca4-17f9723bf2ec.png" width="95%">

#### Availability of shuffle, color and shape group change functions by key types

|Parameter|11, 11L, 15A, 15Bkey|9Akey|9B, 13key|11ikey|17key|Others|
|----|----|----|----|----|----|----|
|ShuffleGr.|:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:|:heavy_check_mark:||
|ColorGr.||:heavy_check_mark:|:heavy_check_mark:||:heavy_check_mark:||
|ShapeGr.||||:heavy_check_mark:|:heavy_check_mark:||

### KeyConfig pattern change (< > Button)
- Change the array pattern of key configuration. "Previous key configuration pattern" → "pattern 1" (→ "pattern 2" → ...) It changes in order of.

<img src="https://user-images.githubusercontent.com/44026291/226273343-f774a3e8-2f17-4f4f-b08d-96c834800121.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/226273432-e1ccd84a-54f2-4522-bcfc-ba80dd7b3bd6.png" width="45%">

#### Another Key Mode
- Depending on the key type, you can play with another key type that has a similar shape. However, the key config and "ColorType" will not be saved because it is not a regular chart. See [this page](./AnotherKeysMode) for details.

<img src="https://user-images.githubusercontent.com/44026291/227932815-16131b18-40d1-4f2b-8b09-afa56e540048.png" width="95%">

### KeySwitch (Switching config keys)
- The buttons on the right side can be used to switch between the respective key types, basically limited to works with key type changes and some key types.

<img src="https://user-images.githubusercontent.com/44026291/226274137-89f87f01-f1e3-48db-a862-b20adc92df9f.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/226274215-ff43be88-0529-44a8-b953-242ea3165f93.png" width="45%">

### Reset (Reset KeyConfig)
- Restore key configuration key layout to default key pattern.

## Main (Playing window)
- The game starts after "Ready?".

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/31game-main1.png" width="70%">

- When you press the keyboard with good timing :D Perfect!!, :) O.K. and life will go up. On the other hand, if you remove the timing :( Bad, :_( Miss, :( N.G. will be, life falls. If the life of the life gauge remains by the end of the game or it is over the quota, the game is cleared.

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/howtoplay2.png" width="70%">

<img src="https://github.com/cwtickle/danoniplus/wiki/wiki/32game-main2.png" width="70%">

## Result
- When the game is over, the screen shifts to the result screen. The final judgment, rank, high score diffs, fast and slow values are displayed on the screen. You can post to X(Twitter) by pressing the "Tweet" button.

<img src="https://user-images.githubusercontent.com/44026291/203458139-72b652e4-bc2d-4e19-8e23-e8bc98f727d3.png" width="70%">

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/07e6cf4c-bbf0-43f3-9c38-5e03efc4b7ea" width="60%">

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
|F|Stage failed|

## Screen Transition Diagram

```mermaid
 graph LR;
   GameTitle--ClickHere-->Settings/Display/ExSettings;
   GameTitle--DataManagement-->DataManagement;
   DataManagement--Back-->GameTitle;
   Settings/Display/ExSettings--Back-->GameTitle;
   Settings/Display/ExSettings--KeyConfig-->KeyConfig;
   Settings/Display/ExSettings--Play-->Main;
   Settings/Display/ExSettings--DataManagement-->DataManagement;
   DataManagement--Back-->Settings/Display/ExSettings;
   KeyConfig--Play-->Main;
   KeyConfig--ToSettings-->Settings/Display/ExSettings;
   Main-->Result;
   Result--Retry-->Main;
   Result--Back-->GameTitle;
   Result--CopyResult-->Result;
```

### Settings screen details

```mermaid
 graph LR;
   GameTitle--ClickHere-->Settings;
   Settings--&gt;-->Display;
   Display--&gt;-->ExSettings;
   ExSettings--&gt;-->Settings;
   Settings--Back-->GameTitle;
   Display--Back-->GameTitle;
   ExSettings--Back-->GameTitle;
   Settings--KeyConfig-->KeyConfig;
   Display--KeyConfig-->KeyConfig;
   ExSettings--KeyConfig-->KeyConfig;
   Settings--PLAY-->Main;
   Display--PLAY-->Main;
   ExSettings--PLAY-->Main;
   KeyConfig--PLAY-->Main;
   Settings--i-->VelocityGraph;
   VelocityGraph--Density-->DensityGraph;
   VelocityGraph--DifLevel-->DifficultyLevel;
   VelocityGraph--Highscore-->HighscoreView;
   VelocityGraph--i-->Settings;
   DensityGraph--Velocity-->VelocityGraph;
   DensityGraph--DifLevel-->DifficultyLevel;
   DensityGraph--Highscore-->HighscoreView;
   DensityGraph--i-->Settings;
   DifficultyLevel--Velocity-->VelocityGraph;
   DifficultyLevel--Density-->DensityGraph;
   DifficultyLevel--Highscore-->HighscoreView;
   DifficultyLevel--i-->Settings;
   HighscoreView--Velocity-->VelocityGraph;
   HighscoreView--Density-->DensityGraph;
   HighscoreView--DifLevel-->DifficultyLevel;
   HighscoreView--i-->Settings;
```

| [< Access Map by Usage](./AccessMap) | **About game system** | [Shortcuts >](./Shortcut) |
