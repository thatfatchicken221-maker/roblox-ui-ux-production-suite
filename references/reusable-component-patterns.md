# Reusable Component Patterns

These are design/implementation contracts for frequently reused UI controls.

## Primary button

Required: label, action, state.
States: default, hover, focus, pressed, disabled, pending.
Rules: one primary button style per context; use a clear verb; pending state prevents double activation; do not show success before confirmation.

## Tab navigation

Required: tab ID, label, selected flag, activation callback.
Rules: selected tab remains obvious without colour alone; tab order is predictable; content updates without leaving stale focus behind; narrow layouts may use a compact selector.

## Item card

Required: stable item ID, display name, icon, ownership/equipped state.
Optional: category, count, rarity, short metadata.
Rules: selection and equipped are different states; keep card content consistent; avoid tiny repeated action controls; mobile card content must remain readable.

## Modal

Required: title, consequence/purpose, main action, cancel/close action.
Rules: lock or deliberately manage background interaction; restore focus when closed; keep copy concise; avoid stacking dialogs; do not use a modal for harmless repeated actions.

## Toggle

Required: setting label, current value, changed callback.
Rules: state is readable as text or a clearly labelled control; update immediately for local settings; for saved settings show a pending or failed save state if needed.

## Slider

Required: label, min/max, current value, value formatting, changed callback.
Rules: display numeric value when precision matters; support touch and focus; do not persist every tiny movement if the save system should debounce or commit after release.

## Toast

Required: message, severity/type, duration, optional action.
Rules: informational only; no decision that requires a response; do not hide important error recovery in a disappearing toast.

## Component acceptance template

For each component, test its default, hover, focus, pressed, selected, disabled, pending, success, and error states as applicable. Test touch and gamepad where supported. Verify clean teardown and repeat opening.
