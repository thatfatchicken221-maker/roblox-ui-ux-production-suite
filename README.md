# Roblox UI/UX Production Suite V1.0

**RBUIX V1.0 · Separate companion pack to Roblox Blender Production Suite V3.1**

This repository contains **exactly five Agent Skills**. It is designed for Markdown-only importers such as RoPilot. Each skill is a folder containing one SKILL.md; Luau examples and reusable workflows are embedded in Markdown code blocks. There are no separate script, image, or binary files for the importer to omit.

## The five skills

1. **ui-visual-design** — visual direction, hierarchy, design tokens, component appearance, and reference matching.
2. **roblox-gui-engineering** — Roblox GUI structure, reusable components, Luau implementation, and safe client/server boundaries.
3. **ux-interaction-design** — screen flows, interaction states, feedback, navigation, and input behaviour.
4. **responsive-ui-systems** — adaptive layouts for desktop, mobile, tablet, and gamepad; scale, constraints, and safe-area planning.
5. **ui-polish-quality-assurance** — motion, micro-interactions, accessibility, performance, and systematic UI testing.

## Import

Import the five skill folders from this repository. The importer should detect **five skills**. The README is documentation and does not count as a skill.

If the importer accepts a repository URL, use this repository's HTTPS URL. If it asks for individual skills, select the five folders listed above. Keep the folder names unchanged.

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
- [Size modifiers and constraints](https://create.roblox.com/docs/ui/size-modifiers)
- [UI animation and tweens](https://create.roblox.com/docs/ui/animation)
- [Cross-platform development](https://create.roblox.com/docs/projects/cross-platform)
