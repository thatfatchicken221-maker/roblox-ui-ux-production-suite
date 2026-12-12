# Roblox UI/UX Production Suite V2.0

**RBUIX V2.0 · Production-system edition · Companion pack to Roblox Blender Production Suite V3.1**

This repository contains **exactly five Agent Skills** plus a companion Markdown reference library. It is designed for Markdown-only importers such as RoPilot. Each skill remains a folder with one SKILL.md; Luau examples, workflows, component contracts, and validation procedures are embedded in Markdown.

## The five skills

1. **ui-visual-design** — reference analysis, art direction, screen hierarchy, design tokens, typography, and production handoff.
2. **roblox-gui-engineering** — UI architecture, native layouts, reusable components, data-driven lists, Luau controllers, and client/server boundaries.
3. **ux-interaction-design** — player journeys, screen flows, state machines, feedback, navigation, and input behaviour.
4. **responsive-ui-systems** — responsive reflow, safe areas, display classes, constraints, and cross-device input.
5. **ui-polish-quality-assurance** — motion systems, lifecycle cleanup, accessibility, performance, visual regression, and Studio QA.

## What's new in V2.0

- Rebuilt all five skill workflows around real production stages.
- Added component contracts and modular Explorer architecture.
- Added design tokens, screen specifications, state models, and responsive reflow rules.
- Added clearer client/server security boundaries for purchases, rewards, and inventory actions.
- Added fuller Luau examples and lifecycle guidance.
- Expanded the companion library with architecture blueprints, reusable component patterns, state machines, data-driven UI, input/gamepad guidance, motion recipes, breakpoint recipes, screen specs, and a Studio QA matrix.
- Kept exactly five skill IDs and folder names stable.
- Kept all skill instructions and reference documents Markdown-only.
- Added two skill-local Markdown reference files inside each skill's own references/ folder, matching the Blender pack's import structure. The shared root reference library remains available as a master index.

## Import

Import the five skill folders from this repository. The expected count is **five skills**. The root README and references folder are supporting documentation, not additional skills.

If the importer supports a repository-level import, use this repository URL. If it imports individual folders only, select the five folders listed above. If it can also include companion Markdown documentation, include the references folder. The core SKILL.md files contain the essential workflows even if the importer does not bring in the companion reference files.

## How to use the pack

For a complete screen or feature, use all five skills together:
1. Define the player task and visual direction.
2. Produce a screen specification and reference analysis.
3. Plan the Explorer hierarchy, component contracts, and state flow.
4. Implement the UI using native Roblox UI objects and Luau.
5. Adapt the layout and input behaviour to supported devices.
6. Validate in Roblox Studio using the QA matrix.

For a narrow task, invoke only the relevant skill. Provide screenshots, game references, existing hierarchy, target devices, and the exact desired player flow whenever available.

## Reference library

Start at references/README.md. The companion docs contain original annotated layout blueprints and production checklists. They are design patterns and written references, not a downloadable gallery of copyrighted game screenshots.

## Important implementation notes

- These are Agent Skill instructions and reference documents, not a Roblox Studio plugin and not a guarantee of automatic Studio control.
- Luau examples are source snippets embedded in Markdown. Place them in the correct Script, LocalScript, or ModuleScript and adapt their paths to the actual Explorer hierarchy.
- Client UI handles presentation and input. The server remains authoritative for purchases, currency, item grants, ownership, rewards, and permissions.
- A code example or successful import is not proof of runtime correctness. Test each feature in Roblox Studio Play mode and on the intended devices.
- Roblox APIs and Creator Hub guidance can change. Verify current properties and platform requirements before production use.
- This independently authored pack is not an official Roblox, Blender, or Anthropic product.

## Current Roblox Creator Hub references

- [User interface overview](https://create.roblox.com/docs/ui)
- [UI and UX design](https://create.roblox.com/docs/production/game-design/ui-ux-design)
- [Adaptive design guidelines](https://create.roblox.com/docs/production/publishing/adaptive-design)
- [ScreenGui API reference](https://create.roblox.com/docs/reference/engine/classes/ScreenGui)
- [GuiObject API reference](https://create.roblox.com/docs/reference/engine/classes/GuiObject)
- [Size modifiers and constraints](https://create.roblox.com/docs/ui/size-modifiers)
- [UI animation and tweens](https://create.roblox.com/docs/ui/animation)
- [GuiService API reference](https://create.roblox.com/docs/reference/engine/classes/GuiService)
- [HUD meter tutorial](https://create.roblox.com/docs/tutorials/use-case-tutorials/ui/create-hud-meters)
