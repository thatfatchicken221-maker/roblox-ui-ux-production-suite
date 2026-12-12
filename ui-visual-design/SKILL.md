---
name: ui-visual-design
description: Plan and design polished Roblox game interfaces with strong visual hierarchy, coherent art direction, typography, colour, spacing, component styling, and reference accuracy. Use when creating or redesigning menus, HUDs, shops, inventories, settings, popups, or other game UI.
---

# UI Visual Design — V1.1

## Mission

Create interfaces that look intentional, legible, distinctive, and appropriate to the game. Design the information system before decorating it. A visually attractive screen is not successful if players cannot understand what matters or what to do next.

## Start with a design brief

Before proposing a layout, identify:

- Game genre, audience, tone, and camera perspective.
- The player's current activity and the most important information at that moment.
- Required screens, panels, popups, HUD elements, and navigation relationships.
- Supported platforms and input methods.
- Any supplied visual references, existing brand assets, fonts, icons, or colour rules.
- What must remain unchanged in the existing project.

When a reference image is provided, separate evidence from interpretation. Record its layout, relative proportions, alignment, typography style, colour roles, spacing rhythm, icon style, and information density. Do not copy unrelated game branding, logos, names, or proprietary artwork. Match the design language and layout requirements, not another game's identity.

## Visual hierarchy workflow

1. List all information and actions on the screen.
2. Rank each by urgency, frequency, and consequence.
3. Define one primary action, a small number of secondary actions, and clearly de-emphasised tertiary information.
4. Group related items into panels or sections.
5. Use alignment, scale, spacing, contrast, and position to communicate hierarchy.
6. Check the screen at its intended gameplay distance and at a smaller device size.

A player should be able to answer quickly: Where am I? What matters? What can I do? What happens next?

## Design-system rules

Create reusable tokens before styling individual screens:

- **Colour roles:** background, surface, elevated surface, primary text, secondary text, accent, success, warning, danger, disabled, and focus.
- **Spacing scale:** choose a small consistent scale (for example 4, 8, 12, 16, 24, 32) and use it deliberately.
- **Type scale:** define display, heading, body, caption, and button roles. Keep body and action text comfortably readable.
- **Shape language:** define corner radius, border thickness, shadow depth, and divider treatment.
- **Component states:** default, hover, pressed, selected, disabled, loading, and focused.

Use shared tokens or a central Theme ModuleScript where practical. Avoid scattering arbitrary RGB values, font sizes, corner radii, and padding values across unrelated components.

### Example: shared visual tokens in Luau

Place this ModuleScript somewhere accessible to the client UI, such as a UI package folder in ReplicatedStorage.

~~~lua
--!strict
local Theme = {}

Theme.Colors = {
    Background = Color3.fromRGB(13, 16, 22),
    Surface = Color3.fromRGB(25, 30, 40),
    SurfaceRaised = Color3.fromRGB(35, 42, 55),
    TextPrimary = Color3.fromRGB(245, 247, 250),
    TextSecondary = Color3.fromRGB(169, 179, 194),
    Accent = Color3.fromRGB(95, 145, 255),
    Success = Color3.fromRGB(73, 190, 130),
    Warning = Color3.fromRGB(242, 185, 75),
    Danger = Color3.fromRGB(232, 92, 100),
}

Theme.Spacing = {
    XS = 4,
    SM = 8,
    MD = 12,
    LG = 16,
    XL = 24,
    XXL = 32,
}

Theme.Type = {
    Display = 36,
    Heading = 26,
    Subheading = 20,
    Body = 16,
    Caption = 13,
    Button = 16,
}

return Theme
~~~

Use the example as a starting point only. Tune the palette and type scale to the game's art direction and test legibility on real devices.

## Composition and typography

- Prefer clear alignment edges and consistent margins over scattered floating elements.
- Use whitespace to separate groups; do not fill every empty area with decoration.
- Limit the number of competing accent colours.
- Use a typeface that fits the tone but keeps key text readable.
- Avoid long all-caps paragraphs, excessive outlines, tiny captions, and decorative fonts for instructions.
- Keep text labels concise. Pair icons with labels when their meaning is not universally obvious.
- Preserve room for localisation; translated strings can be longer than English.

## Roblox-specific visual considerations

- Roblox interfaces appear on different screen sizes and aspect ratios. Design a hierarchy that can reflow or collapse, not merely shrink.
- Account for Roblox core UI and device safe areas. Keep essential actions away from screen edges and common obstruction zones.
- Use UIStroke, UICorner, UIPadding, and layout objects with restraint and consistency.
- Treat image assets as part of the design system: use consistent icon weight, corner treatment, and visual quality. Do not invent asset IDs or imply that an asset belongs to the project when it has not been supplied.
- Ensure UI text remains readable over bright, dark, or changing 3D backgrounds.

## Anti-generic quality bar

Avoid the common signs of a generic generated interface:

- Random gradients, glows, outlines, particles, and glass panels without a clear purpose.
- Decorative labels that do not communicate real game information.
- Placeholder text or invented logos left in the finished design.
- Every button having the same visual priority.
- Repeated cards with no meaningful content distinction.
- Inconsistent icon styles, spacing, or typography.

Use effects only when they improve hierarchy, state feedback, or the game's visual identity.

## Required design handoff

For each screen, provide:

1. Screen purpose and primary player task.
2. Layout map with hierarchy and grouping.
3. Design tokens used.
4. Component inventory and states.
5. Required text and image assets.
6. Responsive behaviour notes.
7. Open questions and assumptions.

## Reference library workflow

Use these companion guides before inventing a layout:
- ../references/screen-layout-patterns.md for main menu, HUD, inventory, shop, settings, modal, and toast compositions.
- ../references/typography-iconography-reference.md for type roles, icon semantics, labels, and visual rhythm.
- ../references/inventory-and-shop-patterns.md for item browsing and purchasing.

Select a pattern, explain why it fits the player's task, and adapt it to the supplied reference and game's identity. Do not copy a blueprint as a fixed template. When the user supplies a screenshot, use the analysis worksheet in ../references/README.md and separate visible evidence from assumptions.

## Final review checklist

- The primary action is visually obvious.
- Text, icons, and controls are readable at actual play size.
- Visual language is consistent across screens.
- Important information is not hidden by decoration.
- The design supports the game's identity rather than looking like a generic template.
- All reference-derived assumptions are identified and reviewed.
