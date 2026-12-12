---
name: responsive-ui-systems
description: Engineer adaptive Roblox layouts for desktop, laptop, tablet, mobile, varying aspect ratios, safe areas, and supported input methods using ScreenInsets, GuiService display information, native layouts, and intentional reflow.
---

# Responsive UI Systems — V2.0

## Mission

Adapt the interface structure to available space and input method. Do not simply shrink desktop UI until it fits a phone. Reflow, collapse, or relocate secondary content while protecting the player's main task.

## Gather platform requirements

Record supported devices and orientations, viewport extremes, whether portrait is supported, gameplay control zones, essential information, collapsible actions, keyboard/gamepad focus requirements, and Roblox core/device safe areas.

## Sizing strategy

Use scale for relative relationships and offset for deliberate fixed details. Choose AnchorPoint intentionally. Use UIListLayout/UIGridLayout for repeated content, UIPadding for margins, UIAspectRatioConstraint for fixed ratios, UISizeConstraint for min/max dimensions, UITextSizeConstraint for bounded text, AutomaticSize for tested content-driven sizing, and ScrollingFrame for long content.

Do not let layout objects and manual Position code compete over the same child.

## Display-class adaptation

GuiService exposes ViewportDisplaySize values such as Small, Medium, and Large. Use this as one layout signal, not a replacement for aspect-ratio and viewport testing.

### Example

~~~lua
--!strict
local GuiService = game:GetService("GuiService")

local root = script.Parent :: Frame
local grid = root:WaitForChild("ItemGrid") :: UIGridLayout
local details = root:WaitForChild("DetailsPanel") :: Frame

local function updateLayout()
    local displaySize = GuiService.ViewportDisplaySize

    if displaySize == Enum.DisplaySize.Small then
        grid.FillDirectionMaxCells = 2
        details.Visible = false
        root:SetAttribute("LayoutMode", "Compact")
    elseif displaySize == Enum.DisplaySize.Large then
        grid.FillDirectionMaxCells = 5
        details.Visible = true
        root:SetAttribute("LayoutMode", "Wide")
    else
        grid.FillDirectionMaxCells = 3
        details.Visible = true
        root:SetAttribute("LayoutMode", "Standard")
    end
end

GuiService:GetPropertyChangedSignal("ViewportDisplaySize"):Connect(updateLayout)
updateLayout()
~~~

This assumes ItemGrid contains UIGridLayout and DetailsPanel exists. Tune cell sizes and panel behaviour for the actual UI. Use viewport dimensions/aspect ratio too when the composition depends on them.

## Safe-area strategy

Choose ScreenGui.ScreenInsets deliberately. CoreUISafeInsets is a sensible default for interactive content that must avoid Roblox core UI and device cutouts. DeviceSafeInsets may reclaim screen space while respecting device cutouts. None can allow content behind core UI or cutouts, so reserve it for deliberate edge-to-edge presentation and carefully tested cases.

### Example safe default

~~~lua
--!strict
local screenGui = script.Parent :: ScreenGui
screenGui.ScreenInsets = Enum.ScreenInsets.CoreUISafeInsets
screenGui.ClipToDeviceSafeArea = true
~~~

Do not use IgnoreGuiInset or ScreenInsets.None as a quick fix for misalignment. Check the current ScreenGui API before changing inset behaviour.

## Reflow recipes

Wide desktop: main content plus optional detail panel; avoid over-wide cards. Laptop/standard: reduce secondary columns first; preserve readable cards. Tablet: fewer grid columns; compact navigation; comfortable touch targets. Mobile landscape: protect game view and touch controls; move detail into a sheet. Mobile portrait: stack main regions when supported; scroll long content; keep actions reachable.

## Input-aware adaptation

Touch needs large separated targets. Mouse can use hover but must not hide essential details. Keyboard needs a sensible focus order. Gamepad needs visible focus and predictable confirm/back behaviour. Never use hover as the only way to reveal important information.

## Test matrix

Test representative wide, standard, narrow, tablet landscape, phone landscape, and phone portrait if supported. Check clipping, overlap, text wrapping, primary action visibility, touch targets, safe areas, lists/grids, focus order, and whether hierarchy still makes sense.

A single Studio viewport is not proof of responsive support.

## Skill-local reference files

These files are bundled inside this skill's own references folder:
- [Responsive safe-area reference](references/responsive-safe-area-reference.md)
- [Responsive breakpoint recipes](references/responsive-breakpoint-recipes.md)

Use them when deciding layout reflow, ScreenGui inset behaviour, and viewport test coverage.

## Acceptance checklist

Layout reflows rather than merely shrinks; important controls remain visible/reachable; text is readable; constraints are tested at extremes; safe areas are respected; supported input paths are tested.
