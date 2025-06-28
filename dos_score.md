**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos_score)** 

| [< Chart settings specification](./dos_header) | **Chart body specification** | [Screen effects specification >](./dos_effect) |

# Chart body specification
- Chart data consists of three parts: chart settings, chart body, and screen effect data (footer).

## Data format
- The numerical data is the number of frames in which the arrow or freeze-arrow reached the step zone in sequence.
- In the case of freeze-arrows, one set consists of a start and an end. In the example below, two freeze-arrows are played.
```
|left_data=200,220,240,260|
|frzLeft_data=300,320,360,380|
```

## Multiple charts format
- In the case of multiple charts, from the second chart onward, they are distinguished by putting a number in front of `_data`.
- If *left2_data*, *down2_data*, then it is the second chart, if *left3_data*, *down3_data*, then it is the third chart, and so on.

## Data name by key types (standard loaded key types)
- This section describes the specifications of the chart itself. No. is assigned from top to bottom and left to right. Pattern 1 Standard.
- The shuffle group numbers on the key configuration screen are assigned in the order *1, 2, 3, ...* for clarity, but in this table they are specified in the order *0, 1, 2, ...*.

### 5key
<img src="https://user-images.githubusercontent.com/44026291/199854103-75a15326-9c53-4d22-9b6f-f947f04f080e.png" width="70%">

|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|←|0|0|
|1|Top-1|down_data|frzDown_data|↓|0|0|
|2|Top-2|up_data|frzUp_data|↑|0|0|
|3|Top-3|right_data|frzRight_data|→|0|0|
|4|Top-4|space_data|frzSpace_data|Space|2|1|

### 7key
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|S|0|0|
|1|Top-1|leftdia_data|frzLdia_data|D|1|0|
|2|Top-2|down_data|frzDown_data|F|0|0|
|3|Top-3|space_data|frzSpace_data|Space|2|1|
|4|Top-4|up_data|frzUp_data|J|0|0|
|5|Top-5|rightdia_data|frzRdia_data|K|1|0|
|6|Top-6|right_data|frzRight_data|L|0|0|

### 7ikey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|Z|2|0|
|1|Top-1|leftdia_data|frzLdia_data|X|2|0|
|2|Top-2|down_data|frzDown_data|C|2|0|
|3|Top-3|space_data|frzSpace_data|←|0|1|
|4|Top-4|up_data|frzUp_data|↓|0|1|
|5|Top-5|rightdia_data|frzRdia_data|↑|0|1|
|6|Top-6|right_data|frzRight_data|→|0|1|

### 8key
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|S|0|0|
|1|Top-1|leftdia_data|frzLdia_data|D|1|0|
|2|Top-2|down_data|frzDown_data|F|0|0|
|3|Top-3|space_data|frzSpace_data|Space|2|1|
|4|Top-4|up_data|frzUp_data|J|0|0|
|5|Top-5|rightdia_data|frzRdia_data|K|1|0|
|6|Top-6|right_data|frzRight_data|L|0|0|
|7|Top-7|sleft_data|sfrzLeft_data|Enter|2|2|

### 9Akey(DP)
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|S|0|0|
|1|Top-1|down_data|frzDown_data|D|0|0|
|2|Top-2|up_data|frzUp_data|E (R)|0|0|
|3|Top-3|right_data|frzRight_data|F|0|0|
|4|Top-4|space_data|frzSpace_data|Space|2|1|
|5|Top-5|sleft_data|sfrzLeft_data|J|3|0 (2)|
|6|Top-6|sdown_data|sfrzDown_data|K|3|0 (2)|
|7|Top-7|sup_data|sfrzUp_data|I|3|0 (2)|
|8|Top-8|sright_data|sfrzRight_data|L|3|0 (2)|

### 9Bkey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|A|1 (3)|0|
|1|Top-1|down_data|frzDown_data|S|0 (2)|0|
|2|Top-2|up_data|frzUp_data|D|1|0|
|3|Top-3|right_data|frzRight_data|F|0|0|
|4|Top-4|space_data|frzSpace_data|Space|2|1|
|5|Top-5|sleft_data|sfrzLeft_data|J|0|0|
|6|Top-6|sdown_data|sfrzDown_data|K|1|0|
|7|Top-7|sup_data|sfrzUp_data|L|0 (2)|0|
|8|Top-8|sright_data|sfrzRight_data|+|1 (3)|0|

