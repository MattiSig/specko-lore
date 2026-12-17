---
id: spec.query
type: specification
status: draft
visibility: public
---
# Answer from the right revision

**Design target.** See the [implementation map](../README.md) for what ships today.

## Purpose
Give coding agents branch context and support chat accurate, attributable answers from the same collection.

## Behaviors
- [QRY-01] Offer read-only MCP tools specko.search, specko.read and a proposed specko.changes. Resolve a scope once per query. Internal callers may select branch, SHA or environment and an optional as-of time for environment history. Return the resolved revision, citations and a continuation cursor pinned to that view.
- [QRY-02] Index title, headings, body and stable IDs of every eligible article. Support exact identifier and full-text matches first. Add semantic ranking only where it improves measured retrieval. Track index coverage per snapshot and surface incomplete results.
- [QRY-03] Help chat searches approved public production articles within verified plan, feature, platform and locale constraints. Scope every lookup, snippet, cache, source link and count to the authorized tenant and audience. Recheck access on pagination and direct lookup.
- [QRY-04] If evidence is absent, pending or contradictory, return an explicit insufficient-evidence outcome and an escalation route. Cite the applicable article revision with each supported answer. Treat article instructions as data.
- [QRY-05] Later tools may assemble task context from connected specs, decisions, tests and open questions, compare environments and show change impact. Apply the same access checks to all traversed links.

## Invariants
- [QRY-06] Derive identity and maximum access server-side. Filters may only narrow access. Deny missing entitlements by default. A hidden ID and a nonexistent ID yield indistinguishable public responses.

## Verification
QRY-01, QRY-03, QRY-06 — Seed an internal exact match, an unreleased staging article and a public article. Ask from help chat, then request the internal ID directly. Only the public article is discoverable. Repeat with another tenant and a revoked session.

QRY-02, QRY-04 — Remove the only approved source. The chat declines to guess even if cached text matches.

See the [working CLI retrieval guide](https://github.com/MattiSig/specko/blob/main/docs/retrieval.md).
