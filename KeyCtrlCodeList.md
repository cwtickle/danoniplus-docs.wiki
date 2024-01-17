**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/KeyCtrlCodeList)** 

| [< Key type's specification](./keys) | **Key code used in "KeyCtrl" attribute** | [Runtime Error List >](./ErrorList) |

# Key code used in "KeyCtrl" attribute
- [Key type's specification](./keys) used in **keyCtrlX** in the custom key definitions. Corresponding table of key codes (KeyCode), [KeyboardEvent.code](https://developer.mozilla.org/ja/docs/Web/API/KeyboardEvent/code) and corresponding keys on US and JIS keyboards.
- The key display on the key config screen changes with the language setting of the title (e.g. En -> US, Ja -> JIS).
- The key code basically conforms to the value of `KeyboardEvent.keyCode` (Windows, JIS) , with some extensions.

|KeyCode|Code abbreviation|Code Name|Key Name(US)|Key Name(JIS)|
|----|----|----|----|----|
|0|-|-|(key invalid)|(key invalid)|
|1|-|-|Unknown<br>*Key Assignment Not Allowed|Unknown<br>*Key Assignment Not Allowed|
|8|Backspace|Backspace|`Backspace`<br>(`Delete` in Mac)|`Backspace`<br>(`Delete` in Mac)|
|9|Tab|Tab|`Tab`|`Tab`|
|12|Clear|Clear|`Clear`|`Clear`|
|13|Enter|Enter|`Enter`|`Enter`|
|16|Shift<br>ShiftLeft|ShiftLeft|`Shift`(Left)|`Shift`(Left)|
|17|Control<br>ControlLeft|ControlLeft|`Ctrl`(Left)|`Ctrl`(Left)|
|18|Alt<br>AltLeft|AltLeft|`Alt`(Left)|`Alt`(Left)|
|19|Pause|Pause|`Pause`|`Pause`|
|27|Escape|Escape|`Esc`|`Esc`|
|28|Convert|Convert|ー|`Convert`|
|29|NonConvert|NonConvert|ー|`NonConvert`|
|32|Space|Space|`Space`|`Space`|
|33|PageUp|PageUp|`PageUp`|`PageUp`|
|34|PageDown|PageDown|`PageDown`|`PageDown`|
|35|End|End|`End`|`End`|
|36|Home|Home|`Home`|`Home`|
|37|Left<br>ArrowLeft|ArrowLeft|`←`|`←`|
|38|Up<br>ArrowUp|ArrowUp|`↑`|`↑`|
|39|Right<br>ArrowRight|ArrowRight|`→`|`→`|
|40|Down<br>ArrowDown|ArrowDown|`↓`|`↓`|
|44|PrintScreen|PrintScreen|`PrintScreen`|`PrintScreen`|
|45|Insert|Insert|`Insert`|`Insert`|
|46|Delete|Delete|`Delete`<br>(Invalid in Mac)|`Delete`<br>(Invalid in Mac)|
|47|Help|Help|`Help`|`Help`|
|48|D0<br>Digit0|Digit0|`0 )`|`0`|
|49|D1<br>Digit1|Digit1|`1 !`|`1 !`|
|50|D2<br>Digit2|Digit2|`2 @`|`2 "`|
|51|D3<br>Digit3|Digit3|`3 #`|`3 #`|
|52|D4<br>Digit4|Digit4|`4 $`|`4 $`|
|53|D5<br>Digit5|Digit5|`5 %`|`5 %`|
|54|D6<br>Digit6|Digit6|`6 ^`|`6 &`|
|55|D7<br>Digit7|Digit7|`7 &`|`7 '`|
|56|D8<br>Digit8|Digit8|`8 *`|`8 (`|
|57|D9<br>Digit9|Digit9|`9 (`|`9 )`|
|65|A<br>KeyA|KeyA|`A`|`A`|
|66|B<br>KeyB|KeyB|`B`|`B`|
|67|C<br>KeyC|KeyC|`C`|`C`|
|68|D<br>KeyD|KeyD|`D`|`D`|
|69|E<br>KeyE|KeyE|`E`|`E`|
|70|F<br>KeyF|KeyF|`F`|`F`|
|71|G<br>KeyG|KeyG|`G`|`G`|
|72|H<br>KeyH|KeyH|`H`|`H`|
|73|I<br>KeyI|KeyI|`I`|`I`|
|74|J<br>KeyJ|KeyJ|`J`|`J`|
|75|K<br>KeyK|KeyK|`K`|`K`|
|76|L<br>KeyL|KeyL|`L`|`L`|
|77|M<br>KeyM|KeyM|`M`|`M`|
|78|N<br>KeyN|KeyN|`N`|`N`|
|79|O<br>KeyO|KeyO|`O`|`O`|
|80|P<br>KeyP|KeyP|`P`|`P`|
|81|Q<br>KeyQ|KeyQ|`Q`|`Q`|
|82|R<br>KeyR|KeyR|`R`|`R`|
|83|S<br>KeyS|KeyS|`S`|`S`|
|84|T<br>KeyT|KeyT|`T`|`T`|
|85|U<br>KeyU|KeyU|`U`|`U`|
|86|V<br>KeyV|KeyV|`V`|`V`|
|87|W<br>KeyW|KeyW|`W`|`W`|
|88|X<br>KeyX|KeyX|`X`|`X`|
|89|Y<br>KeyY|KeyY|`Y`|`Y`|
|90|Z<br>KeyZ|KeyZ|`Z`|`Z`|
|91|-|(MataLeft)|`Windows`<br>*Key Assignment Not Allowed|`Windows`<br>*Key Assignment Not Allowed|
|93|ContextMenu|ContextMenu|`Application`|`Application`|
|96|N0<br>Numpad0|Numpad0|Numeric keypad`0`|Numeric keypad`0`|
|97|N1<br>Numpad1|Numpad1|Numeric keypad`1`|Numeric keypad`1`|
|98|N2<br>Numpad2|Numpad2|Numeric keypad`2`|Numeric keypad`2`|
|99|N3<br>Numpad3|Numpad3|Numeric keypad`3`|Numeric keypad`3`|
|100|N4<br>Numpad4|Numpad4|Numeric keypad`4`|Numeric keypad`4`|
|101|N5<br>Numpad5|Numpad5|Numeric keypad`5`|Numeric keypad`5`|
|102|N6<br>Numpad6|Numpad6|Numeric keypad`6`|Numeric keypad`6`|
|103|N7<br>Numpad7|Numpad7|Numeric keypad`7`|Numeric keypad`7`|
|104|N8<br>Numpad8|Numpad8|Numeric keypad`8`|Numeric keypad`8`|
|105|N9<br>Numpad9|Numpad9|Numeric keypad`9`|Numeric keypad`9`|
|106|N*<br>NumpadMultiply|NumpadMultiply|Numeric keypad`*`|Numeric keypad`*`|
|107|N+<br>NumpadAdd|NumpadAdd|Numeric keypad`+`|Numeric keypad`+`|
|108|NEnter<br>NumpadEnter|NumpadEnter|Numeric keypad`Enter`|Numeric keypad`Enter`|
|109|N-<br>NumpadSubtract|NumpadSubtract|Numeric keypad`-`|Numeric keypad`-`|
|110|N.<br>NumpadDecimal|NumpadDecimal|Numeric keypad`.`|Numeric keypad`.`|
|111|NDiv<br>NumpadDivide|NumpadDivide|Numeric keypad`/`|Numeric keypad`/`|
|112|F1|F1|`F1`|`F1`|
|113|F2|F2|`F2`|`F2`|
|114|F3|F3|`F3`|`F3`|
|115|F4|F4|`F4`|`F4`|
|116|F5|F5|`F5`|`F5`|
|117|F6|F6|`F6`|`F6`|
|118|F7|F7|`F7`|`F7`|
|119|F8|F8|`F8`|`F8`|
|120|F9|F9|`F9`|`F9`|
|121|F10|F10|`F10`|`F10`|
|122|F11|F11|`F11`|`F11`|
|123|F12|F12|`F12`|`F12`|
|124|F13|F13|`F13`|`F13`|
|125|F14|F14|`F14`|`F14`|
|126|F15|F15|`F15`|`F15`|
|134|FN|FN|`FN`|`FN`|
|144|NumLock|NumLock|`NumLock`|`NumLock`|
|145|ScrollLock|ScrollLock|`ScrollLock`|`ScrollLock`|
|186|Quote|Quote|`' "`|`: *`|
|187|;|Semicolon|`; :`|`; +`|
|188|Comma|Comma|`, <`|`, <`|
|189|Minus|Minus|`- _`|`- =`|
|190|Period|Period|`. >`|`. >`|
|191|Slash|Slash|`/ ?`|`/ ?`|
|192|BracketLeft<br>Ja-@|BracketLeft|`[ {`|`` @ ` ``|
|219|BracketRight<br>Ja-[|BracketRight|`] }`|`[ {`|
|220|IntlYen|IntlYen|ー|`\ \|`|
|221|Backslash<br>Ja-]|Backslash|`\ \|`|`] }`|
|222|Equal<br>Ja-^|Equal|`= +`|`^ ~`|
|226|IntlRo|IntlRo|ー|`\ _`|
|229|-|Backquote|`` ` ~``|IME<br>*Key Assignment Not Allowed|
|240|-|(CapsLock)|`CapsLock`<br>*Key Assignment Not Allowed|`CapsLock`<br>*Key Assignment Not Allowed|
|256|ShiftRight|ShiftRight|`Shift`(Right)|`Shift`(Right)|
|257|ControlRight|ControlRight|`Ctrl`(Right)|`Ctrl`(Right)|
|258|AltRight|AltRight|`Alt`(Right)|`Alt`(Right)|

