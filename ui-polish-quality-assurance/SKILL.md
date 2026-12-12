---
name: ui-polish-quality-assurance
description: Finalise Roblox interfaces through consistent component states, purposeful TweenService motion, cleanup, accessibility and readability checks, performance review, visual regression, and structured Roblox Studio QA.
---

# UI Polish & Quality Assurance — V2.0

## Mission

Polish makes state and interaction clearer. It must not slow down the player, obscure information, or create maintenance problems. QA is part of production, not just a cosmetic final pass.

## Shared state language

Default, hover, focused, pressed, selected, disabled, pending, success, and error states must be visually distinguishable where relevant. Do not rely on colour alone; combine colour with text, shape, icon, border, or position.

## Motion system

Define shared timing/easing tokens for micro feedback, panel transitions, and meaningful sequences. Small feedback may start around 0.08–0.18 seconds and panel transitions around 0.16–0.28 seconds. These are tuning suggestions, not engine requirements.

Use TweenService for meaningful property transitions. Avoid per-frame tween creation and conflicting tweens that overwrite a newer state.

## Example tween controller

~~~lua
--!strict
local TweenService = game:GetService("TweenService")

local TweenController = {}
TweenController.__index = TweenController

function TweenController.new()
    return setmetatable({
        Active = {} :: {[Instance]: Tween},
    }, TweenController)
end

function TweenController:Play(
    object: Instance,
    duration: number,
    goals: {[string]: any}
): Tween
    local previous = self.Active[object]
    if previous then
        previous:Cancel()
        self.Active[object] = nil
    end

    local tween = TweenService:Create(
        object,
        TweenInfo.new(duration, Enum.EasingStyle.Quad, Enum.EasingDirection.Out),
        goals
    )

    self.Active[object] = tween
    tween.Completed:Once(function()
        if self.Active[object] == tween then
            self.Active[object] = nil
        end
    end)

    tween:Play()
    return tween
end

function TweenController:Cancel(object: Instance)
    local tween = self.Active[object]
    if tween then
        tween:Cancel()
        self.Active[object] = nil
    end
end

function TweenController:Destroy()
    for object, tween in pairs(self.Active) do
        tween:Cancel()
        self.Active[object] = nil
    end
end

return TweenController
~~~

The owning screen/controller must clean up active tweens and event connections when the component is removed. Check object lifetime before completion callbacks update UI.

## Accessibility and clarity

Keep text readable and contrast sufficient. Do not rely on colour alone for state. Label unfamiliar icons. Avoid tiny/tightly packed touch targets. Preserve visible keyboard/gamepad focus. Essential information must not exist only in hover tooltips. Allow longer translated labels and player names. Avoid rapid flashing and excessive pulsing. If the game implements a reduced-motion preference, honour it consistently.

Do not promise screen-reader behaviour without testing the actual UI objects, device, and platform.

## Performance and lifecycle

Reuse components and update only changed properties. Avoid rebuilding entire trees for simple updates and avoid unnecessary per-frame polling. Disconnect events when components are removed. Cancel active tweens on teardown. Avoid needless transparency layers, blur, gradients, nested instances, and expensive list rebuilds. Use loading states for asset/network waits.

## Visual regression

Capture consistent before/after images at the same viewport and compare alignment, spacing, typography, wrapping, clipping, component states, Z-order, contrast, and responsive behaviour. Screenshot review is not runtime validation unless the UI was actually run in Studio.

## Roblox Studio QA matrix

Function: every button/input works; back/close/cancel/confirm paths work; loading/empty/error/success states are covered; network failures recover; reopening does not duplicate connections; server-backed outcomes are authoritative.

Visual: no clipping, overlap, hidden controls, or accidental scrollbars; typography and tokens are consistent; focused/selected/disabled/pending/error states are visible; long labels fit; animations do not block the task.

Platform: desktop/tablet/mobile checked where supported; touch targets usable; keyboard/gamepad tested where supported; safe areas and Roblox core UI do not obscure important content.

Performance: no unnecessary per-frame work; events/tweens clean up; realistic lists remain responsive; asset loading does not freeze the whole interface.

## Skill-local reference files

These files are bundled inside this skill's own references folder:
- [Component states and motion](references/component-states-motion-reference.md)
- [Studio QA playtest matrix](references/studio-qa-playtest-matrix.md)

Use them during state review, motion tuning, lifecycle cleanup, and final acceptance testing.

## Release gate

A new player can complete the primary task without coaching. Important state changes are communicated. The interface survives network failure, interrupted motion, and supported viewport changes. The actual result has been inspected in Roblox Studio Play mode. Code generation or successful import alone is not a test.
