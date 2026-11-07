Spruce's primary user interface when not in a game is called PyUI. As of spruce 
v4.5.7, PyUI supports touchscreen navigation alongside the handheld's physical 
controls. Touch input is enabled automatically on supported builds when the 
touchscreen is detected; there is no separate touch on/off switch in PyUI.

## Supported devices

Touch controls are currently configured for:

- **Anbernic RG353M**
- **MagicX XU20 V32**
- **MagicX Zero40**


## Common gestures

The touch gestures below are available where the current screen supports them.
What a tap or swipe does depends on the type of screen.

| Gesture | What it does |
| --- | --- |
| Tap | Selects or activates an item. See the screen-specific behavior below. |
| Swipe | Moves through items or scrolls content. Behavior differs by where the swipe begins. |
| Drag | Can move selection across items or scroll a list/grid, depending on where the drag begins. |
| Hold near an edge while dragging | Repeatedly scrolls a list or grid that supports edge scrolling. |
| Long press | Usually goes back. The top bar has additional shortcuts. |


## Behavior by screen

### Lists

- Tap a row to select it; tap the currently selected row again to open or confirm it.
- Drag from the selected row to move selection through other rows.
- Drag from a non-selected row to scroll the list like you would an article on a tablet.
- Hold a drag near the top or bottom edge to keep scrolling.

### Grids

- Tap a cell to immediately open or confirm it.
- In a grid with more items than fit on screen, dragging can scroll the grid.
  One-row grids scroll horizontally; multi-row grids scroll vertically.
- Holding a drag near the scrolling edge continues scrolling.

### Carousels

- Tap a visible item to select and activate it.
- Swipe along the carousel's direction to move between items. A horizontal
  carousel responds to horizontal swipes; a vertical carousel responds to
  vertical swipes.
- Tapping outside the carousel's item area does not activate an item.

### Game selection

- In list views with game art, you can swipe your finger along the box art area to roll through games like a scroll wheel.
- Tapping the game art will launch the game immediately.
- A long press on the top left corner of the screen opens a popup menu, including options such as Rom search.
- A long press on the middle of the top bar opens the emulator options menu for the current system, including core and CPU mode.

### Popups and bars

- Tap inside a popup to use its contents. Double-tap outside a popup to confirm
  the current selection.
- Double-tap within the same top or bottom bar area to confirm the current
  selection.
- In themes that skip the main menu, tapping a different top-bar tab switches
  to that tab.
- The bottom bar acts as a sort of scroll wheel in list and grid views: slide 
your finger across it to quickly progress through the list. Double tap it to 
launch the current selection.

### Long-press shortcuts

Hold your finger in place until the long-press time is reached:

- On the top bar's left third: sends a **Menu** button press.
- On the top bar's middle third: sends an **X** button press.
- Anywhere else: sends a **B** button press.

Outside the top-bar shortcuts, continuing to hold repeats Back until you
release.

## Adjust touch behavior

On a touch-capable device, open **Settings → Input Settings** to change
these values:

| Setting | Default | Available range |
| --- | ---: | ---: |
| Touch Long Press | 0.50 seconds | 0.2–2.0 seconds |
| Touch Double Tap | 0.35 seconds | 0.10–1.0 seconds |
| Touch Edge Scroll Interval | 0.30 seconds | 0.10–1.0 seconds |
| Touch Edge Scroll Margin Ratio | 15% of the screen edge | 5–25% |

The edge-scroll interval controls how often a held drag scrolls again. The
margin ratio controls how close to the screen edge a drag must be before
edge-scrolling begins. Gesture movement thresholds and each screen's swipe and
scroll behavior are built into PyUI and are not presently user-adjustable.
