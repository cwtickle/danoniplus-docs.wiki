**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/tips-0028-sidemenu-setting-components)**

[^ Back to Tips Index](./tips-index)

# How the sidemenu skin uses the setting components
- The sample skin `sidemenu` (`skin/danoni_skin_sidemenu.js`) rearranges the setting screen into a "left: list of settings / right: selected setting and help" layout.
- This page explains how sidemenu combines the built-in setting components. Use it as a reference when building your own setting screen.
- To use it, specify `|skinType=default,sidemenu|` in the chart header. Combine it with `default` / `light` / `skyblue` for colors and other appearance.
  - Specifying candidates separated by `$`, such as `|skinType=$light$default,sidemenu|`, lets you switch skins on the title screen.

## Overall flow
The sidemenu initialization roughly proceeds in this order:

1. Replace the standard setting screen (`option`) with `registerSettingScreen`
2. Build the standard setting screen parts in a hidden area (the standard parts hold and update the values)
3. Build the list of settings on the left with `createSettingList`
4. Show the selected setting on the right with `createSettingPicker` and `openHelpPane` (or `createDisplayPreview`)
5. Build common buttons such as Back / KeyConfig / PLAY with `commonSettingBtn`

The key point is to **keep the setting values in the standard parts and only replace how they are presented**. The components read and write values through the setting definitions registered in `g_settingDefs`, so saving and linked changes (such as the relationship between Reverse and Scroll) use the same processing as the standard screen.

## 1. Replacing the setting screen (registerSettingScreen / openSettingPage)
```javascript
const PAGE = `sidemenuOption`;
registerSettingScreen(PAGE, sidemenuOptionInit, { replace: `option` });
```
- Specifying an existing screen name in `replace` replaces that screen. Transitions from the title screen and returns from the key config also go to the new screen.
- Omitting `replace` adds a new screen, and with `nav: true` (the default) it is included in the setting-screen navigation order (the > button).
- Use `openSettingPage(screenName)` to move between screens. If the destination is not in the navigation order, it is recorded as the return destination.
- Like the standard setting screens, the initialization function starts with `clearWindow()` and sets `g_currentPage` to the screen name.

In sidemenu, Display and Ex-Settings are included as groups within the same screen, so they are removed from the navigation order.
```javascript
[`settingsDisplay`, `exSetting`].forEach(name => {
    g_settings.settingWindows = g_settings.settingWindows.filter(func => func !== g_settingPages.get(name));
});
```
Removed screens can still be opened with `openSettingPage`.

## 2. Building the standard parts in a hidden area
The setting components (`createSettingList`, etc.) assume that the target setting has been created on the screen (`hasSettingDef` checks the setting definition and its button element). So first, build the standard setting screen parts in a transparent area.
```javascript
const host = createEmptySprite(divRoot, `sidemenuHost`, { x: 0, y: 0, w: g_sWidth, h: g_sHeight });
Object.assign(host.style, { opacity: 0, pointerEvents: C_DIS_NONE });
buildStandardParts(host, visibleGroups);
```
- Do not use `display: none`, so that shortcut key operations are not hindered. To prevent clicks from reaching it, the CSS also specifies `#sidemenuHost, #sidemenuHost * { pointer-events: none !important; }`.
- When building the parts, set `g_currentPage` to the standard screen name (`option` / `settingsDisplay` / `exSetting`) first, and restore your own screen name afterwards, because the screen name at creation time is recorded in the setting definitions.
- Each screen is built with the same ID (`optionsprite`), so rename it to another ID so the next one can be built.
- Display is not rebuilt when switching charts, so the ring settings are also created in advance (`createSettingsDisplayWindow(host, { createRingSettings: true })`). On charts without ring notes they are disabled and packed out of the list.
- Screens with `displayWindowUse` / `exSettingWindowUse` set to `false` are not shown as tabs, so their parts are not built either.

### Moving some standard parts to the right side
The Gauge detail table (`lblGauge2`), Excessive (`lblExcessive`, `lnkExcessive`), the judgment range detail (`lblJudgRangeView`), in-play speed change (`lblSpeedChange`, `btnSpeedChange`), and the Appearance range slider (`lblAppearancePos`, `lblAppearanceBar`, `lnkLockBtn`) are elements built by the standard parts, moved as-is into the right area and shown only when the corresponding setting is selected. Since the elements are only moved, value updates are still handled by the standard processing.

The judgment range detail table itself is built by the built-in component `createJudgRangeDetail(parent, { x, y, w, h, siz })` and is rebuilt following JudgRange changes. It is used by both the standard screen and sidemenu.

