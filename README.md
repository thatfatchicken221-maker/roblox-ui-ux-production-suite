# Roblox UI/UX Production Suite V1.1

**RBUIX V1.1 · Reference-library edition · Companion pack to Roblox Blender Production Suite V3.1**

This repository contains **exactly five Agent Skills** plus an optional Markdown reference library. It is designed for Markdown-only importers such as RoPilot. Each skill remains a folder containing one SKILL.md; Luau examples and workflows are embedded in Markdown code blocks.

## The five skills

1. **ui-visual-design** — visual direction, hierarchy, design tokens, component appearance, and reference matching.
2. **roblox-gui-engineering** — Roblox GUI structure, reusable components, Luau implementation, and safe client/server boundaries.
3. **ux-interaction-design** — screen flows, interaction states, feedback, navigation, and input behaviour.
4. **responsive-ui-systems** — adaptive layouts for desktop, mobile, tablet, and gamepad; scale, constraints, and safe-area planning.
5. **ui-polish-quality-assurance** — motion, micro-interactions, accessibility, performance, and systematic UI testing.

## What's new in V1.1

- Added an eight-document Markdown reference library under references/.
- Added original annotated blueprints for main menus, HUDs, inventories, shops, settings, modals, and toasts.
- Added dedicated HUD, inventory/shop, settings/accessibility, typography/iconography, responsive/safe-area, and component-state/motion guides.
- Updated each skill to consult relevant reference guides during design and implementation.
- Kept exactly five skill folders; reference documents are supporting material, not extra skills.
- Kept the pack Markdown-only for the RoPilot importer.

## Import

Import the five skill folders from this repository. The expected count is **five skills**. The README and references/ directory are supporting documentation and do not count as skills.

If the importer accepts a repository URL, use this repository's HTTPS URL. If it asks for individual skills, select the five folders listed above. Keep folder names unchanged. If the importer only imports each main SKILL.md, the core skill instructions remain available; import or provide the references/ directory separately when the tool supports companion Markdown files.

## Reference library

Start at references/README.md. It includes a reference index, screenshot-analysis worksheet, original layout blueprints, and official platform guidance.

## Recommended use

For a full interface task, use the five skills together. For a narrow task, use the relevant skill only. Provide a screenshot or visual reference when matching matters, and describe the game's genre, player action, supported devices, and required screens.

A useful task brief includes:
- Game genre, mood, and visual references.
- Screens required (for example: main menu, settings, inventory, shop, HUD).
- Target devices and input methods.
- Required content, states, and interactions.
- Existing Roblox hierarchy or scripts that must be preserved.
- Supplied fonts, images, icons, or colour references.

## Implementation notes

- These are instruction and reference skills, not a Roblox Studio plugin and not a guarantee of automatic Studio control.
- Code samples are Luau source embedded in Markdown. Place each snippet in the correct Script, LocalScript, or ModuleScript and test it in Studio.
- On-screen UI is generally created and controlled on the client. Server-owned game state, purchases, rewards, and permissions must still be validated by the server.
- Roblox APIs and Creator Hub guidance can change. Confirm current class properties and platform requirements during production.
- This is an independently authored skill pack, not an official Roblox, Blender, or Anthropic product.

## Official Roblox references

- [User interface overview](https://create.roblox.com/docs/ui)
- [UI and UX design](https://create.roblox.com/docs/production/game-design/ui-ux-design)
- [Adaptive design guidelines](https://create.roblox.com/docs/production/publishing/adaptive-design)
- [ScreenGui API reference](https://create.roblox.com/docs/reference/engine/classes/ScreenGui)
- [UI animation and tweens](https://create.roblox.com/docs/ui/animation)
- [HUD meter tutorial](https://create.roblox.com/docs/tutorials/use-case-tutorials/ui/create-hud-meters)
