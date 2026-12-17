---
version: "1.3.0"
updated: 2026-12-17
---
# Git Operations

Cross-cutting git conventions for all managed repos: how git work is structured, and who may commit to a shared working tree.

## Git Work Conventions

- Branch names MUST follow the pattern `{user-prefix}_{description}`.
- Commit messages and PR descriptions MUST be concise and bulleted.
- Implementation changes MUST go through a branch with PR creation. There is no trivial-change exception.
- The one exception is **fe-governance-deploy output**: the rules, `settings.json` and managed workflow files it distributes. It commits direct to the target repo's base branch, which is `main` unless the registry sets `base_branch`. The approval that stands in for the PR is the `[User] Approve deploy strategy` gate the deploy takes before writing anything. A deploy that skipped that gate has no exception to rely on.

## Git-Operation Ownership (Shared Working Tree)

Concurrent agents committing to one shared working tree stop the main agent from trusting its own view of `HEAD`, the index and the tree. That forces wasteful defensive re-checking and conflict-hedging, and a single-writer convention removes the overhead.

- Only the orchestrating (main) agent commits or pushes to the shared working tree. A subagent or background task MUST NOT run `git commit` or `git push` against the checkout the main agent is using.
- Every subagent and background task MUST either isolate or return work. These are the only two sanctioned patterns.
  - *Isolate:* Run in its own git worktree, where it may commit. The main agent lands that work, e.g. by a merge.
  - *Return work:* Hand its result back to the main agent, which performs the commit. The result can be edits left in the tree, a diff or a structured result.
- There is NO sequential exception. Even a blocking, one-at-a-time subagent MUST NOT self-commit to the shared tree. Committing to the shared tree is never a subagent or background-task responsibility, whether it runs concurrently or in sequence.
- The orchestrator MUST treat its own git view as authoritative and MUST NOT add defensive re-checking or conflict-hedging that exists only to guard against concurrent unowned commits.
- When subagents write **disjoint paths** and the orchestrator holds a pre-commit barrier as **sole committer**, that parallelism needs no worktree. The sole committer MUST still commit by **explicit pathspec** (`git add <path>` / `git commit -- <paths>`), never a blanket `git add -A`, because the index is shared state. This is the 2026-08-03 incident invariant: a bare commit captured a third file another subagent had staged. An explicit pathspec may list several paths and should list every path the change touches, both halves of a rename included. A multi-path `git add` or `git fetch` applies nothing if any one argument fails to match.
