# Frontend — delta over root AGENTS.md

Root rules still apply. Only the differences live here.

## Structure
Layers import downward only. A lower layer never imports an upper one.
A component owns its folder: view · model/state · public `index` barrel.
Cross-module access goes through the public barrel, never a deep path.

## Data
Server state through the shared data layer only — no `fetch` inside a component.
Client state stays local until two unrelated subtrees need it.
Loading, empty, and error states are required, not optional polish.

## Styling
Follow whatever the neighbouring components already use. Do not introduce a
second styling system. No inline styles for anything reusable.

## Performance
Memoize only after measuring. Speculative `memo`/`useMemo` is noise.
Lazy-load routes, not leaf components.

## Tests
Query by role and accessible name, not by test id.
Test behaviour a user can observe, not internal state.

## Verify (scoped)
Typecheck and test this package only. Do not run the workspace-wide suite.
