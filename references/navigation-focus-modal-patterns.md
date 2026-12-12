# Navigation, Focus, and Modal Patterns

## Navigation model

Define the screen map, parent/child relationships, back route, selected destination, and focus restoration rule before wiring buttons.

## Focus states are not selected states

- Focused: the control currently reached by keyboard/gamepad navigation.
- Selected: the currently chosen tab/item/value.
- Activated: the player has triggered the control.

A tab may be selected without currently having focus. Make these states visually distinguishable.

## Modal contract

A modal should define:
- Title and consequence.
- Primary action.
- Cancel/close action.
- Whether background input is blocked.
- What happens on Escape/B/cancel.
- Where focus goes when opened.
- Where focus returns when closed.
- Whether unsaved values are preserved or discarded.

## Modal flow

~~~text
SCREEN CONTROL
   | Open modal
   v
MODAL OPEN (focus inside)
   | Confirm           | Cancel / close
   v                   v
ACTION RESULT        RETURN TO SCREEN
   |                   |
   +---- restore focus-+
~~~

## Avoid traps

- Never create an overlay with no clear exit.
- Avoid stacking several modals.
- Do not silently discard unsaved changes.
- Do not rely on clicking outside as the only close path.
- Ensure gamepad/keyboard users can reach all actions.
- Test returning focus after closing the overlay.
