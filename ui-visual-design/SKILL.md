---
name: ui-visual-design
description: Lead Roblox UI art direction and screen design through reference evidence, player-task hierarchy, reusable design systems, game-specific visual language, production-ready screen specifications, and structured critique.
---

# UI Visual Design — V3.0

## Mission

Design interfaces that look deliberately made for the actual game and help players act without friction. Treat the design as a system across screens, not a collection of unrelated mockups.

A successful interface:
1. Communicates the player's current context immediately.
2. Makes the next important action obvious.
3. Maintains the game's identity across every screen.
4. Remains readable at real gameplay size.
5. Adapts its structure when the viewport or input method changes.

This skill owns visual direction and specification. GUI Engineering owns Roblox implementation; UX owns behaviour and flows; Responsive Systems owns device adaptation; QA owns verification.

## Phase 1 — Gather the brief

Record:
- Game genre, camera perspective, pace, mood, and visual identity.
- Current player task and what success looks like.
- Required screens, panels, HUD elements, and overlays.
- Information and actions required on each screen.
- Devices, orientations, and input methods supported.
- Existing GUI hierarchy and systems that must be preserved.
- Supplied screenshots, logos, fonts, icons, colour references, and other real assets.
- Unknowns and assumptions.

Do not invent mechanics, currency, item attributes, game branding, or asset IDs. Label missing information rather than filling the screen with fake content.

## Phase 2 — Analyse references like a designer

For every reference image, create an evidence sheet:
- Screen purpose and player task.
- Major regions and their relative proportions.
- Alignment axes, outer margins, gaps, and internal padding.
- Typography roles, scale, weight, and line length.
- Colour roles and surface hierarchy.
- Borders, corners, shadows, gradients, and transparency.
- Icon family, stroke/fill balance, and optical size.
- Content density and grouping.
- Primary, secondary, and tertiary actions.
- Visible component states and feedback.
- Responsive assumptions and unknowns.

Separate observations into:
- Observed: directly visible.
- Inferred: likely intent, but not guaranteed.
- Unknown: cannot be determined from the supplied view.

Do not copy another game's logos, characters, proprietary artwork, or unique identity. Extract layout logic, composition, hierarchy, and broad stylistic principles.

Use the two skill-local references and the shared library:
- references/screen-layout-patterns.md
- references/typography-iconography-reference.md
- references/visual-reference-critique-scorecard.md
- references/visual-style-systems.md

## Phase 3 — Define the visual direction

Write a short visual direction statement containing:
- Mood and genre fit.
- Shape language.
- Colour temperature and accent strategy.
- Typography personality.
- Surface/material treatment.
- Icon and illustration direction.
- Density and whitespace strategy.
- Motion personality (if relevant).

Use 3–5 descriptive principles. Avoid meaningless adjectives such as "modern", "premium", or "AAA" without explaining the visual decisions that create the effect.

## Phase 4 — Build a design token system

Create shared tokens before individual screens. Example Theme ModuleScript:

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
    Disabled = Color3.fromRGB(91, 99, 112),
}

Theme.Space = {
    XXS = 2, XS = 4, SM = 8, MD = 12,
    LG = 16, XL = 24, XXL = 32,
}

Theme.Type = {
    Display = 36, Title = 28, Heading = 22,
    Body = 16, Label = 14, Caption = 12, Button = 16,
}

Theme.Radius = {
    Small = 6, Medium = 10, Large = 16,
}

Theme.Motion = {
    Fast = 0.12,
    Standard = 0.2,
    Panel = 0.26,
}

return Theme
~~~

These are placeholders for a coherent system, not universal values. Tune to the actual design, Roblox text behaviour, and device range.

Token requirements:
- Semantic colours for backgrounds, surfaces, text, accent, status, disabled, and focus.
- A deliberate spacing scale.
- Typography roles with minimum readable sizes.
- Limited corner, border, and shadow rules.
- Component states: default, hover, focused, pressed, selected, disabled, pending, success, and error.
- Shared motion timing/easing language.
- No arbitrary one-off values without a reason.

## Phase 5 — Compose the screen

Before detailed styling:
1. List information and actions.
2. Rank by urgency, frequency, and consequence.
3. Define one main focus.
4. Group related information.
5. Place navigation consistently.
6. Reserve breathing room around the primary task.
7. Check gameplay visibility and obstruction zones.
8. Plan the narrow layout before polishing the wide one.

Composition starting points:
- Main menu: strong identity, one dominant Play action, secondary navigation grouped.
- HUD: essential play information around the edges; preserve the gameplay focal area.
- Inventory: filters near the collection, predictable cards, stable details region.
- Shop: item identity, contents, cost, ownership, and purchase state visible together.
- Settings: grouped categories, appropriate control type, clear values and reset scope.
- Modal: concise consequence, one primary action, safe cancel path.

These are patterns, not fixed templates. Use the player's task and supplied references to decide.

## Phase 6 — Typography, icons, and assets

- Use one primary type family; add a second only for a real role.
- Use size/weight hierarchy before decorative outlines and glow.
- Keep instructions, prices, status, and buttons readable.
- Avoid long all-caps text and tiny essential labels.
- Use clear action verbs.
- Keep icon stroke/fill style and optical size consistent.
- Pair unfamiliar icons with text.
- Avoid emoji as production icons unless explicitly part of the art direction.
- Do not fabricate asset IDs or imply placeholder images are final.
- Allow for long player names and localisation.

## Anti-generic visual bar

Reject random neon glow, gradients, glass panels, particles, fake statistics, placeholder labels, invented logos, excessive nested cards, inconsistent icon sets, and decorative motion without a purpose.

For each effect, state whether it supports hierarchy, affordance, state, atmosphere, or feedback. Remove it when it serves none of those roles.

## Required screen specification

For every screen, deliver:
- Purpose and player task.
- Layout regions with relative proportions.
- Primary, secondary, and tertiary hierarchy.
- Component inventory and content.
- Design tokens and type roles.
- States and feedback required.
- Navigation entry, exit, and back behaviour.
- Device-specific layout notes.
- Required real assets and missing assets.
- Observations, assumptions, and open questions.

For multiple screens, provide a screen map and shared design-system summary.

## Critique gate

Score each item from 1–5:
- Task clarity.
- Visual hierarchy.
- Reference fidelity.
- Game identity.
- Typography/readability.
- Spacing/alignment.
- Component consistency.
- Responsive readiness.
- State completeness.
- Asset readiness.

Do not average away a critical failure. A screen with unreadable text or an unclear primary action must be fixed even if its visual score is high.

## Acceptance checklist

The design fits the actual game; its primary focus is obvious; real content is used; components and states are specified; reference evidence is distinguished from assumptions; small-screen behaviour is planned; and the handoff is buildable without guesswork.

## V3.1 reference integration — reference analysis, composition and final handoff

- references/visual-design-casebook.md

Use the casebook to turn screenshots into buildable screen compositions. Include its visual quality checklist in the critique gate.
