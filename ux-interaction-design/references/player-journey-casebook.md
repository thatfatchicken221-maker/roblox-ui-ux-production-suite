# Player Journey Casebook — V3.1

Use these end-to-end examples to specify what players see and what the system must do. Each flow includes normal, delayed, rejected, and exit paths. Adapt the states to the game's actual rules.

## Flow A — Equip an owned item

~~~text
INVENTORY READY
   | select card
   v
ITEM DETAILS
   | press Equip
   v
REQUEST PENDING
   | server confirms       | server rejects
   v                       v
EQUIPPED                  REJECTED
   | update display         | explain reason
   v                       v
INVENTORY READY <----------+
~~~

| Stage | Player sees | System responsibility |
|---|---|---|
| Ready | Item cards and current equipment | Render trusted display data |
| Selected | Details for one stable item ID | Preserve selection as the list changes |
| Pending | Progress feedback; duplicate action blocked | Send intent and correlate response |
| Confirmed | Equipped state and clear feedback | Apply server-returned state |
| Rejected | Reason and safe next step | Do not change ownership/equipment locally |
| Closed | Previous screen or game | Ignore stale results for closed UI |

Acceptance: selecting a different card while the first request is pending must not let a late response update the wrong card. Reopening the inventory must not duplicate event handlers.

## Flow B — Purchase an item

~~~text
SHOP READY
   | choose offer
   v
OFFER DETAILS
   | purchase
   v
PENDING
   | accepted       | rejected          | no response
   v                v                   v
SUCCESS           REJECTED          UNKNOWN RESULT
   |                |                   |
   v                v                   v
UPDATED SHOP     EXPLAIN / RETRY    CHECK AUTHORITATIVE STATUS
~~~

Important rules:
- Show the actual offer, cost, and relevant conditions before activation.
- Server independently determines price and eligibility.
- Pending state prevents accidental double activation.
- Rejection gives a specific reason when safe to disclose.
- A timeout is not proof that the server did nothing.
- Do not blindly send a second purchase after an unknown result; check authoritative status or use a server-side idempotency design.
- Update balance and ownership from authoritative returned data.

Acceptance: rapidly activating Purchase cannot create duplicate grants. A rejected purchase does not make the UI display the item as owned. A missing response produces a clear recovery state, not a false success.

## Flow C — Confirm a consequential action

~~~text
SETTINGS / ITEM SCREEN
   | activate reset / discard / remove
   v
CONFIRMATION
   | confirm             | cancel / close
   v                     v
ACTION PENDING        RETURN TO ORIGIN
   | result                 |
   v                        |
SUCCESS / REJECTED          |
   |                        |
   +---- stable return -----+
~~~

The confirmation must name the consequence. Avoid vague copy such as "Are you sure?" when the player could be deleting data, spending currency, or discarding progress.

Acceptance: Cancel performs no mutation. Closing the dialog follows a documented rule. Focus returns to the initiating control where supported. Unsaved values are either preserved or explicitly discarded with warning.

## State table template

| State | Entry event | Visible feedback | Allowed actions | Exit events |
|---|---|---|---|---|
| Ready | Screen opened with data | Content and actions | Select / activate / close | Selection or action |
| Pending | Request initiated | Progress; duplicate blocked | Cancel only if safe; close per policy | Confirm / reject / timeout |
| Success | Authoritative success | Specific result | Continue / close | Next state |
| Rejected | Authoritative rejection | Reason and recovery | Retry if safe / close | New request |
| Unknown | Outcome cannot be confirmed | Explain uncertainty | Check status / return | Status resolved |

Do not use every state for every feature. Include only states that the actual system can reach, but do not omit a meaningful failure path.

## Input and focus journey

For each important flow, test:
- Mouse activation and hover/focus appearance.
- Touch activation without hover-only instructions.
- Keyboard traversal and text-entry focus.
- Gamepad selection, confirm, back, and focus restoration.
- Modal open and close without losing the intended selection.
- Repeated navigation without stale highlights or unreachable controls.

## UX writing rules

Use labels that describe the actual result: "Equip", "Claim reward", "Return to lobby", "Reset audio settings". Pending language says what is happening. Success language is shown only after confirmation. Rejection language explains what the player can do next. Avoid fake urgency, ambiguous "OK" labels, and unexplained error codes.

## Journey review checklist

A new player should be able to answer:
1. Where am I?
2. What can I do here?
3. What will happen if I activate this?
4. Did it work?
5. What can I do if it did not work?
6. How do I leave or go back?

Record hesitation, wrong actions, repeated activations, and recovery failures during a playtest. Fix the highest-impact friction first.
