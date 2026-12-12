# Roblox Studio UI QA and Playtest Matrix

Use this before treating a UI feature as complete.

## Functional pass
- Every button produces the intended action.
- Text inputs, sliders, toggles, and tabs behave correctly.
- Close/back/cancel/confirm paths work.
- Empty, loading, error, and success states are visible.
- Network requests cannot be double-submitted accidentally.
- Server-backed results are authoritative.
- Reopening screens does not duplicate event connections.
- No Output errors or warnings remain unexplained.

## Visual pass
- Typography and spacing follow shared tokens.
- No clipping, overlap, unexpected scrollbars, or hidden controls.
- ZIndex and modal layering are correct.
- Important information has adequate contrast.
- Selected, focused, disabled, pending, and error states are visible.
- Long labels and player-generated names fit.

## Device matrix

| Test | Wide PC | Laptop | Tablet | Phone | Gamepad |
|---|---|---|---|---|---|
| Open/close screens | ✓ | ✓ | ✓ | ✓ | ✓ |
| Primary action | ✓ | ✓ | ✓ | ✓ | ✓ |
| Navigation/focus | ✓ | ✓ | ✓ | ✓ | ✓ |
| Scrolling/grid | ✓ | ✓ | ✓ | ✓ | ✓ |
| Safe area | ✓ | ✓ | ✓ | ✓ | N/A |
| Text/overflow | ✓ | ✓ | ✓ | ✓ | ✓ |

Only mark devices and inputs that the experience actually supports. Use Studio device emulation and real-device playtests where available.

## Performance pass
- No unnecessary per-frame UI work.
- No repeated full-tree recreation for simple updates.
- Event connections are disconnected when screens close.
- Tweens are cancelled on teardown.
- Lists remain responsive with realistic item counts.
- Asset loading does not freeze the entire screen.

## Playtest notes template
- Build/version:
- Screen:
- Device/viewport:
- Input:
- Player task:
- Pass/fail:
- Error or friction:
- Screenshot/video reference:
- Severity:
- Fix owner/status:

## Release gate
Do not call the UI complete until functional, visual, device, and performance passes have been reviewed. A successful code generation or successful import is not a Studio test.
