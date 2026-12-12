---
name: ui-polish-quality-assurance
description: Validate and polish Roblox interfaces using consistent component states, purposeful TweenService motion, event/tween cleanup, accessibility, performance profiling, screenshot comparison, and a structured Studio release gate.
---

# UI Polish & Quality Assurance — V3.1

## Mission

Polish should make state clearer and interactions feel responsive. It must not slow down the player, obscure information, or create maintenance/performance problems. QA is a production phase, not a decorative final pass.

## 1. Shared state language

Default, hover, focused, pressed, selected, disabled, pending, success, and error states must be visually distinguishable where relevant. Do not use colour alone; combine it with text, icon, shape, border, or position.

## 2. Motion tokens and rules

Define shared timing/easing for micro feedback, panel transitions, and meaningful sequences. Starting points: 0.08–0.18 seconds for small feedback and 0.16–0.28 seconds for panel transitions. These are design suggestions, not engine requirements.

Use TweenService for meaningful property transitions. Cancel conflicting tweens before starting a new state. Keep a final stable value. Never create tweens every frame.

## 3. Example tween controller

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

The screen/controller that creates the tween owns its cleanup. Disconnect events and cancel active tweens when the component is removed. Ensure completion callbacks do not update destroyed or replaced UI.

## 4. Accessibility and clarity

Keep text readable and contrast sufficient. Do not rely on colour alone for state. Label unfamiliar icons. Avoid tiny/tightly packed touch targets. Preserve visible keyboard/gamepad focus. Essential information must not exist only in hover tooltips. Allow longer translated labels and player names. Avoid rapid flashing and excessive pulsing. Honour a reduced-motion preference if the game implements one.

Do not promise screen-reader behaviour without testing actual objects, device, and platform.

## 5. Performance and lifecycle

Reuse components and update only changed properties. Avoid rebuilding entire trees for simple updates and avoid unnecessary per-frame polling. Disconnect event connections on teardown. Cancel active tweens. Avoid needless transparency layers, blur, gradients, nested instances, and unbounded list rebuilds. Use loading states for asset/network waits.

For performance issues, reproduce with a realistic number of cards/items and use Studio performance tools rather than guessing from an empty screen.

## 6. Visual regression

Capture the same screen at the same viewport before and after a change. Compare alignment, spacing, typography, wrapping, clipping, component states, Z-order, contrast, and responsive behaviour. Screenshot review is not runtime validation unless the UI was run in Studio.

## 7. Roblox Studio QA matrix

Function: all controls work; back/close/cancel/confirm paths work; loading/empty/error/success states are covered; network failures recover; reopening does not duplicate connections; server-backed outcomes are authoritative.

Visual: no clipping, overlap, hidden controls, or accidental scrollbars; tokens consistent; focus/selected/disabled/pending/error states visible; long labels fit; animations do not block tasks.

Platform: desktop/tablet/mobile checked where supported; touch targets usable; keyboard/gamepad tested where supported; safe areas and core UI do not obscure content.

Performance: no unnecessary per-frame work; events/tweens clean up; realistic lists remain responsive; asset loading does not freeze the whole screen.

Use references/studio-qa-playtest-matrix.md, references/studio-debugging-and-regression.md, references/ui-performance-release-gates.md, and references/component-states-motion-reference.md, and references/release-evidence-test-catalogue.md.

## Release gate

A new player can complete the primary task without coaching. Important state changes are communicated. The interface survives network failure, interrupted motion, and supported viewport changes. The actual result has been inspected in Roblox Studio Play mode. Code generation or successful import alone is not a test.

## V3.1 reference integration — functional, visual, lifecycle and release verification

Use the catalogue as repeatable test cases and record actual evidence. Do not mark an untested case as passed.
