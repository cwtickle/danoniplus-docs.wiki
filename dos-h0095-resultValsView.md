**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0072-resultFormat)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings for title and result screens](dos_header#%EF%B8%8F-initial-settings-for-title-and-result-screens)

| [<- resultFormat](dos-h0072-resultFormat) | **resultValsView** || [customJs ->](dos-h0019-customjs) |

## resultValsView
- Custom variable image display settings for results data
- **Common settings -> [g_presetObj.resultValsView](dos-s0008-resultVals)**

### Usage
```
|resultValsView=exScore|
```
### Overview
- Specify the custom variables to be displayed in the result image in array format from the `g_presetObj.resultVals` entry.
Multiple selections can be comma-separated.
- If not set, all items defined in `g_presetObj.resultVals` are output.

#### Example implementation of g_presetObj.resultVals
- In `resultValsView`, specify the following items (before the colon).
```javascript
g_presetObj.resultVals = {
    exScore: `exScores`; // corresponds to g_resultObj.exScores
};
```
<img src="https://github.com/cwtickle/danoniplus/assets/44026291/2ba43b21-1782-4f8c-bd3f-46868aa96917" width="50%">

### Related pages
- [Common settings](dos_setting) &gt; [Result Data](dos-s0008-resultVals)

### Changelog

|Version|Change details|
|----|----|
|[v33.3.0](./Changelog-latest#v3330-2023-08-22)|- Initial implementation|

| [<- resultFormat](dos-h0072-resultFormat) | **resultValsView** || [customJs ->](dos-h0019-customjs) |
