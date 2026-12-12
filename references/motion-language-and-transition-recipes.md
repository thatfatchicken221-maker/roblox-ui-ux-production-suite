# Motion Language and Transition Recipes

## Assign motion a purpose
- Confirm: brief button press response.
- Enter: panel appears from a predictable direction.
- Exit: panel clears quickly and does not block the next task.
- Selection: a subtle change that persists until selection changes.
- Progress: value changes at a legible rate.
- Alert: attention is drawn to a meaningful new state.

## Starting timing ranges
- Micro feedback: approximately 0.08–0.18 seconds.
- Panel enter/exit: approximately 0.16–0.28 seconds.
- Multi-stage sequence: use only when the sequence communicates meaningful order.

These are visual tuning starting points, not Roblox requirements.

## Easing vocabulary
- Quad/Sine Out: gentle arrival and focus changes.
- Quad In: quick departure.
- Linear: steady progress.
- Back/Bounce: limited playful use where overshoot suits the game.

## Transition rules
- Keep a final stable position and size.
- Cancel conflicting tweens before starting a new state transition.
- Do not block input during a purely decorative animation.
- Do not hide important state changes behind motion.
- Cancel active tweens when the owning component is destroyed.
- Do not run a per-frame loop for ordinary UI transitions.

Roblox implementation guidance: [UI animation and tweens](https://create.roblox.com/docs/ui/animation).
