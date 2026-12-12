# Inventory and Shop Reference Patterns

Inventory answers "What do I own and what can I do with it?" A shop answers "What is available and what will I receive if I choose it?" Keep those goals distinct.

## Inventory anatomy

~~~text
+----------------------------------------------------+
| INVENTORY                 SEARCH           [CLOSE] |
| [ALL] [TOOLS] [COSMETICS] [MATERIALS]               |
|----------------------------------------------------|
| ITEM GRID                         | ITEM DETAILS   |
| +------+ +------+ +------+        | Name           |
| | Icon | | Icon | | Icon |        | Description    |
| | Name | | Name | | Name |        | Attributes     |
| +------+ +------+ +------+        | [EQUIP]        |
| +------+ +------+ +------+        | [OTHER ACTION] |
| | Icon | | Icon | | Icon |        |                |
| +------+ +------+ +------+        |                |
+----------------------------------------------------+
~~~

### Inventory states
Owned and available; equipped; selected; locked; new/unseen; empty inventory; filter has no results; loading/syncing.

Use a selected outline/shape plus a label or icon. Use a separate equipped indicator. Do not use rarity colour as the only source of item identity.

## Item card anatomy
1. Image/icon region with consistent aspect ratio.
2. Short item name.
3. Optional rarity/category marker.
4. Owned/equipped/locked state.
5. Optional count.

Keep card actions in the detail panel or a predictable overflow menu unless fast actions are central to the game.

## Shop anatomy

~~~text
+----------------------------------------------------+
| SHOP                     BALANCE            [CLOSE]|
| [FEATURED] [ITEMS] [BUNDLES] [OWNED]                |
|----------------------------------------------------|
| ITEM LIST / GRID              | PREVIEW / DETAILS  |
| +------+ +------+             | Preview image      |
| |Item A| |Item B|             | Name / description |
| |Price | |Price |             | What is included   |
| +------+ +------+             | Price / ownership  |
|                               | [PURCHASE]         |
+----------------------------------------------------+
~~~

### Purchase states
Available; already owned; insufficient currency; unavailable; pending server response; succeeded; failed with retry or dismiss.

A purchase button must never claim success merely because the client fired a RemoteEvent. Show pending state, receive an authoritative server response, and update ownership/balance from trusted server data. Never trust a client-supplied price or grant decision.

## Search, sort, and filters
- Put search near the list it affects.
- Make active filters visible and easy to clear.
- Label the active sort rule.
- Preserve scroll position when returning from details where practical.
- Provide a useful no-results state.

## Mobile adaptation
Reduce grid columns, not card readability. Move detail into a bottom sheet or separate view. Keep back/close and primary actions reachable. Do not require hover to reveal essential information.

## Presentation data example
This is display data, not an authoritative inventory source.

~~~lua
--!strict
export type ItemCardData = {
    Id: string,
    DisplayName: string,
    Icon: string,
    Category: string,
    IsOwned: boolean,
    IsEquipped: boolean,
    Count: number?,
}

local exampleItem: ItemCardData = {
    Id = "starter_compass",
    DisplayName = "Compass",
    Icon = "rbxassetid://0", -- Replace with a real, approved asset ID.
    Category = "Utility",
    IsOwned = true,
    IsEquipped = false,
    Count = 1,
}
~~~

Do not ship placeholder asset IDs. The server must provide or validate authoritative ownership and inventory changes.

## Completion checklist
Players can distinguish owned/equipped/locked/selected items; details and prices are readable; filters have clear active and empty states; purchase outcomes are handled; server validates purchases; mobile reflows rather than merely shrinking desktop.
