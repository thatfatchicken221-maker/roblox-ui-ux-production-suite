---
name: ux-interaction-design
description: Design player journeys, screen navigation, interaction state machines, async feedback, confirmation flows, keyboard/gamepad focus, and robust failure recovery for Roblox interfaces.
---

# UX & Interaction Design — V3.0

## Mission

Every interaction must be understandable, predictable, and recoverable. Players should know what a control does, whether it worked, what changed, and how to recover when something fails.

## Phase 1 — Map the task

For each screen or feature, define:
- Entry point.
- Player goal.
- Choices and primary action.
- Expected local and server-side outcomes.
- Exit/back path.
- Cancellation behaviour.
- Loading and failure possibilities.
- Whether the action is reversible.

For multi-screen features, create a flow map before coding.

## Phase 2 — Define the state model

Use explicit states, not button text or colour as hidden logic.

Common states:
- Closed.
- Idle/Ready.
- Focused/Selected.
- Pending.
- Success.
- Rejected/Error.
- Empty.
- Loading.
- Disabled.

Example purchase transaction:

~~~text
READY
  | player activates
  v
PENDING
  | server accepts       | server rejects
  v                      v
SUCCESS                REJECTED
  | update display       | show reason
  v                      v
READY                  READY / RETRY
~~~

Each transition should define its trigger, UI change, side effect, and recovery path.

## Phase 3 — Choose feedback by consequence

- Harmless local action: immediate small response.
- Navigation: clear transition and selected destination.
- Network request: pending indicator and duplicate-action prevention.
- Confirmed success: specific result message.
- Rejection: plain explanation and next action.
- Costly/irreversible action: concise confirmation naming the consequence.
- Destructive action: deliberate cancel route.

Do not show success because a client request was sent. Wait for authoritative confirmation.

## Phase 4 — Handle asynchronous results

A remote-driven action needs:
- Request initiation.
- Pending state.
- Duplicate-submit protection.
- A response contract.
- Timeout or no-response handling.
- Success update.
- Rejection/retry path.
- Cleanup if the screen closes while the request is pending.

Use a request identifier when multiple concurrent requests or stale responses are possible. A late response must not update a screen that no longer owns that request.

See references/async-transaction-state-patterns.md and references/data-driven-ui-and-server-boundaries.md.

## Phase 5 — Navigation, dialogs, and focus

- Keep primary navigation stable and show the current destination.
- Maintain predictable back/cancel behaviour.
- Preserve unsaved input or warn before discarding it.
- Give a modal a title, concise consequence, main action, and cancel path.
- Deliberately manage background interaction.
- Avoid stacking modals.
- Restore selection/focus to a sensible previous control where supported.
- Keep the focus indicator visually distinct from the selected state.

See references/navigation-and-state-machine-patterns.md and references/navigation-focus-modal-patterns.md.

## Phase 6 — Input parity

Mouse: pointer feedback and clear targets.

Touch: larger spaced targets; no hover-only information.

Keyboard: logical focus order, non-conflicting shortcuts, correct text-input focus.

Gamepad: explicit selection order, visible focus, predictable confirm/back, and reliable focus restoration after overlays.

VR, if supported: separate comfort and interaction review.

GuiButton.Activated supports common mouse, touch, and console UI navigation activation, but it does not guarantee that the full navigation flow is well designed. Test it.

## Example — guarded async UI request

This demonstrates client presentation only. The matching RemoteEvents and server validation must be implemented by the project.

~~~lua
--!strict
local ReplicatedStorage = game:GetService("ReplicatedStorage")
local remotes = ReplicatedStorage:WaitForChild("Remotes")
local requestEvent = remotes:WaitForChild("ActionRequest") :: RemoteEvent
local resultEvent = remotes:WaitForChild("ActionResult") :: RemoteEvent

local button = script.Parent :: TextButton
local status = button.Parent:WaitForChild("StatusLabel") :: TextLabel

local pending = false
local originalText = button.Text
local actionId = "example_action"

local function setPending(value: boolean)
    pending = value
    button.Active = not value
    button.Selectable = not value
    button.Text = if value then "PLEASE WAIT..." else originalText
    status.Text = if value then "Processing..." else ""
end

button.Activated:Connect(function()
    if pending then
        return
    end

    setPending(true)
    requestEvent:FireServer(actionId)
end)

resultEvent.OnClientEvent:Connect(function(result)
    if not pending or typeof(result) ~= "table" then
        return
    end

    setPending(false)

    if result.Success == true then
        status.Text = tostring(result.Message or "Complete.")
    else
        status.Text = tostring(result.Message or "Action unavailable.")
    end
end)
~~~

This is not a complete transaction protocol. Production needs request correlation, timeout handling, rate limits, server validation, and a defined response schema. Never trust client-supplied price or grant data.

## Usability test

Ask an unfamiliar player to complete the primary task without coaching. Record completion, hesitation, backtracking, misclicks, misunderstood labels, and failure recovery. Fix the biggest friction point first.

## Skill-local references

- references/navigation-and-state-machine-patterns.md
- references/data-driven-ui-and-server-boundaries.md
- references/async-transaction-state-patterns.md
- references/navigation-focus-modal-patterns.md

## Acceptance

Every screen has a purpose and exit route; controls have explicit states; pending blocks duplicate actions; server confirms consequential results; errors explain recovery; focus is visible; supported inputs work; and no modal traps the player.

## V3.1 reference integration — journey mapping, state modelling and usability test

- references/player-journey-casebook.md

Use the casebook to specify normal, rejected, delayed, unknown-result and exit paths for consequential interactions.
