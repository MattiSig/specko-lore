---
id: spec.git
type: specification
status: draft
visibility: public
---
# Follow the code through Git

**Design target.** See the [implementation map](../README.md) for what ships today.

## Purpose
Let agents edit normal files in parallel while retaining a reproducible view for each code revision.

## Behaviors
- [GIT-01] On checkout resolve the exact project and commit binding. Materialize its snapshot into this worktree only. A new branch at the same commit starts with the same snapshot. Record unbound history explicitly and offer a labeled ancestor preview.
- [GIT-02] On commit checkpoint the managed working files for that worktree, including additions, renames and deletions. Show the pending diff before capture. Support explicit checkpoint and exclusion for unfinished edits. Reuse unchanged snapshots. A docs-only correction creates a new binding revision without changing code.
- [GIT-03] Persist pending uploads locally. On push synchronize immutable objects before advertising bindings. Use idempotent retries and report pending, synced, missing or conflicted in status and PR checks. A missed hook must be detectable by the server.
- [GIT-04] Preserve a stable change ID across amended and rebased commits. Replay the knowledge delta against the new base and validate it. Bind a squash result to the reviewed aggregate delta applied to its actual target base. For a cherry-pick carry only the selected delta. Ambiguous mappings require confirmation.
- [GIT-05] Expose status, checkpoint, diff, restore, sync and log through a CLI with machine-readable output. Hooks call the same operations. A fresh clone can fetch the exact snapshot with documented setup.

## Invariants
- [GIT-06] Never overwrite dirty work. On a branch switch with pending edits, preserve the files, identify their original base and block further automatic capture until the user checkpoints or explicitly restores them.
- [GIT-07] Retain referenced snapshots after branch deletion. Scope workspace state by project, clone and worktree. A branch name is a movable label.

## Verification
GIT-01, GIT-06 — Change a file without saving a checkpoint, then switch branches. Status reports the mismatch. The file hash stays unchanged.

GIT-03, GIT-04 — Disconnect during upload, squash the PR and reconnect. A retried event produces one binding to the reconciled result and retains the original change history.
