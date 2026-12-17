---
id: adr.003
type: decision
status: accepted
visibility: public
---
# 003 · Bind knowledge to a product and a component

2026-12-17 · PRJ-02, PRJ-05

A SHA alone is ambiguous across forks. Matching all branch names would also force service teams to coordinate branch creation. Use a project and component pair on each checkpoint, and a shared knowledge branch for intentional coordination. Give each component its own deployment ref.

This preserves independent rollbacks. Teams must coordinate integration of a shared change. A checkpoint in a public repo discloses its component ID and code SHA. Keep confidential bindings in separate access-controlled Git storage.
