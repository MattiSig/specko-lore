---
id: spec.knowledge
type: specification
status: draft
visibility: public
---
# What belongs in a specification?

**Design target.** See the [implementation map](../README.md) for what ships today.

## Purpose
Give an agent enough context to change behavior, identify what must survive the change and prove the result. A reader should be able to predict the outcome of an edge case without reading the implementation.

## Behaviors
- [KN-01] A managed document has a stable project-unique ID independent of its path, a type, status and visibility. Import ordinary Markdown without rewriting it. Store missing metadata in a companion catalog. New documents here use simple YAML front matter.
- [KN-02] A living spec has Purpose, Behaviors, Invariants and Verification sections. Each obligation names an observable result and has a stable ID. A verification example identifies the relevant IDs, starting condition, action and expected result.
- [KN-03] Track proposed intent, implementation evidence and deployment events separately. A link to a test is evidence only when its result and tested commit are known. A release alone cannot prove a requirement passed.
- [KN-04] Keep decisions as dated rationale with alternatives and consequences. Correct the current architectural view as often as needed. Supersede an accepted decision through a new linked record. Keep the old record queryable.
- [KN-05] Allow arbitrary Markdown for articles and runbooks. A runbook includes a trigger, steps, success check and recovery. Each project selects its own required sections and review gates.

## Invariants
- [KN-06] Never recycle retired IDs or silently drop unknown Markdown on round trip. Default unclassified material to internal.

## Verification
KN-01, KN-06 — Rename a runbook containing a diagram. Its ID, history and diagram survive export. A duplicate ID causes a diagnostic listing both paths.

KN-02, KN-03 — A draft behavior linked to a test with no recorded result appears as unverified, even on a deployed SHA.
