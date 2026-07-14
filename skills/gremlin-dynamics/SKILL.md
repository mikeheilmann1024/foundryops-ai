---
name: gremlin-dynamics
description: Dynamics 365, Dataverse, and Power Platform operations through g-gremlin, including auth selection, environment verification, solution snapshots, comparison, and planned pack workflows. Use instead of raw pac CLI calls for Dynamics administration, investigation, deployment, or mutation. Apply the shared gremlin-crm-safety write contract.
---

# Dynamics 365 through g-gremlin

Use `g-gremlin dynamics` instead of `pac` whenever a wrapper exists. Apply `gremlin-crm-safety` to every remote write.

## Verify auth and environment

```bash
g-gremlin dynamics doctor --json
g-gremlin dynamics auth list --json
g-gremlin dynamics auth status --json
g-gremlin dynamics whoami --json
```

Confirm the selected profile and live environment URL before planning and immediately before apply. Do not infer the target from an auth-list index or a previously current environment.

Use `g-gremlin dynamics auth use <index>` only after matching the displayed environment and tenant. Pass `--profile` and `--environment`/`--env` explicitly when the command supports them.

## Snapshots

```bash
g-gremlin dynamics snapshot --solution MySolution --out ./snap --json
g-gremlin dynamics compare-snapshots snap_a snap_b --json
```

Treat snapshots as recovery and comparison evidence, not proof of automatic rollback support.

## Planned pack workflow

```bash
g-gremlin dynamics pack init my_pack
g-gremlin dynamics pack plan my_pack --json
# Review environment, changes, destructive operations, artifact, and plan_hash.
g-gremlin dynamics pack apply my_pack --yes --plan-hash HASH
g-gremlin dynamics pack doctor my_pack --json
```

Set `options.require_plan_hash: true` in AI/CI managed `pack.yaml` files. Even where the CLI accepts `--yes` without a hash, always pass the hash returned by the reviewed plan.

Do not use `pac solution import` directly unless the current user explicitly authorizes a break-glass path and the shared safety skill's preimage, target, and receipt requirements are satisfied.

## Common flags

- `--profile <name>` selects a Dynamics profile where supported.
- `--environment <url>` or `--env <url>` selects the target environment where supported.
- `--plan <path>` selects a saved `plan.json` artifact.
- `--plan-hash <hash>` binds apply to the reviewed plan.
- `--yes` authorizes pack execution but does not prove plan review.

## Discovery

```bash
g-gremlin help dynamics --json
g-gremlin help dynamics pack plan --json
g-gremlin dynamics --help
```
