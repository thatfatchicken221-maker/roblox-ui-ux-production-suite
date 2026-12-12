# Navigation and State-Machine Patterns

## Screen flow example

~~~text
MAIN MENU
  | open inventory
  v
INVENTORY
  | select item
  v
ITEM DETAILS
  | equip request
  v
PENDING
  | confirmed       | rejected
  v                 v
EQUIPPED          ERROR
  |                 |
  +---- back -------+
~~~

Draw the screens and the transitions between them before scripting. Every state needs a way forward or a way to leave, unless the player is intentionally waiting for an unavoidable result.

## State model

For each screen, define:
- Current state.
- Events that cause a transition.
- State data required to render it.
- Side effects such as remote requests.
- Failure/retry route.
- Cleanup when leaving the screen.

Do not derive important behaviour from button text or a colour value. Use explicit state variables and functions.

## Navigation rules

- Keep navigation destinations stable.
- Mark the current destination.
- Keep back/cancel behaviour consistent.
- Preserve a selection when the player returns from a detail view where practical.
- Do not let a modal silently discard unsaved changes.
- Restore selection/focus after overlays close where supported.
- Keep transitions short and reversible.

## Example screen state type

~~~lua
--!strict
export type ScreenState =
    "Closed"
    | "Idle"
    | "Loading"
    | "Ready"
    | "Error"

local currentState: ScreenState = "Closed"

local function setState(nextState: ScreenState)
    currentState = nextState
    print("Screen state:", currentState)
end

setState("Idle")
~~~

This example shows the vocabulary only. A production controller should validate allowed transitions and update the screen from the state, not just print it.
