**English | [Japanese](https://github.com/cwtickle/danoniplus/wiki/tips-0027-id-inspector)**

[^ Back to Tips Index](./tips-index)

# How to use the ID Inspector (debug overlay)
- In debug mode, you can use an overlay (the ID Inspector) that visualizes elements with an ID on the screen.
- It is intended for customjs / skin / CSS authors who want to know "what is the ID of this part?" or "where is it in the hierarchy?".
- It does not modify the game's DOM, styles, or classes (a dedicated overlay is drawn directly under `<body>`).

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/8e6dd99f-22c4-44ca-995c-8b8656dac67e" /><img width="45%" alt="image" src="https://github.com/user-attachments/assets/9c0a6127-2f68-4d01-b4aa-df33a6c22039" />

<img width="45%" alt="image" src="https://github.com/user-attachments/assets/d3d94602-26fe-412f-96c0-9183e973e42d" /><img width="45%" alt="image" src="https://github.com/user-attachments/assets/8cc3134f-e925-4ee3-a5ac-425fd7061cb2" />

## Requirements
- It is available only when debug mode is enabled, in any of the following cases:
  - Running from a local file (`file://`) or `localhost`
  - Running on a domain that always allows debugging
  - Running with `?debug=true` added to the URL
- Targets are elements with an ID under `divRoot`.

## Controls

| Shortcut | Description |
|----|----|
| Alt + Shift + I | Switch display mode (OFF → Hover → All → OFF) |
| Alt + Shift + C | Toggle whether "containers" are included |
| Alt + Shift + ↑ / ↓ | (Hover mode only) Switch the selected candidate among overlapping elements |
| Alt + Click | Copy the ID of the selected element to the clipboard |
| Alt + Shift + Click | Copy the ID together with its path from `divRoot` |

- Normal clicks are passed through to the game. Only Alt + Click is handled by the inspector.
- The Alt+Shift shortcuts above are not passed to the game's shortcuts or key config assignments.
  - ↑ / ↓ are captured only in Hover mode; in other modes they work as normal shortcuts.
- The current mode, the container setting, and a short help are shown at the bottom right of the screen.

## Display modes

### OFF
- No overlay is displayed (initial state).

### Hover
- Highlights the element under the mouse pointer and shows a label.
- The label shows:

| Item | Description |
|----|----|
| `#ID` | The element ID. `(container)` is added for containers |
| `x / y / w / h` | Position and size in the game's coordinate system (inline style). `-` if unspecified |
| `class` | Applied CSS classes |
| `path` | Chain of parent IDs (up to 4 levels; the rest is omitted with `…`) |
| `hits` | Number of overlapping candidates, the selected position, and the candidate list (up to 10 shown) |

- When several elements overlap at the pointer, use **Alt + Shift + ↑/↓** to switch candidates.
  - ↑: to a smaller (child) element
  - ↓: to a larger (parent) element
- Candidates are ordered by area, smallest first (deeper elements first when the area is equal).

### All
- Draws frames and IDs for all visible elements with an ID at once.
- Frame colors change by hierarchy depth.
- Labels are placed with smaller elements first. If a label overlaps another, it moves to another corner; if there is no room, it is omitted.
  - The status at the bottom right shows `(labeled/total labeled)`.
- Elements completely covered by other elements are treated as hidden and excluded.
- It is redrawn automatically:
  - When the window is resized
  - On screen transitions
  - After elements change or scrolling stops (about 150 ms later)
  - Note: on the play screen (main), changes are not followed to reduce load.

## Which elements are targeted
- The following are excluded:
  - Elements with `visibility: hidden`, or whose cumulative opacity (including ancestors) is almost 0
  - Elements with no size
  - Parts clipped by `overflow` (only the visible area is targeted)
- Empty hierarchy containers with no visual appearance are excluded by default.
  - Press **Alt + Shift + C** to include containers; they are labeled `container`.
  - Elements with a background, border, text, canvas, or image are always targeted as "painted" elements.

## Use cases
- Find the ID of a button to add or remove handling with `g_btnAddFunc` / `g_btnDeleteFlg`
- Check the target button ID to register in `g_shortcutObj`
- Identify the ID or class of an element to style or hide in skin CSS or customjs
- Verify the placement and hierarchy of parts created with `createEmptySprite`, etc.

## Supported version
- Available in vXX.X.X or later. <!-- replace with the version that added it -->

## Author
- tickle

[^ Back to Tips Index](./tips-index)
