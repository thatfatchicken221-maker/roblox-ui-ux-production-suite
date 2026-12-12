---
name: responsive-ui-systems
description: Build adaptive Roblox interfaces for desktop, mobile, tablet, different aspect ratios, and supported input methods using scale-based sizing, layout objects, safe-area planning, and UI constraints. Use whenever a UI must work across devices.
---

# Responsive UI Systems — V1.1

## Mission

Build one coherent interface system that adapts to different viewports and input methods. Do not simply shrink a desktop layout until it fits a phone. Reflow, simplify, or relocate content when the available space changes.

## Gather viewport and input requirements

Before implementation, define:

- Supported devices and orientations.
- Minimum and maximum viewport sizes to test.
- Whether mobile portrait is supported or the game requires landscape.
- Which controls are essential during active gameplay.
- Which secondary actions can move into a collapsible panel on narrow screens.
- Any Roblox core UI or device safe-area regions that must remain clear.

## Sizing strategy

- Use UDim2 scale values for relationships to the parent or viewport.
- Use offset values for controlled fixed details such as padding, border thickness, or small gaps.
- Use a mixture of scale and offset when it makes a component predictable.
- Set AnchorPoint intentionally so a panel remains attached to the expected corner or centre as the viewport changes.
- Use UIListLayout and UIGridLayout for repeated content.
- Use UIPadding for consistent internal spacing.
- Use UIAspectRatioConstraint when an object must preserve a particular ratio.
- Use UISizeConstraint to prevent important panels from becoming too small or excessively large.
- Use UITextSizeConstraint where a text element needs a defined size range.
- Use AutomaticSize and text wrapping carefully; check the final layout for clipping and unexpected growth.
- Use UIScale as a controlled scaling tool, not as a substitute for a responsive layout plan.

## Example: responsive panel with constraints

Run this from a LocalScript after creating or locating the relevant ScreenGui. It creates a centred panel with a proportional size and a maximum/minimum size. Adjust values for the actual design and test multiple devices.

~~~lua
--!strict
local Players = game:GetService("Players")
local playerGui = Players.LocalPlayer:WaitForChild("PlayerGui")
local screenGui = playerGui:WaitForChild("SettingsGui") :: ScreenGui

local panel = Instance.new("Frame")
panel.Name = "SettingsPanel"
panel.AnchorPoint = Vector2.new(0.5, 0.5)
panel.Position = UDim2.fromScale(0.5, 0.5)
panel.Size = UDim2.fromScale(0.72, 0.78)
panel.BackgroundColor3 = Color3.fromRGB(24, 29, 39)
panel.Parent = screenGui

local corner = Instance.new("UICorner")
corner.CornerRadius = UDim.new(0, 14)
corner.Parent = panel

local sizeConstraint = Instance.new("UISizeConstraint")
sizeConstraint.MinSize = Vector2.new(300, 320)
sizeConstraint.MaxSize = Vector2.new(760, 680)
sizeConstraint.Parent = panel

local padding = Instance.new("UIPadding")
padding.PaddingTop = UDim.new(0, 18)
padding.PaddingBottom = UDim.new(0, 18)
padding.PaddingLeft = UDim.new(0, 18)
padding.PaddingRight = UDim.new(0, 18)
padding.Parent = panel
~~~

The example demonstrates the sizing pattern only. Check how the minimum size behaves on the smallest supported screen. If the panel cannot fit, create a compact layout rather than forcing the constraint beyond the viewport.

## Adaptive layout patterns

### Wide desktop

- Use available width for a main content region and optional side panel.
- Keep primary controls near predictable edges or central content.
- Avoid stretching cards and text lines across the entire monitor.

### Narrow desktop and tablet

- Reduce secondary columns first.
- Allow cards to wrap into fewer columns.
- Keep the main task and navigation visible.

### Mobile landscape

- Protect the gameplay view and touch controls.
- Increase hit-target dimensions and spacing.
- Collapse non-essential information into a panel or compact tab.

### Mobile portrait

- Stack major regions vertically when supported.
- Use scrolling for long lists instead of compressing every row.
- Keep essential actions reachable and away from screen cutouts and core controls.

## Input-aware adaptation

- Provide touch-friendly hit areas and spacing.
- Provide visible selection and focus for keyboard or gamepad navigation.
- Do not use hover as the only way to reveal essential information.
- Use input-appropriate hints where the game supports multiple input types.
- Keep navigation order logical when the player moves with a D-pad or stick.

## Safe-area and obstruction review

Keep critical text, counters, and buttons away from screen edges and areas covered by device cutouts or Roblox core UI. Test with actual device emulation and live device playtests. A layout that fits the Studio preview at one resolution is not proof of cross-device support.

## Responsive test matrix

At minimum, test:

- Wide desktop aspect ratio.
- Standard laptop aspect ratio.
- Tablet landscape.
- Phone landscape.
- Phone portrait if supported.
- Mouse and keyboard.
- Touch.
- Gamepad if supported.

For each, check clipping, text wrapping, overlap, panel bounds, hit targets, safe areas, focus order, and whether the hierarchy still makes sense.

## Reference library workflow

Use ../references/responsive-safe-area-reference.md to decide what reflows, collapses, moves into a sheet, or remains fixed across devices. Use ../references/screen-layout-patterns.md for starting compositions, then build a viewport test matrix for the actual experience. Do not treat a reference diagram as a pixel specification.

## Responsive quality checklist

- The layout reflows instead of merely shrinking.
- Essential actions remain visible and reachable.
- Text remains readable and is not clipped.
- Cards and lists adapt to parent size.
- Aspect ratios are preserved where necessary.
- Safe areas and Roblox UI obstructions are respected.
- All supported device classes and input methods have been tested.
