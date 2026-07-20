# Coding guidelines

Loaded on demand. Root `AGENTS.md` carries the short version; this is the detail.

> Scaffolded by `kit`. Replace the placeholder sections with what this repo actually
> does. A guideline nobody follows trains agents to write code nobody wants.

## Precedence
The file you are editing wins over this document. Consistency inside a module beats
global correctness. If the two genuinely conflict, raise it instead of splitting the
difference.

## Naming
Names describe purpose, not implementation. No abbreviations outside domain terms
that already appear in the codebase. Booleans read as assertions (`isReady`, `hasAccess`).

## Types
Strict mode, no implicit escapes. Every escape hatch carries a `// why:` comment.
Model the domain in types so illegal states cannot be constructed, rather than
validating the same invariant in five call sites.

## Errors
Fail loud and early at boundaries; recover deliberately, never silently.
An error carries enough context to debug it without a reproduction.
Never catch to log-and-continue unless continuing is genuinely correct.

## Async
No floating promises. Cancellation and timeouts are designed in, not bolted on.
Concurrency limits are explicit for anything that fans out.

## Tests
A test names the behaviour, not the function: `rejects duplicate email on signup`.
Mock only real boundaries — network, clock, randomness, filesystem. Mocking your own
modules tests the mock. One assertion concept per test.

## API design
Additive changes are cheap; removals and renames are breaking. Version or deprecate,
never silently change a response shape. Pagination and limits from day one.

## Review checklist
Correctness · security (authz, injection, secret leakage) · layer boundaries respected ·
tests cover the new behaviour · no unrequested refactoring · errors handled at the edge.

## TODO for maintainers
- [ ] Replace the generic sections above with this repo's real conventions
- [ ] Delete anything that does not apply — dead guidance is worse than none
