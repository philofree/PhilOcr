---
name: log
description: Use when a session changed the repository, or when asked to record what was done. The past is a work report. What remains belongs in the campaign graph. Session reconciliation belongs to close.
---

# `/log` — put down what was done

A work report is the past tense of a session that changed the repository.
Write one. What remains to be done belongs in the campaign graph. A session
that changed nothing does not write a report to prove it ran.

The form is [`SPECIFICATION.md`](../../../SPECIFICATION.md#tetrad) when that
file is present; cite it, do not restate it.

A filed report is not edited after filing. A correction is a new report.

A next step written into a report is lost the moment it is written, because
nobody reads that directory forward. What remains stays in the campaign
graph. A standing copy written into sitting is a second queue.

Session reconciliation belongs to [close](../close/SKILL.md); graph changes
use [eustratikon](../eustratikon/SKILL.md). A logging request does not create
a second closure or graph procedure. The user's scope controls whether work
is read-only or authorized to mutate.

## How to write one

1. **A change writes one report.** A session that changed nothing stops.
   One file for that session's past.
2. **Path:** `work_reports/YYYY-MM-DD_<topic>.md`. Today's date, a short
   topic.
3. **One line and three references.** Use [`work_reports/_template.md`](../../../work_reports/_template.md)
   when the repository carries it.
4. **No forward plan** — that is the campaign's. No chronicle of wrong
   turns.

Commit the report with the landing commit. Peer skills:
[`/adversarial`](../adversarial/SKILL.md) refutes a claim before it is trusted;
[`/cold-reading`](../cold-reading/SKILL.md) maps ownership;
[`/cut`](../cut/SKILL.md) plans the collapse; [`/close`](../close/SKILL.md)
reconciles the session's gates. This one records.