## 3. List of settings (createSettingList)
```javascript
list = createSettingList(side, getItems(group), {
    id: `sidemenuList`, x: 0, y: 86, w: SIDE_W, h: g_sHeight - 86 - 110, rowH: 30, siz: 14,
    shortcutPage: PAGE, onSelect: showItem, borders: group.borders ?? [], highlightNonDefault: true,
});
```
- The second argument is a list of setting names. Display names can be specified in the form `{ name, label }`. In sidemenu, the order is specified explicitly for Settings, while for Display and Ex-Settings all settings of the target screen (`def.page`) are collected from `g_settingDefs`.
- Unusable settings (such as `xxxUse` in the chart header) are packed out of the list. When they become usable again, they return to their original position. If the selected setting becomes unusable, the next setting is selected and `onSelect` is called.
- Each row shows the setting name and current value, and changes made by other operations are reflected.
- Specifying `shortcutPage` registers ↑↓ (switch setting), ←→ (change value), and Shift+←→ (change by a larger amount) as shortcuts for that screen. On disposal (`remove`), the original shortcuts are restored.
- `borders` lists setting names whose top edge gets a border as a category boundary. If that setting is packed out, the border is drawn on the next displayed setting.
- With `highlightNonDefault: true`, current values that differ from the initial values (`g_settingDefaults`) are highlighted (Speed is excluded). If an accompanying setting not in the list (in-play speed change / Excessive) is ON, it is shown next to the parent setting's row.
- The return value provides `getSelected()` for the selected setting name, `select(name)` / `moveItem(direction)` / `stepValue(direction)` for operations, and `remove()` for disposal. It returns `null` if a component with the same ID already exists.
- The default placement is screen-based: `x: g_btnX()`, `w: g_btnWidth(1 / 4)`, `h: g_sHeight - 200`.

When switching groups (Settings / Display / Ex-Settings), the old list is disposed with `list?.remove()` before building the new one, and the first usable setting is shown on the right. For a group with no usable settings, the detail area on the right is cleared.

## 4. Changing the selected setting (createSettingPicker)
```javascript
picker = createSettingPicker(pickerArea, name, { id: `sidemenuPk`, x: 0, y: 0, w: panelW, h: 44 });
```
- Places a component that operates the same setting in a different location from the setting screen buttons. It returns `null` if the target setting has not been created or a component with the same ID already exists.
- The display pattern defaults to the setting definition's `pattern` and can be overridden with the `pattern` option.
  - `slider`: a slider with left/right buttons (the buttons adjust by `stepNum` steps; default 1 step)
  - `toggle`: two-choice buttons
  - `stepper`: "<" current value ">"
  - `popup`: pressing the button shows all choices to pick from (two columns)
- If no default pattern is defined, it becomes `toggle` for 2 choices, `popup` for 12 or fewer, and `slider` otherwise. Settings whose number of choices changes by chart, such as Scroll, are re-decided each time the component is rebuilt.
- The width is capped at `g_btnWidth(3 / 4)`.
- Changes made by other operations and enabling/disabling of the setting are reflected. If the choices themselves change, the component is rebuilt.
- Each time the setting is switched, the old picker is disposed with `picker?.remove()` before rebuilding.

To read and write values directly, the following functions are available. All of them assume the target setting has been created, and disabled settings do not move.
- `stepSetting(name, direction, { level })`: move the value forward/backward (`level` is the skip-interval index of the setting buttons)
- `setSettingValue(name, value)`: set a specific value
- `getSettingText(name)`: display name of the current value
- `isSettingDisabled(name)`: whether the setting is unusable
- `onSettingChange(keys, func)`: receive setting-change notifications (keys is a setting name, an array, or `null` for all). The return value is an unsubscribe function. Listeners are discarded when switching screens.

## 5. Embedded detail help (openHelpPane / closeHelpPane)
```javascript
openHelpPane(helpArea, msg, key, { x: 0, y: 0, w: panelW, h: panelH - helpY, chips: false, previewRate: 0.68, summary: `current` });
```
- Embeds the detail help in the specified area. Unlike the overlay, screen operations can continue. No heading or close button is shown.
- The second argument is a `g_msgObj` string and the third is a `g_stateObj` key. The content is rebuilt automatically when the setting changes.
- `summary` filters the description text (only for settings with a preview; without a preview everything is shown).
  - `true` (default): overview only
  - `'current'`: overview and the current value's description only
  - `false`: only the descriptions of the choices
