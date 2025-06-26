**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-e0007-scrollchData)** 

[^ Return to Screen effects specification](./dos_effect)

| [< Key types change](./dos-e0006-keychData) | **Scroll reversal &amp; layer shift** || [Speed change >](./dos-e0001-speedData) |

## Scroll reversal &amp; layer shift (scrollch_data)
### Overview
- Reverses the scrolling of the lanes of the target arrow, freeze arrow, and step zone by frame specification.
- You can also move each lane to a different level.

<img src="https://github.com/user-attachments/assets/45ef8538-3fef-43de-8a39-28ef496e21f2" width="80%">


### Usage
```
|scrollch_data=
1100,20,-1
1200,21,-1
1300,22,-1
2000,20,1
2000,21,1
2000,22,1
3000,20,-1,1,rotateX(60deg) // Move to other layer
4000,20,1
|

|scrollch2_data=...|
|scrollch3_data=scrollch2_data|  // The third chart is a copy of the data of the second chart
```
- To ensure that scroll reversal is completed in the specified number of frames, the change timing is different for arrows, freeze arrows and step zones.

|Type|Change Timing|
|----|----|
|StepZone|Number of frames specified (immediate change)|
|Arrow/Freeze Arrow|Number of frames specified minus the number of frames until the arrow/freeze arrow appears and reaches the step zone|

### Descriptive specification

|No|Logical name|Example|Description|
|----|----|----|----|
|1|Frame|200|Specifies the number of timing frames to be changed.|
|2|ColorNo|20|Specify the object (arrow number) to be changed, such as an arrow or freeze arrow. See below.|
|3|Scroll Direction|-1|Scroll reversal setting. `-1` to reverse, `1` to undo.|
|4|LayerGroup|1|Layer group number. Same as layerGroupX_Y in the key type's specification. Defaults to "-1" and follows the default key type's definition.|
|5|layerTrans|rotateX(60deg)|Transition of the destination layer.|

### Arrow number
The color change specifies an arrow number indicating the target. The specifications are as follows.

|Arrow Number|Logical name|Description|
|----|----|----|
|0-19 or<br>1000-|Arrows (individual)|Specifies how many arrows are in the step zone when arranged in left-to-right and top-to-bottom order. Starts at 0. Used to apply arrows individually. Pattern 0 for each key is the standard. Other patterns are automatically selected in the source.|
|20-24|Arrow groups 1-5|Set the arrow group specified by "setColor" from 1 to 5.|

#### Transition setting for the destination layer

- If omitted, the previous transition is inherited.
- To restore the original transition, specify it explicitly using 'rotateX(0deg)' or a similar command.
- To multiply transitions, specify them, separated by spaces.
Example: 'rotateX(30deg) rotateY(20deg)'
- A layer group consists of two layers, but only one layer can be specified here.
To apply the transition to the reversed layer, specify the transition at the time of reversal, as shown above.

### Changelog

|Version|Change details|
|----|----|
|[v39.1.0](./Changelog-v39#v3910-2025-02-04)|- Added the layer group.|
|[v34.0.0](./Changelog-v34#v3400-2023-09-24)|- Added the ability to combine individual scroll reversal settings while referencing data from other charts.|
|[v31.2.0](./Changelog-v31#v3120-2023-04-01)|- Added a function to refer to data of other chart by specifying `scrollch_data` name of other chart.|
|[v30.2.0](./Changelog-v30#v3020-2023-02-17)|- Initial implementation|

| [< Key types change](./dos-e0006-keychData) | **Scroll reversal &amp; layer shift** || [Speed change >](./dos-e0001-speedData) |