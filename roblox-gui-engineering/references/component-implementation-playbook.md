# Component Implementation Playbook — V3.1

Use this playbook to translate a visual specification into Roblox instances and maintainable Luau. The examples describe patterns; adapt paths, classes, data contracts, and ownership to the actual project.

## Start with an instance map

Before writing code, map the existing Explorer hierarchy and identify the owner of each responsibility.

~~~text
StarterGui
└── GameUI (ScreenGui)
    ├── Screens
    │   ├── Inventory
    │   └── Shop
    ├── Components
    │   ├── PrimaryButton
    │   ├── ItemCard
    │   └── Modal
    └── UIController (LocalScript)

ReplicatedStorage
└── Shared
    └── UI
        └── Theme (ModuleScript)

ServerScriptService
└── Services
    └── InventoryService
~~~

This is one possible structure, not a required migration target. Preserve working project names and paths unless there is a clear reason to change them.

## Component contract

Every reusable component should define:

| Contract field | Example |
|---|---|
| Purpose | Display and select one inventory item |
| Required instance | Frame containing a GuiButton |
| Inputs | Stable item ID and display model |
| Outputs | Selection intent with item ID |
| States | Default, focused, selected, disabled, pending |
| Layout | Minimum readable card size; responsive content rules |
| Ownership | Screen controller owns event connection |
| Cleanup | Disconnect signals and cancel owned tweens |
| Dependencies | Theme module and approved icon assets |

A component should not silently become responsible for server authority, navigation, persistence, and visual rendering at once.

## Separate display data from authority

A client display model may contain fields such as ID, name, icon, category, description, and visible status. It does not prove ownership or eligibility.

~~~lua
--!strict
export type ItemDisplay = {
    Id: string,
    Name: string,
    Description: string?,
    Icon: string,
    Category: string,
    IsOwned: boolean,
    IsEquipped: boolean,
}

local sample: ItemDisplay = {
    Id = "starter_compass",
    Name = "Compass",
    Description = "Points toward the objective.",
    Icon = "rbxassetid://0", -- Replace with an approved asset ID.
    Category = "Utility",
    IsOwned = true,
    IsEquipped = false,
}
~~~

Use a stable ID that does not change when the collection is sorted or filtered. Do not use a visible list index as identity.

## Button implementation rules

- Use TextButton or ImageButton for controls that activate.
- Use GuiButton.Activated for common mouse, touch, and gamepad/console activation paths.
- Keep the visual component separate from the action's business logic.
- Make the focused state visible for keyboard/gamepad navigation.
- Prevent duplicate activation while an asynchronous action is pending.
- Do not communicate success before the authoritative result arrives.
- Give every action a meaningful accessible label or visible text.

A decorative Frame should not be used as the only clickable surface when a native GuiButton can express the interaction.

## Layout ownership

Give each child one layout owner:
- UIListLayout or UIGridLayout owns repeated child placement.
- UIPadding owns internal edge spacing.
- Constraints own intended min/max or aspect behaviour.
- The screen controller changes layout modes or data, not arbitrary child positions that conflict with a layout object.

Do not combine automatic layout positioning with a second script that continually overwrites the same Position values. Use scale for relationships, offsets for deliberate fixed details, and constraints for controlled bounds.

## Screen controller responsibilities

A screen controller should:
1. Resolve required instances once.
2. Connect events once.
3. Own the screen's state and subscriptions.
4. Expose predictable Open, Close, and Destroy behaviour.
5. Ignore stale asynchronous results after the owning screen closes or the selected item changes.
6. Cancel owned tweens and temporary tasks during teardown.
7. Restore a known state when reopened.

Prefer updating only the properties that changed. Do not rebuild an entire ScreenGui for a currency label or one selected card.

## Safe data/request boundary

For any purchase, equip, reward, or inventory mutation:

1. Client sends an action intent and stable identifier.
2. Server validates the player, identifier, current state, eligibility, and rate limit.
3. Server changes authoritative data only after validation.
4. Server returns a defined result.
5. Client updates the display from that result.

Never accept a client-provided price, balance, grant, permission, or reward as authoritative. A successful FireServer call only means the request was sent.

## Resource lifetime checklist

For each connection, tween, delayed task, temporary instance, and async callback, answer:
- Who created it?
- Who owns it?
- When should it stop?
- What happens if its screen closes?
- What happens if its target instance is destroyed?
- Can a second open create a duplicate?

Use a cleanup utility if the project already has one. Do not add a new dependency or framework for a one-off screen without a reason.

## Implementation review

Before handing off:
- Explorer paths match the actual project.
- Instance classes match their intended interaction.
- Every reusable component has a clear contract.
- Layout objects do not compete with manual positioning.
- Stable IDs survive sorting and filtering.
- Empty/loading/error/no-results states exist where needed.
- Client display data is not treated as server authority.
- Connections, tweens, and temporary work have an owner and cleanup path.
- Actual behaviour has been tested in Studio Play mode.
