# Visual Design Casebook — V3.1

A practical visual reference for turning a game brief and supplied inspiration into a coherent, buildable Roblox interface. These are original layout specimens, not screenshots to copy. Proportions are illustrative; adapt them to the task, art direction, and supported viewport.

## The composition model

A polished screen usually has three layers:

1. **Anchor:** the strongest focal point or primary task.
2. **Support:** the information needed to understand or complete that task.
3. **Quiet space:** areas deliberately kept clear so the important content can breathe.

Do not make every panel, card, label, and icon equally loud. Establish hierarchy before adding decoration.

## Case A — Focused main menu

~~~text
+-----------------------------------------------------------+
| [GAME MARK]                                  [PROFILE]    |
|                                                           |
|                  WORLD / CHARACTER ART                    |
|                                                           |
|                  GAME TITLE                               |
|                  one short supporting line                |
|                                                           |
|                  [       PLAY       ]                     |
|                  [ Continue / Party ]                     |
|                                                           |
| [News] [Codes] [Settings]                 [Credits]        |
+-----------------------------------------------------------+
~~~

**Why it works**
- The game identity is visible without competing with the main action.
- Play is the single dominant control.
- Secondary destinations are grouped and visually quieter.
- The background supports the game's mood but does not reduce text contrast.

**Build notes**
- Choose the hero artwork from supplied assets or explicitly approved assets.
- Keep title, subtitle, and action group aligned to one deliberate axis.
- Define a clear minimum width for the Play control.
- On narrow layouts, keep Play visible and move low-frequency destinations into a menu or compact row.
- Do not invent news, player counts, currencies, badges, or game logos to fill empty space.

## Case B — Inventory with inspectable details

~~~text
+-----------------------------------------------------------+
| INVENTORY                                  [SEARCH] [X]   |
| [ALL] [GEAR] [COSMETICS] [MATERIALS]                       |
|-----------------------------------------------------------|
| +----------+ +----------+ +----------+ +----------+       |
| |  ICON    | |  ICON    | |  ICON    | |  ICON    |       |
| | Item A   | | Item B   | | Item C   | | Item D   |       |
| | OWNED    | | EQUIPPED | | LOCKED   | | NEW      |       |
| +----------+ +----------+ +----------+ +----------+       |
|                                                           |
| SELECTED ITEM                                              |
| Name · useful description                 [EQUIP] [MORE]   |
+-----------------------------------------------------------+
~~~

**Why it works**
- Filters sit close to the content they control.
- Repeated cards share a stable structure.
- Selected, equipped, owned, locked, and new are not represented as one state.
- Details remain visible while the player compares items on a wide screen.

**Build notes**
- Use consistent image wells, title baselines, padding, and card heights.
- Show selection separately from ownership and equipped state.
- Provide loading, empty, no-results, and error states.
- For compact screens, reduce columns before shrinking essential text; move details into a sheet or separate page.
- A card selection is an intent, not proof that the server will equip or grant an item.

## Case C — Shop with clear purchase information

~~~text
+-----------------------------------------------------------+
| SHOP                         BALANCE: [VALUE]       [X]   |
| [FEATURED] [ITEMS] [BUNDLES] [OWNED]                      |
|-----------------------------------------------------------|
| +----------------------+  ITEM NAME                       |
| |                      |  What the player receives        |
| |    ITEM PREVIEW      |  Important attributes             |
| |                      |  Price / availability              |
| +----------------------+  [       PURCHASE       ]        |
|                           Owned / pending / unavailable    |
|-----------------------------------------------------------|
| Related items, only when useful                            |
+-----------------------------------------------------------+
~~~

**Why it works**
- The player can inspect the item and understand the offer before acting.
- Price, contents, ownership, and availability are grouped.
- The action changes to reflect pending or completed state.

**Build notes**
- Never hide material purchase conditions in tiny captions.
- Do not claim success until the server confirms it.
- Handle insufficient currency, already-owned, unavailable, and network-unknown outcomes.
- Avoid fake countdowns or scarcity labels.

## Case D — In-game HUD

~~~text
+-----------------------------------------------------------+
| [VITALS]             OBJECTIVE / TIMER              [MENU] |
|                                                           |
|                                                           |
|                     GAMEPLAY VIEW                         |
|                                                           |
|                                                           |
| [TEMP STATUS]             [ACTION]              [HOTBAR]  |
+-----------------------------------------------------------+
~~~

**Why it works**
- The centre remains available for gameplay.
- Persistent information sits near predictable edges.
- Temporary information is visually distinct from permanent status.

**Build notes**
- Check overlap with Roblox core UI, mobile controls, and device cutouts.
- Keep urgent information concise and readable at actual play size.
- Do not let decorative frames consume more space than the information they contain.
- Test at the actual camera distance and gameplay brightness.

## Turn a reference into buildable decisions

For each supplied screenshot, create a small evidence table:

| Question | Record |
|---|---|
| What is directly visible? | Position, relative size, visible text, colour, borders, icons |
| What is inferred? | Likely interaction, hidden states, layout intent |
| What is unknown? | Unseen hover/focus states, exact fonts, behaviour, asset source |
| What should be preserved? | Distinctive hierarchy and useful composition decisions |
| What should change? | Game-specific content, usability problems, responsive issues |

Never claim an inferred property is visible evidence. Do not reproduce another game's logo, characters, proprietary artwork, or exact distinctive branding. Borrow general design principles, not identity.

## Before/after visual critique

A weak redesign often adds more effects without improving the task. A strong redesign:
- Makes the primary action easier to find.
- Improves text contrast and scan order.
- Gives related controls consistent spacing and shape.
- Clarifies selected, pending, disabled, and error states.
- Removes clutter that does not support the task.
- Preserves what already works in the reference.

Compare before and after at the same viewport, screen, data, and interaction state. Otherwise the comparison is not reliable.

## Visual quality checklist

- One clear focal point.
- Consistent alignment and spacing rhythm.
- Readable type hierarchy with no essential micro-text.
- Coherent icon family and meaningful icon labels.
- Consistent card and button construction.
- Deliberate colour roles; status colours are not decorative accents.
- Real assets or clearly identified placeholders.
- Loading, empty, error, selected, disabled, and pending states specified where relevant.
- Narrow-screen behaviour described before the wide layout is considered finished.

## Design handoff card

Provide:
- Screen purpose and player task.
- Layout regions and their relative proportions.
- Primary, secondary, and tertiary hierarchy.
- Component list and content.
- Shared colour, type, spacing, shape, and motion tokens.
- Component states and feedback.
- Required real assets and missing assets.
- Wide and compact behaviour.
- Observed facts, assumptions, and unresolved questions.
- A visual acceptance checklist.

A design is ready for engineering when another developer can build the intended hierarchy without inventing missing content or behaviour.
