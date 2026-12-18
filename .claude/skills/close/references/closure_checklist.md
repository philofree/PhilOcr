# Work report form

| | |
|---|---|
| **Title** | Work report form |
| **Status** | Current procedure reference |
| **Authority level** | 3 — supports the close and log skills |
| **Scope** | The past tense of a session that changed the repository |
| **Relationship-to** | Cited by `.claude/skills/close/SKILL.md`; `/log` decides whether a report exists |
| **Document class** | procedure |
| **Contract** | `epitomikon/document-contract/v1` |

A session that changed the repository writes one report at
`work_reports/YYYY-MM-DD_<topic>.md`. What remains stays in the campaign
graph. The shape is [`SPECIFICATION.md`](../../../../SPECIFICATION.md#tetrad)
when that file is present; cite it, do not restate it.

The hub working tree is clean. Commit it and push it. Leave it dirty
only when the owner has asked for a dirty tree. A dirty tree on
arrival is committed and pushed before new work is stacked on it.
A finished session that modified the repository does not leave the
tree dirty. A hub sync is not stopped by a dirty working tree.