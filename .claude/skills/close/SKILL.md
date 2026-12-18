---
name: close
description: >
  Session closure. Use at the end of every working session — including
  interrupted ones. Reconciles the gates, campaign graph and sitting; removes
  unused rebuildable build data it finds, including what an earlier session
  left; writes a dated work report of what the session did when the
  session changed the repository. What remains stays in the campaign graph.
  A session that modified
  the repository is committed, synchronized, and pushed. Silence is
  that instruction. The owner withholds it only by saying not to. A
  dirty tree on arrival is this same step, before new work is stacked
  on it.
---

# `/close` — end in reconciled repository state

## Procedure

1. **Reconcile the gates.** Walk the armed checklist from `/open`: each gate
   is `done`, or named as not-reached with the reason. Nothing silently drops.
   Follow the [EuKrinikon lifecycle](../eukrinikon/SKILL.md#compulsory-lifecycle-and-compliance) for the close reading and reusable batch evidence.
   Report findings, unread coverage, failures, and changes against open,
   [printing all nine axes](../eukrinikon/SKILL.md#print_all_nine_axes) before and after. A red close records
   unfinished work; it blocks no commit and grants no exemption. The
   [score must be maintained at zero, and nothing releases that obligation](../eukrinikon/SKILL.md#score_maintained_at_zero) and the session owns it. The code the session changed meets
   [the code concerned](../eukrinikon/SKILL.md#code_concerned) before the work is called complete. A failure outside that code stays owed. No reader change lands without
   [the owner's explicit approval](../eukrinikon/SKILL.md#changes_need_owner_approval).
2. **Reconcile the graph.** Finished work leaves through the
   [graph procedure](../eustratikon/SKILL.md#register-and-change).
   Record truthful progress and preserve remaining side work. Do not copy standing.
3. **Reconcile sitting.** When the current instruction changed, use that same
   graph procedure to update sitting and its projection. Sitting is one bounded
   current instruction, not standing or the compaction frame.
4. **Record the past.** When the session changed the repository, write
   `work_reports/YYYY-MM-DD_<topic>.md` through [`/log`](../log/SKILL.md).
   One line and three references per
   [`SPECIFICATION.md`](../../../SPECIFICATION.md#tetrad) when present.
   What remains stays in the graph. A session that changed nothing does
   not file a report to prove that close ran.
   If the session changed the specification or another scanned governing
   surface and no commit names its scan, run the scan now
   ([`GOVERNANCE.md`](../../../GOVERNANCE.md) §2.9 when present).
5. **Clean as work proceeds, and at closure.** After a replacement is accepted,
   at each phase boundary, and at session closure, remove unused build outputs
   and demonstrably superseded retained copies. Do not wait for disk pressure.
   The owner of this machine owns every leftover on it
   (`DECISIONS.md#found_build_data`). Unused rebuildable build data is
   removed when found, including what an earlier session left. Age and size
   are why it goes. Leaving it is the failure.
   Before removal, check active processes, open files and current consumers;
   preserve anything a session is using, including between commands.
   Where a build or writer provides a lock, hold it during cleanup so new work
   cannot race the deletion.
   Storage on this machine is limited, and
   redundant data must not build up (owner, 2026-10-29: `DECISIONS.md`).
   Remove what no longer serves an answer: failed-run
   scratch once its diagnosis is kept, run outputs and caches that a newer
   accepted one supersedes, probe output, the build directory of a merged
   worktree, and temporary files. Keep what a plan,
   manifest, bake register or test names as current, and the accepted
   evidence. Historical references alone do not justify retaining full
   superseded outputs. Keep an older full payload only for a concrete current
   consumer, active comparison, or necessary rollback. Otherwise preserve
   the manifests, recorded hashes, acceptance results and specific comparison
   evidence still needed, and remove the superseded bulk files. Mark retained
   receipts clearly when their payload has been removed; hashes and receipts
   preserve provenance, not the ability to reproduce deleted content.
   Never remove what a session is using, or current accepted evidence.
   Say what was removed and the space freed.
   A directory a build remakes (`target/`, `build/`, `node_modules/`, a
   virtualenv, and the same class under another name) is deleted when
   nothing is using it, including one an earlier session left. An output
   that cost a long run — a corpus walk, an index, a trained model — does
   not live there. One found there moves to the home the repository names,
   and the tree then goes. If that home is not named, keep that output, say
   so, and still delete the rest. Uncertain retention of an output a build
   does not remake means keep it; age and size are not a reason to delete
   that class. The cheap goes first, so the expensive never has to.
   Four more cases, found when a disk ran at 98% (owner, 2026-11-15):
   - **Measure.** Report free space (`df -h /System/Volumes/Data`) at `/open` and here; at 90% full, cleaning comes before
     new large work.
   - **Identical copies.** Find them by checksum (`shasum -a 256`), never by name or size, and keep one. An unpacked tree
     and its archive are two copies: keep the one a tool reads, after checking which tool reads which.
   - **Issued, pinned or irreplaceable data leaves by verified archive.** Copy it to the external volume when one is
     mounted (`ls /Volumes`), verify checksums at the destination, and only then remove the local copy; say where it went
     and what a tool needs copied back.
   - **Staging from an issue or freeze run.** An isolated clone or workspace made to build an issue goes once its products
     have landed in their home and match their manifests (compare the manifests, not the names). Idle scratch with nothing
     using it (`lsof +D`) goes with the rest.
6. **Committed, synchronized, and pushed.** Silence is the instruction.
   In the absence of a specific instruction not to commit, push, and
   sync, those three are done. The owner withholds them only by saying
   so. The hub working tree is clean. Leave it dirty only when the
   owner has asked for a dirty tree. Commit what is uncommitted,
   including work a previous agent left behind, and do it on arrival
   before new work is stacked on that dirt.    Synchronize the hub to the members. Push the hub, and push every
   repository this session edited. A member sync commit is not that push.

   ```sh
   git add -A
   git commit -m "<what landed>"
   git push
   HUB="${EUKOINE_HUB:-../eukoine}"
   go -C "$HUB/naming/sync" run . push --execute
   ```

   Where a repository's own guide has each session commit only its own paths
   (a tree that sessions share), that guide governs the commit there in place
   of `git add -A`.

   What that command does to member trees is
   [`.eukoine/WRITE_ACCESS.md`](../../../.eukoine/WRITE_ACCESS.md).
   A sync commit that is not pushed in the hub has not been
   synchronized. The command commits on each member and does not
   fetch, merge, fast-forward, or git-push it. A member left ahead,
   behind, diverged, or without an upstream is still synchronized.

   Run the commit and the push in the hub as well when the session
   changed it from another repository. A predicate change that is not
   committed and pushed on the hub, and committed on the members, has
   not been made. A rejected hub push is fixed and pushed again before
   stopping.

## What `/close` is not

- Not a summary for the user's reading pleasure — it reconciles the next
  session's actual inputs.
- A one-off question with no persistent state closes LIGHT without inventing
  a repository artifact.

## Reject list

- Leaving changed graph or frontier evidence only in chat.
- Setting a completion status or proof envelope on a live node.
- Closing arrival while campaign side work remains.
- A report that states what remains to be done. That belongs in the graph.
- Copying standing into sitting.
- A report filed when the session changed nothing, to prove that close ran.
- A quoted failure, measurement, or plant paraphrased into a claim the
  next debugger cannot re-derive.
- Leaving unused rebuildable build data, including what an earlier session
  left, or removing what a session is using, or an output a build does not
  remake, to make room.
- An expensive output left in a build tree, where the first wholesale
  cleanup destroys it.
- A dirty hub, or a hub branch ahead of its upstream, when the session stops.
- Treating a member as unfinished because its sync commit is unpushed.
- A dirty tree left on arrival for the next agent to work around.
- Leaving the hub dirty. The owner asks when it is to stay dirty.
  Silence is commit, push, and sync.
- A shared change left unsynchronized. The next agent then wades through
  the previous agent's uncommitted work.

## References

- [`references/closure_checklist.md`](references/closure_checklist.md) —
  the report anatomy and status vocabulary.
