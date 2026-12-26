**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/UpdateInfo)**

| [< Migration Guide](./MigrationGuide) | **Update Info** | [Defect information for unsupported versions >](./DeprecatedVersionBugs) |

# Update Info

- This section focuses on new features.
- Please use Changelog (links by version below) for the latest information.
- For more information on upgrading, see also [Migration Guide](./MigrationGuide).

## ⭐ v54 ([Changelog](./Changelog-latest))

- Added a feature that allows individual speed adjustments of up to 2x during gameplay (Home/End).
- Implemented a feature that allows users to adjust the display of real-time tempo changes in the Preview section of the Display settings.
- Added detailed help for Velocity, Color, Background, and ArrowEffect in the Display settings.
- Added a layout adjustment hook (`g_skinJsObj.layout`) for skin JS.
- Made it possible to specify the horizontal position, width, and visibility of setting items via `g_settingPos`.
- Changed the options in the Display settings detail help into buttons that can be reflected in the settings.
- Added the setting list component `createSettingList`.
- Added a side-menu style sample skin (sidemenu).
- Made it possible to switch skins on the title screen.

### 💡 Feature Updates

- [v54.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v54.3.0) / [v54.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v54.2.0) / [v54.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v54.1.0) / [v54.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v54.0.0)

### 📔 Documentation

- Chart settings specification ( [settingUse](./dos-h0035-settingUse) )
- Common setting file specification ( [Option Enable](./dos-s0006-settingUse) )
- [ID Reference](./IdReferenceIndex)
- [Local storage specification](./LocalStorage)
- [Migration Guide](./MigrationGuide)
- [Shortcuts](./Shortcut)

## ⭐ v53 ([Changelog](./Changelog-v53))

- Added a pseudo-fullscreen feature.
- Added touch judgment around the step zone so that regular notes can be judged by tapping.
- Added the LaneSpread setting, which changes the lane width, to the KeyConfig screen.
- Added a feature that visualizes elements with IDs, available only during debugging.
- Added the chart setting scoreIdOrder, which allows setting the order of charts and excluding charts for which a non-numeric value is specified.
- Added the dif URL query so that a chart can be identified by its key type, chart name, and creator name.
- Changed the URL built when copying results to use the dif query in principle.
- Changed the behavior to display the setup screen guide only on the first use.
- Added a "Reverse" setting to the detailed help display.
- Added a first-time setup guide for the key configuration screen.
- Added a first-time guide for the Display screen.

### 💡 Feature Updates

