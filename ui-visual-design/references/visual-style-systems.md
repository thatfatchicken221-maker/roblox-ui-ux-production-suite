# Visual Style Systems

This guide turns an art direction into repeatable interface rules.

## Style ingredients

Define the following before building multiple screens:

- Shape language: rounded, squared, angular, soft, mechanical, organic.
- Surface treatment: flat, layered, outlined, textured, translucent.
- Contrast: restrained, high-contrast, muted, dramatic.
- Typography: geometric, humanist, condensed, playful, editorial.
- Icon language: outline, solid, duotone, custom silhouette.
- Motion character: snappy, calm, weighty, playful, minimal.
- Density: sparse, balanced, information-rich.

Choose a small number of coherent ingredients. Avoid mixing several unrelated aesthetics.

## Translate adjectives into decisions

"Premium" might mean controlled spacing, restrained colours, consistent icon geometry, precise alignment, and subtle motion—not necessarily gold, blur, or glow.

"Dark fantasy" might mean low-saturation surfaces, a controlled warm accent, a distinctive display typeface, and restrained ornamental borders—not illegible dark text.

"Playful" might mean rounder shapes, expressive iconography, bright but limited accents, and spring-like feedback—not chaotic layout.

## Component family rules

For each family, define:
- Base height/width logic.
- Internal padding.
- Radius and border.
- Text style.
- Icon position and size.
- Primary/secondary variants.
- Hover, focus, pressed, selected, disabled, pending, and error appearance.

## Screen consistency

A main menu, shop, inventory, and settings screen should feel related even if their layouts differ. Keep shared tokens and component behaviour consistent. Introduce a special treatment only when the feature has a clear reason.

## Design-system review

Check that no colour is doing two conflicting jobs, labels share consistent type roles, spacing comes from the token scale, cards share construction logic, and state appearance is not reinvented on every screen.
