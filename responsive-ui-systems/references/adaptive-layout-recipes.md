# Adaptive Layout Recipes — V3.1

Responsive Roblox UI should change its information structure when space becomes constrained. A smaller screen is not simply a smaller desktop screen.

## Choose modes by available space

Use content fit as the decision:
- **Wide:** enough room for navigation, content, and persistent details.
- **Standard:** content remains readable, but secondary regions may narrow.
- **Compact:** only the core task and essential actions stay visible.
- **Minimal HUD:** gameplay visibility and touch-control zones take priority.

Device categories can guide testing, but the actual viewport, aspect ratio, safe area, text preference, and input method determine the layout.

## Recipe 1 — Inventory

| Mode | Recommended structure |
|---|---|
| Wide | Filters + multi-column grid + persistent details panel |
| Standard | Fewer grid columns + narrower details panel |
| Compact | One/two readable columns + details sheet or separate detail page |
| Minimal | Avoid showing a dense inventory over active gameplay unless required |

Do not shrink item names to preserve desktop column count. Reduce columns first.

## Recipe 2 — Shop

| Mode | Recommended structure |
|---|---|
| Wide | Item preview beside offer details and purchase action |
| Standard | Smaller preview with stacked metadata |
| Compact | Preview above details; purchase action remains easy to reach |
| Minimal | Use a focused offer page rather than compressing all offers onto one screen |

Price, contents, availability, and the primary purchase action must remain together and readable.

## Recipe 3 — Navigation

| Mode | Recommended structure |
|---|---|
| Wide | Labelled tabs or side navigation |
| Standard | Compact labelled tabs |
| Compact | Short labels or a menu sheet |
| Any touch mode | No important destination available only through hover |

Always show the current destination and maintain a predictable back route.

## Recipe 4 — HUD

| Mode | Recommended structure |
|---|---|
| Wide | Useful labels plus values |
| Standard | Short labels and values |
| Compact | Essential values, concise labels, limited secondary detail |
| Minimal | Keep the gameplay view and touch controls unobstructed |

Do not remove critical state just because the viewport is small. Move secondary detail to a pause/status view.

## Recipe 5 — Settings

| Mode | Recommended structure |
|---|---|
| Wide | Category navigation and aligned settings rows |
| Standard | Narrower category rail or tabs |
| Compact | Stacked categories and controls |
| Long text | Allow rows and descriptions to grow vertically |

Do not clip player-facing explanations to preserve a fixed row height.

## Responsive decision sequence

1. List the content and controls required for the task.
2. Identify the minimum readable size of each essential element.
3. Identify regions that can move, collapse, or become a separate page.
4. Choose a layout mode based on whether the essential content fits.
5. Preserve primary action visibility and predictable close/back behaviour.
6. Check Roblox core UI and device safe areas.
7. Test long names, localisation, and larger preferred text sizes.
8. Verify mouse, touch, keyboard, and gamepad paths that the experience supports.

## Safe-area design

Separate decorative full-screen art from interactive content when they need different inset behaviour. Choose ScreenGui inset settings deliberately. Important interactive controls should not be hidden behind core UI or device cutouts. Do not set ScreenInsets to None merely to align a panel to the screen edge; validate the actual device and intended edge-to-edge behaviour.

## Text growth and overflow

- Prefer wrapping and content-aware growth for player-generated or translated text.
- Avoid fixed-height containers that clip essential labels.
- Use minimum/maximum constraints when they preserve readability.
- Do not rely on TextScaled as a universal text-size preference solution.
- Test the longest realistic item name, username, translated label, and description.
- Keep the main action visible while text expands.

## Reflow acceptance tests

- Smallest supported viewport.
- Widest supported aspect ratio.
- Portrait and landscape if supported.
- Roblox core UI visible.
- Longest realistic text.
- Largest supported player text-size preference.
- Full list, empty list, and no-results state.
- Touch target separation and reachability.
- Keyboard/gamepad focus order where supported.

A layout is responsive only when the intended task remains usable, not merely when nothing is technically clipped.
