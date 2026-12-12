# Release Evidence Test Catalogue — V3.1

Use these repeatable tests to prove that a Roblox UI feature works. A checklist is a plan; a test result with build, setup, observed outcome, and evidence is proof.

## Test record format

| Field | Record |
|---|---|
| Build / commit | Exact version tested |
| Screen / feature | What is being tested |
| Setup | Player state, data, permissions, network condition |
| Device / viewport | Screen size and orientation |
| Input | Mouse, touch, keyboard, or gamepad |
| Steps | Exact reproducible actions |
| Expected | Required visible and system behaviour |
| Actual | What happened |
| Evidence | Screenshot, recording, Output, or server log |
| Result | Pass / Fail / Blocked |
| Defect | Severity, reproduction steps, owner |

## Core regression tests

### UI-01 — Repeated open and close
**Setup:** Start in the normal game state.

**Steps:** Open and close the screen repeatedly; reopen it and activate one control.

**Expected:** One activation produces one action. No duplicate connections, stale selection, orphan overlays, or unexplained Output errors.

### UI-02 — Pending request and duplicate activation
**Setup:** Use a test action whose server response can be delayed.

**Steps:** Activate once, then rapidly activate again before the response arrives.

**Expected:** The UI communicates pending state and prevents duplicate consequential requests. The server independently rejects invalid or duplicate requests.

### UI-03 — Rejection and recovery
**Setup:** Make the server reject the action using a legitimate test condition.

**Steps:** Activate the control and receive the rejection.

**Expected:** No false success state or local grant. The player receives a clear explanation and a safe next step.

### UI-04 — Unknown request outcome
**Setup:** Simulate a response that does not arrive after the request may have reached the server.

**Steps:** Activate the action and allow the client timeout/recovery policy to run.

**Expected:** The UI does not claim failure or success without evidence. Consequential actions are checked against authoritative status before another attempt.

### UI-05 — Stale result
**Setup:** Delay a response while allowing the player to change selection or close the owning screen.

**Steps:** Start the request, change selection or close, then allow the response to arrive.

**Expected:** The old result does not update an unrelated item, destroyed instance, or closed screen.

### UI-06 — Responsive extremes
**Setup:** Use the smallest and widest supported viewports.

**Steps:** Open the screen, navigate, scroll, and activate the primary action at each extreme.

**Expected:** No clipping or overlap; the primary action remains reachable; the information structure reflows intentionally.

### UI-07 — Text growth
**Setup:** Use long player names, long item names, translated labels, and the largest supported text preference.

**Steps:** Open the relevant screen and inspect every label and action.

**Expected:** Essential text remains readable; containers grow or reflow; no important action is clipped or pushed off-screen.

### UI-08 — Focus and input parity
**Setup:** Test the supported mouse, touch, keyboard, and gamepad paths.

**Steps:** Navigate every important control, open/close a modal, confirm, cancel, and return to the originating view.

**Expected:** Focus is visible and predictable; no action is available only through hover; modal close restores a useful focus destination.

### UI-09 — Interrupted motion and teardown
**Setup:** Start a panel transition or button tween.

**Steps:** Close or destroy the screen before the animation finishes; reopen it.

**Expected:** No stale completion callback changes the new screen; owned tweens and connections are cleaned up; final properties are stable.

### UI-10 — Realistic collection size
**Setup:** Populate a realistic upper-range inventory or shop list.

**Steps:** Scroll, filter, sort, select, and update an item.

**Expected:** The interface remains responsive; stable IDs preserve correct selection; a small data change does not require rebuilding the entire screen.

## Visual regression protocol

Capture before and after using:
- The same viewport and device orientation.
- The same screen and navigation state.
- The same selected/focused item.
- The same data and text lengths.
- The same camera and gameplay context.

Compare hierarchy, text readability, spacing, clipping, Z-order, status states, and gameplay obstruction. A screenshot cannot prove server validation, request correctness, or cleanup.

## Severity guidance

- **Blocker:** A core task cannot be completed, an unintended consequential action occurs, or authoritative state is corrupted.
- **Major:** Important information/action is unreachable, duplicated, misleading, or unusable on a supported device.
- **Minor:** Noticeable polish issue that does not prevent the task.
- **Trivial:** Cosmetic inconsistency with no meaningful usability impact.

## Release decision

A feature is ready only when applicable functional, visual, responsive, input, lifecycle, and performance checks have recorded results. Mark a test Blocked when the required device, server setup, or test condition was not available. Never convert an untested assumption into a Pass.

## Final evidence summary

Record:
- Build tested and date.
- Supported devices/inputs actually tested.
- Passed, failed, and blocked test IDs.
- Remaining known issues and severity.
- Screenshots/videos/logs location.
- Who reviewed the result.

Code generation, a successful import, or a clean-looking screenshot alone is not a production release test.
