---
name: roblox-gui-engineering
description: Implement maintainable Roblox GUI systems using ScreenGui, native GuiObjects, layouts, constraints, reusable Luau components, modular controllers, data-driven lists, and secure client/server boundaries.
---

# Roblox GUI Engineering — V2.0

## Mission

Turn a screen specification into a reliable Roblox hierarchy and maintainable Luau implementation. Prefer native UI objects, layout systems, and clear component boundaries over brittle one-off positioning and giant scripts.

## Architecture

Separate responsibilities: Screen layer (ScreenGui and major roots); View components (buttons, cards, tabs, meters, rows, dialogs); Controller layer (input and screen state); Theme/config layer; Data adapter; and Server services for authoritative purchases, rewards, currency, ownership, and permissions.

Example hierarchy:

~~~text
StarterGui
└── GameUI (ScreenGui)
    ├── Screens
    │   ├── MainMenu
    │   ├── Inventory
    │   └── Settings
    ├── SharedComponents
    │   ├── PrimaryButton
    │   ├── ItemCard
    │   └── Modal
    └── UIController (LocalScript)

ReplicatedStorage
└── Shared
    ├── UI
    │   └── Theme (ModuleScript)
    └── Remotes

ServerScriptService
└── Services
    └── PurchaseService
~~~

Inspect the existing Explorer tree before reorganising it. Preserve working systems unless the task requires a refactor.

## Choose the correct container

ScreenGui: standard on-screen 2D UI. SurfaceGui: UI on a 3D surface. BillboardGui: camera-facing UI in the 3D world. StarterGui: common source for ScreenGui instances cloned into each player's PlayerGui.

On-screen presentation/input is generally client-side. The server owns authoritative game state.

## Native layouts and constraints

Use UIListLayout for rows/columns, UIGridLayout for regular grids, UIPageLayout for pages, UIPadding for margins, UICorner/UIStroke for consistent shape, UIAspectRatioConstraint for fixed ratios, UISizeConstraint for min/max sizes, UITextSizeConstraint for bounded text, AutomaticSize for tested content-driven sizing, and ScrollingFrame for long content.

A layout object controls child placement. Do not also manually assign conflicting Position/Size values to children it controls.

## Reusable component contract

Every component documents required parent/children, configurable properties, callback/event, supported states, responsive behaviour, lifetime owner, cleanup method, and dependencies.

### Example button component

~~~lua
--!strict
local ButtonFactory = {}

export type ButtonOptions = {
    Name: string?,
    Text: string,
    Parent: Instance,
    Size: UDim2?,
    BackgroundColor: Color3?,
    OnActivated: (() -> ())?,
}

function ButtonFactory.create(options: ButtonOptions): TextButton
    assert(options.Parent, "ButtonFactory requires a Parent")

    local button = Instance.new("TextButton")
    button.Name = options.Name or "ActionButton"
    button.Size = options.Size or UDim2.fromOffset(220, 52)
    button.BackgroundColor3 = options.BackgroundColor
        or Color3.fromRGB(50, 100, 195)
    button.TextColor3 = Color3.fromRGB(255, 255, 255)
    button.Text = options.Text
    button.Font = Enum.Font.GothamSemibold
    button.TextSize = 16
    button.AutoButtonColor = true
    button.Active = true
    button.Selectable = true
    button.Parent = options.Parent

    local corner = Instance.new("UICorner")
    corner.CornerRadius = UDim.new(0, 10)
    corner.Parent = button

    if options.OnActivated then
        button.Activated:Connect(options.OnActivated)
    end

    return button
end

return ButtonFactory
~~~

For production, let a screen controller own event connections and clean them up when the screen closes. Do not hide server side effects inside visual components.

## Screen controllers

A controller resolves required instances once, connects events once, updates only affected properties, and exposes a cleanup path. Avoid repeated WaitForChild calls inside update loops and avoid rebuilding the whole screen for one changed value.

## Data-driven lists

For inventory/shop/collection screens, use stable item IDs, reuse one card template, use UIGridLayout/UIListLayout, update changed properties instead of recreating every card, support loading/empty/error/no-results states, and keep display data separate from server authority.

## Client/server security boundary

Never trust the client for prices, balances, rewards, ownership, permissions, cooldown completion, or saved progress. A LocalScript may request an action. The server independently validates player, item ID, state, price, eligibility, rate limit, and request context before changing data. The server returns the result; the UI displays it. FireServer is a request, not proof of success.

Keep server-only logic and secrets out of ReplicatedStorage and LocalScripts.

## Debugging workflow

Inspect Explorer and instance classes; read the first relevant Output error; confirm Script/LocalScript/ModuleScript context; check parentage, Enabled, Visible, Active, Selectable, ZIndex, clipping, and layout ownership; inspect constraints before changing offsets; test in Play mode with intended inputs; reopen the screen to detect duplicate connections.

## Skill-local reference files

These files are bundled inside this skill's own references folder:
- [Component architecture blueprints](references/component-architecture-blueprints.md)
- [Reusable component patterns](references/reusable-component-patterns.md)

Use them when defining Explorer structure, component contracts, and reusable UI elements.

## Production acceptance

Hierarchy and component contracts are clear; events do not duplicate; layout ownership is consistent; async actions have success/failure paths; server validates consequential actions; screens reopen without stale state; input parity is tested; actual Studio result is verified.
