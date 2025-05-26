**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/AnotherKeysMode)** 

# Another Key Mode
- *Dancing Onigiri "CW Edition"* has a function that you can play by converting to a different key type's style from the target one.
- Key configuration settings etc. cannot be saved during another key mode.

## Another Key Mode List
|Key type|Another Key type|
|----|----|
|7key|7ikey, 12key(lower column)|
|7ikey|7key, 12key(lower column)|
|8key|12key(lower column)|
|9Akey|9Bkey, 11ikey, 9ikey, 9dkey, 9hkey|
|9Bkey|9Akey, 11ikey, 9ikey, 9dkey, 9hkey|
|9ikey|9Akey, 9Bkey, 11ikey, 9dkey, 9hkey|
|9dkey|9Akey, 9Bkey, 11ikey, 9ikey, 9hkey|
|9hkey|9Akey, 9Bkey, 11ikey, 9ikey, 9dkey|
|11key|11Lkey, 11ikey, 12key|
|11Lkey|11key, 11ikey, 12key|
|11Wkey|12key|
|12key|12ikey|
|12ikey|12key|

## Saving settings in another key mode
- Some settings are restricted so that they do not overwrite the original key settings.

|Saving settings|Original key types|Another key mode|
|----|----|----|
|Reverse|:heavy_check_mark:||
|Adjustment|:heavy_check_mark:|:heavy_check_mark:|
|Volume|:heavy_check_mark:|:heavy_check_mark:|
|Appearance|:heavy_check_mark:|:heavy_check_mark:|
|Opacity|:heavy_check_mark:|:heavy_check_mark:|
|HitPosition|:heavy_check_mark:|:heavy_check_mark:|
|High score|:heavy_check_mark:|:heavy_check_mark:|
|Key configuration|:heavy_check_mark:||
|Arrow and Freeze-arrow color configuration|:heavy_check_mark:||
|Shuffle group configuration|:heavy_check_mark:||
|ColorType|:heavy_check_mark:||
|ShuffleGr.|:heavy_check_mark:||
|ColorGr.|:heavy_check_mark:||
|ShapeGr.|:heavy_check_mark:||

## How to set
- It can be set by changing KeyPattern on the key config screen.

<img src="https://user-images.githubusercontent.com/44026291/226273587-7804ca76-c1a5-490b-9f29-d8f370217d08.png" width="45%"><img src="https://user-images.githubusercontent.com/44026291/226273658-7afdc349-4e0c-4ae8-9d70-2f30eb80ab5f.png" width="45%">

### Related Pages
- [Key type's specification](keys)
- [About Game System](AboutGameSystem)

### Changelog

|Version|Change details|
|----|----|
|[v42.0.0](./Changelog-latest#v4200-2025-05-24)|- Added another keymodes for 9key series and 12key with the addition of 9d, 9h, and 12ikey.<br>- Added 11ikey as another keymode in 11key and 11Lkey.|
|[v31.6.0](./Changelog-v31-3160-2023-04-26)|- Changed so that 7key and 12key can be played as another keymode in 7ikey.|
|[v31.5.0](./Changelog-v31#v3150-2023-04-16)|- Supports for saving the high scores and some settings in another key mode.|
|[v23.1.0](./Changelog-v23#v2310-2021-09-11)|- Changed so that 7ikey can be played as another keymode in 7key.|
|[v19.4.1](./Changelog-v19#v1941-20@9-02-06)|- Changed so that 12key can be played as another keymode on 8key.|
|[v18.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v18.5.0)|- Changed some color schemes for 9A/9Bkey in alternate key mode.|
|[v15.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v15.6.0)|- Changed so that 12key can be played as a separate key in 7, 11, 11L, and 11Wkey.|
|[v4.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.8.0)|- Initial implementation (9A, 9B, 11, 11Lkey)|
