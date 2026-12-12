# Studio Debugging and Visual Regression

## Debug in a controlled order

1. Reproduce the problem in Play mode.
2. Read the first relevant Output error.
3. Inspect the target instance in Explorer.
4. Check whether its parent exists and is enabled/visible.
5. Check layout object ownership, AnchorPoint, Size, Position, ZIndex, clipping, and constraints.
6. Check script context and client/server execution.
7. Check event connection count and async lifetime.
8. Fix the root cause, then retest the full interaction.

Do not rewrite the entire screen to fix one misplaced child. Determine whether a layout object or controller owns that property.

## Visual regression protocol

Capture before and after at:
- Same viewport.
- Same game state.
- Same screen/panel.
- Same selected/focused item.
- Same content length.

Compare alignment, spacing, typography, clipping, z-order, component states, and responsive behaviour. A screenshot cannot verify remote security or runtime logic.

## Runtime vs visual validation

Visual review: hierarchy, spacing, type, states, contrast, and clipping.

Runtime review: activation, navigation, async result, error path, cleanup, input parity, and performance.

Passing one does not imply passing the other.
