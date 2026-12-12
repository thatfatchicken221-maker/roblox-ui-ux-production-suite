# Data-Driven UI and Server Boundaries

## Display data versus authority

The client needs enough data to render a screen. It does not become the authority for the underlying game state.

Client display data may include:
- Item name, icon, category, short description.
- Publicly visible price or availability.
- Current visual selection.
- Local filter and sort settings.

Server-authoritative data includes:
- Currency balance and transactions.
- Item ownership and grants.
- Player permissions.
- Rewards, achievements, and progress.
- Purchase eligibility and cooldowns.

## Recommended request/result flow

~~~text
CLIENT UI
  | sends item ID / action intent
  v
SERVER VALIDATION
  | validates player, state, eligibility, price, rate
  | rejects invalid or duplicate request
  v
SERVER RESULT
  | success/failure + authoritative updated data
  v
CLIENT UI
  | updates label, balance, ownership, and feedback
~~~

## Remote design checklist

- Use stable action identifiers, not client-provided prices or reward values.
- Validate all input types and lengths on the server.
- Validate the player, item, ownership, eligibility, and current server state.
- Apply rate limits and reject duplicate or stale requests.
- Return a clear result contract.
- Treat all client data as untrusted.
- Do not place server-only modules or secrets in ReplicatedStorage.

## UI response states

Every remote-driven control should consider:
- Ready.
- Pending.
- Success.
- Rejected.
- Timeout/no response.
- Retry or recovery.

A client call to FireServer is only a request. It does not prove the operation succeeded.

## Stable item identity

Use unique IDs in card data and event payloads. Never use a visible list index as an item identifier because sorting and filtering can change indexes.

## Example display model

~~~lua
--!strict
export type ProductView = {
    Id: string,
    Name: string,
    Description: string,
    DisplayPrice: string,
    Owned: boolean,
}

local product: ProductView = {
    Id = "starter_item",
    Name = "Starter Item",
    Description = "A basic item for new players.",
    DisplayPrice = "250 Coins",
    Owned = false,
}
~~~

The display model is not purchase authority. The server must independently determine the actual cost and eligibility.
