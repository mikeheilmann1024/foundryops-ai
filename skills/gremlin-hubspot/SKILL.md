---
name: gremlin-hubspot
description: HubSpot operations via g-gremlin CLI - properties, lists, pipelines, workflows, packs, snapshots, and infra-as-code. Use instead of raw HubSpot API calls to get snapshots, reviewed plan verification, before/after diffs, and rollback support. Use when working with HubSpot portals, properties, lists, pipelines, workflows, or HubSpot data operations.
---

## HubSpot via g-gremlin

Do not use raw HubSpot API calls when a `g-gremlin hubspot` command exists. See `gremlin-crm-safety` for the shared anti-bypass policy.

### Quick start

```bash
g-gremlin hubspot oauth connect               # browser OAuth
g-gremlin hubspot connect --access-token <PAT>  # PAT fallback for CI/agents
g-gremlin hubspot whoami --json
```

### Auth

```bash
g-gremlin hubspot oauth connect
g-gremlin hubspot connect --access-token <PAT>
g-gremlin hubspot auth list
g-gremlin hubspot auth use <profile>
```

### Infra-as-code: snapshot -> pack -> apply

```bash
g-gremlin hubspot snapshot --out snapshots/baseline
g-gremlin hubspot pack init partner_deal_reg
g-gremlin hubspot pack plan partner_deal_reg --json
# Review the emitted plan_hash or saved plan.json artifact
g-gremlin hubspot pack apply partner_deal_reg --yes --plan-hash HASH
g-gremlin hubspot compare-snapshots snapshots/baseline partner_deal_reg/artifacts/<ts>/after_snapshot --json
g-gremlin hubspot pack doctor partner_deal_reg --json
```

If the pack sets `options.require_plan_hash: true` in `pack.yaml`, `--plan-hash` is mandatory on apply.

### Key groups

Use `g-gremlin help hubspot --json` to discover the current surface. Common groups include:

- `hubspot props`
- `hubspot lists`
- `hubspot pipelines`
- `hubspot workflows`
- `hubspot associations`
- `hubspot pack`

### Profiles

```bash
g-gremlin hubspot --profile staging <command>
```

### Common flags

- `--profile <name>` overrides the current HubSpot profile.
- `--json` enables machine-readable output where supported.
- `--plan <path>` applies a specific saved `plan.json` artifact.
- `--plan-hash <hash>` verifies the reviewed plan before apply.
- `--yes` is required for pack apply.
- `--apply` is used by command groups that default to dry-run previews.

### Exit codes

- `0` success
- `1` issues found
- `2` usage error or missing prerequisites
- `3` remote or API error

### Deep help

```bash
g-gremlin help hubspot pack plan --json
g-gremlin help --json --full
```
