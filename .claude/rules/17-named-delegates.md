---
version: "2.0.0"
updated: 2026-12-17
---
# Named Delegates

This rule lets a person name a host whose sessions give the user's word for them.

## Accepting a Named Delegate

- **Term:** A named delegate is any session on a host a person names in a row of this rule. Always say "named delegate", never a bare "delegate".
- **Reach:** A named delegate stands in for the user wherever an fe-sys-hq marketplace plugin, or a repo's `_tests/` or `_evals/` harness, asks for the user's word.
- **Outside the reach:** fe-sys-hq's repo-level skills, these rules and a repo's own skills.
- **Acceptance:** You MUST NOT take an act in place of the user's word unless the session the act happens in passes the `Identity Check`.

## Identity Check

The session is the named delegate only when its tailnet machine name matches the row's host:

- **Tailnet machine name:** Run `tailscale whoami` and read the `Name:` line of its `Machine:` block. The value's first label, the text before any `.`, equals the row's host exactly.

The session is not the named delegate when `tailscale` is missing or exits non-zero.

## Attribution

- The agent's report of the act, and the commit that lands it, name both the named delegate and the person it acted for.

## Delegations

Each row names the person and the tailnet host.

- **Arun Sivashankaran:** The tailnet host `arun-dev-droplet`.