### 9ikey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-2|sleft_data|sfrzLeft_data|←|0|0|
|1|Top-3|sdown_data|sfrzDown_data|↓|0|0|
|2|Top-4|sup_data|sfrzUp_data|↑|0|0|
|3|Top-5|sright_data|sfrzRight_data|→|0|0|
|4|Bottom-6|left_data|frzLeft_data|A|2|1|
|5|Bottom-7|down_data|frzDown_data|S|2|1|
|6|Bottom-8|up_data|frzUp_data|D|2|1|
|7|Bottom-9|right_data|frzRight_data|F|2|1|
|8|Bottom-10|space_data|frzSpace_data|Space|2|1|

### 9dkey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|S|0|0|
|1|Top-1|down_data|frzDown_data|D|1|0|
|2|Top-2|up_data|frzUp_data|F|0|0|
|3|Top-3|right_data|frzRight_data|V|2|1|
|4|Top-4|space_data|frzSpace_data|B|2|1|
|5|Top-5|sleft_data|sfrzLeft_data|N|2|1|
|6|Top-6|sdown_data|sfrzDown_data|J|0|2|
|7|Top-7|sup_data|sfrzUp_data|K|1|2|
|8|Top-8|sright_data|sfrzRight_data|L|0|2|

### 9hkey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|1x_data|frz1x_data|1|2|1|
|1|Top-4|yx_data|frzYx_data|Y|3|0|
|2|Top-5|ux_data|frzUx_data|U|3|0|
|3|Top-6|ix_data|frzIx_data|I|3|0|
|4|Bottom-8|ax_data|frzAx_data|A|1|1|
|5|Bottom-9|zx_data|frzZx_data|Z|0|1|
|6|Bottom-10|sx_data|frzSx_data|S|1|1|
|7|Bottom-11.75|hx_data|frzHx_data|H|1|0|
|8|Bottom-13|mx_data|frzMx_data|M|0|0|


### 11key, 11Lkey
<img src="https://user-images.githubusercontent.com/44026291/199854337-98af3915-698f-4561-80c0-b713f78953c8.png" width="80%">

|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-2 / 0|sleft_data|sfrzLeft_data|← / W|3|0|
|1|Top-3 / 1|sdown_data|sfrzDown_data|↓ / E|3|0|
|2|Top-4 / 2|sup_data|sfrzUp_data|↑ / 3 (4)|3|0|
|3|Top-5 / 3|sright_data|sfrzRight_data|→ / R|3|0|
|4|Bottom-6|left_data|frzLeft_data|S|0|1|
|5|Bottom-7|leftdia_data|frzLdia_data|D|1|1|
|6|Bottom-8|down_data|frzDown_data|F|0|1|
|7|Bottom-9|space_data|frzSpace_data|Space|2|2|
|8|Bottom-10|up_data|frzUp_data|J|0|1 (3)|
|9|Bottom-11|rightdia_data|frzRdia_data|K|1|1 (3)|
|10|Bottom-12|right_data|frzRight_data|L|0|1 (3)|

### 11Wkey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|sleft_data|sfrzLeft_data|1 (2)|2|0|
|1|Top-2|sdown_data|sfrzDown_data|T|3|0|
|2|Top-3|sup_data|sfrzUp_data|Y|3|0|
|3|Top-5|sright_data|sfrzRight_data|0 (-)|2|0|
|4|Bottom-6|left_data|frzLeft_data|S|0|1|
|5|Bottom-7|leftdia_data|frzLdia_data|D|1|1|
|6|Bottom-8|down_data|frzDown_data|F|0|1|
|7|Bottom-9|space_data|frzSpace_data|Space|2|2|
|8|Bottom-10|up_data|frzUp_data|J|0|1|
|9|Bottom-11|rightdia_data|frzRdia_data|K|1|1|
|10|Bottom-12|right_data|frzRight_data|L|0|1|


