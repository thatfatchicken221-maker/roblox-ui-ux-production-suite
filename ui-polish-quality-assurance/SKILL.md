---
name: ui-polish-quality-assurance
description: Add restrained UI motion and micro-interactions, improve accessibility and clarity, test visual consistency and performance, and run a Roblox Studio UI quality checklist. Use before finalising or shipping a game interface.
---

# UI Polish & Quality Assurance — V1.1

## Mission

Polish should clarify state and make interactions feel responsive. It should not distract from gameplay, hide information, or make the interface slower to use.

## Motion principles

- Use short, purposeful transitions for hover, press, open, close, selection, and progress feedback.
- Use consistent easing and durations across related components.
- Avoid animating every element independently when one grouped transition is clearer.
- Do not make an essential action wait for a long decorative animation.
- Ensure a panel remains usable if an animation is interrupted or skipped.
- Do not use flashing or rapid motion as a default feedback technique.

## Example: reusable hover/press tween

This LocalScript example adds subtle scale feedback to one GuiButton using a UIScale. For touch and gamepad, also ensure the selected or focused state is clearly visible; hover alone is not enough.

~~~lua
--!strict
local TweenService = game:GetService("TweenService")
local button = script.Parent :: GuiButton

local scale = button:FindFirstChildOfClass("UIScale") :: UIScale?
if not scale then
    scale = Instance.new("UIScale")
    scale.Scale = 1
    scale.Parent = button
end

local activeTween: Tween? = nil
local function animateTo(targetScale: number, duration: number)
    if activeTween then
        activeTween:Cancel()
    end

    local info = TweenInfo.new(
        duration,
        Enum.EasingStyle.Quad,
        Enum.EasingDirection.Out
    )

    activeTween = TweenService:Create(scale, info, {
        Scale = targetScale,
    })
    activeTween:Play()
end

button.MouseEnter:Connect(function()
    animateTo(1.035, 0.12)
end)

button.MouseLeave:Connect(function()
    animateTo(1, 0.12)
end)

button.Activated:Connect(function()
    animateTo(0.97, 0.06)
    task.delay(0.07, function()
        if button.Parent then
            animateTo(1, 0.1)
        end
    end)
end)
~~~

For production, connect and clean up event handlers with the component lifecycle. Avoid stacking multiple UIScale objects or creating a new tween on every frame.

## Accessibility and clarity checks

- Do not rely on colour alone to communicate success, failure, selection, or rarity.
- Keep important text readable and provide enough contrast against its background.
- Use clear labels for unfamiliar icons.
- Avoid overly small hit targets and tightly packed controls.
- Preserve keyboard and gamepad focus visibility where supported.
- Do not put essential instructions only in hover tooltips.
- Allow text to wrap or grow where needed; check translated strings and longer player names.
- Keep animation from being the only signal that a state changed.

## Performance and maintainability

- Avoid rebuilding entire UI trees for small text or state changes.
- Reuse components and update only the properties that changed.
- Avoid unnecessary per-frame loops for ordinary UI updates; respond to events or state changes.
- Disconnect event connections and cancel active tweens when components are removed.
- Avoid excessive transparency layers, blur effects, gradients, and nested UI objects without a visual reason.
- Keep asset loading and network-dependent content from blocking the entire interface.
- Use placeholders or loading states where content may take time to appear.

## Visual regression review

For each screen, capture a screenshot at the same viewport size before and after a change. Compare:

- Alignment and margins.
- Typography and wrapping.
- Component sizes and state appearance.
- Z-order and clipping.
- Contrast and readability.
- Responsive behaviour at the same device presets.

A visual review is not an in-Studio test unless the interface has actually been run in Studio.

## Reference library workflow

Use ../references/component-states-motion-reference.md as the shared state vocabulary and motion baseline. Use ../references/typography-iconography-reference.md when reviewing readability and icon meaning, and ../references/settings-accessibility-reference.md for accessible settings and preference controls. Treat the guides as review aids; confirm final behaviour in Roblox Studio.

## Studio QA checklist

### Functionality
- Every button and input does the correct action.
- Close, back, cancel, and confirm paths work.
- Loading, empty, success, and error states are covered.
- Network-dependent actions recover from failure.
- Reopening screens does not duplicate connections or cause stale state.

### Visual quality
- Components share a consistent design system.
- Text and icons are aligned and legible.
- No clipping, overlap, accidental scrollbars, or hidden controls.
- Focus, selected, disabled, and pending states are visible.
- Animations are smooth and do not block the task.

### Cross-platform
- Desktop, mobile, and tablet layouts are checked where supported.
- Touch targets are usable.
- Keyboard and gamepad navigation is tested where supported.
- Safe areas and Roblox core UI are not obscuring key content.

### Final acceptance
- A player unfamiliar with the UI can complete the primary task without coaching.
- Every important state change is communicated clearly.
- The UI remains functional if an animation does not complete.
- The actual Roblox Studio result has been inspected in Play mode.
