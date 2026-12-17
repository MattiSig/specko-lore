---
id: spec.deploy
type: specification
status: draft
visibility: public
---
# Record what is running

**Design target.** See the [implementation map](../README.md) for what ships today.

## Purpose
Use the successful deployment as the release signal. A tag is optional.

## Behaviors
- [DEP-01] Accept a full deployed commit and environment via CLI or authenticated webhook. Derive project from the registered repository. Record event ID, source sequence, effective time, receipt time and snapshot binding. Resolve a branch tip to a SHA at deployment time.
- [DEP-02] Apply each event once. A later source sequence can move the environment to an older commit. Store late events for history without regressing the current pointer. Reject conflicting reuse of an event ID. Require reconciliation for ambiguous ordering.
- [DEP-03] Record a successful deployment even when its knowledge is missing. Mark the binding pending and alert maintainers. Hold affected publications until an approved compatible snapshot exists. Suppress stale guidance where compatibility is unknown.
- [DEP-04] Preserve the original deployment binding and append publication revisions with effective times for approved documentation fixes. Rollback re-evaluates approvals and availability for the restored SHA. Keep staging independent.

## Invariants
- [DEP-05] Never infer production from main, a tag or the newest indexed document. Only successful deployment observations advance the environment. Preserve separate deployed and published histories.

## Verification
DEP-01, DEP-02 — Receive sequences 10, 12, 12 and 11. The pointer remains at 12. Sequence 13 restores the SHA from 10 and creates a rollback entry.

DEP-03, DEP-04 — Deploy before sync. The deployment is visible internally while public answers for affected content are unavailable. Approve a correction tomorrow. Yesterday's as-of query still shows yesterday's publication state.
