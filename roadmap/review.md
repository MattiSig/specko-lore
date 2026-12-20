# Review and merge · proposed

For authorized reviewers, show the exact knowledge base and head associated with an application PR. Keep private repository details out of public PRs. Offer source and rendered comparisons with an exportable static review for self-hosted teams. Updating the preview should leave the application SHA intact.

Resolve independent heading and requirement edits deterministically before offering optional agent suggestions. Conflicting requirements and protected invariants need explicit review. See [merge spec](../specs/merge.md). Current shared changes supply a branch identity only.

Verify by editing two unrelated requirements, then proposing incompatible expiry periods for one. The independent edits should survive and both expiry alternatives should remain available.

## One review for code and Lore

**Decided.** [Specko Sync](../decisions/005-sync.md) coordinates application PRs and their reviewed Lore changes through GitHub App events. The reviewer can inspect and approve the precise pair privately without opening another PR. A team can retain manual Lore review by leaving Sync disabled. Shared changes that cross component boundaries require explicit reconciliation.

Test the integration with two applications sharing a private Lore repository, using separate component queues and disjoint file scopes.

- Review a specific application head and Lore revision. A later edit must invalidate the affected approval. A public PR must reveal no private content, links or repository identifiers.
- Squash-merge one PR. Bind only its approved change to the final application SHA on Lore's first-parent history. Leave the other application's pending edits untouched. Deliver the event twice and verify a single binding.
- Close an unmerged PR or encounter a conflict, missing permission or stale review. Leave Lore unchanged and provide an authorized reviewer with a recovery path.
- Verify that integration neither records a deployment nor publishes help. A docs-only correction must still be possible without changing the application SHA.
