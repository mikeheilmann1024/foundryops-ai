---
name: gremlin-hubspot
description: HubSpot operations through g-gremlin, including OAuth and PAT authentication, credential-source diagnosis, portal verification, CRM reads and writes, properties, lists, pipelines, workflows, snapshots, and packs. Use for any HubSpot portal or API task, especially 401/403 investigation, profile selection, reauthentication, or a planned mutation. Apply the shared gremlin-crm-safety write contract.
---

# HubSpot through g-gremlin

Use `g-gremlin hubspot` instead of raw HubSpot API calls whenever a wrapper exists. Apply `gremlin-crm-safety` to every remote write.

## Verify auth and portal identity

Never assume that a named profile, successful OAuth browser page, or healthy doctor result means the intended credential won. Before work, and again immediately before apply, run:

```bash
g-gremlin auth explain hubspot --surface runtime --profile <profile> --json
g-gremlin hubspot --profile <profile> whoami --json
g-gremlin hubspot --profile <profile> doctor --json
```

Confirm the resolver's selected source, credential mode, profile, and live portal ID. A PAT-backed job should report a local/PAT source; an OAuth-backed job should report the expected server session. Stop if the selected source or portal differs from the requested client.

### Browser OAuth

```bash
g-gremlin hubspot oauth connect
g-gremlin hubspot oauth status --json
g-gremlin auth explain hubspot --surface runtime --profile default --json
g-gremlin hubspot whoami --json
```

Use the default FoundryOps API base, `https://api.foundryops.io`. Do not substitute an application UI domain. Treat browser completion as bootstrap only; the runtime checks above determine whether authentication is actually usable.

### Private App token profile

Load the PAT into a temporary process environment without printing it, then store it in a named profile:

```bash
g-gremlin hubspot --profile <profile> connect --access-token <token-from-secure-environment> --no-set-current
g-gremlin auth explain hubspot --surface runtime --profile <profile> --json
g-gremlin hubspot --profile <profile> whoami --json
```

Do not treat `--profile` as proof that the PAT was selected. Verify the resolver output and portal identity. Avoid changing the global current profile for client-specific automation; pass `--profile` explicitly on every command.

## Diagnose 401 and 403 responses

1. Run `auth explain` for the exact profile and runtime surface.
2. Run `whoami`, then a minimal read against the same object type used by the failing job.
3. Treat `401` primarily as invalid, expired, or incorrectly selected credentials. Inspect resolution and refresh state before starting another OAuth flow.
4. Treat `403` primarily as a scope, subscription, object-access, or endpoint capability problem. Do not loop on reauthentication until credential source and portal are confirmed.
5. Distinguish an optional doctor capability failure from failure of the required job path. Record both results.

## Snapshot and pack workflow

```bash
g-gremlin hubspot --profile <profile> snapshot --out snapshots/baseline
g-gremlin hubspot --profile <profile> pack init partner_deal_reg
g-gremlin hubspot --profile <profile> pack plan partner_deal_reg --json
# Review target, counts, destructive operations, artifact, and plan_hash.
g-gremlin hubspot --profile <profile> pack apply partner_deal_reg --yes --plan-hash HASH
g-gremlin hubspot --profile <profile> compare-snapshots snapshots/baseline partner_deal_reg/artifacts/<ts>/after_snapshot --json
g-gremlin hubspot --profile <profile> pack doctor partner_deal_reg --json
```

Set `options.require_plan_hash: true` in AI/CI managed `pack.yaml` files. Pack apply writes before/after snapshots and some component backups, but there is no universal HubSpot pack rollback command. Identify the component-specific recovery path before destructive work.

Commands that use `--apply` default to preview or dry-run. Review their preview and verify the target portal before rerunning with `--apply`.

## Discovery

```bash
g-gremlin help hubspot --json
g-gremlin help hubspot pack plan --json
g-gremlin hubspot --help
```

Common groups include `props`, `lists`, `pipelines`, `workflows`, `associations`, `objects`, `pull`, `upsert`, and `pack`.
