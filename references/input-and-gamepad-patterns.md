# Input and Gamepad Patterns

## Input parity
A control that works with mouse is not necessarily usable by touch or gamepad. Define supported input explicitly for every screen.

## Mouse
- Use visible hover feedback.
- Keep pointer targets clear.
- Do not make hover reveal the only important explanation.

## Touch
- Use generous target areas and spacing.
- Avoid tiny adjacent controls.
- Make scrolling and tapping targets unambiguous.
- Keep primary actions reachable.
- Do not rely on hover states.

## Keyboard
- Define sensible tab/focus order.
- Use shortcuts only when discoverable and non-conflicting.
- Ensure text fields accept and release focus correctly.

## Gamepad
- Make selectable controls discoverable.
- Use a visible focus treatment distinct from selected state.
- Verify navigation order between tabs, lists, sliders, cards, and dialogs.
- Ensure confirm and cancel/back work consistently.
- Check that closing an overlay returns selection to a sensible previous control.

## Input testing worksheet
For each screen, test opening, navigating, selecting, confirming, cancelling, scrolling, and closing with every supported device. Record any focus traps or routes that require a mouse.

## Roblox implementation note
GuiButton.Activated supports common activation across input methods, but it does not replace testing gamepad selection behaviour and focus order in Studio.
