**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/dos-s0003-initialGauge)** 
---

[^ Return to Common setting file specification](dos_setting)

[ < Custom file settings ](dos-s0002-customFile) | **Gauge settings** | [Freeze arrow settings > ](dos-s0004-frzArrow)

## Gauge settings
### g_presetObj.gauge - Default gauge settings
-> Priority chart settings if specified : [difData](dos-h0002-difData), [gaugeX](dos-h0022-gaugeX)
- Specifies the default gauge setting when unspecified.  
- Initially unspecified, in which case the default values of the source body are applied.

```javascript
g_presetObj.gauge = {
	//	Border: 70,  // Specify `x` if you want to use a borderline or life system with a quota system.
	//	Recovery: 2, // Amount of recovery
	//	Damage: 7,   // Amount of damage
	//	Init: 25,    // Initial value
};
```

### g_presetObj.gaugeCustom - Default non-default gauge values
-> Priority chart settings if specified : [gaugeX](dos-h0022-gaugeX)
- You can set the initial value of each gauge value for each gauge setting by setting.  
Changing `SuddenDeath` is deprecated as it will not result in 1 Miss Failed.

```javascript
g_presetObj.gaugeCustom = {
	Easy: {
		Border: 70,
		Recovery: 4,
		Damage: 7,
		Init: 25,
	},
	Hard: {
		Border: `x`,
		Recovery: 1,
		Damage: 50,
		Init: 100,
	},
	NoRecovery: {
		Border: `x`,
		Recovery: 0,
		Damage: 50,
		Init: 100,
	},
	SuddenDeath: {
		Border: `x`,
		Recovery: 0,
		Damage: setVal(g_rootObj.maxLifeVal, C_VAL_MAXLIFE, C_TYP_FLOAT),
		Init: 100,
	},
	Practice: {
		Border: `x`,
		Recovery: 0,
		Damage: 0,
		Init: 50,
	}
};
```

### g_presetObj.gaugeList - Custom gauge list
-> Priority chart settings if specified : [customGauge](dos-h0053-customGauge)
- Specifies the list to be used by default for custom gauges.
If specified, the list of gauge settings provided by default is ignored.

```javascript
// Default custom gauge settings
// 'Gauge name': in the form of `recovery/damage amount setting`.
// (F : fixed regardless of the number of arrows, V: varies depending on the number of arrows)
g_presetObj.gaugeList = {
	'Original': `F`,
	'Normal': `V`,
	'Hard': `V`,
};
```

### g_presetObj.excessiveJdgUse - Default setting of excessive miss judgment
-> Priority chart settings if specified : [excessiveJdgUse](dos-h0093-excessiveJdgUse)
- Sets whether the excessive miss judgment is applied by default. The default setting is "do not apply".
- Even if you set "true", players can use the Excessive miss judgment setting.

```javascript
/**
  Sets whether the excessive miss judgment is applied by default
  - true: apply / false: do not apply
*/
g_presetObj.excessiveJdgUse = `false`;
```

## Changelog

|Version|Change details|
|----|----|
|[v32.5.0](Changelog-v32#v3250-2023-06-24)|- Implemented default setting of excessive miss judgment (g_presetObj.excessiveJdgUse)|
|[v26.3.1](Changelog-v26#v2631-2022-02-23)|<< Variable name change >><br>　- g_presetGauge -> g_presetObj.gauge<br>　- g_presetGaugeCustom -> g_presetObj.gaugeCustom<br>　- g_presetGaugeList -> g_presetObj.gaugeList|
|[v19.1.0](Changelog-v19#v1910-2021-01-18)|- Implemented custom gauge list (g_presetGaugeList)|
|[v9.4.2](https://github.com/cwtickle/danoniplus/releases/tag/v9.4.2)|- Update contents of default non-default gauge value (g_presetGaugeCustom) - with variable life limits due to the implementation of custom gauges|
|[v9.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v9.4.0)|- Update contents of default non-default gauge value (g_presetGaugeCustom)<br>(Added NoRecovery, SuddenDeath and Practice)|
|[v3.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v3.0.0)|- Default gauge settings (g_presetGauge) and default non-default gauge values (g_presetGaugeCustom) initially implemented|

[ < Custom file settings ](dos-s0002-customFile) | **Gauge settings** | [Freeze arrow settings > ](dos-s0004-frzArrow)