- [v53.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v53.6.0) / [v53.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v53.5.0) / [v53.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v53.4.0) / [**v53.3.1**](https://github.com/cwtickle/danoniplus/releases/tag/v53.3.1) / [v53.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v53.2.0) / [v53.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v53.1.0) / [**v53.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v53.0.0)

### 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [scoreIdOrder](./dos-h0108-scoreIdOrder) )
- [Query parameter specification for work URL](./QueryParameter)
- [Migration Guide](./MigrationGuide)
- [Shortcuts](./Shortcut)
- [How to use the ID Inspector (debug overlay)](./tips-0027-id-inspector)

## ⭐ v52 ([Changelog](./Changelog-v52))

- Added a "settings preview screen" that shows a description for each setting item and a screen preview for some settings.
- Added custom hooks (helpOverlay, helpPreview) to the settings preview screen. 
- Added support for previewing the sub-settings of the PlayWindow and FrzReturn settings on the settings preview screen.
- Implemented ring notes.
- Added settings for ring notes (RingSpeed, RingGuide).
- Added judgment-specific custom hooks for ring notes (judg_ring\_\*\*).
- Added `ring_speed_data` to support mid-run speed changes in Ring Note, and changed the settings for individual acceleration to `ring_boost_data`.
- Added a hit motion for ring notes.
- Added a feature to switch the target of the speed change graph between arrows/freeze arrows and ring notes for charts that contain ring notes.
- Changed ring notes so that a separate chart (ringRev_data) can be specified for Reverse (extended scroll).

### 💡 Feature Updates

- [v52.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v52.7.0) / [v52.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v52.6.0) / [v52.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v52.5.0) / [v52.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v52.4.0) / [**v52.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v52.3.0) / [**v52.2.1**](https://github.com/cwtickle/danoniplus/releases/tag/v52.2.1) / [**v52.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v52.1.0) / [**v52.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v52.0.0)

### 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- [Shortcuts](./Shortcut)
- Chart settings specification ( [settingUse](./dos-h0035-settingUse) / [ringWidth](./dos-h0071-playingWidth) / [ringSound](./dos-h0107-ringSound) )
- Common setting file specification ( [Option Enable](./dos-s0006-settingUse) / [Play screen control](./dos-s0007-viewControl) )
- Screen effects specification ( [Ring notes](./dos-e0008-ring-note) )
- [Custom functions specification](./AboutCustomFunction)
- [Migration Guide](./MigrationGuide)

## ⭐ v51 ([Changelog](./Changelog-v51))

- Added headers that let custom gauge and per-gauge individual settings apply to only the first chart.
- Refactored gauge-setting-related code and revised the structure of g_gaugeOptionObj.
- Added support for saving shortcut keys to local storage.
- Added a feature to color-code the keyboard preview by color group.
- Added settings to disable the Display and Ex-Settings screens themselve.

### 💡 Feature Updates

- [**v51.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v51.4.0) / [v51.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v51.3.0) / [v51.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v51.2.0) / [v51.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v51.1.0) / [**v51.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v51.0.0)

### 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [customGauge](./dos-h0053-customGauge) / [gaugeX](./dos-h0022-gaugeX) / [displayWindowUse / exSettingWindowUse](./dos-h0106-displayWindowUse) )
- [Local storage specification](./LocalStorage)
- [Migration Guide](./MigrationGuide)

## ⭐ v50 ([Changelog](./Changelog-v50))

- Added a mechanism (registerKeyFamily/resolveKeyFamily) that automatically swaps out and restores related settings when switching to a specific custom key type family.
- Added support for pausing the currently playing audio and objects while the tab is in the background.
- Added support for pausing via the Pause key (changeable).
- Added a custom hook to allow inserting custom JavaScript when an “Excessive” judgment is occured.
- Added custom hooks in the latter half of each frame and before the generation of arrows/freeze arrows.
- Introduced control wrappers (g_timerHandler / g_rafHandler) for setInterval/setTimeout/requestAnimationFrame.
- Addressed cases where speed changes (reverse scroll) disrupted the generation order of per-note color changes, motion data, and scroll reversal.
- Split danoni_main.js into multiple files by screen and role.

### 💡 Feature Updates

- [**v50.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v50.5.0) / [v50.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v50.4.0) / [v50.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v50.3.0) / [v50.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v50.2.0) / [**v50.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v50.1.0) / [**v50.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v50.0.0)

### 📔 Documentation

- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- [Key type's specification](./keys)
- Chart settings specification ( [keyPause](./dos-h0039-keyRetry) )
- [Custom functions specification](./AboutCustomFunction)
- [Migration Guide](./MigrationGuide)

## ⭐ v49 ([Changelog](./Changelog-v49))

- Added a mode to disable key assignments on the key configuration screen.
- Changed the Enter key in 8-key (Pattern: 2) to the Tab key.
- Support for Multiple Lines and Resizing of chart names. 
- Implemented parallelization of music loading and chart data loading processes.
- Added a feature to specify aliases for custom gauge names.
- Added a feature to display each lane's variable name on the key configuration screen during debug mode.
- Implemented a feature to load the key configuration of the corresponding key type when in another key mode.
- Adapted the key configuration screen so that key display rotates and its vertical position adjusts according to the layer group (layerGroup) settings.
- Added support for specifying lane numbers for color objects in background/mask motion.
- Added a feature to specify transform settings (including transformId) per layer in background/mask motion.

### 💡 Feature Updates

- [**v49.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v49.6.0) / [v49.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v49.5.0) / [v49.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v49.4.1) / [v49.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v49.3.0) / [v49.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v49.2.0) / [v49.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v49.1.0) / [**v49.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v49.0.0)

### 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- [Migration Guide](./MigrationGuide)

## ⭐ v48 ([Changelog](./Changelog-v48))

- Added lane number as an argument to custom functions in the evaluation system.
- Added a feature to partially display the color at frame 0 of the color transition (ncolor_data) on the key configuration screen.
- Separate the CSS custom properties for the FrzReturn gauge in the score details sub-screen. 
- Added a preview feature to the Display settings and implemented a function to change the detection position.
- Combined the "Judgment" and "FastSlow" settings, as well as the "Background" and "Lyrics" settings, which are part of the display settings.
- Regarding the Opacity setting, the filter bars for "Hidden+" and "Sudden+" have been excluded from the selection.
- Added a custom function for previewing display settings.
- Changed the display to show the gauge name on the gameplay screen.
- Added gauge names and the FrzReturn gauge display to the Display settings preview.
- Implemented a feature that allows users to adjust shortcut display settings in the Display settings preview.
- Added a chart header to control the initial position of shortcut indicators and the X-coordinate of the target character.
- Added the coordinates adjusted in the Display Settings preview to local storage.
- Changed the preview in the Display settings to visualize the Opacity and HitPosition values.
- Changed the preview in the Display settings to adjust based on the brightness of the background.
- Added a link explaining the key mode of the currently selected chart near the Difficulty setting in the settings screen.

### 💡 Feature Updates

- [v48.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v48.5.0) / [v48.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v48.4.0) / [**v48.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v48.3.0) / [**v48.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v48.2.0) / [**v48.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v48.1.0) / [**v48.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v48.0.0)

### 📔 Documentation

- [About Game System](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [displayUse](./dos-h0057-displayUse) / [displayChainOFF](./dos-h0064-displayChainOFF) / [arrowJdgX/Y, frzJdgX/Y, shortcutX/Y](./dos-h0058-jdgY) )
- Common setting file specification ( [Option Enable](./dos-s0006-settingUse) )
- [Key type's specification](./keys)
- [Migration Guide](./MigrationGuide)
- [CSS skin specification](./AboutSkin)
- [Custom functions specification](./AboutCustomFunction)

## ⭐ v47 ([Changelog](./Changelog-v47))

- Added a feature to display chart details on the chart details screen.
- Modified to force a return to the default keymode if a custom keymode is undefined, thereby allowing the process to continue.
- Changed to retain the current scroll position (percentage) when switching charts in the chart minimap.
- Implemented measures to address situations where the order of arrow generation and arrival is disrupted due to changes in speed (reverse direction).
- Changed the method for assigning individual velocities to arrows regarding velocity changes (individual acceleration). 
- Separated the chart details sub-screen internally as a separate page.
- Added a keyboard map preview to the key configuration screen.
- Changed the X-Mirror setting in Swapping to InnerSwap, and added OuterSwap.

### 💡 Feature Updates

- [**v47.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v47.6.0) / [v47.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v47.5.0) / [v47.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v47.4.0) / [v47.3.2](https://github.com/cwtickle/danoniplus/releases/tag/v47.3.2) / [v47.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v47.2.0) / [v47.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v47.1.0) / [**v47.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v47.0.0)

### 📔 Documentation

- [About Game System](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [scoreDetailUse](./dos-h0060-scoreDetailUse) )
- [Migration Guide](./MigrationGuide)

## ⭐ v46 ([Changelog](./Changelog-v46))

- Added advanced settings to the Camouflage settings. 
- Changed the behavior so that the step zones being swapped are highlighted when Swapping is enabled.
- Add "Mirror+" to the Swapping settings.
- Added a gauge to visualize the timing of rotation triggered by the arrow keys when configuring FrzReturn.
- Modified the code to minimize interruptions to the main process when an error occurs within a custom function.
- Added chart information above the music-specific comments on the song selection screen.
- Added a difficulty-based color-coding feature to the music selection screen.
- Added a custom link feature for each song on the music selection screen.
- Added a BGM usage flag to the music selection screen and set the default BGM setting to OFF.
- Modified to display a message on the screen if an error occurs while executing custom JavaScript.

### 💡 Feature Updates

- [v46.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.7.0) / [**v46.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v46.6.0) / [**v46.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v46.5.0) / [v46.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.4.0) / [v46.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.3.0) / [v46.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.2.0) / [v46.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v46.1.0) / [**v46.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v46.0.0)

### 📔 Documentation

- [About Game System (Expansion settings)](./AboutGameSystem-ex)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- [Migration Guide](./MigrationGuide)
- Chart settings specification ( [settingUse](./dos-h0035-settingUse) / [difData](./dos-h0002-difData) / [packageName](./dos-h0101-packageName) / [difColor](./dos-h0104-difColor) / [difCustomLink](./dos-h0105-difCustomLink) )
- Common setting file specification ( [Option Enable](./dos-s0006-settingUse) )

## ⭐ v45 ([Changelog](./Changelog-v45))

- Added the "priority" argument to the addTransform function to enable changing the insertion order based on the priority value.
- Added delTransform and rotateXY functions.
- Regarding arrow and freeze arrow movement: Changed from coordinate-based movement to movement via transform.
- Implementation of movement lock and initial position reset functions via key-specific settings.
- Added settings to enable movement lock and initial position control using arrow/freeze arrow motion.
- Added H-Drunk to Shaking settings, and modified S-Drunk specifications.
- Added extended settings to the FrzReturn configuration.
- Supports for custom JavaScript when updating the settings summary display.

### 💡 Feature Updates

- [v45.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v45.5.0) / [**v45.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v45.4.0) / [v45.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v45.3.0) / [v45.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v45.2.0) / [**v45.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v45.1.0) / [**v45.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v45.0.0)

### 📔 Documentation

- [About Game System (Expansion settings)](./AboutGameSystem-ex)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- [Migration Guide](./MigrationGuide)
- Chart settings specification ( [settingUse](./dos-h0035-settingUse) / [displayUse](./dos-h0057-displayUse) / [displayChainOFF](./dos-h0064-displayChainOFF) )
- Common setting file specification ( [Option Enable](./dos-s0006-settingUse) )
- [Key type's specification](./keys)
- Screen effects specification ( [Arrow and freeze-arrow motion](./dos-e0005-motionData) )
- [Custom functions specification](./AboutCustomFunction)

## ⭐ v44 ([Changelog](./Changelog-v44))

- Added setting to extend arrow drawing time.
- Modified Compress and Fountain specifications in Motion settings; added Magnet option.
- Added key type patterns where the step zone positions align horizontally in 11key and 13key layouts. 
- Added an option to adjust the intensity of velocity changes in the Display Velocity settings. 
- When applying the FrzReturn setting, change to add depth to the rotation.
- When switching the filter bar for Appearance with multiple hierarchical groups, ensure the filter position remains unchanged.
- When scrolling is only available in one direction, the filter bar will no longer be displayed unnecessarily.
- Added custom function when changing Appearance filter.
- Added a feature to view a summary of the settings.

### 💡 Feature Updates

- [v44.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v44.5.0) / [v44.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v44.4.0) / [v44.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v44.3.0) / [v44.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v44.2.0) / [v44.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v44.1.0) / [**v44.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v44.0.0)

### 📔 Documentation

- [About Game System](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [stretchYRate](./dos-h0103-stretchYRate) )
- [Velocity change &amp; Motions](./SpeedChange)
- [Custom functions specification](./AboutCustomFunction)

## ⭐ v43 ([Changelog](./Changelog-v43))

- Supports excessive settings per chart.
- Added X-Horizontal, X-Vertical, and S-Drunk to Shaking settings.
- Added Alt-Crossing to StepArea settings.
- Supports for transferring high scores from old key type definitions.
- Added gauge transition graph.
- Specification Changes to PlayWindow Settings: Slope, R-Slope, SideScroll, and R-SideScroll.
- Added a feature to display the total speed on the velocity graph.

### 💡 Feature Updates

- [**v43.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v43.6.0) / [v43.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v43.5.0) / [v43.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v43.4.0) / [**v43.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v43.3.0) / [v43.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v43.2.0) / [**v43.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v43.1.0) / [**v43.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v43.0.0)

### 📔 Documentation

- [About Game System (Expansion settings)](./AboutGameSystem-ex)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [settingUse](./dos-h0035-settingUse) / [excessiveJdgUse](./dos-h0093-excessiveJdgUse) )
- [Migration Guide](./MigrationGuide)

## ⭐ v42 ([Changelog](./Changelog-v42))

- Added 9h, 9d, 11j, 12ikey to default keymodes.
- Added 11ikey as another keymode for 11key and 11Lkey.
- Added 12ikey as another keymode for 12key.
- Supports specifying the root path of js files.
- Supported multi-layers in the StepArea settings.
- Supported the transition specification for both scroll reversal and layer shift.
- Implemented initial color settings (setColor1/frzColor1) that apply only to the first page.
- Changed so that the initial color can be defined from the split file side when the chart number is fixed.

### 💡 Feature Updates

- [v42.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v42.5.0) / [**v42.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v42.4.0) / [**v42.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v42.3.0) / [v42.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v42.2.0) / [v42.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v42.1.0) / [**v42.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v42.0.0)

### 📔 Documentation

- Chart settings specification ( [setColor](./dos-h0003-setColor) / [frzColor](./dos-h0004-frzColor) )
- [Another key mode](./AnotherKeysMode)
- [Migration Guide](./MigrationGuide)
- [Scroll reversal & layer shift (scrollch_data)](./dos-e0007-scrollchData)

## ⭐ v41 ([Changelog](./Changelog-v41))

- Implemented music selection function. 
- Extended musicTitle (music information) specification to support BPM notation. 
- Supported line breaks in musicNo, startFrame, fadeFrame, endFrame.
- Supported multiple name display in tuning.
- Change to change local storage key for each music data in song selection mode.
- Change to automatically enable makerView in music selection mode when there are multiple makers for a music, even if makerView is not enabled.
- Added ability to display comments for each song in song selection mode. 
- Added custom JS insert process when changing song selection.
- Implemented the ability to partially combine multiple musics in music selection mode.
- Implemented a process to play background music during the music selection screen.

### 💡 Feature Updates

- [v41.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v41.4.1) / [v41.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.3.0) / [**v41.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v41.2.0) / [v41.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v41.1.0) / [**v41.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v41.0.0)

### 📔 Documentation

- [About Game System (Expansion settings)](./AboutGameSystem-ex)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [musicTitle](./dos-h0001-musicTitle) / [packageName](./dos-h0101-packageName) / [musicGroup](./dos-h0102-musicGroup) /  [musicUrl](./dos-h0011-musicUrl) /  [musicNo](./dos-h0012-musicNo) / [blankFrame](./dos-h0006-blankFrame) / [endFrame](./dos-h0007-endFrame) / [fadeFrame](./dos-h0008-fadeFrame) / [commentVal*N*](./dos-h0066-commentVal) / [tuning](./dos-h0017-tuning) / [makerView](./dos-h0050-makerView) )
- [Query parameter specification for work URL](./QueryParameter)
- [Local storage specification](./LocalStorage)
- [Custom functions specification](./AboutCustomFunction)
- [Migration Guide](./MigrationGuide)

## ⭐ v40 ([Changelog](./Changelog-v40))

- Implement a screen that displays the contents of key objects for debugging purposes.
- Changed to allow multiple custom key type definitions.
- Changed unused g_keyObj properties to be deleted after the title is displayed.
- Added the ability to automatically generate custom key type definitions for Dancing☆Onigiri Editor (CW Edition compatible).
- Added the ability to copy to the clipboard for objects in the Precondition screen.
- Add jsdelivr and UNPKG as a CDN to remote targets.
- Changed so that remote files are not retrieved except for the default skin file when remote is specified.
- Changed to retrieve custom image files from own server when connecting remotely.
- Allow external remotes to specify custom JS, CSS, and image files conditionally.
- Implemented automatic generation of Dan-Oni chart editor ver3 format.
- Supported for automatic generation of orderGroups for custom key definitions for Dancing☆Onigiri Editor (CW Edition compatible).

### 💡 Feature Updates

- [**v40.7.0**](https://github.com/cwtickle/danoniplus/releases/tag/v40.7.0) / [v40.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.6.0) / [v40.5.2](https://github.com/cwtickle/danoniplus/releases/tag/v40.5.2) / [v40.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.4.0) / [v40.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.3.0) / [v40.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.2.0) / [v40.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v40.1.0) / [**v40.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v40.0.0)

### 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- [Custom functions specification](./AboutCustomFunction)
- [Object viewing specification](./AboutObjectViewing)
- [Migration Guide](./MigrationGuide)

## ⭐ v39 ([Changelog](./Changelog-v39))

- Added Ex-Settings screen. 
- Added PlayWindow, StepArea, FrzReturn, Shaking, Effect, Camoufrage, Swapping, JudgRange, and AutoRetry functions.
- Add custom JS for makeArrow and makeFrzArrow functions on the play screen.
- Partially changed the hierarchical structure of Freeze Arrow.
- Changed the hierarchical structure of the play screen to support multi-layering.
- Revised the layout of the setting name (PlayStyle) displayed on the results screen so that it fits in the entire screen.
- Added assignment hierarchy by lane and CSS Transition definitions by hierarchy to custom key definitions.
- Scroll reversal (scrollch_data) data is extended to support additions to other levels.
- Added variable for transform management.
- Changed filter for Appearance to be defined by layer.
- Implemented a screen to manage local storage data.
- Implement a safe mode that does not use local storage information.

### 💡 Feature Updates

- [v39.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v39.8.0) / [v39.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v39.7.0) / [**v39.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v39.6.0) / [**v39.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v39.5.0) / [v39.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v39.4.0) / [**v39.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v39.3.0) / [**v39.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v39.2.0) / [**v39.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v39.1.0) / [**v39.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v39.0.0)

### 📔 Documentation

- [About Game System (Expansion settings)](./AboutGameSystem-ex)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- [CSS skin specification](./AboutSkin)
- [Custom functions specification](./AboutCustomFunction)
- [Local storage specification](./LocalStorage)
- [Key type's specification](./keys)
- [Scroll reversal (scrollch_data)](./dos-e0007-scrollchData)
- Chart settings specification ( [settingUse](./dos-h0035-settingUse) )
- Common setting file specification ( [Option Enable](./dos-s0006-settingUse) )
- [Migration Guide](./MigrationGuide)

## ⭐ v38 ([Changelog](./Changelog-v38))

- Changed so that formulas can be used in the gauge setting section.
- Added Compress, Fountain to Motion options.
- Changed to refer to a file as a relative path of the work URL without specifying the current path only when referring to it remotely.
- Revised some shuffling methods for Scatter options.
- Support for changing shortcuts during play.

### 💡 Feature Updates

- [**v38.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v38.3.0) / [v38.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v38.2.0) / [**v38.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v38.1.0) / [**v38.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v38.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [Base directory specification](./AboutBaseDirectory)
- [Velocity change & Motions](./SpeedChange)
- Chart settings specification ( [gaugeX](./dos-h0022-gaugeX) )

## ⭐ v37 ([Changelog](./Changelog-v37))

- Implemented the ability to have multiple key types coexist at the same time with key types change (keych_data).
- Assign a shortcut key to the Lock button in Appearance settings.
- Changed to indicate the minimum/maximum change in the velocity change graph.
- Changed Adjustment setting width to expand and contract according to the playbackRate value.
- Arrows and freeze arrows can now be generated separately even when the generation timing is the same but the Y coordinate is different.
- Added color groups to 9Akey and 13key.
- Implemented the ability to limit reverse settings.
- Added setting to change unit name for custom key types.

### 💡 Feature Updates

- [v37.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.8.0) / [v37.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.7.0) / [v37.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.6.0) / [v37.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.5.0) / [v37.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.4.0) / [v37.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.3.0) / [v37.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v37.2.0) / [**v37.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v37.1.0) / [**v37.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v37.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [Key types change (keych_data)](./dos-e0006-keychData)
- [Key type's specification](./keys)
- [Velocity change & Motions](./SpeedChange)
- Chart settings specification ( [settingUse](./dos-h0035-settingUse) )

## ⭐ v36 ([Changelog](./Changelog-v36))

- New description format for color change implemented.
- Supports changes in the fill area of arrows and freeze-arrows in color change (new specification).
- Supports for individual lane color change of Freeze Arrow in color change (new specification).
- High score display is implemented on the chart details screen.
- Expanded the number of color groups from 5 to 10, and implemented the ability to reset colors set in the color picker.
- Changed the number of shuffle groups that can be temporarily changed from 10 (fixed) to automatically determined for each keytype.
- Added S-Random setting (Scatter/Scatter+) with scatter arrows and freeze arrows to shuffle settings.

### 💡 Feature Updates

- [**v36.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v36.5.0) / [v36.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v36.4.0) / [**v36.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v36.3.0) / [**v36.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v36.2.0) / [**v36.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v36.1.0) / [**v36.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v36.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [ID Reference](./IdReferenceIndex)
- [Color change](./dos-e0002-ncolorData)
- [CSS skin specification](./AboutSkin)
- [Local storage specification](./LocalStorage)
- Chart settings specification ( [setColor](./dos-h0003-setColor) / [frzColor](./dos-h0004-frzColor) )

## ⭐ v35 ([Changelog](./Changelog-v35))

- Changed specifications to change reference speed according to window size (height) and step zone position.
- Changed Appearance settings to specify visible range.
- Added ability to change window size (height) from external parameters.
- Add "keyGroupOrder" as one item in custom key type's definition.
- Standard implementation of some partial key types definitions for custom key types.
- Added custom key types abbreviation specification pattern.
- Supports combinations of abbreviation designations in custom key type's definitions.
- Added setting to force flatten step zone to custom key type's definition.
- Added "FlatBar" setting to "StepZone" in Display Options.
- Changed so that if there are step zones on both the top and bottom, a "Flat" line appears on both.
- Changed so that the step zone is automatically flattened if the extended scroll name ends in "Flat".
- Changed to fix button expansion and contraction when width exceeds 900px.

### 💡 Feature Updates

- [**v35.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v35.5.0) / [**v35.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v35.4.0) / [**v35.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v35.3.0) / [**v35.2.1**](https://github.com/cwtickle/danoniplus/releases/tag/v35.2.1) / [v35.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v35.1.0) / [**v35.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v35.0.0)

### 📔 Documentation

- [ID Reference](./IdReferenceIndex)
- [Shortcuts](./Shortcut)
- [Common setting file specification](./dos_setting) ( [Maker credits and basic settings](./dos-s0001-makerInfo) )
- Chart settings specification ( [heightVariable](./dos-h0100-heightVariable) / [keyGroupOrder](./dos-h0092-keyGroupOrder) )
- [Key type's specification](./keys)
- [Query parameter specification for work URL](./QueryParameter)
- [Abbreviated notation for custom key type's definitions](./tips-0016-custom-key-abbreviation)

## ⭐ v34 ([Changelog](./Changelog-v34))

- Added ability to set lyrics display, background, mask, and style data for each key name and key pattern.
- Added the ability to cite other existing data for screen effect data, if it exists.
- Support for conditional commas in the lyrics display and music title name and artist name display.
- Supports key configuration notation for US keyboards.
- Added indication of the maximum and minimum number of arrows per lane on the chart detail child screen.
- Added the ability to refer to other chart file numbers and chart numbers when the chart number is fixed.
- Added ability to output default result format.

### 💡 Feature Updates

- [**v34.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v34.6.0) / [**v34.5.1**](https://github.com/cwtickle/danoniplus/releases/tag/v34.5.1) / [v34.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v34.4.0) / [v34.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v34.3.0) / [v34.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v34.2.0) / [**v34.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v34.1.0) / [**v34.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v34.0.0)

### 📔 Documentation

- [Shortcuts](./Shortcut)
- [Screen effects specification](./dos_effect)
- [Key code used in "KeyCtrl" attribute](./KeyCtrlCodeList)
- [CSS skin specification](./AboutSkin)
- Chart settings specification ( [dosNo](./dos-h0098-dosNo) )

## ⭐ v33 ([Changelog](./Changelog-v33))

- Implemented the ability to temporarily change CSS skins.
- Gradient specifications have been extended to include more than just gradients.
- Separate CSS classes for combo display, Fast, Slow, Estimated Adjustment, Excessive display, chart detail screen background, chart selector screen background.
- Implemented image copy function for SNS posting on the results screen.
- Add a common border uniformly at the top and bottom of the screen.
- Added setting to enable or disable Canvas background for default skin.
- Added setting to display custom variables for result images.
- Added a setting for the display of unusual shortcut keys and their display area.
- Corresponds to the lower abbreviation of the custom key type position.
- Implemented the ability to adjust window height and Y-coordinate.

### 💡 Feature Updates

- [v33.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.7.0) / [v33.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.6.0) / [v33.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.5.0) / [**v33.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v33.4.0) / [v33.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.3.0) / [v33.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v33.2.0) / [**v33.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v33.1.0) / [**v33.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v33.0.0)

### 📔 Documentation

- [Shortcuts](./Shortcut)
- [CSS skin specification](./AboutSkin)
- [CSS skin change (style_data)](./dos-e0008-styleData)
- [Gradation specification](./dos-c0001-gradation)
- Chart settings specification ( [bgCanvasUse](./dos-h0094-bgCanvasUse) / [resultValsView](./dos-h0095-resultValsView) / [scArea](./dos-h0096-scArea) / [playingX / playingY](./dos-h0070-playingX) / [playingWidth / playingHeight](./dos-h0071-playingWidth) / [windowHeight](./dos-h0097-windowHeight) )
- [Common setting file specification](./dos_setting) ( [Maker credits and basic settings](./dos-s0001-makerInfo) / [Custom file settings](./dos-s0002-customFile) / [Play screen control](./dos-s0007-viewControl) / [Results data](./dos-s0008-resultVals) )

## ⭐ v32 ([Changelog](./Changelog-v32))

- Separate left and right key assignments for Shift, Ctrl, and Alt keys.
- Enhanced abbreviation specification for custom key definitions.
- Added the ability to refer to the default processing of buttons.
- Supported "blankFrame" setting (number of blank frames before the start of the music) for each chart.
- Added display of average value of speed change in speed change graph.
- Support for partial display of chart details screen.
- Shuffle option "Asym-Mirror" extended and renamed "X-Mirror".
- Changed default shuffle group for 9Akey, 11ikey, 17key.
- Changed default color group for 17key.
- Added "Accuracy" to gauge details on settings screen.
- Changed to always display actual values for the amount of recovery and damage displayed in the gauge details on the settings screen.
- Implemented excessive miss judgment.
- Changed the order and name of the chart details display.
- Changed the display of "Velocity" and "DifLevel" in the chart details screen when the starting point of Freeze Arrow is valid.
- Gauge settings are no longer initialized when Difficulty settings are changed if the same gauge settings are available.
- Multilingual support for title display settings and custom function settings.

### 💡 Feature Updates

- [v32.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v32.7.0) / [v32.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v32.6.0) / [**v32.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v32.5.0) / [**v32.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v32.4.0) / [v32.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v32.3.0) / [**v32.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v32.2.0) / [v32.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v32.1.0) / [**v32.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v32.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [blankFrame](./dos-h0006-blankFrame) / [scoreDetailUse](./dos-h0060-scoreDetailUse) / [customCreditWidth](./dos-h0083-customCreditWidth) / [excessiveJdgUse](./dos-h0093-excessiveJdgUse) / [settingUse](./dos-h0035-settingUse) / [titleSize](./dos-h0030-titlesize) / [titleFont](./dos-h0031-titlefont) / [titlegrd / titleArrowgrd](./dos-h0032-titlegrd) / [titlePos](./dos-h0033-titlepos) / [titleLineHeight](./dos-h0034-titlelineheight) / [titleAnimation](./dos-h0077-titleanimation) / [titleAnimationClass](./dos-h0079-titleanimationclass) / [customJs](./dos-h0019-customjs) / [customCss](./dos-h0086-customcss) )
- Common setting file specification ( [Gauge settings](./dos-s0003-initialGauge) / [Option Enable](./dos-s0006-settingUse) )
- [Custom key types template](./tips-0004-extrakeys)
- [Key code used in "KeyCtrl" attribute](./KeyCtrlCodeList)
- [Judgment specification](./AboutJudgment)

## ⭐ v31 ([Changelog](./Changelog-v31))

- Implemented the ability to shift the hit position of arrows and freeze arrows out of the step zone.
- Implemented the rotation of arrows and groups (ShapeGroup) about characters.
- Added shuffle, color, and shape groups in 17keys.
- Changed the coloring of the top 3 on the chart density graph.
- Changed to refer to another chart's data if the screen effect data and initial arrow color data contain another chart's variable name.
- **KeyboardEvent.code** values and abbreviation names can be used for key assignment settings.
- Changed to use **KeyboardEvent.code** values and abbreviated names for retry and titleback shortcut key settings.
- Implemented "Turning" in the "Shuffle" setting.
- Supports saving high scores in another key mode and mirror settings ("Mirror" or "Asym-Mirror").
- Added another key mode to 7ikey, added shuffle group to 23key.
- Changed sub-functions on the configuration screen to global functions.
- Implemented interrupt processing when freeze-arrow starting point judgment succeeds.

### 💡 Feature Updates

- [v31.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.7.0) / [v31.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.6.0) / [**v31.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v31.5.0) / [**v31.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v31.4.0) / [v31.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v31.3.1) / [v31.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v31.2.0) / [**v31.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v31.1.0) / [**v31.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v31.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [Key type's specification](./keys)
- [ID Reference](./IdReferenceIndex)
- Chart settings specification ( [setColor](./dos-h0003-setColor) / [frzColor](./dos-h0004-frzColor) / [setShadowColor](./dos-h0041-setShadowColor) / [frzShadowColor](./dos-h0062-frzShadowColor) / [keyRetry](./dos-h0039-keyRetry) / [keyTitleBack](./dos-h0040-keyTitleBack) )
- [Screen effects specification](./dos_effect)

## ⭐ v30 ([Changelog](./Changelog-v30))

- Added ability to define partial key types within custom key types.
- Added setting to consider "R-Flat" as "Flat" when "Reverse" setting is disabled.
- Impremented lyrics display and background/mask motion for another key mode.
- Implemented colored objects in background and mask motion.
- Supports variable embedding for coordinates of background and mask motion.
- Implemented "Animation-Fill-Mode" for background and mask motion.
- Implemented scroll reversal of arrows and freeze arrows.
- Added word, back, and mask data by scroll setting.
- Supports partial abbreviation of "divX", "colorX", "shuffleX", "scrollX" and "assistX" in custom key definitions.
- Added scroll extension settings for 12 and 23 keys.
- Changed so that relative pattern numbers can be specified as abbreviations when overwriting existing key types.
- Added a button to skip key patterns in the key configuration screen.
- Support for custom key definitions separate from user definitions.

### 💡 Feature Updates

- [v30.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v30.6.0) / [v30.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v30.5.0) / [v30.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v30.4.0) / [v30.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v30.3.0) / [**v30.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v30.2.0) / [**v30.1.1**](https://github.com/cwtickle/danoniplus/releases/tag/v30.1.1) / [**v30.0.1**](https://github.com/cwtickle/danoniplus/releases/tag/v30.0.1)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [Key type's specification](./keys)
- [Lyrics display (word_data)](./dos-e0003-wordData)
- [Background and mask motion (back_data, mask_data)](./dos-e0004-animationData)
- [Key types change (keych_data)](./dos-e0006-keychData)
- [Scroll reversal (scrollch_data)](./dos-e0007-scrollchData)
- Chart settings specification ( [keyGroupOrder](./dos-h0092-keyGroupOrder) )
- Common setting file specification ( [Default design and image settings](./dos-s0005-defaultDesign) / [Definition of custom key types](./dos-s0010-customKeys) )
- [Colored objects specification](./AboutColorObject)
- [Overwrite key pattern of regular key types](./tips-0006-keypattern-update)

## ⭐ v29 ([Changelog](./Changelog-v29))

- Changed to always count Fast and Slow against the starting point of Freeze Arrow.
- Expanded the starting point of Freeze Arrow to _Good_ and _Bad_.
- Changed to use clear judgment even at the end of the process.
- Multi-language support for music credit display and creators' credits.
- Changed to display Fast and Slow for _Bad_.
- Changed to disable the "Reverse" setting when "Reverse" is added to the "Scroll" setting.

### 💡 Feature Updates

- [v29.4.1](https://github.com/cwtickle/danoniplus/releases/tag/v29.4.1) / [v29.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.3.0) / [v29.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v29.2.0) / [**v29.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v29.1.0) / [**v29.0.1**](https://github.com/cwtickle/danoniplus/releases/tag/v29.0.1)

### 📔 Documentation

- [Judgment specification](./AboutJudgment)
- Chart settings specification ( [musicTitle](./dos-h0001-musicTitle) / [tuning](./dos-h0017-tuning) / [titlesize](./dos-h0030-titlesize) / [titlefont](./dos-h0031-titlefont) / [titlepos](./dos-h0033-titlepos) / [titlelineheight](./dos-h0034-titlelineheight) )
- Common setting file specification ( [Maker credits and basic settings](./dos-s0001-makerInfo) )

## ⭐ v28 ([Changelog](./Changelog-v28))

- Added a shortcut for moving the cursor on the chart details screen.
- Support for batch saving of color sets, color groups and shuffle groups by key types.
- Implementation of color groups and shuffle groups for custom key types.
- Revised size of 17key(KeyPattern: 1).
- Changed so that the orbit-adding portion of Motion is not affected by individual acceleration.
- Added _Hi-Boost_ to Motion options.
- Added a process to force the judgment of the arrow to be shifted to the later arrow when the judgment of the previous arrow seems to take precedence, mainly in vertical strikes.
- Changed the number of frames in the upper left corner of the play screen and the elapsed time in the lower left corner to be based on the chart data (baseFrame).

### 💡 Feature Updates

- [**v28.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v28.6.0) / [**v28.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v28.5.0) / [**v28.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v28.4.0) / [v28.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.3.0) / [**v28.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v28.2.0) / [**v28.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v28.1.0) / [v28.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v28.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [Key type's specification](./keys)
- [Local storage specification](./LocalStorage)
- [Speed change and motion orbits specification](./SpeedChange)
- [Judgment specification](./AboutJudgment)
- [Pseudo-frame processing specification](./AboutFrameProcessing)

## ⭐ v27 ([Changelog](./Changelog-v27))

- Eliminate 100 milliseconds when transitioning from play screen to results screen.
- Implemented automatic control of window width and placement by key types.
- Added ability to reference common settings for work-specific custom file designations.
- Implemented the ability to change the arrow and freeze-arrow color to any color for ColorType 1-4.
- Changed to allow custom functions to be inserted before the title screen is displayed.
- Rotation support for color objects except for arrows.
- Supported line feed delimitation for some $-delimited chart settings.
- Expanded method of adding custom key patterns.
- D rank added, B and C rank criteria revised.
- Implemented direct buttons and shortcuts to chart details (speed change, chart density graph, etc.).

### 💡 Feature Updates

- [v27.8.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.8.0) / [v27.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.7.0) / [v27.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.6.0) / [v27.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.5.0) / [v27.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.4.0) / [v27.3.1](https://github.com/cwtickle/danoniplus/releases/tag/v27.3.1) / [**v27.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v27.2.0) / [**v27.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v27.1.0) / [v27.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v27.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [How to make chart overview](./HowtoMake)
- Common setting file specification ( [Maker credits and basic settings](./dos-s0001-makerInfo) )
- Chart settings specification ( [autoSpread](./dos-h0089-autoSpread) / [windowWidth](./dos-h0090-windowWidth) / [windowAlign](./dos-h0091-windowAlign) / [customjs](./dos-h0019-customjs) / [customcss](./dos-h0086-customcss) / [musicTitle](./dos-h0001-musicTitle) / [difData](./dos-h0002-difData) / [musicUrl](./dos-h0011-musicUrl) / [frzColor](./dos-h0004-frzColor) / [gaugeX](./dos-h0022-gaugeX) / [imgType](./dos-h0082-imgType) )
- [Objects reference](./ObjectReferenceIndex) ( [setShortcutEvent](./fnc-c0035-setShortcutEvent) / [commonKeyDown](./fnc-c0007-commonKeyDown) )
- [Key type's specification](./keys)

## ⭐ v26 ([Changelog](./Changelog-v26))

- Implemented color change and motion data for dummy arrows and freeze arrows.
- Added the ability to embed predefined variables in comment text.
- Changed the chart density graph to show chords and triads.
- Changed the method of calculating the estimated adjustment from a simple average to an estimate based on the assumption that the errors are normally distributed.
- Added support for common definition of custom key typess in "danoni_setting.js".
- Make the _keyExtraList_ specification optional for definition of custom key typess by work.
- Migrate variables in "danoni_setting.js" to _g_presetObj_.
- Change the reading position of _customjs_ to before the _headerConvert_ function.
- Support decimal point for "posX" in definition of custom key types.
- URL information is no longer added to the result copy during local play.

### 💡 Feature Updates

- [v26.7.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.7.0) / [v26.6.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.6.0) / [v26.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.5.0) / [v26.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v26.4.0) / [**v26.3.1**](https://github.com/cwtickle/danoniplus/releases/tag/v26.3.1) / [**v26.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v26.2.0) / [**v26.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v26.1.0) / [**v26.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v26.0.0)

### 📔 Documentation

- [Common setting file specification](./dos_setting)
- Chart settings specification ( [commentVal](./dos-h0066-commentVal) )
- [Objects reference](./ObjectReferenceIndex) ( [loadScript2](./fnc-c0010-loadScript) / [importCssFile2](./fnc-c0020-importCssFile) / [loadMultipleFiles](./fnc-c0044-loadMultipleFiles) / [loadChartFile](./fnc-c0011-loadChartFile) )
- [Special characters specification](./SpecialCharacters)
- [Key type's specification](./keys)

## ⭐ v25 ([Changelog](./Changelog-v25))

- Changed to retain the lyrics, background, and mask motion when fading in.
- Implemented a conditional function to apply the same color change to freeze arrows following the color change of arrows.
- Changed so that color change is reflected even when individual color change and overall color change are mixed during fade-in.
- Added support for horizontal scrolling when some objects are hidden in the key configuration screen.
- Removed the two-file limit for _customjs_ and _skinType_.
- Changed custom functions, _XXXInit_, _XXXInit2_, etc., so that _XXXInit2_ can be called directly without _XXXInit_.
- Implemented settings to load your own css files.
- Set alternate key for Ascii Art part of 14i, 16ikey.
- Support for specifying the current directory for the image path used in background and mask motion.
- Added the ability to display the estimated adjustment value on the result screen.

### 💡 Feature Updates

- [**v25.5.1**](https://github.com/cwtickle/danoniplus/releases/tag/v25.5.1) / [v25.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.4.0) / [**v25.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v25.3.0) / [v25.2.0](https://github.com/cwtickle/danoniplus/releases/tag/v25.2.0) / [**v25.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v25.1.0) / [**v25.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v25.0.0)

### 📔 Documentation

- [ID reference](./IdReferenceIndex)
- [Common setting file specification](./dos_setting)
- [Custom function specification](./AboutCustomFunction)
- [Processing interrupt by customjs (skinjs)](./AboutCustomJs)
- Chart settings specification ( [unStockCategory](./dos-h0084-unStockCategory) / [wordStockForceDel / backStockForceDel / maskStockForceDel](./dos-h0085-stockForceDel) / [customjs](./dos-h0019-customjs) / [customcss](./dos-h0086-customcss) / [skinType](./dos-h0054-skinType) / [syncBackPath](./dos-h0087-syncBackPath) / [frzScopeFromAC](./dos-h0088-frzScopeFromAC) / [defaultFrzColorUse](./dos-h0063-defaultFrzColorUse) )

## ⭐ v24 ([Changelog](./Changelog-v24))

- Added the ability to switch between English and Japanese for various messages.
- Added shuffle name to the name of the chart on the play screen.
- Changed so that settings will be inherited even when moving to other key types if the corresponding expansion scroll is present.
- Added the ability to change the name of the setting for assisted play.
- Multi-language support for lyrics display, background and mask motion.
- Changed so that fractional frame values are taken into account when using _playbackRate_.
- Implemented a function that allows scroll expansion and assist settings for individual key configuration patterns.
- Added partial scroll extension for 9ikey, 17key.
- Support abbreviation specification for custom key pattern settings.
- Implemented Twist and Asymmetry in 9A, 9B, 9i and 11ikey.
- Implemented settings for initial position and lock of lane covers for _Hidden+_, _Sudden+_, and _Hid&Sud+_.
- Changed to retain the color change and motion data up to that point when fading in.
- Added _Cross_ to 13key scroll extension.

### 💡 Feature Updates

- [**v24.6.0**](https://github.com/cwtickle/danoniplus/releases/tag/v24.6.0) / [**v24.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v24.5.0) / [v24.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v24.4.0) /
  [**v24.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v24.3.0) / [v24.2.1](https://github.com/cwtickle/danoniplus/releases/tag/v24.2.1) / [v24.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v24.1.0) / [**v24.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v24.0.0)

### 📔 Documentation

- [ID reference](./IdReferenceIndex)
- [About game system](./AboutGameSystem)
- [Shortcuts](./Shortcut)
- [Object reference](./ObjectReferenceIndex) ( [makeWarningWindow](./fnc-c0013-makeWarningWindow) )
- [Key type's specification](./keys)
- Screen effects specification ( [Lyrics display (word_data)](./dos-e0003-wordData) / [Background and mask motion (back_data, mask_data)](./dos-e0004-animationData) )
- Chart settings specification ( [commentVal / commentValJa / commentValEn ](./dos-h0066-commentVal) / [autoPreload](./dos-h0055-autoPreload) )

## ⭐ v23 ([Changelog](./Changelog-v23))

- Added the ability to set Adjustment in pseudo 0.1 frame increments.
- Changed Adjustment button and shortcut key specifications in the settings screen.
- Adjustment (screen) can now be adjusted by 0.1f using the label button or Alt + "+" or "-".
- Changed to allow multiple default image sets (ImgType) to be specified.
- Added "note" as an additional image set for "ImgType", and added various settings.
- Support for changing the position of "ImgType" _Original_ freely.
- Added 7ikey as another key mode for 7key.
- Changed speed setting to be limited to shortcut keys in 0.05x increments.
- Added key patterns using the left side of the keyboard for 12 and 14 keys.
- Implementation of Rank AP.
- Displayed the name of the chart on the play screen and revised the layout accordingly.
- Added play button on key config screen, modified layout.
- Added ability to rename custom key types.
- Changed so that Reverse/Scroll/AutoPlay/Key Patterns are inherited if the key is the same when the chart is changed.
- Eliminated grace frames for retry keys during play.

### 💡 Feature Updates

- [v23.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.5.0) / [**v23.4.0**](https://github.com/cwtickle/danoniplus/releases/tag/v23.4.0) / [v23.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v23.3.0) / [**v23.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v23.2.0) / [**v23.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v23.1.0) / [**v23.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v23.0.0)

### 📔 Documentation

- [ID reference](./IdReferenceIndex)
- [Common setting file specification](./dos_setting)
- Chart settings specification ( [imgType](./dos-h0082-imgType) / [adjustment](./dos-h0009-adjustment) / [customCreditWidth](./dos-h0083-customCreditWidth) )
- [Colored objects specification](./AboutColorObject)
- [Key type's specification](./keys)
- [Shortcuts](./Shortcut)

## ⭐ v22 ([Changelog](./Changelog-v22))

- Multiple shuffle groups and color groups can be specified in the normal key.
- Implemented the ability to temporarily change the initial arrow color and shuffle group assignment.
- Changed the on-mouse explanation for the setting buttons in the key configuration screen.
- Asymmetric mirror is implemented in the Shuffle setting.
- Added a setting in the Shuffle settings that allows only swapping within a shuffle group.
- Added "Type3" and "Type4" to ColorType.
- Support for switching and resetting the default image set on the server.
- Partial support for adding character images.

### 💡 Feature Updates

- [**v22.5.1**](https://github.com/cwtickle/danoniplus/releases/tag/v22.5.1) / [**v22.4.1**](https://github.com/cwtickle/danoniplus/releases/tag/v22.4.1) / [**v22.3.2**](https://github.com/cwtickle/danoniplus/releases/tag/v22.3.2) / [**v22.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v22.2.0) / [**v22.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v22.1.0) / [**v22.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v22.0.0)

### 📔 Documentation

- [About game system](./AboutGameSystem)
- [ID reference](./IdReferenceIndex)
- [Objects reference](./ObjectReferenceIndex) ( [g_lblNameObj / g_local_lblNameObj](./obj-v0015-g_lblNameObj) / [g_msgObj / g_lbl_msgObj](./obj-v0016-g_msgObj) )
- Chart settings specification ( [settingUse](./dos-h0035-settingUse) )
- [Colored objects specification](./AboutColorObject)

## ⭐ v21 ([Changelog](./Changelog-v21))

- Initial arrow and freeze arrow color (setColor/frzColor) settings for each chart.
- When chart file is split and chart number is fixed, if there is a description of setColor/frzColor/setShadowColor/frzShadowColor in each chart file, the value is used.
- Implemented shortcut keys when displaying the chart selector.
- Support for more than 20 keys for arrow and freeze-arrow motion.
- Changed the shadow arrow portion of the key configuration screen to correspond to the ColorType change.
- Changed so that a custom gauge list can be created for each chart.
- Support for separate notation for each chart for individual gauge settings in chart settings.
- Custom gauge lists can now be set for life-based gauges, quota-based gauges, and specified lists in the common settings file.
- Changed to use light and dark color sets depending on background conditions.
- Refactor the source code around message display.
- Empty sprite creation process is moved to _createEmptySprite_ function.
- Changed the corresponding key point in the key configuration to a button.
- Reversed display of chart details, right-click support for Save and Display switching buttons.

### 💡 Feature Updates

- [v21.5.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.5.0) / [**v21.4.2**](https://github.com/cwtickle/danoniplus/releases/tag/v21.4.2) / [v21.3.0](https://github.com/cwtickle/danoniplus/releases/tag/v21.3.0) / [**v21.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v21.2.0) / [**v21.1.0**](https://github.com/cwtickle/danoniplus/releases/tag/v21.1.0) / [**v21.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v21.0.0)

### 📔 Documentation

- [ID reference](./IdReferenceIndex)
- [Shortcuts](./Shortcut)
- [Object reference](./ObjectReferenceIndex) ( [g_shortcutObj](./obj-v0017-g_shortcutObj) / [g_gaugeOptionObj](./obj-v0007-g_gaugeOptionObj) / [fuzzyListMatching](./fnc-c0039-fuzzyListMatching) / [makeWarningWindow](./fnc-c0013-makeWarningWindow) / [importCssFile](./fnc-c0020-importCssFile) / [createEmptySprite](./fnc-c0043-createEmptySprite) / [g_errMsgObj](./obj-v0026-g_errMsgObj) )
- Chart settings specification ( [customGauge](./dos-h0053-customGauge) / [gaugeX](./dos-h0022-gaugeX) / [setColor](./dos-h0003-setColor) / [frzColor](./dos-h0004-frzColor) / [setShadowColor](./dos-h0041-setShadowColor) / [frzShadowColor](./dos-h0062-frzShadowColor) / [baseBright](./dos-h0081-baseBright) / [defaultColorgrd](./dos-h0061-defaultColorgrd) )
- Screen effects specification ( [Arrow and freeze-arrow motion (arrowMotion_data, frzMotion_data)](./dos-e0005-motionData) )

## ⭐ v20 ([Changelog](./Changelog-v20))

- Separate button processing into screen movement and other types of processing.
- Changed so that button interrupt processing can be inserted before the main body processing.
- Changed so that processing can be added to buttons without right-click operation.
- Improved automatic font size setting method for title text and chart names.
- Implemented setting of number of frames before activation of buttons and shortcut keys.
- Added key patterns with different directional indications to 11ikey.
- Implemented the ability to replace simplified names for setting names and result screens.
- Added shortcut keys for the title screen and the load screen that appears only on iOS.

### 💡 Feature Updates

- [v20.5.1](https://github.com/cwtickle/danoniplus/releases/tag/v20.5.1) / [v20.4.0](https://github.com/cwtickle/danoniplus/releases/tag/v20.4.0) / [**v20.3.1**](https://github.com/cwtickle/danoniplus/releases/tag/v20.3.1) / [**v20.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v20.2.0) / [v20.1.2](https://github.com/cwtickle/danoniplus/releases/tag/v20.1.2) / [**v20.0.0**](https://github.com/cwtickle/danoniplus/releases/tag/v20.0.0)

### 📔 Documentation

- [Shortcuts](./Shortcut)
- [Common setting file specification](./dos_setting)
- [Objects reference](./ObjectReferenceIndex) ( [createCss2Button](./fnc-c0004-createCss2Button) / [g_btnAddFunc / g_cxtAddFunc](./obj-v0018-g_btnAddFunc) / [g_btnDeleteFlg / g_cxtDeleteFlg](./obj-v0019-g_btnDeleteFlg) / [g_shortcutObj](./obj-v0017-g_shortcutObj) / [g_btnWaitFrame](./obj-v0020-g_btnWaitFrame) / [g_btnPatterns](./obj-v0021-g_btnPatterns) / [g_lblNameObj / g_local_lblNameObj](./obj-v0015-g_lblNameObj) / [getBasicFont](./fnc-c0029-getBasicFont) / [setShortcutEvent](./fnc-c0035-setShortcutEvent) / [clearWindow](./fnc-c0021-clearWindow) )

## ⭐ v19 ([Changelog](./Changelog-v19))

- Supports input completion by gauge type and chart in Gauge settings.
- Added custom gauge list, default skin and default _customjs_ to "danoni_setting.js".
- Changed so that the transparency of the background arrow in the title can be specified.
- Changed so that when specifying a color name in a gradient, the transparency can be specified as well.
- Move and consolidate label text and descriptions to "danoni_constants.js".
- Support for specifying the current directory for _musicFolder_.
- Support for current directory notation for _settingType_, _skinType_, and _customjs_.
- Added a setting to directly rewrite the "Ready?" character.
- Support for changing the placement location of work html.
- Implemented Enter Onigiri as left side in 8key and 12key mode.
- Implemented shortcut keys by screen.
- Changed the text width of "Ready?" to fit the screen width.

### 💡 Feature Updates

- [**v19.5.0**](https://github.com/cwtickle/danoniplus/releases/tag/v19.5.0) / [**v19.4.1**](https://github.com/cwtickle/danoniplus/releases/tag/v19.4.1) / [**v19.3.0**](https://github.com/cwtickle/danoniplus/releases/tag/v19.3.0) / [**v19.2.0**](https://github.com/cwtickle/danoniplus/releases/tag/v19.2.0) / [v19.1.0](https://github.com/cwtickle/danoniplus/releases/tag/v19.1.0) / [v19.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v19.0.0)

### 📔 Documentation

- [ID reference](./IdReferenceIndex)
- [Shortcuts](./Shortcut)
- Chart settings specification ( [gaugeX](./dos-h0022-gaugeX) / [titlegrd / titlearrowgrd](./dos-h0032-titlegrd) / [musicFolder](./dos-h0013-musicFolder) / [settingType](./dos-h0056-settingType) / [skinType](./dos-h0054-skinType) / [customjs](./dos-h0019-customjs) / [readyHtml](./dos-h0080-readyHtml) )
- [Common setting file specification](./dos_setting)
- [Color gradation specification](./dos-c0001-gradation)
- [Objects reference](./ObjectReferenceIndex) ( [g_lblNameObj](./obj-v0015-g_lblNameObj) / [g_msgObj](./obj-v0016-g_msgObj) / [g_shortcutObj](./obj-v0017-g_shortcutObj) / [commonKeyDown](./fnc-c0007-commonKeyDown) )

| [< Migration Guide](./MigrationGuide) | **Update Info** | [Defect information for unsupported versions >](./DeprecatedVersionBugs) |
