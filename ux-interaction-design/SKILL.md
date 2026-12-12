---
name: ux-interaction-design
description: Design player flows, navigation, interaction states, feedback, confirmations, empty and error states, and input behaviour for Roblox game interfaces. Use when defining how menus and controls behave, not just how they look.
---

# UX & Interaction Design — V1.1

## Mission

Make every interaction understandable and predictable. A player should know what a control does, whether it worked, and how to recover when something fails.

## Map the player journey

For each requested interface, identify:

- Entry point: how the player reaches the screen.
- Goal: what the player is trying to complete.
- Choices: what actions are available and which are primary.
- Outcome: what changes after each action.
- Exit: how the player returns or continues.
- Failure cases: unavailable item, insufficient currency, network delay, full inventory, invalid input, or cancelled action.

Represent multi-screen flows as a simple state map before coding. Avoid dead ends and screens that can only be closed using one device's input.

## Define component states

Every interactive component should have the states that apply to its role:

- Default.
- Hover (where hover exists).
- Pressed or activated.
- Selected or current.
- Focused for keyboard or gamepad navigation.
- Disabled or unavailable.
- Loading or pending.
- Success or complete.
- Error or retry.

Do not communicate state through colour alone. Combine colour with text, an icon, position, or another clear cue.

## Design meaningful feedback

- A button press should receive immediate acknowledgement.
- A network-dependent action should show pending state and prevent accidental duplicate submission.
- Success should describe the result, not merely flash a green colour.
- An error should explain what happened and what the player can do next.
- Destructive or costly actions should use a confirmation step when the consequence is not easily reversible.
- Do not ask for confirmation for every harmless action; excessive prompts make the interface tiring.

## Example: guarded action state

This LocalScript pattern prevents rapid repeated activations while a client request is in progress. The server must still validate the request. PurchaseRequest is an example RemoteEvent that must exist in the project's agreed hierarchy.

~~~lua
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local purchaseRequest = ReplicatedStorage:WaitForChild("PurchaseRequest") :: RemoteEvent

local button = script.Parent :: TextButton
local statusLabel = button.Parent:WaitForChild("StatusLabel") :: TextLabel

local pending = false
local originalText = button.Text

local function setPending(isPending: boolean)
    pending = isPending
    button.Active = not isPending
    button.Selectable = not isPending
    button.AutoButtonColor = not isPending
    button.Text = if isPending then "PLEASE WAIT..." else originalText
    statusLabel.Text = if isPending then "Sending request..." else ""
end

button.Activated:Connect(function()
    if pending then
        return
    end

    setPending(true)
    purchaseRequest:FireServer("ExampleItemId")
end)

-- In a complete implementation, listen for a server response RemoteEvent.
-- On success or failure, call setPending(false) and show a clear result.
~~~

Do not treat FireServer() as proof of success. Build a response path from the server and restore the button on both success and failure. If the response can take too long, add a timeout and a retry or cancel path.

## Navigation and modal behaviour

- Keep primary navigation in a stable, predictable location.
- Make the current section visibly selected.
- Preserve sensible back behaviour and avoid losing unsaved input silently.
- A modal should have a clear title, content, primary action, and close or cancel path.
- Decide whether the background is blocked while a modal is open.
- Restore focus to the control that opened a modal when it closes, when practical.
- Keep confirmation dialogs concise and name the actual consequence.

## Input design

- Mouse: visible hover state and clear hit targets.
- Touch: generous hit area, no hover-only information, no tiny adjacent controls.
- Gamepad: meaningful selection order, visible focus, and back/cancel behaviour.
- Keyboard: logical navigation and shortcuts only when discoverable and non-conflicting.
- VR, if supported: use appropriate input and comfort conventions rather than assuming a flat-screen cursor.

Use GuiButton.Activated for common button activation and test actual gamepad selection and focus behaviour in Studio. Do not assume every control that works with a mouse will work equally well with a controller.

## Usability test script

Ask a tester to complete the main task without verbal coaching. Observe:

1. Can they identify the primary action?
2. Do they understand labels and icons?
3. Can they tell what is selected or focused?
4. Do they understand loading and success states?
5. Can they recover from an error?
6. Can they close a modal and return to the previous context?
7. Can they complete the task on each supported input method?

Record task completion, hesitation points, misclicks, and misunderstandings. Fix the largest friction point before adding decoration.

## Reference library workflow

Use ../references/screen-layout-patterns.md for screen entry/exit patterns and modal composition, ../references/inventory-and-shop-patterns.md for purchase and collection states, and ../references/component-states-motion-reference.md for state and feedback definitions. Include empty, loading, pending, success, and failure states wherever they apply.

## UX quality checklist

- Every screen has one clear purpose.
- Every important action has immediate feedback.
- Pending actions prevent accidental duplicate requests.
- Errors explain recovery steps.
- Modal and navigation paths do not trap the player.
- Touch, keyboard, and gamepad flows are considered when supported.
- Important decisions are not hidden behind ambiguous icons or colour alone.
