---
name: open
description: >
  Session entry for agent work. Orients through campaign standing and git
  status, commits and pushes a dirty tree before new work is stacked on
  it, classifies the work against the arming matrix, and arms the gates
  the session must pass (plan, verify, close). Use at session start and
  whenever the work type genuinely changes mid-session. Self-invoked — it
  does not wait for a slash command. Leaves the repository on the way to
  a clean tree.
---

# `/open` — session entry: orient, classify, arm

A mission starts at entry, not at the first edit. `/open` does three things
once per session — orient, classify, arm — and emits one transient checklist in
the active task. Persistent forward state belongs only in the campaign graph;
the current session instruction belongs in sitting.

## Procedure

1. **Orient.**
   - `go tool eustratikon campaign-standing .` — destination, remaining
     arrival chain, next and why, head exit, latest event, other work, and
     sitting. Do not copy the output into a file.
   - `go tool eustratikon campaign-frontier .` — the full derived order
     only when the standing read is not enough.
   - `git status` — the hub working tree is clean. A dirty tree is
     committed and pushed before new work is stacked on it. Leave it
     dirty only when the owner has asked for a dirty tree. The
     procedure is [`/close`](../close/SKILL.md) step 6. Dirt is not
     the session's substrate.
   - `df -h /System/Volumes/Data` — free space. At 90% full, cleaning
     ([`/close`](../close/SKILL.md) step 5) comes before new large work.
   - Where this repository sits in the one project, and what it draws on
     and gives: [`docs/family/FUNCTIONAL_MAP.md`](../../../docs/family/FUNCTIONAL_MAP.md)
     §2, drawn from `docs/family/family_graph.yaml`. Read it when the work
     reaches into a sibling or changes what one draws on. It describes; it
     gates nothing.
   - Follow the [EuKrinikon lifecycle](../eukrinikon/SKILL.md#compulsory-lifecycle-and-compliance) for the opening reading and reusable baselines.
     Print all nine axes and hold its [two standing rules](../eukrinikon/SKILL.md#standing_rules).
     Before planning, writing, benchmarking, long-running or releasing code,
     open the saved whole reading and follow
     [the code concerned](../eukrinikon/SKILL.md#code_concerned)
     for the code that work will touch.
2. **Classify.** Read the three signals (prompt, dirty files, campaign frontier)
   against [`references/arming_matrix.md`](references/arming_matrix.md) —
   the classification authority. Follow its decision order; do not improvise
   a work type to fit the gates you wanted.
3. **Select procedures.** Match actual common and local triggers in the
   [routing table](references/arming_matrix.md#skill-discovery-and-routing).
   Read their canonical files and local bindings; reconsider only changed triggers.
4. **Arm.** From the matrix row: whether `/plan` arms, which sections; how
   `/verify` arms; the `/close` bar (FULL or LIGHT).
5. **Emit** `session_state` (schema in the matrix file) as the armed checklist:
   one line per gate, what arms it, why. Do not create a file merely to hold
   transient gate state.

After each gate completes, update the task's `session_state` and proceed. The
checklist is the transient schedule; the campaign graph remains the persistent
schedule and sitting remains the one session instruction.

## What `/open` is not

- Not a gate itself — it fills no sheet and discharges no obligation.
- Not a chronicle — `session_state` is working state and disappears at close.
- Not per-turn — once per session, or on a genuine work-type change. The
  per-turn surface is the posture hook.

## Reject list

- Classifying by convenience — picking the row whose gates look cheapest.
- Skipping `/open` because the task "looks small" — small work arms fewer
  sections, never no classification.
- A persistent scratch file or TODO surface for gate state. The active task is
  the transient owner; graph and sitting own what must survive the session.
- Re-running `/open` to re-roll an unfavourable classification.
- Leaving the tree dirty, or treating a dirty arrival as the work's
  substrate. The standing rule is a clean tree
  ([`/close`](../close/SKILL.md)).

## References

- [`references/arming_matrix.md`](references/arming_matrix.md) — the
  classification authority and transient `session_state` schema.
