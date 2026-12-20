# GitHub App

Hosted MCP access is available in the open-source GitHub App. [Specko Sync](../decisions/005-sync.md) extends it with optional server-side coordination.

## Why

The CLI works well in a developer's checkout, where Git already has access to the application and its knowledge companion. A hosted agent may have no Git session on its machine. Give Specko an identity of its own for hosted access instead of asking the user to sign a shared machine in or copy credentials onto it.

## First slice

- Keep the CLI as the local workflow. Add a GitHub App for hosted access, not a second editor or a standalone web UI.
- Start read-only. Install the app only on the application and private knowledge repositories the owner chooses. Use short-lived installation credentials. Deny access to other repositories and fail closed when access is revoked.
- Use the existing project and component IDs and exact code-to-knowledge bindings to read a reviewed knowledge revision. Resolve production through the existing deployment pin, not the latest branch head. Do not copy private knowledge into a public app repo or broaden its audience.
- Keep hosted checkpoint writing opt-in. Limit it to a designated knowledge repository, require explicit review for publication, and keep app deployments, knowledge checkpoints and audience publications independent.

## Acceptance

In a clean hosted environment with no interactive Git login, install the app on two test repositories: one app and one private knowledge repo. Read the correct knowledge for a known app commit and for a production pin. Confirm an unselected repo cannot be read, removing access prevents new reads, and no app deploy or knowledge publication is triggered.
