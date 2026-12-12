---
name: roblox-gui-engineering
description: Implement maintainable Roblox on-screen interfaces using ScreenGui, GuiObjects, layout objects, constraints, reusable Luau components, and safe client/server architecture. Use when building or debugging GUI systems in Roblox Studio.
---

# Roblox GUI Engineering — V1.1

## Mission

Turn a UI design into a clean, maintainable Roblox GUI hierarchy and working Luau implementation. Prefer native Roblox UI objects and layout systems over brittle manual pixel positioning.

## Choose the right container

- Use ScreenGui for standard on-screen player UI.
- Use SurfaceGui when UI belongs on a 3D surface.
- Use BillboardGui when UI should face the camera above or near a world object.
- On-screen UI is commonly cloned from StarterGui into each player's PlayerGui and controlled by LocalScripts.

## Recommended hierarchy pattern

Use names that communicate purpose and keep related components grouped. A typical screen might look like this:

~~~text
StarterGui
└── MainMenuGui (ScreenGui)
    ├── Root (Frame)
    │   ├── Background (Frame or ImageLabel)
    │   ├── Header (Frame)
    │   ├── Navigation (Frame)
    │   ├── Content (Frame)
    │   └── Footer (Frame)
    └── MainMenuController (LocalScript)
~~~

For larger projects, split controllers and reusable components into ModuleScripts. Avoid one enormous LocalScript that owns every screen, animation, and remote call.

## Native UI construction principles

- Use Frame, TextLabel, TextButton, ImageLabel, ImageButton, and TextBox for their intended roles.
- Use UIListLayout, UIGridLayout, or UIPageLayout for repeated or navigable content.
- Use UIPadding to define internal spacing.
- Use UICorner and UIStroke for consistent appearance.
- Use UISizeConstraint, UIAspectRatioConstraint, UIScale, and UITextSizeConstraint when a component needs controlled sizing.
- Set AnchorPoint, Position, Size, and ZIndex intentionally. Explain the coordinate choice in non-trivial layouts.
- Prefer GuiButton.Activated when a button should respond across mouse, touch, and gamepad activation.
- Use layout objects for collections rather than assigning a unique hard-coded position to every repeated card.

## Example: reusable button factory

This client-side ModuleScript creates a basic button with named children and a single activation signal. Call it from a LocalScript.

~~~lua
--!strict
local ButtonFactory = {}

export type ButtonOptions = {
    Name: string?,
    Text: string,
    Size: UDim2?,
    BackgroundColor: Color3?,
    TextColor: Color3?,
    Parent: Instance,
}

function ButtonFactory.create(options: ButtonOptions): TextButton
    local button = Instance.new("TextButton")
    button.Name = options.Name or "ActionButton"
    button.Size = options.Size or UDim2.fromOffset(220, 52)
    button.BackgroundColor3 = options.BackgroundColor or Color3.fromRGB(45, 95, 190)
    button.TextColor3 = options.TextColor or Color3.fromRGB(255, 255, 255)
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

    local stroke = Instance.new("UIStroke")
    stroke.Thickness = 1
    stroke.Transparency = 0.55
    stroke.Color = Color3.fromRGB(210, 225, 255)
    stroke.Parent = button

    return button
end

return ButtonFactory
~~~

Example usage in a LocalScript:

~~~lua
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local uiFolder = ReplicatedStorage:WaitForChild("UI")
local ButtonFactory = require(uiFolder:WaitForChild("ButtonFactory"))

local player = game:GetService("Players").LocalPlayer
local playerGui = player:WaitForChild("PlayerGui")
local screenGui = playerGui:WaitForChild("MainMenuGui")
local root = screenGui:WaitForChild("Root")

local playButton = ButtonFactory.create({
    Name = "PlayButton",
    Text = "PLAY",
    Size = UDim2.fromScale(0.28, 0.1),
    Parent = root,
})

playButton.Activated:Connect(function()
    print("Play selected")
end)
~~~

Match the ModuleScript path and return value to the actual Explorer hierarchy. For production, keep style tokens in a separate Theme ModuleScript rather than duplicating colours and typography in every component.

## Client/server boundary

The client owns presentation and input. The server owns authoritative game state.

- A LocalScript may display a shop item, send a purchase request, and show a pending state.
- The server validates the item, price, player eligibility, currency, ownership, and any cooldown before granting anything.
- Do not trust a client-supplied price, reward amount, inventory result, permission, or claim that an action is valid.
- Use RemoteEvent for one-way messages and RemoteFunction only when a request/response pattern is truly needed. Design timeouts and failure feedback for network-dependent UI.
- Keep secrets and server-only logic out of ReplicatedStorage and LocalScripts.

## Debugging workflow

1. Inspect the actual Explorer hierarchy and the class of each object.
2. Check Output for missing-child, nil-reference, and permission errors.
3. Confirm the correct script context: Script, LocalScript, or ModuleScript.
4. Check Visible, Enabled, Active, Selectable, ZIndex, AnchorPoint, and parent clipping.
5. Inspect layout objects and constraints before changing many offsets manually.
6. Test the interaction in Play mode, not only in the editor viewport.

## Reference library workflow

Use ../references/screen-layout-patterns.md to map hierarchy before building the Explorer tree. Use ../references/component-states-motion-reference.md for consistent control states and ../references/responsive-safe-area-reference.md for layout behaviour and ScreenGui safe-area choices. Treat diagrams as conceptual structure, then create real Roblox instances and test the hierarchy in Studio.

## Engineering quality checklist

- Clear hierarchy and object names.
- Reusable components with limited responsibilities.
- No duplicate event connections from repeated screen openings.
- Connections and tweens are cleaned up when a screen is destroyed or replaced.
- Input works across supported devices.
- Client requests are validated by the server.
- Error, loading, and empty states are implemented where relevant.
