---
id: adr.004
type: decision
status: accepted
visibility: public
---
# 004 · External workspaces for concurrent agents

2026-12-17 · Extends [storage](001-storage.md) and [project identity](003-projects.md).

Deleting an ephemeral application checkout used to remove unsynced knowledge edits as well. A single shared writable clone would let concurrent agents overwrite each other's edits. Each application worktree now owns an external knowledge checkout, located with specko path. A random ID in local Git metadata ties the two together.

Within a project, matching sources and remotes can reuse fetched Git objects, parsed documents and embeddings. Private branches and dirty files remain local to each workspace. The shared store retains old fetched tips for durability. Back up the entire storage directory. Separate storage does not grant or revoke access to upstream Git repositories.

A pull-only watcher can accept clean fast-forwards. Divergence stops it. Automatic conflict resolution is still proposed. See the [storage guide](https://github.com/MattiSig/specko/blob/main/docs/storage.md).