- `chips: false` hides the preview choice buttons. Since the setting side already has buttons (`createSettingPicker`), the preview can be shown larger.
- `previewRate` is the fraction of the area height used for the preview.
- With `apply` enabled (default `true`), preview selections are reflected in the actual setting. If the target setting is not on the setting screen, nothing is reflected and the conventional display is used.
- When switching settings, close it with `closeHelpPane()` before reopening. While the overlay is shown, creation is deferred until the overlay is closed.

## 6. Embedded Display preview (createDisplayPreview)
When Opacity, HitPosition, StepZone, Judgment, LifeGauge, Score, or MusicInfo is selected, the Display preview is shown instead of the detail help.
```javascript
const preview = createDisplayPreview(helpArea, { x: 0, y: 24, w: panelW, h: panelH - helpY - 24 });
```
- Shows the play screen scaled down in the specified area. Omitting `rate` uses a rate that fits the area.
- The judgment character, shortcut, and speed-change displays can be repositioned by dragging. It is redrawn automatically when related settings change.
- The return value is `{ root, refresh, remove }`. Dispose it with `remove()` when switching settings.
- Positions adjusted by dragging can be reset with `resetDisplayPreviewPositions()` (a confirmation dialog appears). Sidemenu places a Reset button and calls `preview.refresh()` after resetting.

## 7. Chart selector placement (setDifSelectorArea)
The chart selector screen shown when there are many charts can be given a parent and area.
```javascript
const difX = (g_sWidth - 445) / 2;
setDifSelectorArea(divRoot, {
    cover: { ...g_windowObj.difCover, x: difX, y: g_windowObj.difCover.y + 30 },
    list: { ...g_windowObj.difList, x: difX + 165, y: g_windowObj.difList.y + 30 },
});
```
- `list` is the chart list area, `cover` is the key-filter area, and `filter` is the filter button area. Omitting them uses the standard setting screen values (`g_windowObj.difList`, etc.).
- The chart selector is created at the front of the parent. To bring it in front of other elements, specify a parent that comes after those elements.
- It is valid only for the current screen and is cleared when switching screens.
- The chart selection buttons themselves operate by clicking the standard `lnkDifficulty` / `lnkDifficultyL` / `lnkDifficultyR`. The chart name display follows the standard button's text with a `MutationObserver` and wraps before the parenthesis.

## 8. Handling shortcuts
- Carrying over the standard screen's setting shortcuts (S: Shuffle, etc.) as-is would change settings in the background even after switching tabs, so sidemenu keeps only screen-operation shortcuts (Back / KeyConfig / PLAY / Data Save / Setting Summary / chart selection / graphs, etc.).
- Shortcuts for accompanying settings (E: Excessive, Y: in-play speed change) are enabled only while the corresponding setting (Gauge / Speed) detail is shown.
- To switch groups forward/backward with Tab / Shift+Tab, `g_shortcutObj[PAGE].Tab` and related entries are rewritten each time the group changes.
- Buttons targeted by shortcut labels are registered by screen name, e.g. `g_btnPatterns[PAGE] = { Back: 0, KeyConfig: 0, Play: 0, Save: -10, SettingSummary: -10 }`.

## 9. Custom events (sidemenuOption)
Custom events for the standard setting screen (`option`) may error on this screen if they specify div elements, so sidemenu uses a separate `sidemenuOption`.
```javascript
g_customJsObj.sidemenuOption ??= [];
g_skinJsObj.sidemenuOption ??= [];
// Called at the end of initialization
safeExecuteCustomHooks(`g_skinJsObj.sidemenuOption`, g_skinJsObj.sidemenuOption);
safeExecuteCustomHooks(`g_customJsObj.sidemenuOption`, g_customJsObj.sidemenuOption);
```
When registering from a derivative skin or custom JS, prepare the array with `??=` before `push`, since the load order of skin JS and custom JS is not guaranteed.
```javascript
(g_customJsObj.sidemenuOption ??= []).push(() => { ... });
(g_skinJsObj.sidemenuOption ??= []).push(() => { ... });
```

## 10. Cleanup (g_settingCleanups)
Register cleanup to run when switching screens in `g_settingCleanups`. `createSettingList` and `setDifSelectorArea` register their own, but your own watchers such as `MutationObserver` must be registered yourself.
```javascript
const difObserver = new MutationObserver(updateDif);
difObserver.observe(lnkDifficulty, { childList: true, characterData: true, subtree: true });
g_settingCleanups.push(() => difObserver.disconnect());
```

## Verified versions
- Available from v54.3.0.

## Page author
- tickle

[^ Back to Tips Index](./tips-index)
