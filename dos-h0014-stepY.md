**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-h0014-stepY)** 
---

[Home](./) &gt; [Chart settings specification](dos_header) &gt; [Initial settings during play](dos_header#-initial-settings-during-play) &gt; [Setting the play screen position](dos_header#setting-the-play-screen-position)

| [<- customCreditWidth](dos-h0083-customCreditWidth) | **stepY** | [stepYR ->](dos-h0049-stepYR) |

## stepY
- Y coordinate position of step zone

### Usage
```
|stepY=100|
```

### Overview
Specifies the Y coordinate of the step zone. Unit is "px"; default is 70px.
For reverse, place it at the bottom minus "stepY".

### Example of Use
- Changing the value of stepY changes the Y coordinate of the step zone up and down as shown below.

![dos-h0014-01.png](https://github.com/cwtickle/danoniplus/wiki/wiki/dos-h0014-01.png)

### Related pages
- [stepYR](dos-h0049-stepYR) [:pencil:](dos-h0049-stepYR/_edit) Difference from the current Y coordinate position of the step zone (bottom)
- [arrowJdgY / frzJdgY](dos-h0058-jdgY) [:pencil:](dos-h0058-jdgY/_edit) Y coordinate position of judgment character

### Changelog

|Version|Change details|
|----|----|
|[v1.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v1.0.1)|- Initial implementation|

| [<- customCreditWidth](dos-h0083-customCreditWidth) | **stepY** | [stepYR ->](dos-h0049-stepYR) |