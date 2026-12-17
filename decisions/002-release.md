---
id: adr.002
type: decision
status: proposed
visibility: public
---
# 002 · Follow the deployed commit

2026-12-16 · Applies to DEP-01 and DEP-05

A team can deploy a branch tip without creating a tag. Main can advance again before a build finishes. Record the SHA from the deployed artifact after rollout succeeds. Keep an append-only event history per environment.

Tags remain optional labels. Polling the branch would lose rollbacks and intermediate releases. The chosen design requires an ordered deployment feed and must report missing observations. Revisit environment granularity for regions, canaries and multiple simultaneous production versions.
