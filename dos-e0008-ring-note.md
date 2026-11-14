**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-e0008-ring-note)** 

[↑ Back to Chart Effect Specifications](./dos_effect)

| [< Scroll reversal &amp; layer shift](./dos-e0007-scrollchData) | **Ring Notes** || [Speed Change >](./dos-e0001-speedData) |

## Ring Notes ( ring_data )
### Overview
- You can place ring notes that can be collected with the mouse cursor when they overlap with the guide ring.
- If you want to change the ring speed mid-way, you can use ringspeed_data.

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/4e0ba13b-48dc-46f0-b4e4-ed6ae7c8f6d8" />

### How to Use
```
|ring_data=
300,150,200,1
300,150,250,1
330,250,150,1
360,350,200,2,40,#ffcc00
420,250,300,3,60,#ff6699
480,120,120,4,30,#66ccff
540,380,320,5,,#99ff99
600,250,200,6,,,90
720,300,300,3
780,150,150,7,,,90
840,350,150,7
900,350,350,2,40,#ff9966
960,150,350,3,40,#ff9966
1020,250,250,4,80,#ffff66
|
 
|ring_speed_data=
0,1
700,2
1000,0.5
|

|ring_boost_data=
400,2
800,1
|

|ring2_data=
300,250,200
|
```

### Format Specifications (ring_data)

|No.|Logical Name|Example|Required|Description|
|----|----|----|----|----|
|1|Frame|1436|*|Specifies the frame count at which the ring reaches its target.|
|2|X Coordinate|100|*|Specifies the X coordinate where the ring is displayed.|
|3|Y Coordinate|150|*|Specifies the Y coordinate where the ring is displayed.|
|4|Sound Number|1||Specifies the sound number using a number starting from 0. 0 is silent, and specifying a value of 1 or higher plays the corresponding sound upon a hit.<br>Default sounds 1 to 7 are available.<br>If not specified, it defaults to "1".|
|5|Ring Radius|50||Specifies the radius of the ring. If not specified, it is 50px.<br>The minimum radius is 5px, and smaller rings cannot be created.|
|6|Ring Color|#9999ff||Specifies the color of the ring. If not specified, it is white (or black on a light background).|
|7|Frames to Arrival|80||The number of frames from when the ring appears until it arrives.<br>If not specified, it is automatically determined based on the ring radius.|

#### Regarding Scroll-Specific Designations and Priorities

- You can separate ring note charts for Reverse or extended scrolling.
- The priority order is as follows:
- By specifying `|ringRev_data=ring_data|`, you can apply the values of `ring_data` directly to Reverse.
- If `XXX` is not specified in `ringXXX{chart_number}_data`, the ring notes will automatically rotate on the X-axis during Reverse.

| Application Order | Applied Motion | Meaning |
|----|----|----|
| 1 | ringRev2_data | 2nd chart during Reverse |
| 2 | ring2_data | 2nd chart during normal play |

### Format Specifications (ring_speed_data / ring_boost_data)
- `ring_speed_data` represents overall acceleration, and `ring_boost_data` represents individual acceleration.

|No.|Logical Name|Example|Required|Description|
|----|----|----|----|----|
|1|Frame|1436|*|Specifies the frame count at which the speed changes. This varies based on the arriving ring.|
|2|Speed Multiplier|1.5|*|Specifies the speed change multiplier.|

### Changelog

|Version|Change details|
|----|----|
|[v52.6.0](./Changelog-latest#v5260-2026-11-14)|- Added support for chart designations for Reverse and extended scrolling of ring notes.|
|[v52.3.0](./Changelog-latest#v5230-2026-11-09)|- Implemented mid-run speed changes for Ring Note (ring_speed_data)<br>- Renamed the individual acceleration parameter for Ring Note (ringspeed_data → ring_boost_data)|
|[v52.2.1](./Changelog-latest#v5221-2026-11-08)|- Initial implementation|

| [< Scroll reversal &amp; layer shift](./dos-e0007-scrollchData) | **Ring Notes** || [Speed Change >](./dos-e0001-speedData) |
