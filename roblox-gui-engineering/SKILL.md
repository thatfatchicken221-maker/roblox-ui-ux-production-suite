---
name: roblox-gui-engineering
description: Build robust Roblox UI systems with ScreenGui, native GuiObjects, layout constraints, reusable Luau components, screen controllers, lifecycle cleanup, data-driven lists, and secure client/server request patterns.
---

# Roblox GUI Engineering — V3.0

## Mission

Implement a visual specification as a maintainable Roblox UI system. The goal is not merely to make instances appear; it is to create a clear hierarchy, reusable components, predictable state updates, safe remote boundaries, and reliable teardown.

## Phase 1 — Inspect before changing

Before editing an existing project:
- Inspect the Explorer hierarchy and relevant scripts.
- Identify existing ScreenGuis, controllers, shared modules, themes, remotes, and data contracts.
- Determine which code is already working.
- Preserve names and paths unless there is a reason to migrate them.
- Identify missing instances and dependencies before writing code.

Do not assume a folder, RemoteEvent, or ModuleScript exists merely because an example uses that name.

## Phase 2 — Architecture

Separate responsibilities:
- Screen layer: ScreenGui and page/panel roots.
- View layer: buttons, cards, tabs, meters, rows, dialogs.
- Controller layer: connects inputs and coordinates screen state.
- Theme/config layer: shared colours, spacing, typography, shape, and motion.
- Data adapter: converts project data into display models.
- Server services: authoritative purchases, rewards, currency, ownership, and permissions.

Example:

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

This is a reference architecture, not a demand to reorganise every existing project.

## Phase 3 — Choose the correct UI container

- ScreenGui: standard 2D on-screen UI, shown when parented to PlayerGui; StarterGui is commonly used as the source template.
- SurfaceGui: UI attached to a 3D surface.
- BillboardGui: camera-facing UI in the 3D world.

Presentation and input are generally client-side. The server owns consequential game state.

## Phase 4 — Use native layout systems correctly

- UIListLayout: rows and columns.
- UIGridLayout: regular grids.
- UIPageLayout: page navigation.
- UIPadding: internal spacing.
- UIAspectRatioConstraint: preserve a visual ratio.
- UISizeConstraint: minimum/maximum bounds.
- UITextSizeConstraint: bound text sizes.
- AutomaticSize: content-driven sizing after testing growth and clipping.
- ScrollingFrame: long collections with deliberate CanvasSize/AutomaticCanvasSize behaviour.
- UICorner/UIStroke: consistent visual treatment.

A layout object owns the placement of its child elements. Do not also apply competing Position/Size code to the same controlled children.

## Phase 5 — Reusable components with contracts

Each component documents:
- Purpose and supported class.
- Required parent/children.
- Configurable properties.
- Events/callbacks.
- Visual/interaction states.
- Responsive behaviour.
- Lifetime owner and cleanup method.
- Dependencies and assumptions.

Example button factory:

~~~lua
--!strict
local ButtonFactory = {}

export type ButtonOptions = {
    Name: string?,
    Text: string,
    Parent: Instance,
    Size: UDim2?,
    BackgroundColor: Color3?,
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

    return button
end

return ButtonFactory
~~~

Let the screen controller own the Activated connection where possible. This keeps the component visual and makes the caller responsible for behaviour.

Use GuiButton.Activated for cross-input activation. It supports mouse, touch, and UI navigation activation on console; it is not a substitute for testing focus order.

## Phase 6 — Screen controller lifecycle

A screen controller should:
1. Resolve required instances once.
2. Connect events once.
3. Expose Open, Close, and Destroy or equivalent lifecycle methods.
4. Update only affected properties when state changes.
5. Cancel active tweens when closing/destroying.
6. Disconnect event connections on teardown.
7. Prevent duplicate screen instances or duplicate event handlers.
8. Avoid repeated WaitForChild calls inside update loops.

### Example cleanup pattern

~~~lua
--!strict
local Controller = {}
Controller.__index = Controller

function Controller.new()
    return setmetatable({
        Connections = {} :: {RBXScriptConnection},
        Destroyed = false,
    }, Controller)
end

function Controller:Track(connection: RBXScriptConnection)
    table.insert(self.Connections, connection)
    return connection
end

function Controller:Destroy()
    if self.Destroyed then
        return
    end

    self.Destroyed = true

    for _, connection in ipairs(self.Connections) do
        connection:Disconnect()
    end

    table.clear(self.Connections)
end

return Controller
~~~

Extend this pattern for tweens, temporary instances, and async tasks owned by the screen. Do not assume disconnecting a connection automatically cancels unrelated work.

## Phase 7 — Data-driven UI

For inventories, shops, and collections:
- Use stable item IDs, not visible list indexes.
- Keep a clear display-data type.
- Reuse a card template.
- Use UIGridLayout/UIListLayout for placement.
- Update changed properties rather than rebuilding every card.
- Support loading, empty, error, and no-results states.
- Keep display data separate from server authority.
- Avoid unbounded creation of thousands of UI instances; use paging or a tested virtualisation strategy for very large collections.

## Phase 8 — Client/server boundary

Never trust the client for price, balance, rewards, inventory ownership, grants, permissions, cooldown completion, or saved progress.

The client sends an intent, such as an item ID. The server independently validates the player, item, current state, price, eligibility, rate limit, and request context before changing data. The server sends a result; the UI displays it.

FireServer is only a request, not proof of success. Do not put server-only logic or secrets in ReplicatedStorage or LocalScripts.

Use RemoteEvent for asynchronous one-way messages. Use RemoteFunction only when a request/response yield is appropriate and its failure/timeout behaviour is designed.

## Debugging workflow

Inspect Explorer and instance classes; read the first relevant Output error; confirm Script/LocalScript/ModuleScript context; check parentage, Enabled, Visible, Active, Selectable, ZIndex, clipping, and layout ownership; inspect constraints before changing offsets; test in Play mode; close and reopen to detect stale state and duplicate connections.

## Skill-local references

- references/component-architecture-blueprints.md
- references/reusable-component-patterns.md
- references/screen-controller-lifecycle.md
- references/data-driven-ui-components.md

## Acceptance

Hierarchy and contracts are clear; components can be reused; layout ownership is consistent; events and tweens clean up; lists have empty/loading/error states; remote results are authoritative; screens reopen without stale state; and the actual Studio runtime has been tested.

## V3.1 reference integration — component contracts, architecture and implementation review

- references/component-implementation-playbook.md

Use the playbook to define component ownership, layout ownership, data boundaries and cleanup before implementation.