### 11ikey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|left_data|frzLeft_data|S|0|0|
|1|Top-1|down_data|frzDown_data|X (C)|0|0|
|2|Top-2|gor_data|frzGor_data|D|2|1|
|3|Top-3|up_data|frzUp_data|E (R)|0|0|
|4|Top-4|right_data|frzRight_data|F|0|0|
|5|Top-5|space_data|frzSpace_data|Space|2|2|
|6|Top-6|sleft_data|sfrzLeft_data|J|3|0 (3)|
|7|Top-7|sdown_data|sfrzDown_data|M (&lt;)|3|0 (3)|
|8|Top-8|siyo_data|sfrzIyo_data|K|2|1 (4)|
|9|Top-9|sup_data|sfrzUp_data|I (O)|3|0 (3)|
|10|Top-10|sright_data|sfrzRight_data|L|3|0 (3)|

### 11jkey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|gor_data|frzGor_data|Tab|2|3|
|1|Top-1|left_data|frzLeft_data|S|0|0|
|2|Top-2|down_data|frzDown_data|D|0|0|
|3|Top-3|up_data|frzUp_data|E (R)|0|0|
|4|Top-4|right_data|frzRight_data|F|0|0|
|5|Top-5|space_data|frzSpace_data|Space|2|1|
|6|Top-6|sleft_data|sfrzLeft_data|J|3|0 (2)|
|7|Top-7|sdown_data|sfrzDown_data|K|3|0 (2)|
|8|Top-8|sup_data|sfrzUp_data|I|3|0 (2)|
|9|Top-9|sright_data|sfrzRight_data|L|3|0 (2)|
|10|Top-10|siyo_data|sfrzIyo_data|Enter|2|1 (4)|

### 12key
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-1|sleft_data|sfrzLeft_data|U|3|0|
|1|Top-2|sdown_data|sfrzDown_data|I|3|0|
|2|Top-3|sup_data|sfrzUp_data|8 (9)|3|0|
|3|Top-4|sright_data|sfrzRight_data|O|3|0|
|4|Bottom-5|oni_data|foni_data|Space|2|1|
|5|Bottom-6|left_data|frzLeft_data|N|0|2|
|6|Bottom-7|leftdia_data|frzLdia_data|J|1|2|
|7|Bottom-8|down_data|frzDown_data|M|0|2|
|8|Bottom-9|space_data|frzSpace_data|K|1|2|
|9|Bottom-10|up_data|frzUp_data|&lt;|0|2|
|10|Bottom-11|rightdia_data|frzRdia_data|L|1|2|
|11|Bottom-12|right_data|frzRight_data|&gt;|0|2|

### 12ikey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|oni_data|foni_data|F1|1|0|
|1|Top-1|left_data|frzLeft_data|F2|0|0|
|2|Top-2|leftdia_data|frzLdia_data|F3|1|0|
|3|Top-3|down_data|frzDown_data|F4|0|0|
|4|Top-4|space_data|frzSpace_data|F5|3|0|
|5|Top-5|up_data|frzUp_data|F6|3|0|
|6|Top-6|rightdia_data|frzRdia_data|F7|3|0|
|7|Top-7|right_data|frzRight_data|F8|3|0|
|8|Top-8|sleft_data|sfrzLeft_data|F9|0|0|
|9|Top-9|sdown_data|sfrzDown_data|F10|1|0|
|10|Top-10|sup_data|sfrzUp_data|F11|0|0|
|11|Top-11|sright_data|sfrzRight_data|F12|1|0|

### 13key(TP)
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-4|tleft_data|tfrzLeft_data|←|4|0|
|1|Top-5|tdown_data|tfrzDown_data|↓|4|0|
|2|Top-6|tup_data|tfrzUp_data|↑|4|0|
|3|Top-7|tright_data|tfrzRight_data|→|4|0|
|4|Bottom-8|left_data|frzLeft_data|S|0|1|
|5|Bottom-9|down_data|frzDown_data|D|0|1|
|6|Bottom-10|up_data|frzUp_data|E (R)|0|1|
|7|Bottom-11|right_data|frzRight_data|F|0|1|
|8|Bottom-12|space_data|frzSpace_data|Space|2|2|
|9|Bottom-13|sleft_data|sfrzLeft_data|J|3|3|
|10|Bottom-14|sdown_data|sfrzDown_data|K|3|3|
|11|Bottom-15|sup_data|sfrzUp_data|I|3|3|
|12|Bottom-16|sright_data|sfrzRight_data|L|3|3|

