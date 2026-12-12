---
name: ux-interaction-design
description: Design Roblox player journeys, navigation architecture, component state machines, confirmations, feedback, errors, empty states, and input behaviour so every action is understandable and recoverable.
---

# UX & Interaction Design — V2.0

## Mission

Players should know what a control does, whether it worked, what changed, and what to do when it fails.

## Map the player journey

For each screen/task define entry point, goal, choices, primary action, expected result, exit/back path, cancellation behaviour, loading possibilities, and failure cases.

For multi-screen features, create a flow map before coding. Avoid dead ends and screens that can only be closed by one device's input.

## Model interaction states

| State | Meaning |
|---|---|
| Default | Ready for interaction |
| Hover | Pointer is over the control |
| Focused | Selected by keyboard/gamepad |
| Pressed | Activation is occurring |
| Selected | Current value or active tab |
| Disabled | Action unavailable, reason where useful |
| Pending | Request in progress |
| Success | Action confirmed |
| Error | Failed, with recovery path |

Do not communicate state through colour alone. Use label, icon, border, shape, position, or text as additional cues.

## Explicit state transitions

~~~text
IDLE
  | player activates action
  v
PENDING
  | server confirms       | server rejects
  v                       v
SUCCESS                 ERROR
  | update UI              | explain why
  v                       v
IDLE                    IDLE / RETRY
~~~

The client prevents duplicate submissions while pending. The server validates the request and returns the authoritative result.

## Feedback by consequence

Harmless local action: immediate small visual response. Navigation: clear transition and selected destination. Slow request: pending indicator and duplicate-action prevention. Success: specific result message. Failure: plain explanation and next step. Costly/irreversible action: concise confirmation naming the consequence. Destructive action: deliberate cancel route.

Do not show success merely because the client sent a request.

## Example server-result flow

This LocalScript demonstrates presentation logic. The project must provide matching RemoteEvents. The server must validate item, cost, eligibility, and player state before replying.

~~~lua
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local remotes = ReplicatedStorage:WaitForChild("Remotes")
local request = remotes:WaitForChild("PurchaseRequest") :: RemoteEvent
local resultEvent = remotes:WaitForChild("PurchaseResult") :: RemoteEvent

local button = script.Parent :: TextButton
local status = button.Parent:WaitForChild("StatusLabel") :: TextLabel

local pending = false
local originalText = button.Text
local itemId = "example_item"

local function setPending(value: boolean)
    pending = value
    button.Active = not value
    button.Selectable = not value
    button.AutoButtonColor = not value
    button.Text = if value then "PLEASE WAIT..." else originalText
    status.Text = if value then "Processing..." else ""
end

button.Activated:Connect(function()
    if pending then
        return
    end

    setPending(true)
    request:FireServer(itemId)
end)

resultEvent.OnClientEvent:Connect(function(result)
    if typeof(result) ~= "table" then
        setPending(false)
        status.Text = "Unexpected response. Please try again."
        return
    end

    setPending(false)
    if result.Success == true then
        status.Text = "Purchase complete."
    else
        status.Text = tostring(result.Message or "Purchase unavailable.")
    end
end)
~~~

This is not a complete commerce implementation. Production also needs request correlation, timeout handling, server-side rate limiting, validation, and a defined result contract. Never place price/grant authority in the LocalScript.

## Navigation and modal rules

Keep primary navigation stable; mark the active destination; maintain predictable back/cancel behaviour; preserve unsaved input or warn before discarding; give modals a title, concise explanation, main action, and cancel path; deliberately manage background interaction; restore focus where practical; avoid stacked modals and unnecessary confirmations.

## Input design

Mouse needs pointer feedback. Touch needs large spaced targets and no hover-only information. Keyboard needs logical focus order and non-conflicting shortcuts. Gamepad needs explicit selection order and visible focus. VR, if supported, needs dedicated comfort review.

GuiButton.Activated supports common activation, but it does not replace testing focus/navigation for each supported platform.

## Usability testing

Ask an unfamiliar player to complete the main task without coaching. Record completion, hesitation, backtracking, misclicks, misunderstood labels, and recovery from failures. Fix the biggest friction point first.

## Skill-local reference files

These files are bundled inside this skill's own references folder:
- [Navigation and state-machine patterns](references/navigation-and-state-machine-patterns.md)
- [Data-driven UI and server boundaries](references/data-driven-ui-and-server-boundaries.md)

Use them when mapping flows, pending/success/error states, and server-backed actions.

## Acceptance checklist

Purpose and exit path are defined; every control has an action/state model; pending prevents duplicate activation; server confirms consequential results; errors explain recovery; modals do not trap players; supported input paths are tested.
