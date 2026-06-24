# Controls

Smart! controls are available in Satisfactory's controls menu under Mods, so you can rebind them.

> Screenshot placeholder: Satisfactory Options > Controls > Mods showing Smart! keybinds.

## Default Keys

| Key | What it does |
|-----|--------------|
| `K` | Open or close the Smart Panel |
| `Num 8` | Increase the active value |
| `Num 5` | Decrease the active value |
| `Num 6` | Increase Y grid count |
| `Num 4` | Decrease Y grid count |
| `Num 9` | Increase Z grid count |
| `Num 3` | Decrease Z grid count |
| `X` | Hold to adjust X with the shared controls or mouse wheel |
| `Z` | Hold to adjust Y with the shared controls or mouse wheel |
| `X + Z` | Hold both to adjust Z with the shared controls or mouse wheel |
| `;` | Hold Spacing mode |
| `I` | Hold Steps mode |
| `Y` | Hold Stagger mode |
| `,` | Hold Rotation mode |
| `Num 0` | Cycle the active mode's axis |
| `U` | Recipe mode / clear selected recipe |
| `Num 1` | Toggle direction arrows |
| `Mouse Wheel` | Adjust the active Smart mode, or vanilla rotate when no Smart mode is active |

## Basic Scaling

When you are just scaling a grid:

- `Num 8` / `Num 5` changes X.
- `Num 6` / `Num 4` changes Y.
- `Num 9` / `Num 3` changes Z.

For mouse wheel scaling, hold `X`, `Z`, or both.

## Mode Keys

Some keys are held to temporarily change what the increase/decrease controls do.

| Hold | Mode | Use it for |
|------|------|------------|
| `;` | Spacing | Adding or removing gaps |
| `I` | Steps | Raising each row or column |
| `Y` | Stagger | Offsetting rows or layers |
| `,` | Rotation | Making a horizontal arc |
| `U` | Recipe | Choosing or clearing a recipe |

While holding one of these modes, use `Num 8`, `Num 5`, or mouse wheel to adjust the value. Press `Num 0` to cycle which axis or option the mode is editing.

## Double-Tap Num 0

Double-tapping `Num 0` with no mode key held toggles Smart Auto-Connect and Extend for the current session. This is useful when Smart! is trying to help but you want one normal placement.

## Smart Walking

[Smart Walking](Smart-Walking) lays one connected run that turns corners and climbs slopes. There are no new keybinds — it reuses the scaling controls, applied to the active leading segment.

Hold a stackable conveyor pole or pipeline support, press `K` to open the Smart Panel, then click the "Smart Walking" button (it only shows for buildables that can be walked).

| Control | What it does |
|---------|--------------|
| Mouse wheel, `Num 8` / `Num 5`, or Scale-X | Advance the run (wheel up or `Num 8`), or back up (wheel down or `Num 5`) |
| Hold `,` | Turn the corner |
| Hold `;` | Set the gap to the next pole |
| Hold `I` | Raise the run for a slope |
| Hold `Y` | Shift the segment sideways |
| `K` | Open the segment panel |
| `Left Mouse` | Commit the whole run |
| `Escape` | Cancel the run |

Advancing reuses Scale-X but also responds to a bare mouse wheel in walk mode (no need to hold `X` as you would for grid scaling); turn, gap, rise, and shift reuse the Rotation, Spacing, Steps, and Stagger modes. Only the active segment moves while the rest of the run stays locked, and you stay free to move the whole time.
