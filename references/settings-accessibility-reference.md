# Settings and Accessibility Reference

Settings should be easy to locate, understandable without technical knowledge, and safe to change.

## Suggested categories
- Gameplay: camera options, hints, damage numbers, vibration.
- Audio: music, effects, dialogue, master volume.
- Graphics: visual effects density or supported quality choices.
- Controls: sensitivity, inversion, button hints, keybinds where supported.
- Accessibility: text size, contrast, reduced motion where implemented, captions or relevant support.
- Privacy/social: only features the experience actually supports.

Do not add empty categories. Avoid burying frequently used controls several screens deep.

## Choose the right control

| Setting type | Recommended control |
|---|---|
| On/off choice | Toggle with clear state text |
| Continuous amount | Slider with visible value |
| Small fixed set | Segmented choices or dropdown |
| Key binding | Capture/rebind interaction with cancel/reset |
| Destructive reset | Explicit confirmation and clear scope |
| Informational choice | Short description beside the control |

## Example settings layout

~~~text
+----------------------------------------------------+
| SETTINGS                                  [CLOSE] |
| [GAMEPLAY] [AUDIO] [GRAPHICS] [ACCESSIBILITY]      |
|----------------------------------------------------|
| Music volume           [---------O--]  75          |
| Effects volume         [------O-----]  55          |
| Dialogue captions      [ ON ]                       |
| Screen shake           [ OFF ]                      |
|----------------------------------------------------|
| [RESET THIS PAGE]                    [DONE]        |
+----------------------------------------------------+
~~~

## Accessible interaction principles
- Do not rely on colour alone to show enabled, disabled, success, or error.
- Keep important text readable and controls separated.
- Make keyboard/gamepad focus visible.
- Keep a clear cancel/back route.
- Avoid rapid flashing or continuous pulsing.
- If a reduced-motion preference exists, honour it consistently.
- Allow text to grow and consider longer translated strings.
- Essential instructions should not exist only as an image or hover tooltip.

## Safe defaults and reset behaviour
Choose defaults that do not hide essential information. Make reset scope clear. Persist preferences through the project's legitimate data system; do not imply a setting is saved until saving succeeds. If saving fails, show an understandable message.

## Test cases
Can players find settings quickly? Do they understand every toggle? Is the slider value visible? Is focus obvious? Can they reset without losing unrelated preferences? Do longer strings fit? Are saved changes confirmed and failures communicated?

Do not promise screen-reader behaviour without testing the actual UI, object types, device, and platform.
