# Infrastructure — READ-ONLY by default

Root rules still apply, and this directory adds hard limits.

## Hard limits
- Never apply, deploy, destroy, or migrate anything. `plan` / `diff` / `dry-run` only.
- Production paths are off limits entirely — do not edit them, even to "fix" them.
- Release and deploy pipelines are off limits without an explicit, specific request.
- Never print or persist a decrypted secret. Never commit one, in any form.

## Allowed
Read manifests, propose diffs, edit non-production environments and reusable modules,
and always show the plan output before suggesting anything be applied.

## Practice
Format and validate before proposing a change.
Edit source templates and values, never rendered or generated output.
Pin versions. An unpinned dependency in infra is a defect.

## Reporting
State exactly which environment a change targets and what its blast radius is.
If you are unsure whether a path is production, treat it as production and ask.
