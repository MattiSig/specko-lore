---
id: spec.projects
type: specification
status: implemented
visibility: public
---
# Multiple repositories in one Specko project

## Purpose
Let different application repos share the same product knowledge while retaining independent histories, access boundaries and release dates.

## Behaviors
- [PRJ-01] Discover specko.yml at the application root. Initialize one Git checkout outside the application per required source and worktree. Optional sources require explicit selection.
- [PRJ-02] Bind the exact application SHA to project and component in the selected source. Resolve the latest exact match on the selected first-parent history. Missing matches fail.
- [PRJ-03] Search initialized sources together with source-prefixed citations. Restrict a help MCP process to one public, pinned source. Only explicitly approved public articles with supported metadata are eligible.
- [PRJ-04] Create and join named knowledge changes from different application branches. Share through Git sync. Disagreement requires review.
- [PRJ-05] Pin deployment events independently by project, component and environment. List the last fetched component pins in a source.

## Invariants
- [PRJ-06] A checkpoint, sync or deployment targets one source. The default must be writable. A read-only source may fast-forward but cannot publish through the CLI.
- [PRJ-07] Never infer release state across applications or silently substitute another source when the requested binding is missing.

- [PRJ-08] Two app worktrees can use the same knowledge branch without sharing unstaged work. A separate project uses its own storage scope even when source names match.
- [PRJ-09] A pull or watch never pushes, checkpoints or resolves a conflict. Migration must preserve local edits and refuse an occupied destination.

## Verification
In the [CLI integration tests](https://github.com/MattiSig/specko/blob/main/project_test.go), clone two applications at the same SHA and give them different IDs. Checkpoint each independently. Deploy both and confirm each still reads its own snapshot. Join one change from two branches, sync and verify both component trailers. Try to push a private source through a different URL and expect rejection.

See [storage tests](https://github.com/MattiSig/specko/blob/main/storage_test.go) for recovery, concurrent checkouts and project separation.
