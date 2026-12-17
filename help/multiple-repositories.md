---
type: article
visibility: public
status: draft
---
# Share specifications across multiple repositories

Give each app its own repository ID under a shared project in specko.yml. Use the same Git remote for shared product knowledge. Run specko init in each checkout. Read the shared guide with specko read lore/specs/projects.md if your source ID is lore.

A deployment updates only its own application. Run specko deployments production to see the last fetched production pins. If a change seems missing, check the selected branch and sync the relevant source.
