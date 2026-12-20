# 🦎 Specko Lore

Specko keeps product knowledge alongside code without requiring an application rebuild for an editorial change. This public repository is the companion for the [Go CLI](https://github.com/MattiSig/specko). Start with the [project contract](specs/projects.md) and [contributor workflow](runbooks/contributing.md).

## Implementation map

| Area | Implemented workflows | Proposed |
| --- | --- | --- |
| [Projects](specs/projects.md) | YAML discovery, source selection, shared changes and independent deployment pins | Shared review interface |
| [Knowledge](specs/knowledge.md) | Markdown, headings, links and requirement references | Enforced authoring schema |
| [Git](specs/git.md) | Manual checkpoints, working trees, sync and exact lookups | Automatic hooks and rewrite mapping |
| [Merge](specs/merge.md) | Fast-forward sync, manual Git reconciliation and optional [server coordination](decisions/005-sync.md) | Structural and assisted merges |
| [Deployment](specs/deploy.md) | Environment branches, rollback and [independent publication](specs/publication.md) | Automatic rollout events, scheduling and audience approvals |
| [Query](specs/query.md) | Search, context, read, related, local embeddings and restricted help retrieval | Hosted chat and entitlement-aware answers |
| [Updates](specs/updates.md) | Synthetic [timeline](changes/timeline.json) for design examples | Generated briefings and What's New |

The draft specs describe intended behavior. Tests and reviewed code establish what exists. The [roadmap](roadmap/README.md) lists product ideas without delivery commitments. See [storage](decisions/001-storage.md), [rollout](decisions/002-release.md) [identity](decisions/003-projects.md) and [external workspaces](decisions/004-storage.md) for design rationale.

## How does Specko handle multiple repositories?

Each app shares a project ID and has its own component ID. The knowledge branch stores checkpoints for different components. A deployment pins one component without advancing another. See the [multiple repository guide](help/multiple-repositories.md) for an example.

## Editing

Preserve IDs. Describe an observable behavior, an invariant and a verification example. Mark proposals clearly. Public lore contains no confidential implementation details or support records. An article is eligible for public chat only after an explicit review of its entire contents.
