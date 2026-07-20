# Backend — delta over root AGENTS.md

Root rules still apply. Only the differences live here.

## Layering
transport (validate input) → service (business logic) → repository (data access).
Never skip a layer. No data-access calls in a transport handler.
Transactions are owned by the service layer.

## Contracts
Request and response shapes are validated at the edge, typed everywhere inside.
A contract change is a breaking change: update the schema, the tests, and the callers
in the same change, or stop and ask.

## Errors
Domain errors are typed and carry a stable code. One place maps them to transport
status codes. Never leak internal messages, stack traces, or identifiers to clients.

## Logging
Structured, with a request/correlation id. Never log credentials, tokens, or PII.

## Data
Schema changes go through the migration tool, never hand-edited SQL, never applied
without explicit approval. Read the newest migration only; older ones are noise.

## Tests
Every endpoint gets an integration test against a real datastore, not a mocked one.
Mock only true external boundaries: third-party network, clock, randomness.

## Verify (scoped)
Typecheck and test this service only.
