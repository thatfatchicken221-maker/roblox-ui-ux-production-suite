# Component States and Motion Reference

This guide defines a shared vocabulary for interactive components and restrained motion.

## State matrix

| Component | Default | Hover / Focus | Pressed | Disabled | Pending |
|---|---|---|---|---|---|
| Button | Clear action | Visible emphasis | Brief response | Unavailable cue | Status + no duplicate activation |
| Tab | Inactive label | Focus outline | Activation response | Only if unavailable | Usually not applicable |
| Item card | Neutral card | Border/scale cue | Brief response | Lock/unavailable label | Skeleton/loading |
| Slider | Track + value | Focus outline | Thumb movement | Muted but readable | Usually not applicable |
| Toggle | Clear on/off | Focus outline | Immediate response | Explicit unavailable state | Saving indicator if async |

Do not communicate state only through colour. Use shape, icon, text, position, or motion as another cue.

## Motion purpose
Motion can confirm input, explain a panel transition, show a value changing, draw attention to a relevant state, or connect related screens.

Motion should not delay the task, hide information behind a flourish, constantly pulse/flash, animate every element independently, or become the only state signal.

## Timing starting points
For small feedback, try 0.08–0.18 seconds. For panel transitions, try 0.16–0.28 seconds. These are design starting points, not platform requirements. Tune in gameplay.

- Quad or Sine Out: gentle entrances and focus changes.
- Quad In: exits that should clear quickly.
- Linear: progress moving at constant rate.
- Back or Bounce: playful moments where overshoot suits the game's style.

## Tween lifecycle
- Keep a reference to the active tween.
- Cancel an older tween before starting a conflicting one.
- Restore stable final values when a panel closes or is destroyed.
- Disconnect event connections when a component is removed.
- Do not create tweens every frame.
- Avoid animating properties that trigger unnecessary layout rebuilds.

## Example: simple state transition helper

~~~lua
--!strict
local TweenService = game:GetService("TweenService")

local activeTweens: {[Instance]: Tween} = {}

local function tweenObject(
    object: GuiObject,
    duration: number,
    goals: {[string]: any}
): Tween
    local previous = activeTweens[object]
    if previous then
        previous:Cancel()
    end

    local tween = TweenService:Create(
        object,
        TweenInfo.new(
            duration,
            Enum.EasingStyle.Quad,
            Enum.EasingDirection.Out
        ),
        goals
    )

    activeTweens[object] = tween
    tween.Completed:Once(function()
        if activeTweens[object] == tween then
            activeTweens[object] = nil
        end
    end)

    tween:Play()
    return tween
end

return tweenObject
~~~

If a UI component can be destroyed while a tween is active, cancel it and clear its reference during component cleanup.

## Interaction-state review
For each component, ask: How does the player know it is interactive? What is its focused state? What happens on activation? What indicates pending? What happens on failure? How does it behave on touch/gamepad? Does it remain usable if animation is interrupted?

## Final checklist
Motion reinforces meaning; related components share timing; essential actions are not delayed; focus states remain visible; no unnecessary flashing; tweens/connections are cleaned up; interface remains usable if motion is interrupted.
