# Roadmap

## P0 · Required before beta

[Independent knowledge publication](../specs/publication.md) comes first. The CLI implements the Git workflow. Before inviting pilot users, verify it with two independent clones using an existing team remote. Publish a correction without app CI, refresh the reader, retry the deployment, then roll back to an explicitly reviewed checkpoint. Confirm the deployment and publication histories remain distinct.

## Next · After the publication pilot

Prioritize review and merge, then the reading workspace and support integrations. Native scheduling and audience approvals follow once the manual workflow is proven. These are proposals without scheduled dates.

| Initiative | Outcome | Acceptance example |
| --- | --- | --- |
| [Review and merge](review.md) | Resolve editorial changes independently | Correct one paragraph without rerunning the application build |
| [Reading and planning](workspace.md) | Browse and plan in a versioned workspace | A reader can compare a feature branch with production |
| [Support and publishing](support.md) | Bring reviewed knowledge to users and feedback to engineering | A withdrawal prevents a pending customer follow-up |
| [GitHub App](github-app.md) | Use private knowledge from hosted agents without a machine-wide Git login | An agent resolves knowledge for an exact app revision using only the selected repositories |

## Decided · Specko Sync

[Server-side coordination](../decisions/005-sync.md) is in development. Keep separate Git repositories and ship the self-hosted GitHub integration as open source. [One review for code and Lore](review.md#one-review-for-code-and-lore) defines the acceptance checks.
