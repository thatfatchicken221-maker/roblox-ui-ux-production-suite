---
name: responsive-ui-systems
description: Engineer adaptive Roblox UI for desktop, laptop, tablet, mobile, varying aspect ratios, safe areas, player text-size preferences, and supported input methods using native layout objects and deliberate reflow.
---

# Responsive UI Systems — V3.1

## Mission

Adapt the information structure to the available space and input method. Do not simply shrink desktop UI until it fits a phone. Reflow, collapse, or relocate secondary content while protecting the player's primary task.

## Phase 1 — Define device requirements

Record supported devices/orientations, viewport extremes, portrait support, game control zones, essential information, collapsible actions, keyboard/gamepad needs, text-length/localisation risks, and Roblox core/device safe areas.

## Phase 2 — Choose sizing tools deliberately

- Scale: parent-relative relationships.
- Offset: deliberate fixed details such as padding/borders.
- AnchorPoint: stable positioning origin.
- UIListLayout/UIGridLayout: repeated content.
- UIPadding: internal rhythm.
- UIAspectRatioConstraint: preserve aspect ratio.
- UISizeConstraint: min/max dimensions.
- UITextSizeConstraint: bound text size.
- AutomaticSize: content-driven sizing after testing.
- ScrollingFrame: long content with intentional canvas sizing.
- UIScale: controlled group scaling, not a substitute for reflow.

Do not let a layout object and manual positioning compete over the same child.

## Phase 3 — Adapt by display class and viewport

GuiService.ViewportDisplaySize provides Small, Medium, and Large categories. Use it as one signal, not a universal breakpoint. Also consider viewport dimensions, aspect ratio, and available space.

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

This assumes the named instances exist. Tune the grid cell size and detail presentation for the actual project. Add viewport/aspect checks when the composition needs them.

## Phase 4 — Respect text-size preferences

Roblox exposes a preferred text size setting through GuiService. UITextSizeConstraint can cap a text object's size; TextScaled does not follow PreferredTextSize in the same way as AutomaticSize and TextWrapped. Avoid hard-coded tiny caption text and test long strings.

Design for text growth:
- Prefer TextWrapped for descriptions that may expand.
- Use AutomaticSize carefully with a known layout parent.
- Avoid fixed-height containers that clip larger text.
- Keep essential information out of tiny captions.
- Check button labels and player names at increased text size.

Consult the current GuiService docs for exact property behaviour before implementing custom text adaptation.

## Phase 5 — Choose safe-area behaviour per ScreenGui

CoreUISafeInsets is the recommended mode for important interactive content that should avoid both Roblox core UI and device cutouts. DeviceSafeInsets respects device cutouts but not Roblox core UI. None can allow content under core UI/cutouts and should be reserved for deliberately edge-to-edge non-interactive content or carefully tested cases.

Example for an interactive ScreenGui:

~~~lua
--!strict
local screenGui = script.Parent :: ScreenGui
screenGui.ScreenInsets = Enum.ScreenInsets.CoreUISafeInsets
screenGui.ClipToDeviceSafeArea = true
~~~

Do not use IgnoreGuiInset or ScreenInsets.None as a quick fix for alignment problems. Review the current ScreenGui API.

## Phase 6 — Reflow recipes

Wide desktop: main content and optional detail side panel; avoid over-wide cards.

Laptop/standard: reduce secondary columns; maintain readable card sizes.

Tablet: fewer columns; compact navigation; comfortable touch targets.

Mobile landscape: protect gameplay view and touch controls; move detail into a sheet.

Mobile portrait: stack regions if supported; use scroll for long content; keep actions reachable.

## Phase 7 — Input-aware adaptation

Touch requires large, separated targets. Mouse can use hover but must not hide essential details. Keyboard requires focus order. Gamepad requires visible focus and predictable confirm/back. Never reveal the only explanation of a control on hover.

## Test matrix

Test wide, standard, narrow, tablet landscape, phone landscape, and phone portrait if supported. Check clipping, overlap, text wrapping, primary action visibility, touch targets, safe areas, scrolling, focus order, and visual hierarchy.

Use references/responsive-breakpoint-recipes.md, references/responsive-safe-area-reference.md, references/viewport-text-scaling-recipes.md, and references/device-test-matrix.md, and references/adaptive-layout-recipes.md.

## Acceptance

The layout reflows instead of shrinking; important controls remain reachable; text remains readable at player-preferred sizes; constraints are tested at extremes; safe areas are respected; and all supported input paths are tested.

## V3.1 reference integration — layout adaptation and device validation

Use the recipes to define wide, standard, compact and minimal layouts from content fit, then validate the supported viewport and input matrix.
