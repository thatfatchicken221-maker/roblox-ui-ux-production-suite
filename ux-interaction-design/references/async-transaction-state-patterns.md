# Async Transaction and State Patterns

Use this guide for any UI action that waits for server or network confirmation.

## Required states

READY -> PENDING -> SUCCESS or REJECTED. Add TIMEOUT/UNKNOWN when the request may have reached the server but no answer arrived.

## Rules

- Disable duplicate activation while a request is pending.
- Do not assume a sent request succeeded.
- Use a stable request ID if multiple requests can overlap.
- Include only the action identifier and necessary untrusted arguments.
- Validate everything on the server.
- Return a defined success/failure result.
- Ignore stale responses after screen closure or selection changes.
- Provide a timeout/retry path without duplicating a consequential operation.
- Do not blindly retry purchases or transactions without idempotency protection.

## Request lifecycle

~~~text
USER ACTION
  |
  v
CLIENT PENDING (requestId)
  |
  v
SERVER VALIDATES
  |                   |
  v                   v
SUCCESS             REJECTED
  |                   |
  v                   v
UPDATE UI          EXPLAIN / RETRY
~~~

## Request ID concept

A request ID lets the client match a result to the action that created it. It should not be trusted as proof of eligibility; it is only a correlation token. The server still validates the action itself.

## Timeout handling

A timeout means the client did not receive a response in time. It does not always mean the server failed to process the action. For a consequential operation, show an unknown/pending resolution state and request authoritative status rather than sending a second transaction blindly.

## UI response wording

Use clear language:
- "Processing..." while pending.
- "Added to inventory" only after confirmed success.
- "Not enough coins" when the server returns that reason.
- "Couldn't confirm the result. Check your inventory before trying again." when outcome is unknown.

Avoid vague "Error 1" or false success feedback.