### 14key
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-1|sleftdia_data|sfrzLdia_data|T (Y)|4|3|
|1|Top-2|sleft_data|sfrzLeft_data|U|3|0|
|2|Top-3|sdown_data|sfrzDown_data|I|3|0|
|3|Top-4|sup_data|sfrzUp_data|8 (7, 9, 0)|3|0|
|4|Top-5|sright_data|sfrzRight_data|O|3|0|
|5|Top-6|srightdia_data|sfrzRdia_data|@ (P)|4|3|
|6|Bottom-7|oni_data|foni_data|Space|2|1|
|7|Bottom-8|left_data|frzLeft_data|N|0|2|
|8|Bottom-9|leftdia_data|frzLdia_data|J|1|2|
|9|Bottom-10|down_data|frzDown_data|M|0|2|
|10|Bottom-11|space_data|frzSpace_data|K|1|2|
|11|Bottom-12|up_data|frzUp_data|&lt;|0|2|
|12|Bottom-13|rightdia_data|frzRdia_data|L|1|2|
|13|Bottom-14|right_data|frzRight_data|&gt;|0|2|

### 14ikey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|gor_data|frzGor_data|Z (W)|2|0|
|1|Top-1|space_data|frzSpace_data|X (E)|2|0|
|2|Top-2|iyo_data|frzIyo_data|C (R)|2|0|
|3|Top-3|left_data|frzLeft_data|←|3|1|
|4|Top-4|down_data|frzDown_data|↓|3|1|
|5|Top-5|up_data|frzUp_data|↑|3|1|
|6|Top-6|right_data|frzRight_data|→|3|1|
|7|Bottom-8|sleft_data|sfrzLeft_data|S|0|2|
|8|Bottom-9|sleftdia_data|sfrzLdia_data|D|1|2|
|9|Bottom-10|sdown_data|sfrzDown_data|F|0|2|
|10|Bottom-11|sspace_data|sfrzSpace_data|Space|2|3|
|11|Bottom-12|sup_data|sfrzUp_data|J|0|2|
|12|Bottom-13|srightdia_data|sfrzRdia_data|K|1|2|
|13|Bottom-14|sright_data|sfrzRight_data|L|0|2|

### 15Akey, 15Bkey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|sleft_data|sfrzLeft_data|W|3|0|
|1|Top-1|sdown_data|sfrzDown_data|E|3|0|
|2|Top-2|sup_data|sfrzUp_data|3 (4)|3|0|
|3|Top-3|sright_data|sfrzRight_data|R|3|0|
|4|Top-4|tleft_data|tfrzLeft_data|← / U|4|1 (2, 1)|
|5|Top-5|tdown_data|tfrzDown_data|↓ / I|4|1 (2, 1)|
|6|Top-6|tup_data|tfrzUp_data|↑ / 8 (9)|4|1 (2, 1)|
|7|Top-7|tright_data|tfrzRight_data|→ / O|4|1 (2, 1)|
|8|Bottom-8|left_data|frzLeft_data|S|0|2|
|9|Bottom-9|leftdia_data|frzLdia_data|D|1|2|
|10|Bottom-10|down_data|frzDown_data|F|0|2|
|11|Bottom-11|space_data|frzSpace_data|Space|2|3|
|12|Bottom-12|up_data|frzUp_data|J|0|2 (4, 2)|
|13|Bottom-13|rightdia_data|frzRdia_data|K|1|2 (4, 2)|
|14|Bottom-14|right_data|frzRight_data|L|0|2 (4, 2)|

### 16ikey
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-1|gor_data|frzGor_data|Z (W)|2|0|
|1|Top-2|space_data|frzSpace_data|X (E)|2|0|
|2|Top-3|iyo_data|frzIyo_data|C (R)|2|0|
|3|Top-4|left_data|frzLeft_data|←|3|1|
|4|Top-5|down_data|frzDown_data|↓|3|1|
|5|Top-6|up_data|frzUp_data|↑|3|1|
|6|Top-7|right_data|frzRight_data|→|3|1|
|7|Bottom-8|sleft_data|sfrzLeft_data|A|1|2|
|8|Bottom-9|sdown_data|sfrzDown_data|S|0|2|
|9|Bottom-10|sup_data|sfrzUp_data|D|1|2|
|10|Bottom-11|sright_data|sfrzRight_data|F|0|2|
|11|Bottom-12|aspace_data|afrzSpace_data|Space|2|3|
|12|Bottom-13|aleft_data|afrzLeft_data|J|0|2|
|13|Bottom-14|adown_data|afrzDown_data|K|1|2|
|14|Bottom-15|aup_data|afrzUp_data|L|0|2|
|15|Bottom-16|aright_data|afrzRight_data|+|1|2|

