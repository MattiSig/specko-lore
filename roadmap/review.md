# Review and merge · proposed

For authorized reviewers, show the exact knowledge base and head associated with an application PR. Keep private repository details out of public PRs. Offer source and rendered comparisons with an exportable static review for self-hosted teams. Updating the preview should leave the application SHA intact.

Resolve independent heading and requirement edits deterministically before offering optional agent suggestions. Conflicting requirements and protected invariants need explicit review. See [merge spec](../specs/merge.md). Current shared changes supply a branch identity only.

Verify by editing two unrelated requirements, then proposing incompatible expiry periods for one. The independent edits should survive and both expiry alternatives should remain available.

## One review for code and Lore

**To be decided.** Can a maintainer review a feature and its documentation together without opening a second PR or rerunning the application build after a wording change?

One option is an open-source Core command that integrates only the reviewed Lore change. A self-hosted GitHub App or CI job could invoke it after a remote merge. Local hooks alone miss merges performed on GitHub. Compare this with keeping a separate Lore PR for sources that require independent approval. Decide who may enable automatic integration per source and how to handle a change shared by several application PRs.

Test the proposal with two applications sharing a private Lore repository.

- Review a specific application head and Lore revision. A later edit must invalidate the affected approval. A public PR must reveal no private content, links or repository identifiers.
- Squash-merge one PR. Bind only its approved change to the final application SHA on Lore's first-parent history. Leave the other application's pending edits untouched. Deliver the event twice and verify a single binding.
- Close an unmerged PR or encounter a conflict, missing permission or stale review. Leave Lore unchanged and provide an authorized reviewer with a recovery path.
- Verify that integration neither records a deployment nor publishes help. A docs-only correction must still be possible without changing the application SHA.
