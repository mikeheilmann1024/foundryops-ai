---
name: gremlin-salesforce
description: Salesforce operations via g-gremlin CLI - SOQL queries, schema introspection, data enrichment, ID auditing, metadata deployment, and data packs. Use instead of raw `sf` CLI to get receipts, previews, plan-hash write gates, and audit trails. Use when working with Salesforce orgs, SOQL, SObjects, metadata deployment, or Salesforce data operations.
---

## Salesforce via g-gremlin

Do not use `sf` directly when a `g-gremlin sfdc` command exists. See `gremlin-crm-safety` for the shared anti-bypass policy.

### Quick start

```bash
g-gremlin sfdc doctor --json
g-gremlin sfdc whoami --json
g-gremlin sfdc describe Account --json
```

### Read operations

| Command | Purpose |
|---|---|
| `sfdc doctor --json` | Check `sf` CLI availability and auth |
| `sfdc whoami --json` | Show current org identity |
| `sfdc describe <SObject> --json` | Describe SObject schema |
| `sfdc describe <SObject> --fields-only --json` | Compact field list |
| `sfdc query --soql "SELECT ..." --out results.csv` | Run SOQL and write CSV |
| `sfdc snapshot --out ./snap --object Account --fields Name,Industry` | Deterministic export |
| `sfdc reports list --json` | List reports |
| `sfdc enrich --csv data.csv --id-column Id --object Account --fields Name,Industry --output enriched.csv` | Enrich a CSV from SFDC |
| `sfdc audit --csv data.csv --id-column AccountId --object Account` | Audit IDs for format and existence |

### Write operations

#### Data packs

```bash
g-gremlin sfdc pack init my_pack
g-gremlin sfdc pack plan my_pack --json
# Review plan output and capture plan_hash if present
g-gremlin sfdc pack apply my_pack --yes --plan-hash HASH
```

#### Metadata packs

```bash
g-gremlin sfdc metadata-pack init my_pack
g-gremlin sfdc metadata-pack plan my_pack --json
# Review plan output and capture plan_hash
g-gremlin sfdc metadata-pack apply my_pack --yes --plan-hash HASH
g-gremlin sfdc metadata-pack verify my_pack
g-gremlin sfdc metadata-pack drift my_pack
```

#### Preview before push

```bash
g-gremlin sfdc preview-push --csv changes.csv --object Account --id-column Id --fields Name,Industry --output preview
```

### Drift and smoke testing

```bash
g-gremlin sfdc drift my_pack
g-gremlin sfdc smoke my_pack
g-gremlin sfdc metadata-pack drift my_pack
```

### Org management

```bash
g-gremlin sfdc connect --target myorg
g-gremlin sfdc orgs list --json
g-gremlin sfdc target set myorg --json
```

### Manifest generation

```bash
g-gremlin sfdc manifest-generate force-app/main/default
```

### Common flags

- `--target <org-alias>` overrides the configured org on many commands.
- `--json` enables machine-readable output where supported.
- `--plan-hash <hash>` is used by pack apply commands for CI/MCP handshakes.
- `--yes` is required for apply commands.
- `--replan` regenerates the plan if org state has drifted.
- `--json-summary` is command-specific; only use it when `g-gremlin help <command> --json` shows that flag.

### MCP tools

If `g-gremlin-sfdc` is configured, prefer MCP tools for Salesforce work.

- Read: `sfdc.whoami`, `sfdc.doctor`, `sfdc.query`, `sfdc.describe`, `sfdc.snapshot`, `sfdc.audit`, `sfdc.reports.list`, `sfdc.manifest_generate`
- Analyze: `sfdc.metadata_pack.plan`, `sfdc.metadata_pack.drift`, `sfdc.metadata_pack.verify`, `sfdc.pack.plan`
- Write: `sfdc.metadata_pack.apply`, `sfdc.pack.apply`

### Exit codes

- `0` success
- `1` issues found
- `2` usage error, missing prerequisites, or entitlement blocked
- `3` remote or API error

### Deep help

```bash
g-gremlin help sfdc metadata-pack plan --json
g-gremlin help --json --full
```
