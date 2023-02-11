**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0024-transKeyUse)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings in settings screen](dos_header#-initial-settings-in-settings-screen)

| [<- displayChainOFF](dos-h0064-displayChainOFF) | **transKeyUse** | [keyGroupOrder ->](dos-h0092-keyGroupOrder) |

## transKeyUse
- Availability of another key mode

### Usage
```
|transKeyUse=false|
```

### Overview
Specifies whether to allow another key mode, such as playing an 11-key chart as 11Lkey. 
If not specified, `true`.

|Value|Default|Description|
|----|----|----|
|false||Do not allow another key mode|
|true|*|Allow another key mode|

### Example of another key mode
- The following is an example of 11Lkey chart, showing that 11key can be played as a different key.  
When in another key mode, the chart is not treated as a regular chart, and high score and key config save are not available.  
Since the step zone drawing position may change when the key is changed, the chart settings "transKeyUse" can be used to limit this if necessary.

![dos-h0024-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0024-01.png)

### Related pages
- [Another Key Mode](AnotherKeysMode)
- [**settingUse**](dos-h0035-settingUse) [:pencil:](dos-h0035-settingUse/_edit) Availability of configuration items
   - motionUse, scrollUse, shuffleUse, ... etc
- [displayUse](dos-h0057-displayUse) [:pencil:](dos-h0057-displayUse/_edit) Availability of Display item, initial value setting
   - stepZoneUse, judgmentUse, fastSlowUse, ... etc

### Changelog

|Version|Change details|
|----|----|
|[v4.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v4.8.0)|- Initial implementation|

| [<- displayChainOFF](dos-h0064-displayChainOFF) | **transKeyUse** | [keyGroupOrder ->](dos-h0092-keyGroupOrder) |