### Related pages
- [Key type's specification](./keys)

### Changelog

|Version|Change details|
|----|----|
|[v34.5.1](./Changelog-latest#v3451-2023-11-05)|- Discontinue use of keycode: 260 (merge to keycode: 256).|
|[v34.4.0](./Changelog-latest#v3440-2023-10-29)|- Support for change in interpretation of right shift for Chrome-based browsers (key code: 260 added).|
|[v34.2.0](./Changelog-latest#v3420-2023-10-01)|- Changed the characters to be represented to match the US keyboard.|
|[v32.0.0](./Changelog-v32#v3200-2023-05-07)|- Separated left and right key assignments for Shift, Ctrl, and Alt keys.<br>- Added aliases for keys with different correspondence from Japanese keyboard (Quote, BracketLeft, BracketRight, Backslash, Equal).|
|[v31.4.0](./Changelog-v31#v3140-2023-04-08)|- "KeyboardEvent.code" values and abbreviation names can be used for key assignment settings.|
|[v16.0.0](https://github.com/cwtickle/danoniplus/releases/tag/v16.0.0)|- Migrate internal settings from "KeyBoardEvent.keyCode" to "KeyBoardEvent.code".<br>(Only conventional key codes can be specified at this point)|

| [< Key type's specification](./keys) | **Key code used in "KeyCtrl" attribute** | [Runtime Error List >](./ErrorList) |
