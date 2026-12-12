---
name: ui-visual-design
description: Design distinctive, production-ready Roblox interfaces using reference analysis, art direction, screen hierarchy, design tokens, typography, component states, composition patterns, and a detailed implementation handoff.
---

# UI Visual Design — V2.0

## Mission

Translate the game's identity and player task into a deliberate visual system. The result should feel made for the game, not like a generic generated template.

A successful screen communicates key information immediately, makes the next action obvious, and expresses the game's identity without sacrificing readability.

## Production workflow

1. Gather the game brief, player task, platforms, required screens, references, and existing UI constraints.
2. Analyse references and separate observed evidence from assumptions.
3. Rank information by urgency, frequency, and consequence.
4. Choose a screen composition suited to the task.
5. Define reusable visual tokens before individual components.
6. Specify component roles and states.
7. Review at gameplay size and small viewport size.
8. Deliver a buildable screen specification to GUI Engineering.

## Reference analysis

For each supplied screenshot, record screen purpose and player task; main regions and relative proportions; alignment axes, margins, and spacing rhythm; typography roles and relative scale; colour roles; surfaces and borders; icon family and optical size; information density; visible states; responsive assumptions; and unknowns.

Separate observed evidence, reasonable inference, and unknowns. If references conflict, identify the conflict rather than silently choosing one. Recreate transferable layout and visual principles; do not copy another game's logos, characters, proprietary artwork, or unique identity.

Use the companion reference library when available, especially the screen layout, HUD, inventory/shop, typography, and screen specification guides.

## Hierarchy rules

Rank every element by urgency, frequency, and consequence if missed. Establish one primary focus, a few secondary elements, and clearly quieter metadata.

Use position, size, weight, spacing, contrast, and grouping to communicate priority. Avoid making every card, label, badge, and button equally prominent.

For a typical menu, prioritise screen context, main content, primary action, navigation, then secondary metadata. A HUD may require a different hierarchy to keep real-time information visible without blocking play.

## Shared design tokens

Create semantic tokens before styling screens. Example Theme ModuleScript:

~~~lua
--!strict
local Theme = {}

Theme.Color = {
    Background = Color3.fromRGB(12, 15, 21),
    Surface = Color3.fromRGB(23, 28, 37),
    SurfaceRaised = Color3.fromRGB(34, 41, 53),
    Border = Color3.fromRGB(65, 76, 94),
    Text = Color3.fromRGB(244, 247, 252),
    TextMuted = Color3.fromRGB(165, 176, 192),
    Accent = Color3.fromRGB(103, 151, 255),
    Positive = Color3.fromRGB(79, 190, 132),
    Caution = Color3.fromRGB(241, 183, 76),
    Negative = Color3.fromRGB(229, 91, 101),
}

Theme.Space = {
    XXS = 2,
    XS = 4,
    SM = 8,
    MD = 12,
    LG = 16,
    XL = 24,
    XXL = 32,
}

Theme.Type = {
    Display = 36,
    Title = 28,
    Heading = 22,
    Body = 16,
    Label = 14,
    Caption = 12,
    Button = 16,
}

Theme.Radius = {
    Small = 6,
    Medium = 10,
    Large = 16,
}

return Theme
~~~

These are starting values, not universal requirements. Adapt them to the art direction and validate on supported devices.

Token requirements: semantic colour roles; consistent spacing; type roles; limited shape/border/shadow system; component states; no arbitrary near-duplicate values scattered across screens.

## Screen composition recipes

**Main menu:** one dominant Play action, clear identity, supporting hero art, quieter secondary navigation, reachable settings/profile, uncluttered background.

**HUD:** only active-play information, clear gameplay focal area, grouped resources, reachable action controls, temporary alerts that do not become permanent clutter.

**Inventory:** search and filters near the collection, consistent card dimensions, selected-item detail, distinct owned/equipped/locked/new states.

**Shop:** clear item identity, contents, cost, ownership, availability, and purchase state. Do not imply a purchase succeeded until the server confirms it.

**Settings:** logical categories, toggles for binary choices, sliders for continuous values, visible values, clear reset scope, discoverable accessibility options.

## Typography and iconography

Use one primary type family and a second only if it adds a real role. Use size and weight before decorative outlines. Keep instructions and prices readable. Avoid long all-caps text and tiny metadata. Use clear action verbs. Keep icon family, stroke, fill, and optical sizing consistent. Pair unfamiliar icons with labels. Do not use emoji as production icons unless it is a deliberate art direction choice.

## Anti-generic visual quality

Reject random neon glows, gradients, glass panels, particles, outlines, fake statistics, unexplained badges, placeholder icons, invented logos, excessive nested cards, and animations without purpose.

For each effect, state whether it supports hierarchy, affordance, state, atmosphere, or feedback. Remove it when it serves none of these.

## Buildable screen handoff

Specify screen purpose/player task; layout map and relative proportions; hierarchy; component inventory/content; tokens/type roles; states; navigation entry/exit/back; target devices/responsive changes; required real assets and missing assets; observed facts, assumptions, and open questions.

## Skill-local reference files

These files are bundled inside this skill's own references folder so the importer can associate them directly with UI Visual Design:
- [Screen layout patterns](references/screen-layout-patterns.md)
- [Typography and iconography](references/typography-iconography-reference.md)

Use them during reference analysis and screen composition. The repository-level references folder remains the shared master library.

## Acceptance checklist

Primary focus is obvious; visual identity fits the game; text and icons have real meaning; controls are legible at actual play size; states are defined; screen adapts to narrow sizes; references were analysed rather than copied; handoff is specific enough to build.
