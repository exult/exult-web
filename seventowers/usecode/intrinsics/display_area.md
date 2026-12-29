Displays the specified location on-screen. By default it overlays sprite shape 10 (the crystal ball) over a 320x200 area, waits for a click, then restores the view. Called with only `pos`, or with `flags` of 0, it behaves exactly as it always has.
#### Parameters
| Parameter / value | Description |
| --- | --- |
| `pos` | The location about which the screen is to be centered. Can be a 3-element (x, y, z) location or a 4-element (x, y, z, map) location. If map is omitted or is -1, the current map is used. |
| `flags` | Optional bit mask. `1`: do not draw the crystal ball overlay. `2`: do not wait for a click; return at once and leave the view up. `4`: use the full game area instead of 320x200. |
| `size` | Optional `[w, h]` in tiles, only used with flag `4`. Missing means the whole game area. The area is centered on the screen and limited to the game area. |
#### Notes
- With flag `2` the view stays on screen. The overlay is not drawn, because the game repaints the screen normally. Flags `1` and `4` have no effect with flag `2`.
- A view left up by flag `2` ends when usecode calls `UI_set_camera`, which puts the avatar's map and position back. A later `UI_display_area` call also ends it first, and so does loading a game.
- While a flag `2` view of a different map is up, saving is refused (the Save dialog and Quick-save report that it cannot save). An emergency save after a crash ends the view first and saves the avatar's own map. A flag `2` view of the avatar's own map does not block saving.
- The avatar stays on its own map the whole time; only the picture shows the other map. Usecode that uses flag `2` should end the view with `UI_set_camera` before it finishes.
