---
version: "0.3.0"
updated: 2026-12-18
---
# Managed Repo Network Awareness

This repo belongs to the fe-sys-hq managed-repo network. The network's registry lives in fe-sys-hq and is reached through the resolver, with fe-sys-hq attached on demand when the session does not already hold it.

## Managed Repo Network — MANDATORY

Skipping this gate means an agent treats the repo as standalone and cannot discover the registry or resolve cross-repo references, silently breaking any cross-repo operation.

- This repo is governed by fe-sys-hq: fe-sys-hq deploys its rules, and claude.ai org settings deliver its plugins. You MUST treat fe-sys-hq as the origin of this repo's governance.
- fe-sys-hq carries `repo-registry.yaml`, the single source of truth for the managed-repo network (repo names, tiers, local paths, knowledge bases, `enabledPlugins`). A session does not always hold fe-sys-hq, so reach the registry through the resolver.
- To discover fe-sys-hq, read the registry, or resolve a registry entry or a cross-repo `{repo-name}:path` link, you MUST use the `registry_resolve.py` resolver rather than assuming a path — the registry's location varies by environment, so this rule hardcodes none.
- **Attach and retry:** You MUST put fe-sys-hq beside the working repo and re-run the resolver when either trigger holds. Its `sibling` tier then finds the clone.
  - *No registry:* The resolver reports `registry-not-found`.
  - *Marketplace-clone answer:* The resolver answers through its `plugin-cache` tier, and the operation reads a managed repo's local clone path. Clone paths derived from that tier are wrong.

  A remote session attaches fe-sys-hq and clones it; a local session clones it. The attach-and-retry runs before any consumer acts on `registry-not-found`.
- When a referenced file fails to resolve in the assumed working repo, you MUST attempt resolution against every provisioned source clone. When it still resolves nowhere, run the same attach-and-retry, and declare a missing-precondition halt only if it still fails.
- The authority for the discovery model and resolution rules is fe-repo-management's `Managed Repo Resolution` convention (the `fe-sys-hq Presence & Discovery` subsection); the resolver is its operative implementation. Consult it for how resolution works.
