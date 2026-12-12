# Responsive Layouts and Safe Areas

Roblox experiences run on different screens and input methods. A design should adapt its information structure instead of simply scaling every element down.

## Responsive behaviour matrix

| Region | Wide desktop | Tablet | Phone |
|---|---|---|---|
| Main navigation | Full labels | Compact labels/icons | Tabs or menu sheet |
| Item grid | More columns | Fewer columns | One/two columns |
| Detail panel | Persistent side panel | Narrow side panel or overlay | Bottom sheet or detail page |
| HUD text | Labels and values | Short labels | Essential values and clear icons |
| Secondary actions | Visible | Grouped | Overflow/collapsible area |

This is a starting matrix. Actual behaviour depends on the game, orientation, and player task.

## Reflow rules
1. Keep the primary task visible.
2. Reduce secondary columns before shrinking text.
3. Collapse low-frequency controls into a discoverable panel.
4. Move item detail into a sheet or page when a side panel no longer fits.
5. Preserve clear close/back behaviour.
6. Keep touch targets separated and reachable.
7. Test long labels, player names, and translated strings.

## Roblox safe-area checklist
- Choose ScreenGui.ScreenInsets deliberately for each ScreenGui.
- Keep important controls clear of Roblox top bar and device cutouts.
- Do not set ScreenInsets to None for ordinary interactive content without a deliberate reason.
- Full-screen decorative backgrounds may need a different safe-area treatment from buttons and text.
- Verify behaviour on target devices and Studio device emulation.
- Consider Roblox core UI locations when placing a HUD.

See the current [ScreenGui API reference](https://create.roblox.com/docs/reference/engine/classes/ScreenGui) for ScreenInsets, ClipToDeviceSafeArea, and related properties.

## Input adaptation

**Mouse and keyboard:** provide hover where useful, logical keyboard navigation, and do not make hover the only way to reveal essential details.

**Touch:** increase hit areas and spacing, use clear labels, and keep actions away from cutouts and crowded control zones.

**Gamepad:** define logical selection order, show a strong focus state, and test confirm/back behaviour between tabs, cards, sliders, and dialogs.

**VR, if supported:** treat spatial comfort and readable placement as separate concerns; do not assume flat-screen cursor patterns translate well.

## Viewport test matrix
Capture and inspect wide, standard, and narrow aspect ratios; tablet landscape; phone landscape; and phone portrait if supported. Check for clipping, overlap, text truncation, reachable primary controls, safe areas, usable lists/grids, and meaningful focus order.

A single Studio preview resolution is not evidence of responsive support.
