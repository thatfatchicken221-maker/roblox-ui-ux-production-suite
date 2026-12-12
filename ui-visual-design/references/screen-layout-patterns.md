# Screen Layout Pattern Library

Use these original annotated blueprints as starting points. The diagrams show hierarchy and relationships, not exact screen coordinates.

## 1. Main menu / title screen
Good for experiences where players should understand the game identity and start quickly.

~~~text
+------------------------------------------------------+
| LOGO / GAME TITLE                   PROFILE / SETTINGS|
|                                                      |
|                 HERO ART / SCENE                     |
|             short subtitle or status                 |
|                                                      |
|                 [      PLAY      ]                   |
|              [  Continue / Party ]                   |
|                                                      |
|  Updates / News                 Version / Credits     |
+------------------------------------------------------+
~~~

**Annotations:** Keep one dominant action. Use hero art to establish tone, not hide controls. Secondary options should not compete with Play. On narrow screens, stack the action group and move low-frequency links into a compact menu.

**Avoid:** five equally bright buttons, decorative title text that crowds the action, or backgrounds that make labels unreadable.

## 2. In-game HUD
Good for real-time play where key information must remain visible without taking over the screen.

~~~text
+------------------------------------------------------+
| [HP / SHIELD]       OBJECTIVE / TIMER       [PAUSE]  |
|                                                      |
|                    GAME VIEW                         |
|                                                      |
|                                                      |
| [STATUS / ALERT]       [ACTION]          [HOTBAR]    |
+------------------------------------------------------+
~~~

**Annotations:** Place persistent high-priority information near stable edges. Keep the centre clear. Group closely related resources. Temporary alerts should not become permanent clutter. Test against Roblox core UI and device safe areas.

## 3. Inventory / collection
Good for browsing owned items, equipment, cosmetics, or collectables.

~~~text
+------------------------------------------------------+
| INVENTORY                         SEARCH   [CLOSE]   |
| [All] [Equipment] [Cosmetics] [Materials]             |
|------------------------------------------------------|
| +----------+ +----------+ +----------+ +----------+   |
| | ITEM 01  | | ITEM 02  | | ITEM 03  | | ITEM 04  |   |
| | name     | | name     | | name     | | name     |   |
| +----------+ +----------+ +----------+ +----------+   |
| | ITEM 05  | | ITEM 06  | | ITEM 07  | | ITEM 08  |   |
| +----------+ +----------+ +----------+ +----------+   |
|------------------------------------------------------|
| SELECTED ITEM DETAILS          [EQUIP] [OTHER]       |
+------------------------------------------------------+
~~~

**Annotations:** Put filters near the collection they control. Use consistent card size and image regions. Distinguish owned, equipped, locked, new, and selected states. On mobile, reduce columns and move details into a sheet or separate page. Design loading, empty, and no-results states.

## 4. Shop / purchase flow

~~~text
+------------------------------------------------------+
| SHOP                 CURRENCY BALANCE       [CLOSE]  |
| [Featured] [Items] [Bundles] [Owned]                  |
|------------------------------------------------------|
| +---------------------+  ITEM NAME                   |
| |                     |  Useful description          |
| |    ITEM PREVIEW     |  Key attributes / contents   |
| |                     |  Price: ### currency          |
| +---------------------+  [ PURCHASE ]                |
|                          ownership / availability     |
|------------------------------------------------------|
| Related items / featured offer                        |
+------------------------------------------------------+
~~~

**Annotations:** Show price and contents before purchase. Make owned, unavailable, limited, and insufficient-currency states explicit. The server must validate purchases and grants; a client button press is never proof of success.

## 5. Settings

~~~text
+------------------------------------------------------+
| SETTINGS                                  [CLOSE]   |
| [Gameplay] [Audio] [Graphics] [Controls] [Access.]   |
|------------------------------------------------------|
| Music volume             [------O----]  70%           |
| Sound effects            [----O------]  45%           |
| Camera shake             [ ON / OFF ]                 |
| Damage numbers           [ ON / OFF ]                 |
|------------------------------------------------------|
| [Restore defaults]                     [DONE]         |
+------------------------------------------------------+
~~~

**Annotations:** Group related controls. Use sliders for continuous values and toggles for binary values. Explain unusual settings in plain language. Make reset scope clear and make accessibility settings easy to find.

## 6. Modal / confirmation

~~~text
+--------------------------------------+
|             CONFIRM ACTION           |
|                                      |
|  Explain the actual consequence      |
|                                      |
|       [CANCEL]       [CONFIRM]        |
+--------------------------------------+
~~~

State the consequence rather than asking a vague "Are you sure?". Make Cancel easy to find. Decide whether the background is blocked. Restore focus to the opener where practical.

## 7. Toast / status message

~~~text
+--------------------------------------+
| [ICON]  Item added to inventory      |
+--------------------------------------+
~~~

Use for brief non-blocking feedback. Keep messages specific. Do not use a toast for a decision that requires input. Important errors need a recovery route.

## Pattern selection
- Full screen: focused task with many controls or dense content.
- Side panel: details while retaining context from the game view.
- Modal: short decision that temporarily blocks the underlying task.
- Toast: brief status that requires no response.
- Bottom sheet: touch-friendly detail or action panel.
- Avoid stacking many modals; it makes navigation fragile.

## Handoff checklist
Specify screen purpose, hierarchy, component list, navigation entry/exit, interactive states, target devices, overflow behaviour, and failure/empty states.
