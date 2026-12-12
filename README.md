# Roblox UI/UX Production Suite V3.1

**RBUIX V3.1 · Production workflow edition · Companion pack to Roblox Blender Production Suite V3.1**

This repository contains **exactly five Agent Skills** plus a companion Markdown reference library. It is designed for Markdown-only importers such as RoPilot. Each skill has one SKILL.md with embedded Luau examples and five skill-local Markdown references. Shared master references are also available under the root references folder.

## The five skills

1. **ui-visual-design** — reference evidence, visual direction, design tokens, screen hierarchy, and production-ready design handoff.
2. **roblox-gui-engineering** — Explorer architecture, native layouts, component contracts, screen controllers, data-driven lists, lifecycle cleanup, and secure client/server boundaries.
3. **ux-interaction-design** — player journeys, state machines, asynchronous transactions, navigation, focus, and recovery flows.
4. **responsive-ui-systems** — display classes, viewport/text adaptation, safe areas, reflow, and device/input testing.
5. **ui-polish-quality-assurance** — component states, TweenService ownership, cleanup, accessibility, performance, regression, and release gates.

## What's new in V3.1

- Expanded all five skill files into phase-based production workflows.
- Added clear role boundaries between visual design, engineering, UX, responsive design, and QA.
- Added reusable design tokens, component contracts, screen-controller lifecycle, and cleanup patterns.
- Added explicit asynchronous request states, request correlation concepts, timeout awareness, and server-authoritative transaction rules.
- Added safer responsive handling for Roblox ScreenInsets, display classes, and player text-size preferences.
- Added better list/card architecture and stable item-ID patterns.
- Added a deeper testing and release gate that separates visual inspection from runtime verification.
- Added one high-value practical reference to each skill, bringing the skill-local total to 25.
- Each skill now has five Markdown references in its own references folder, matching the Blender pack's nested-reference structure.
- Preserved exactly five skill names/folders and Markdown-only compatibility.

## Import

Import the five skill folders from this repository. Expected count: **five skills**. The root README and shared references folder are documentation, not extra skills.

If the importer accepts a repository URL, use this repository. If it imports individual folders, select the five skill folders listed above. Each skill-local references folder contains four Markdown guides. If RoPilot only detects the main SKILL.md but also displays a reference count, verify that the four references are listed for each skill.

## V3.1 additions

- Visual Design: visual casebook with annotated composition specimens, reference-evidence rules, and a buildable handoff card.
- GUI Engineering: component implementation playbook covering ownership, layout, data boundaries, and cleanup.
- UX & Interaction: player-journey casebook covering equip, purchase, confirmation, delayed results, and recovery.
- Responsive Systems: adaptive layout recipes for inventory, shop, navigation, HUD, and settings.
- Polish & QA: release-evidence test catalogue with ten repeatable regression scenarios.

## How to use the pack

For a complete UI feature:
1. Supply the game brief and relevant screenshot references.
2. Define the player's task and supported input/device targets.
3. Produce a screen specification and visual hierarchy.
4. Plan the Explorer hierarchy, component contracts, and state flow.
5. Implement with native Roblox UI objects and modular Luau.
6. Validate safe areas, input parity, async states, and lifecycle.
7. Test the actual result in Roblox Studio using the QA references.

For narrow tasks, invoke only the relevant skill. Preserve existing working project structure unless a refactor is needed.

## Reference library

Start at references/README.md. It contains the shared master index. Each skill also contains its own references folder with five task-specific documents.

## Implementation and verification notes

- These are Agent Skills and technical references, not a Roblox Studio plugin and not a guarantee of automatic Studio control.
- Luau samples are source snippets embedded in Markdown. Adapt instance paths to the actual Explorer hierarchy before running.
- Client UI handles presentation/input. The server must validate purchases, currency, item grants, ownership, rewards, and permissions.
- A successful import or generated code block is not proof of runtime correctness. Test each feature in Roblox Studio Play mode and on supported devices.
- Roblox APIs can change. Verify current Creator Hub specifications before production use.
- This independently authored pack is not an official Roblox, Blender, or Anthropic product.

## Official Roblox Creator Hub references

- [User interface overview](https://create.roblox.com/docs/ui)
- [UI and UX design](https://create.roblox.com/docs/production/game-design/ui-ux-design)
- [Adaptive design](https://create.roblox.com/docs/production/publishing/adaptive-design)
- [ScreenGui API](https://create.roblox.com/docs/reference/engine/classes/ScreenGui)
- [GuiButton API](https://create.roblox.com/docs/reference/engine/classes/GuiButton)
- [GuiService API](https://create.roblox.com/docs/reference/engine/classes/GuiService)
- [Remote events and callbacks](https://create.roblox.com/docs/scripting/events/remote)
- [UI animation and tweens](https://create.roblox.com/docs/ui/animation)
- [HUD meter tutorial](https://create.roblox.com/docs/tutorials/use-case-tutorials/ui/create-hud-meters)
