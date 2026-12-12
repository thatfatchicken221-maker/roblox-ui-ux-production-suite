# Device and Input Test Matrix

Use this guide to plan real cross-device UI validation.

## Device coverage

| Profile | What to check |
|---|---|
| Wide desktop | Excessive empty space, over-wide cards, hierarchy |
| Standard laptop | Main screen composition and text size |
| Narrow desktop | Responsive collapse and navigation |
| Tablet landscape | Touch targets and reduced grid columns |
| Phone landscape | Gameplay visibility and reach |
| Phone portrait | Stacking, scrolling, safe areas, reachability |
| Console/gamepad | Focus order, selection, confirm/back |
| High text preference | Wrapping, clipping, control growth |

Only test devices the experience actually supports, but document exclusions.

## Per-screen test actions

Open, close, navigate, select, activate, cancel, scroll, search, filter, receive async result, receive failure, reopen, resize/rotate, and switch supported inputs.

## Defect recording

For each issue record:
- Screen and build.
- Device/viewport and input method.
- Exact steps to reproduce.
- Expected result.
- Actual result.
- Screenshot/video.
- Severity and frequency.
- Fix and retest result.

## Release rule

A successful Studio desktop preview does not prove mobile or gamepad readiness. Validate the actual feature at representative viewport sizes and with its supported inputs.