### 17key
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|aleft_data|afrzLeft_data|A|0 (1)|0|
|1|Top-1|bleft_data|bfrzLeft_data|Z|1 (0)|0|
|2|Top-2|adown_data|afrzDown_data|S|0 (1)|0|
|3|Top-3|bdown_data|bfrzDown_data|X|1 (0)|0|
|4|Top-4|aup_data|afrzUp_data|D|0 (1)|0|
|5|Top-5|bup_data|bfrzUp_data|C|1 (0)|0|
|6|Top-6|aright_data|afrzRight_data|F|0 (1)|0|
|7|Top-7|bright_data|bfrzRight_data|V|1 (0)|0|
|8|Top-8|space_data|frzSpace_data|Space|2|1|
|9|Top-9|cleft_data|cfrzLeft_data|N|3 (0)|0 (2)|
|10|Top-10|dleft_data|dfrzLeft_data|J|4 (1)|0 (2)|
|11|Top-11|cdown_data|cfrzDown_data|M|3 (0)|0 (2)|
|12|Top-12|ddown_data|dfrzDown_data|K|4 (1)|0 (2)|
|13|Top-13|cup_data|cfrzUp_data|&lt;|3 (0)|0 (2)|
|14|Top-14|dup_data|dfrzUp_data|L|4 (1)|0 (2)|
|15|Top-15|cright_data|cfrzRight_data|&gt;|3 (0)|0 (2)|
|16|Top-16|dright_data|dfrzRight_data|+|4 (1)|0 (2)|

### 23key
|No|Position|Arrow<br>name|Freeze-arrow<br>name|Key<br>assignment|Color<br>group|Shuffle<br>group|
|----|----|----|----|----|----|----|
|0|Top-0|aleft_data|afrzLeft_data|W|3|0|
|1|Top-1|adown_data|afrzDown_data|E|3|0|
|2|Top-2|aup_data|afrzUp_data|3 (4)|3|0|
|3|Top-3|aright_data|afrzRight_data|R|3|0|
|4|Top-8|bleft_data|bfrzLeft_data|U|4|1 (0)|
|5|Top-9|bdown_data|bfrzDown_data|I|4|1 (0)|
|6|Top-10|bup_data|bfrzUp_data|8 (9)|4|1 (0)|
|7|Top-11|bright_data|bfrzRight_data|O|4|1 (0)|
|8|Bottom-12|left_data|frzLeft_data|Z|0|2|
|9|Bottom-13|leftdia_data|frzLdia_data|S|1|2|
|10|Bottom-14|down_data|frzDown_data|X|0|2|
|11|Bottom-15|space_data|frzSpace_data|D|1|2|
|12|Bottom-16|up_data|frzUp_data|C|0|2|
|13|Bottom-17|rightdia_data|frzRdia_data|F|1|2|
|14|Bottom-18|right_data|frzRight_data|V|0|2|
|15|Bottom-19|oni_data|foni_data|Space|2|3|
|16|Bottom-20|sleft_data|sfrzLeft_data|N|0|4 (2)|
|17|Bottom-21|sleftdia_data|sfrzLdia_data|J|1|4 (2)|
|18|Bottom-22|sdown_data|sfrzDown_data|M|0|4 (2)|
|19|Bottom-23|sspace_data|sfrzSpace_data|K|1|4 (2)|
|20|Bottom-24|sup_data|sfrzUp_data|&lt;|0|4 (2)|
|21|Bottom-25|srightdia_data|sfrzRdia_data|L|1|4 (2)|
|22|Bottom-26|sright_data|sfrzRight_data|&gt;|0|4 (2)|

| [< Chart settings specification](./dos_header) | **Chart body specification** | [Screen effects specification >](./dos_effect) |
