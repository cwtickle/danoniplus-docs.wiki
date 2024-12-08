**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/DeprecatedVersionBugs)** 

| [< Update Info](./UpdateInfo) | **Defect information for unsupported versions** | [Security Policy (Changelog) >](./SecurityPolicy) |

# Defect information for unsupported versions
- If possible, we recommend updating to the supported version with the help of [Migration guide](MigrationGuide), but this may not be possible depending on the status of changes in the work.
We will include the information so that you can deal with the situation even in that case.
- When a bug is fixed in [supported versions](./SecurityPolicy), it is listed as a bug if the same problem can occur in the last patch version at the end of the update. Therefore, version-specific bugs have not been investigated. Please be aware of this.
In addition, there is a possibility that other problems other than those listed here may still exist in versions prior to the last patch version.  

## v35
- There is a problem with the way the number of motion frames to be added is calculated, and depending on the Motion option, it may shift from the position on the step zone. ⇒ ( [v38.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1734) )

## v33
- There is a problem with the way the number of motion frames to be added is calculated, and depending on the Motion option, it may shift from the position on the step zone. ⇒ ( [v38.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1734) )
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- String replacement process does not work correctly if `$&` character is included in the string replacement process. -> ( [v37.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1697) )
- The legend of the average velocity change (AvgO, AvgB) sometimes appears higher than expected. -> ( [v37.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1685) )
- Auto-reverse of lyrics display does not work when reverse. -> ( [v37.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1679), [Fix2](https://github.com/cwtickle/danoniplus/pull/1681) )
- Fill color of start arrow disappears when dummy freeze arrow is hit. -> ( [v37.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1680) )
- When changing the "HitPosition" in Hudden+/Sudden+, the bar for filtering and the position where it is actually hidden are not aligned. -> ( [v36.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v36.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1673) )

## v32
- There is a problem with the way the number of motion frames to be added is calculated, and depending on the Motion option, it may shift from the position on the step zone. ⇒ ( [v38.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1734) )
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- String replacement process does not work correctly if `$&` character is included in the string replacement process. -> ( [v37.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1697) )
- The legend of the average velocity change (AvgO, AvgB) sometimes appears higher than expected. -> ( [v37.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.1.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1685) )
- Auto-reverse of lyrics display does not work when reverse. -> ( [v37.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1679), [Fix2](https://github.com/cwtickle/danoniplus/pull/1681) )
- Fill color of start arrow disappears when dummy freeze arrow is hit. -> ( [v37.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1680) )
- When changing the "HitPosition" in Hudden+/Sudden+, the bar for filtering and the position where it is actually hidden are not aligned. -> ( [v36.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v36.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1673) )
- When an object is off-screen in the key config screen, pressing a key does not move it to a visible screen position. -> ( [v35.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v35.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1634) )
- When the end point of a freeze arrow is close to the start point, the next freeze arrow may not respond to a key press. -> ( [v35.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v35.4.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1627) )

## v31
- There is a problem with the way the number of motion frames to be added is calculated, and depending on the Motion option, it may shift from the position on the step zone. ⇒ ( [v38.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1734) )
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- String replacement process does not work correctly if `$&` character is included in the string replacement process. -> ( [v37.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1697) )
- Auto-reverse of lyrics display does not work when reverse. -> ( [v37.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1679), [Fix2](https://github.com/cwtickle/danoniplus/pull/1681) )
- Fill color of start arrow disappears when dummy freeze arrow is hit. -> ( [v37.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1680) )
- When an object is off-screen in the key config screen, pressing a key does not move it to a visible screen position. -> ( [v35.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v35.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1634) )
- When the end point of a freeze arrow is close to the start point, the next freeze arrow may not respond to a key press. -> ( [v35.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v35.4.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1627) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- "HitPosition" setting is not working. -> ( [v34.3.2](https://github.com/cwtickle/danoniplus/releases/tag/v34.3.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1579) )

## v30
- There is a problem with the way the number of motion frames to be added is calculated, and depending on the Motion option, it may shift from the position on the step zone. ⇒ ( [v38.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1734) )
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- String replacement process does not work correctly if `$&` character is included in the string replacement process. -> ( [v37.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1697) )
- Auto-reverse of lyrics display does not work when reverse. -> ( [v37.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.1) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1679), [Fix2](https://github.com/cwtickle/danoniplus/pull/1681) )
- When an object is off-screen in the key config screen, pressing a key does not move it to a visible screen position. -> ( [v35.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v35.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1634) )
- When the end point of a freeze arrow is close to the start point, the next freeze arrow may not respond to a key press. -> ( [v35.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v35.4.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1627) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- The URL of the music file reference displayed in the error message is different from the actual URL. -> ( [v33.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1540) )
- Error if undefined search target to exclude while using wordStockForceDel, backStockForceDel or maskStockForceDel. -> ( [v33.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.2.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1536) )
- Key type change does not reflect adjustment or playbackRate. -> ( [v33.1.4](https://github.com/cwtickle/danoniplus/releases/tag/v33.1.4) / [Fix](https://github.com/cwtickle/danoniplus/pull/1534) )
- When the end point of a freeze-arrow and the start point of the next freeze-arrow are close, if the former freeze-arrow is judged NG in the window, the latter freeze-arrows may not respond. -> ( [v33.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v33.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1530) )

## v29
- There is a problem with the way the number of motion frames to be added is calculated, and depending on the Motion option, it may shift from the position on the step zone. ⇒ ( [v38.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1734) )

## v28
- There is a problem with the way the number of motion frames to be added is calculated, and depending on the Motion option, it may shift from the position on the step zone. ⇒ ( [v38.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.2) / [Fix](https://github.com/cwtickle/danoniplus/pull/1734) )
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- String replacement process does not work correctly if `$&` character is included in the string replacement process. -> ( [v37.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1697) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Error if undefined search target to exclude while using wordStockForceDel, backStockForceDel or maskStockForceDel. -> ( [v33.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.2.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1536) )
- In the chart list, when a chart is selected using the up or down keys and the key type is different, the screen stops when moving to the key configuration screen. -> ( [v31.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v31.0.1), [v31.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.6.0) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1446), [Fix2](https://github.com/cwtickle/danoniplus/pull/1470) )

## v27
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- String replacement process does not work correctly if `$&` character is included in the string replacement process. -> ( [v37.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.4.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1697) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Error if undefined search target to exclude while using wordStockForceDel, backStockForceDel or maskStockForceDel. -> ( [v33.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.2.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1536) )
- In the chart list, when a chart is selected using the up or down keys and the key type is different, the screen stops when moving to the key configuration screen. -> ( [v31.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v31.0.1), [v31.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.6.0) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1446), [Fix2](https://github.com/cwtickle/danoniplus/pull/1470) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )

## v26
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Error if undefined search target to exclude while using wordStockForceDel, backStockForceDel or maskStockForceDel. -> ( [v33.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.2.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1536) )
- In the chart list, when a chart is selected using the up or down keys and the key type is different, the screen stops when moving to the key configuration screen. -> ( [v31.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v31.0.1), [v31.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.6.0) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1446), [Fix2](https://github.com/cwtickle/danoniplus/pull/1470) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )
- If the second element of "divX" in a definition of custom key types is not the maximum value of the following "posX" element, the step zone (bottom row) will be shifted after saving the key config. -> ( [v29.3.5](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.5) / [Fix](https://github.com/cwtickle/danoniplus/pull/1385) )
- Timing may deviate from step zone position when speed changes violently. -> ( [v29.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1372) )
- When using the Motion option and pressing a staggered timing for the freeze arrow, the process could stop if the displacement included a stop. -> ( [v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1366) )

## v25
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Error if undefined search target to exclude while using wordStockForceDel, backStockForceDel or maskStockForceDel. -> ( [v33.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.2.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1536) )
- In the chart list, when a chart is selected using the up or down keys and the key type is different, the screen stops when moving to the key configuration screen. -> ( [v31.0.1](https://github.com/cwtickle/danoniplus/releases/tag/v31.0.1), [v31.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.6.0) / [Fix1](https://github.com/cwtickle/danoniplus/pull/1446), [Fix2](https://github.com/cwtickle/danoniplus/pull/1470) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )
- If the second element of "divX" in a definition of custom key types is not the maximum value of the following "posX" element, the step zone (bottom row) will be shifted after saving the key config. -> ( [v29.3.5](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.5) / [Fix](https://github.com/cwtickle/danoniplus/pull/1385) )
- Timing may deviate from step zone position when speed changes violently. -> ( [v29.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1372) )
- When using the Motion option and pressing a staggered timing for the freeze arrow, the process could stop if the displacement included a stop. -> ( [v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1366) )
- If the chart data value is extremely small, the baseFrame value will be out of sync. -> ( [v28.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.6.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1348) )
- The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged. -> ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )

## v24
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )

## v23
- Even if ImgType specifies an extension, it will be overwritten if it is set to force a change to another extension. -> ( [v37.6.2](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.2) / [ Fix](https://github.com/cwtickle/danoniplus/pull/1708) )
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )
- If the second element of "divX" in a definition of custom key types is not the maximum value of the following "posX" element, the step zone (bottom row) will be shifted after saving the key config. -> ( [v29.3.5](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.5) / [Fix](https://github.com/cwtickle/danoniplus/pull/1385) )
- Timing may deviate from step zone position when speed changes violently. -> ( [v29.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1372) )
- When using the Motion option and pressing a staggered timing for the freeze arrow, the process could stop if the displacement included a stop. -> ( [v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1366) )
- The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged. -> ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Duplicate ID names may not be able to change the design from *the custom js* side. -> ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )

## v22
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )
- If the second element of "divX" in a definition of custom key types is not the maximum value of the following "posX" element, the step zone (bottom row) will be shifted after saving the key config. -> ( [v29.3.5](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.5) / [Fix](https://github.com/cwtickle/danoniplus/pull/1385) )
- Timing may deviate from step zone position when speed changes violently. -> ( [v29.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1372) )
- The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged. -> ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Duplicate ID names may not be able to change the design from *the custom js* side. -> ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- When passing through *9Bkeys* while moving key pattern with *9Akeys*, the color scheme of *9Akeys (Pattern: 1)* becomes wrong. -> ( [v24.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v24.5.1) )

## v21
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )
- If the second element of "divX" in a definition of custom key types is not the maximum value of the following "posX" element, the step zone (bottom row) will be shifted after saving the key config. -> ( [v29.3.5](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.5) / [Fix](https://github.com/cwtickle/danoniplus/pull/1385) )
- The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged. -> ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Duplicate ID names may not be able to change the design from *the custom js* side. -> ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )

## v20
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )
- If the second element of "divX" in a definition of custom key types is not the maximum value of the following "posX" element, the step zone (bottom row) will be shifted after saving the key config. -> ( [v29.3.5](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.5) / [Fix](https://github.com/cwtickle/danoniplus/pull/1385) )
- Timing may deviate from step zone position when speed changes violently. -> ( [v29.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1372) )
- The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged. -> ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )
- Duplicate ID names may not be able to change the design from *the custom js* side. -> ( [v27.8.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1300) )
- When starting directly from the *Display* screen, when returning to the *Key Configuration* screen after playing, the key pattern does not change to *Self* when data saving is enabled. -> ( [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1136) )
- Some arrows may not be displayed when arrow data is not in ascending order. -> ( [v23.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1134) )
- Regarding the *reverse* shortcut key "R key", it works in the background even when there is extended scrolling. -> ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- When *Scroll* is disabled, the left key of *Reverse* and some of the label buttons cannot be pressed. -> ( [v23.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1120) )
- When the *freeze-arrow* is pressed again, the termination is misaligned. -> ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- When the *freeze-arrow* is released, the overall position shifts. -> ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- When starting to press *freeze-arrow* early during *Boost* and *Brake*, the end position is shifted. -> ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )
- If you start pressing *freeze-arrow* late, it will be judged *N.G.* even if you press all the way to the end, only if the next *freeze-arrow* exists immediately after the end. -> ( [v23.1.1](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1110) )

## v19
- Shortcut using right shift key does not work in Blink-based browsers (e.g. Chrome). -> ( [v34.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1593) )
- Scrolling flows in the opposite direction of what is expected when Flat is selected in another key mode of 11key and 11Lkey. -> ( [v29.4.3](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.3) / [Fix](https://github.com/cwtickle/danoniplus/compare/v29.4.2...v29.4.3) )
- Step zones do not line up horizontally when "divX" is undefined in custom key definition. -> ( [v30.2.3](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.3) / [Fix](https://github.com/cwtickle/danoniplus/pull/1414) )
- If the second element of "divX" in a definition of custom key types is not the maximum value of the following "posX" element, the step zone (bottom row) will be shifted after saving the key config. -> ( [v29.3.5](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.5) / [Fix](https://github.com/cwtickle/danoniplus/pull/1385) )
- Timing may deviate from step zone position when speed changes violently. -> ( [v29.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.1) / [Fix](https://github.com/cwtickle/danoniplus/pull/1372) )
- The argument of the judgment function for forcibly deleting freeze-arrows is not the number of difference frames to be judged. -> ( [v28.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [Fix](https://github.com/cwtickle/danoniplus/pull/1343) )

| [< Update Info](./UpdateInfo) | **Defect information for unsupported versions** | [Security Policy (Changelog) >](./SecurityPolicy) |
