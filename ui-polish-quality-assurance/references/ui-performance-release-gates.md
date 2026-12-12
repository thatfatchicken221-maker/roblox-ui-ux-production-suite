# UI Performance and Release Gates

## Common avoidable costs

- Rebuilding a full ScreenGui for a single value update.
- Creating thousands of card instances for a large inventory.
- Repeated per-frame polling for ordinary UI state.
- Leaving event connections alive after a screen closes.
- Letting tweens overlap indefinitely.
- Excessive blur, transparency layers, and complex nested visuals.
- Blocking a whole screen on one slow image or network call.

## Better patterns

- Reuse components and update only changed properties.
- Use paging or a tested virtualised list for very large collections.
- Respond to events/state changes instead of polling.
- Cancel tweens and disconnect events on teardown.
- Use placeholders and non-blocking loading states.
- Profile realistic data sizes in Studio before optimising prematurely.

## Release gates

### Gate A — Function
All intended actions work; errors and async states are handled; server validates consequential state.

### Gate B — Visual
No clipping/overlap; states and hierarchy are clear; type and layout are consistent.

### Gate C — Device
All supported devices/input methods pass the test matrix.

### Gate D — Lifecycle
Opening/closing repeatedly creates no duplicate connections, stale callbacks, or orphan tweens.

### Gate E — Performance
Realistic lists and UI effects remain responsive in Play mode.

Do not label a feature production-ready until the gates applicable to that feature have evidence.
