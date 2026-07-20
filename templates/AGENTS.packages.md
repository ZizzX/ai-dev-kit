# Shared package — delta over root AGENTS.md

Root rules still apply. Only the differences live here.

## Public API
The barrel entry point is the whole API. Anything not exported there is private,
and consumers must not deep-import it. Adding an export is a deliberate decision.

## Dependencies
A shared package never depends on an application. Dependency direction is one-way.
Keep the dependency list minimal — every addition is paid for by every consumer.

## Compatibility
A breaking change requires a version bump and a changelog entry in the same change.
If you cannot tell whether a change is breaking, it is breaking — ask.

## Purity
No side effects at import time: no I/O, no global mutation, no environment reads.
Configuration is passed in, never reached out for.

## Tests
Test the public API, not internals. Refactoring internals must not touch tests.

## Verify (scoped)
Build, typecheck, and test this package, then typecheck its direct consumers.
