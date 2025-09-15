**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0093-excessiveJdgUse)**

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Life gauge and judgment related settings](dos_header#life-gauge-and-judgment-related-settings)

| [<- frzAttempt](dos-h0038-frzAttempt) | **excessiveJdgUse** || [readyDelayFrame ->](dos-h0052-readyDelayFrame) |

## excessiveJdgUse
- Default setting of excessive miss judgment

### Usage
```
|excessiveJdgUse=true|
```

### Overview
- Sets whether the excessive miss judgment is applied by default. The default setting is "do not apply".
- Even if you set "true", players can use the Excessive miss judgment setting.
- Starting with v43, `excessiveUse` allows setting default values per chart.  
This `excessiveJdgUse` only controls whether the overall default is "enabled" or not.  
For detailed settings, please use `excessiveUse` (see the `settingUse` page for details).

### Related pages
- [**settingUse**](dos-h0035-settingUse) [:pencil:](dos-h0035-settingUse/_edit) Availability of configuration items
- [Common settings](dos_setting) &gt; [Gauge settings](dos-s0003-initialGauge)
- [Common settings](dos_setting) &gt; [Option Enable](dos-s0006-settingUse)

### Changelog

|Version|Change details|
|----|----|
|[v32.5.0](Changelog-v32#v3250-2023-06-24)|- Initial implementation|

| [<- frzAttempt](dos-h0038-frzAttempt) | **excessiveJdgUse** || [readyDelayFrame ->](dos-h0052-readyDelayFrame) |
