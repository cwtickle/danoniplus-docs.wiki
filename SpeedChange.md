**English | [Japanese](https://github.com/cwtickle/danoniplus-docs/wiki/SpeedChange)** 

| [< Audio Specification](./Audio) | **Velocity change &amp; Motions** | [Judgment specification >](./AboutJudgment) |

# Velocity change &amp; Motions
- There are three main types of arrow velocity changes in Dancing☆Onigiri (CW Edition).

|No|Name|Usage|Overview|
|----|----|----|----|
|1|Overall gear shift|[speed_data](dos-e0001-speedData)|Change the velocity of the arrow and freeze arrow on the screen. Setting the speed to zero will cause it to stop, and setting it to a negative value will cause it to run in reverse.|
|2|Individual acceleration|[boost_data](dos-e0001-speedData)|Change the speed from the arrow and freeze arrow that is judged after the specified frame. The speed of arrows before that time remains the same. It is also known as overtaking acceleration, since an arrow coming from behind may overtake the arrow in front.|
|3|Motion option<br>(Boost/Hi-Boost/Brake)|Motion<br>from Settings|The entire trajectory of the arrow and freeze arrow is subjected to a motion of acceleration and deceleration.|

- The overall speed change and individual acceleration status can be checked on the velocity change graph.
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/a0d1f09a-cc7a-41ab-a17a-7ee3fc0f6fd6" width="50%">

## Formula to move in 1 frame
- ((initial speed from Settings) x (1: Overall gear shift) x (2: Individual acceleration) + (3: Motion from Settings (size)) x (3: Motion from Settings (direction))

## How to calculate the start position of drawing in individual acceleration
- Arrows and freeze arrows are judged in the order in which they are generated.  
- This is to align the order of generation even in cases where arrows are overtaken by individual acceleration,  
Individual acceleration is achieved by expanding and contracting the travel distance of arrows and freeze arrows.

<img src="https://github.com/cwtickle/danoniplus-docs/assets/44026291/9df8889f-f69f-4db7-90c8-6ec07b8e7aee" width="20%">

## Specification of velocity addition in Motion option from Settings
- When the Motion option is enabled, a uniform anomalous speed is added to the arrow flow speed according to its setting.  
Internally, `g_workObj.motionOnFrames` manages the amount of movement per frame.
- When Motion "Hi-Boost" is set, the speed range to be added changes **in proportion** to the speed set by the Speed option.

<img src="https://github.com/cwtickle/danoniplus-docs/assets/44026291/2ad1f346-efff-4230-92ce-9f23d4d60b7d" width="80%">


## Changelog

|Version|Change details|
|----|----|
|[v28.4.0](./Changelog-v28#v2840-2022-10-20)|- Changed the formula for orbit addition in Motion option from Settings.<br>- Added "Hi-Boost" setting to Motion option from Settings.|
|[v23.1.1](./Changelog-v23#v2311-2021-09-17)|- Changed the formula for orbit addition in "Boost" of Motion option from Settings.|
|[v8.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v8.0.0)|- Eliminate distinction between “speed_data” and “speed_change".|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.0)|- initial implementation|

| [< Audio Specification](./Audio) | **Velocity change &amp; Motions** | [Judgment specification >](./AboutJudgment) |
