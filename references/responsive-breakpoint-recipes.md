# Responsive Breakpoint Recipes

## Start with structure, not device labels

The primary breakpoint decision is what the player can still do with the available space. Device classes are useful signals, but viewport ratio, safe areas, and input method also matter.

## Common reflow recipes

### Grid
- Wide: 4–6 cards per row when cards remain readable.
- Standard: 3–4 cards.
- Narrow: 1–2 cards.
These are example ranges, not fixed rules. Prefer a stable card minimum size over forcing too many columns.

### Details panel
- Wide: persistent side panel.
- Standard: narrower panel or overlay.
- Narrow: bottom sheet or separate details page.

### Navigation
- Wide: labelled tabs or side navigation.
- Narrow: compact tabs or a menu sheet.
Never make important navigation accessible only through hover.

### HUD
- Wide: labels and values.
- Narrow: essential values, concise labels, and fewer persistent elements.
Move low-priority detail into a pause or status panel rather than shrinking everything.

## Safe area and inset decisions

For each ScreenGui, identify whether it contains:
- Interactive content that must avoid Roblox core UI and device cutouts.
- Decorative full-screen background content.
- A mixture that should be split across ScreenGuis with different inset rules.

The default CoreUISafeInsets protects content from Roblox core UI. DeviceSafeInsets may be useful when reclaiming screen area while still respecting device cutouts. None is a deliberate edge-to-edge choice, not a generic alignment fix. Verify current API semantics before changing.

## Test extremes
Test the smallest and widest supported screens, the narrowest aspect ratio, long translated labels, full inventories, empty lists, and the game while Roblox core UI is visible.
