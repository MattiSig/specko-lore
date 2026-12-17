---
id: spec.merge
type: specification
status: draft
visibility: public
---
# Reconcile parallel edits

**Design target.** See the [implementation map](../README.md) for what ships today.

## Purpose
Resolve editorial conflicts without restarting a successful application build.

## Behaviors
- [MRG-01] Begin with base, target and incoming snapshots. Accept one-sided changes and identical edits once. Merge independent files and disjoint text edits. In structured mode match stable requirement IDs before comparing content. Preserve order where unambiguous.
- [MRG-02] Represent divergent edits, edit versus deletion, duplicate IDs and ambiguous ordering as conflicts. Show the original and both proposed versions, source commits and affected publications. Record the reviewer's choice as a new snapshot.
- [MRG-03] Report the knowledge check separately on the application SHA. By default an article conflict holds that article. A configured protected requirement may block code integration until approved. Recheck approval if the reviewed base or content changes.
- [MRG-04] If two writers resolve the same target concurrently, accept only the expected prior revision. Reconcile the losing edit against the new revision. Flag possible contradictions across IDs for review when detected.

## Invariants
- [MRG-05] A resolution never writes an application commit. Never choose between conflicting requirements based on timestamps or model confidence. Keep both inputs recoverable.

## Verification
MRG-01, MRG-02 — Two agents change a 24-hour timeout to 12 and 48 hours. Show both alternatives. A third edit to an unrelated runbook survives either resolution.

MRG-03, MRG-05 — Correct a conflicted help paragraph after code CI passes. The knowledge check updates on the same SHA. Verify the app workflow did not run again under the pilot CI configuration.
