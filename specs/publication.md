---
id: spec.publication
type: specification
status: implemented
visibility: public
---
# Publish knowledge independently

A correction must be able to reach readers while the application stays at A. See [deployment history](deploy.md) and the [CLI workflow](https://github.com/MattiSig/specko/blob/main/docs/publication.md).

- [PUB-01] Start a deployment with its exact checkpoint K1. Support an explicit reviewed snapshot. Repeating A cannot promote K2.
- [PUB-02] A synced checkpoint K2 for A is a candidate until explicitly published. Require a matching named branch, exact tip binding, clean knowledge tree and ancestry from the active knowledge. Scope by source, component and environment.
- [PUB-03] Append a publication bound to the deployment event. Keep the original deployment immutable. Expose both selections to operators. Refresh environment reads from the latest applicable publication. Revision lookups still follow checkpoint history.
- [PUB-04] Allow an external job to require the reviewed snapshot and current event IDs. Reject stale inputs. Serialize writers. Native schedules and editorial approvals remain proposed.
- [PUB-05] A later deployment supersedes the publication. Roll back using an explicit reviewed checkpoint. Never reactivate an old publication simply because the code SHA matches.

## Verify

Deploy A + K1 to production and staging. Checkpoint K2 against A and sync. Both remain on K1. Publish production twice. Expect one correction and no deployment changes. Refresh a second clone and verify production K2 and staging K1. Deploy B, then restore A + K1. A scheduled job expecting the previous event must fail.
