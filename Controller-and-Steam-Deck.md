# Controller & Steam Deck (Experimental)

> ⚠️ **Experimental / community-contributed.** Smart! was built for keyboard + mouse and has no
> official controller support. There's no in-game controller binding for Smart! actions — instead
> you map them with **Steam Input** (Steam's per-game controller layout editor). Nothing here
> touches the mod's code; it's all Steam configuration. Feedback and better layouts are very
> welcome in the [Discord](https://discord.gg/SgXY4CwXYw) #help channel.

## Why this works with no conflicts

Base-game Satisfactory build mode only uses the **face buttons, triggers, D-pad, and sticks**. It
leaves the Steam Deck's most useful surfaces **completely free**: both **trackpads**, all four
**back paddles** (L4/L5/R4/R5), and **gyro**. Put every Smart! bind on those unused surfaces and
leave the native buttons alone, and Smart! adds **zero conflict** with normal building and movement.

> If you ever see native controller actions "break" after setting this up, it's almost always
> because a *native* button got remapped in Steam Input — not the mod. Keep ABXY / triggers / D-pad
> on their defaults and only add Smart! binds to the trackpads, paddles, and gyro.

## The single most important binding: the Smart Panel

The highest-leverage thing you can do is bind **one button to the Smart Panel** (default key `K`).
The Panel is a full on-screen form you navigate with the stick + `A`, and it exposes **every** Smart!
feature — all scaling axes, spacing, steps, stagger, rotation, recipe, restore, and toggles — with
**no key-holding at all**. If you do nothing else, this alone makes Smart! usable on a controller.

## Recommended Steam Deck layout

| Surface | Smart! binding |
|---|---|
| **R5** (back paddle) | **Smart Panel** — keyboard `K` (full feature access) |
| **L4** (hold) | X-axis modifier — hold keyboard `X` |
| **L5** (hold) | Y-axis modifier — hold keyboard `Z` |
| **L4 + L5** (hold both) | Z-axis — `X`+`Z` together |
| **R4** (hold) | Bulk dismantle — hold `Left Ctrl` |
| **Right trackpad — swipe** | Mouse-wheel emulation → adjusts the held axis / active mode (and vanilla rotate when no mode is active) |
| **Left trackpad — radial** | The numpad: `Num 8`/`Num 5` (X ±), `Num 6`/`Num 4` (Y ±), `Num 9`/`Num 3` (Z ±), `Num 0` (cycle axis), `Num 1` (toggle arrows) |
| **Right trackpad — click** | *(optional)* "Smart Modes" radial: `;` `I` `Y` `,` `U` — see the note below |
| **Gyro** *(optional)* | Mouse aim for fine build-gun pointing |

With just the paddles + two trackpads, you get: all discrete scaling (left-pad radial), continuous
scaling (paddle + right-pad wheel), axis cycling, arrow toggle, bulk dismantle, and — via the Panel
on R5 — literally everything else. Native movement/build controls stay on the normal buttons.

## Step-by-step setup (Steam Input)

1. In Steam, select Satisfactory → **⚙ (Controller Settings)** → **Edit Layout**.
2. Start from the built-in **Gamepad** template so native build controls are preserved.
3. Turn on **Back Grip Buttons** for the build action set.
4. Assign the paddles: **R5** → `K`; **L4** → `X` (hold); **L5** → `Z` (hold); **R4** → `Left Ctrl`
   (hold). (L4 + L5 pressed together naturally sends `X`+`Z` = the Z axis.)
5. **Left trackpad** → add a **Radial Menu**, 8 items, bound to `Num 8`, `Num 5`, `Num 6`, `Num 4`,
   `Num 9`, `Num 3`, `Num 0`, `Num 1`. Label them X+, X−, Y+, Y−, Z+, Z−, Cycle Axis, Arrows.
6. **Right trackpad** → set the **touch** behavior to **Mouse Wheel** (this drives live scaling and
   value changes). Optionally set the **click** behavior to a second radial for modes (see below).
7. *(Optional)* set **Gyro** to "As Mouse", gated behind a button or trackpad touch, for fine aim.
8. **Save**, and if you like, **Export/Publish** it as a community layout so others can grab it.

## Working with transform modes today

Smart!'s transform **modes** — Spacing (`;`), Steps (`I`), Stagger (`Y`), Rotation (`,`),
Recipe (`U`) — are **hold-to-activate**. A Steam Input radial selection is a momentary *tap*, so a
radial can't cleanly "hold" a mode. Two good options on the current version:

- **Recommended:** change modes from the **Smart Panel** (R5 → `K`). No holding required, and every
  mode + value is right there. Use the left-pad numpad radial and right-pad wheel for the live
  scaling once you've set the mode.
- **Advanced:** map the mode keys to paddles/holds you physically keep pressed while you scroll —
  workable, but fiddly.

A planned enhancement, **[optional tap-to-toggle modes (issue #482)](https://github.com/majormer/SmartFoundations/issues/482)**,
would let a single tap latch a mode on/off — which makes a live "Smart Modes" radial feel fully
native. It has **no committed timeline**; the layout above is fully usable without it.

## Steam Controller (original) variant

The original Steam Controller has only **two** grip paddles, one stick, and two trackpads (the left
one clickable), so it leans harder on the Panel:

- **Left grip** → `X` (axis modifier)  •  **Right grip** → `K` (Smart Panel)
- **Left trackpad (click radial)** → the numpad numbers radial (as above)
- **Right trackpad** → mouse wheel (live adjust) — it's already the "mouse" pad
- Use a **Mode Shift** (hold left grip) to expose a second radial for the mode keys + `Left Ctrl`
  dismantle

## Credits

The community pioneered this — big thanks to **BartekS**, whose `Smart! combos` Steam layout and
experimentation shaped the mapping above, and to **The teacher** for pushing on big-factory Deck
play. If you build a better layout, please share it in #help.
