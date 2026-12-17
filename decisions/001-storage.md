---
id: adr.001
type: decision
status: proposed
visibility: public
---
# 001 · Keep an independent Git history for knowledge

2026-12-16 · Applies to GIT-02 and MRG-05

Shared Markdown edits currently force application conflict resolution and repeat builds. Store the managed tree in companion Git and record code bindings in knowledge commit trailers. Keep bootstrap instructions with the application.

A tracked pointer would reintroduce an application edit on each correction. A database-only document store makes ordinary Git export harder. A separate history costs synchronization and explicit recovery. Preserve plain files and use a durable pending queue.

Reconsider if the pilot cannot reliably restore a clean worktree after a squash merge or offline checkpoint.
