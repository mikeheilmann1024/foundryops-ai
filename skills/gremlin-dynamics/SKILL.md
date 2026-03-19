---
name: gremlin-dynamics
description: Dynamics 365 / Power Platform operations via g-gremlin CLI - auth management, solution snapshots, snapshot comparison, and pack workflows. Use instead of raw `pac` CLI calls to get snapshots, reviewed plan verification, before/after diffs, and receipt generation. Use when working with Dynamics 365, Power Platform, Dataverse, or `pac` CLI operations.
---

## Dynamics 365 via g-gremlin

Do not use `pac` directly when a `g-gremlin dynamics` command exists. See `gremlin-crm-safety` for the shared anti-bypass policy.

### Quick start

```bash
g-gremlin dynamics doctor --json
g-gremlin dynamics whoami --json
g-gremlin dynamics auth list --json
```

### Auth management

```bash
g-gremlin dynamics auth list --json
g-gremlin dynamics auth use 2
g-gremlin dynamics auth status --json
```

### Snapshots

```bash
g-gremlin dynamics snapshot --solution MySolution --out ./snap --json
g-gremlin dynamics compare-snapshots snap_a snap_b --json
```

### Packs

```bash
g-gremlin dynamics pack init my_pack
g-gremlin dynamics pack plan my_pack --json
# Review the emitted plan_hash or saved plan.json artifact
g-gremlin dynamics pack apply my_pack --yes --plan-hash HASH
g-gremlin dynamics pack doctor my_pack --json
```

If the pack sets `options.require_plan_hash: true` in `pack.yaml`, `--plan-hash` is mandatory on apply.

Do not use `pac solution import` directly. That bypasses the g-gremlin planning and receipt flow.

### Common flags

- `--profile <name>` overrides the current Dynamics profile.
- `--environment <url>` or `--env <url>` overrides the target environment.
- `--json` enables machine-readable output where supported.
- `--plan <path>` applies a specific saved `plan.json` artifact.
- `--plan-hash <hash>` verifies the reviewed plan before apply.
- `--yes` is required for pack apply.

### Exit codes

- `0` success
- `1` issues found
- `2` usage error or missing prerequisites
- `3` remote or API error

### Deep help

```bash
g-gremlin help dynamics pack plan --json
g-gremlin help --json --full
```
