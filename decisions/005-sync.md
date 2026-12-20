# 005 · Coordinate application and Lore changes on the server

**Accepted.** Keep application and knowledge in separate Git repositories. Several applications can share private Lore and authors can correct it without running application CI.

Ship Specko Sync as part of the open-source GitHub App. Self-hosting includes coordination. A managed service can provide hosting and operations. Core continues working with ordinary Git, including offline checkpoints. No local hook or special merge command is required to observe a GitHub merge.

Git and GitHub retain the evidence needed to recover after a restart. Associate an application PR with its Lore comparison. Pin approval to both exact heads. On merge, apply only reviewed, in-scope edits to current Lore and bind the final application SHA. Preserve unrelated work. Replays must be safe. Close unmerged work without integrating it. Surface stale reviews, conflicts and permission failures to the operator without exposing private metadata in an application repository.

A deployment is a separate event. Record only a verified deployment against its exact checkpoint. Publishing help remains a separate decision. If an event arrives before its prerequisites, make it recoverable. Independent repositories do not offer atomic cross-repository writes.

Local hooks alone miss remote merges. A mandatory hosted service would prevent offline use. Teams that need independent Lore PRs can leave Sync disabled.
