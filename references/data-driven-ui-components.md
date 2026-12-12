# Data-Driven UI Components

Use a consistent data contract to render collections without duplicating layout logic.

## Stable item identity

Use an ID that remains the same when the list is filtered or sorted. Never use the card's current display index as the item ID.

## Display model example

~~~lua
--!strict
export type ItemViewData = {
    Id: string,
    Name: string,
    Description: string?,
    Icon: string,
    Category: string,
    Owned: boolean,
    Equipped: boolean,
    Count: number?,
}

local example: ItemViewData = {
    Id = "starter_compass",
    Name = "Compass",
    Description = "Points toward the objective.",
    Icon = "rbxassetid://0", -- Replace with an approved asset.
    Category = "Utility",
    Owned = true,
    Equipped = false,
    Count = 1,
}
~~~

This display model does not grant ownership or prove that the server considers the item valid.

## Rendering flow

1. Receive or request a trusted display dataset.
2. Validate its shape before rendering.
3. Sort/filter on the appropriate side for the data size and security needs.
4. Create or update cards using stable IDs.
5. Preserve selected ID when sorting if it still exists.
6. Show loading, empty, no-results, and error states.
7. Destroy cards and disconnect their events when removed.

## Card state separation

Keep these concepts distinct:
- Selected: currently inspected.
- Equipped: currently active.
- Owned: player possesses it.
- Locked: unavailable due to a requirement.
- New: not yet viewed.
- Pending: action in progress.

Do not encode all of these into one boolean.

## Large collections

For modest lists, a ScrollingFrame with a tested layout is often sufficient. For large collections, consider paging or a virtualised rendering strategy. Do not instantiate an unlimited number of heavy card trees at once. Profile a realistic item count before adding complexity.

## Empty and no-results states

Empty collection: explain that the player has no items and provide a relevant next action if one exists.

No results: explain that the current filter/search produced no matches and provide a clear reset action.

Loading: show a stable placeholder rather than a blank panel.

Failure: explain that data could not be loaded and provide a retry path when safe.

## Security boundary

The UI may display data, but the server validates ownership, currency, permissions, and grants. Never let a card click directly modify authoritative state.
