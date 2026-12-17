---
id: spec.updates
type: specification
status: draft
visibility: public
---
# Explain what changed

**Design target.** See the [implementation map](../README.md) for what ships today.

## Purpose
Let support, engineering and customers ask what changed over a period without reconstructing intent from commit messages.

## Behaviors
- [UPD-01] Capture a stable change ID, previous and new behavior, affected requirements, audience, required action and source references. Link commits and deployments automatically. Separate internal details from approved public copy.
- [UPD-02] For environment reports compare consecutive effective snapshots including the one immediately before the window. Emit additions, revisions and withdrawals. Suppress unchanged redeployments. Preserve rollback and reintroduction as distinct transitions.
- [UPD-03] Use inclusive start and exclusive end. Translate calendar boundaries in the subscription zone before querying. Distinguish a rolling seven days from the previous complete calendar week. Label merged work separately from deployed work.
- [UPD-04] Internal briefings include impact, action, unresolved items and sources. What's New uses only approved public changes still available at publication, grouped by feature. Recheck applicability before delivery. A withdrawal can require a separate correction.
- [UPD-05] Save query, audience, cadence or trigger, destination and approval policy. Deduplicate deliveries by subscription, interval or trigger, and revision. Late evidence yields an explicit correction draft. Never report no changes when coverage is incomplete.

## Invariants
- [UPD-06] Every factual bullet links to authorized evidence. Never pass internal copy into a public generator. Drafts remain private until approved.

## Verification
UPD-02, UPD-03 — Run the [sample timeline](../changes/timeline.json). A feature staged earlier appears once on production rollout, then once as withdrawn. Repeating the deployment adds no bullet.

UPD-04, UPD-06 — At the end of that interval, retain both events in the internal summary and omit the withdrawn capability from What's New.
