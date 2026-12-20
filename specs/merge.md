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

## Server-side coordination

[Decision 005](../decisions/005-sync.md) keeps the repositories independent. The open-source Sync pilot adds the following requirements.

- [MRG-06] Resolve a same-repository application PR and matching Lore branch on demand. A private reviewer approves the exact code head, Lore merge base and Lore head. Scope approval to the configured project, component, repositories and PR. A changed pair requires new approval. Keep the comparison and approval out of the application repository.
- [MRG-07] Accept a merge event only from the configured installation and verify the merged PR against GitHub. Copy only approved Markdown changes to current Lore, preserve unrelated files and include a first-parent checkpoint for the final application SHA. Never force a branch update. Reject concurrent edits to the same file, mixed components and unsupported changes. A replay must not add another binding.
- [MRG-08] Save accepted deliveries before acknowledging them. Recover across restarts, retry temporary failures with backoff and retain failures for operator review. Only a separate verified successful deployment may move the configured environment to its exact checkpoint. Never publish help on merge.

### Pilot verification

Use two disposable repositories. Approve a feature, change a different component on Lore main and squash-merge the application PR. Check the first-parent binding, the unrelated file and the result of a repeated delivery. Repeat with a changed approval pair and a conflicting target file. Both should leave the target unchanged. Restart after enqueueing a delivery. Verify a successful rollout separately, then replay an old deployment. See the [operator guide](https://github.com/MattiSig/specko/blob/87cce29b21df73f0c0b4be78d111a488faacac06/docs/sync.md) for setup and recovery.

## Self-hosted installation

- [MRG-09] A personal account may register a private GitHub App from a trusted HTTPS origin. Confirm the configured owner, selected-repository installation and access to the configured repository IDs. Keep registration secrets on private persistent storage. Do not copy them into the repositories.
- [MRG-10] Applications sharing a Lore repository and an authorization boundary may share one installation. Route signed deliveries by numeric repository ID to separate durable queues. Separate Markdown scopes by component. Keep hosted MCP read-only and require a distinct credential to approve changes.

Verify the [hosted setup](https://github.com/MattiSig/specko/blob/b9882f56aeca07841db2bf3438333ba2d75402f8/docs/sync.md#railway-and-github-app-registration) with two components. Reject a callback without matching browser state, an invalid signature and requests without the appropriate token. Send a merge for the second application and check that only its queue receives it. Restart with the same volume and verify the installation persists.
