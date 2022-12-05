**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0048-resultMotionSet)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- maskresultButton](dos-h0044-maskresultButton) | **resultMotionSet** | [resultFormat ->](dos-h0072-resultFormat) |

## resultMotionSet
- ON/OFF setting of result motion

### Usage
```
|resultMotionSet=false|
```
### Overview
Sets whether the result motion ON/OFF should be linked to the ON/OFF of Background in the Display option.

Default is `true` (linked).

|Value|Default|Description|
|----|----|----|
|false||Not linked to settings|
|true|*|Linked to settings|

### Related pages
- [maskresultButton](dos-h0044-maskresultButton) [:pencil:](dos-h0044-maskresultButton/_edit) Enable/disable a group of buttons on result screen
- [Background and mask motion (back_data, mask_data)](dos-e0004-animationData) [:pencil:](dos-e0004-animationData/_edit) 

### 更新履歴

|Version|変更内容|
|----|----|
|[v7.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v7.8.0)|- Initial implementation|

| [<- maskresultButton](dos-h0044-maskresultButton) | **resultMotionSet** | [resultFormat ->](dos-h0072-resultFormat) |
