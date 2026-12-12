# HUD Reference Patterns

A HUD should communicate the minimum information players need for the next decision. Density depends on genre, camera, pace, and player attention.

## Priority tiers
**Tier 1 — immediate survival or task state:** health, critical resource, round timer, active objective, urgent alert. Keep consistently positioned and readable.

**Tier 2 — frequent decisions:** ammo, ability cooldowns, current tool, selected item, nearby task progress. Keep near the relevant action area.

**Tier 3 — occasional reference:** currency, match score, collection progress, quest summary, team roster. Make accessible without letting it dominate gameplay.

## Minimal survival HUD

~~~text
+----------------------------------------------------+
| [HEALTH BAR]                       [OBJECTIVE ICON] |
|                                                    |
|                   CLEAR VIEW                       |
|                                                    |
| [ITEM / TOOL]                         [ACTION]     |
+----------------------------------------------------+
~~~

Use when the environment and player movement are the focus. Keep only health, one objective cue, and essential controls visible.

## Ability / action HUD

~~~text
+----------------------------------------------------+
| [HEALTH]       ROUND / OBJECTIVE         [PAUSE]    |
|                                                    |
|                    GAME VIEW                       |
|                                                    |
| [MOVE / CONTEXT]             [A1] [A2] [A3]        |
|                              cooldown indicators   |
+----------------------------------------------------+
~~~

Use when players make frequent ability decisions. Show cooldown progress and a clear unavailable state. Avoid giving every ability a huge label if the icon and a short hint are sufficient.

## Hotbar / item HUD

~~~text
+----------------------------------------------------+
| [HEALTH / RESOURCE]                  [OBJECTIVE]    |
|                                                    |
|                    GAME VIEW                       |
|                                                    |
|                 [1][2][3][4][5]                    |
|                  selected slot                     |
+----------------------------------------------------+
~~~

Keep slot order stable. Highlight selection with more than a subtle colour shift: add a border, scale change, or clear mark. On touch, enlarge targets and avoid crowding movement controls.

## HUD rules
- Anchor groups to predictable screen regions.
- Leave the centre and important interaction area clear.
- Pair a meter with a number only when precision adds value.
- Use text as well as colour for critical states.
- Animate values smoothly but keep urgent changes immediately legible.
- Avoid excessive permanent notifications.
- Design for the game's camera and pace.

## Meter anatomy
A clear meter has context or a label, current fill, optional useful numeric value, distinct critical state, and a contrasting background track. Depleted and empty states must remain distinguishable.

## Placement worksheet
Record essential information, collapsible information, Roblox core UI locations, touch zones, camera focal region, input needs, and smallest supported viewport.

For implementation, review the [ScreenGui safe-area reference](https://create.roblox.com/docs/reference/engine/classes/ScreenGui) and [Roblox HUD meter tutorial](https://create.roblox.com/docs/tutorials/use-case-tutorials/ui/create-hud-meters).
