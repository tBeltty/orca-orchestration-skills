---
name: worker-ops-hygiene
description: Use while coordinating coding workers in Orca. Covers starting, watching, stopping and cleaning up workers so each worker is easy to identify, the coordinator is woken by Orca instead of a polling script, every stop is confirmed, and no worktree or process outlives the task.
---

# Worker operations hygiene

**Tier: Basic.**

Orchestrating several workers at once fails in quiet ways: a worker that was stopped keeps
editing, a polling script swallows the mail the coordinator was waiting for, a worktree full of
dependencies stays on disk. This skill lists the checks that prevent each one.

Flags change between Orca versions. Check each one against `orca <command> --help` or
`orca agent-context --json` on the active host before relying on it.

## Starting a worker

- Let `worker-start` create the worker's workspace. `--worktree new-child` nests it under yours;
  `--worktree current` shares yours, which is only safe for one worker or read-only work.
- Pass the brief as a file with `--spec-file` (see "Multiline text" below).
- Add `--environment local` to starts meant for this machine, so an `ORCA_ENVIRONMENT` or pairing
  code in the shell cannot send them elsewhere. Starts on a paired server take `--on <server>`.
- Give each worktree its dependencies once. `--setup run` runs the repository's setup hook;
  `--setup skip` leaves the worktree bare. When the dependencies already exist on disk, a
  copy-on-write copy saves space and install time (`cp -cR` on macOS with APFS, or the file
  system's equivalent). Delete the copy with the worktree.
- Start each worker on the agent, model and effort its task needs. The choice, the discovery
  commands and the per-agent flag rules are in [`model-routing`](../model-routing/SKILL.md).
- Name every worker `<Name> | <task-id>` (for example `Ana | T3`), the same string as the
  worktree display name, the task title and the worker's terminal tab. Worktree folders and
  branches stay lower case, `<name>-<task-id>`.
- Record the dispatch id the receipt returns. Every later command addresses the worker by it.

```bash
orca orchestration worker-start --environment local --worktree new-child \
  --name ana-t3 --display-name "Ana | T3" --task-title "Ana | T3" \
  --agent <agent> --model <model-id> --effort <level> --spec-file brief.md
```

Some agents (opencode, for example) retitle their own terminal tab. When the receipt gives a
terminal handle, rename the tab right after the start:

```bash
orca terminal rename --terminal <handle from the receipt> --title "Ana | T3"
```

A project coordinator started with `--keep-open` is a chat worker: `orca terminal rename` does not
apply, and its name is its `--task-title`, the exact repository name.

## One worker per task

Every new task starts a new worker with its own brief and its own worktree. Do not hand the next
task to a worker that just finished: its context carries the earlier task's decisions, dead ends
and file contents, and it grows with every task until the worker drops or mixes up what matters.

A follow-up sent with `orca orchestration send --to dispatch:<id>` to a finished worker is for
correction rounds of the same task only: findings from its review, or a failing proof. It becomes
a new task titled with its `--subject`, so start the subject with the same name
(`Ana | T3 fix: ...`).

Cap the rounds in one worker at 3 after its first delivery (an owner or a project may choose a
different number and record it in the rules file). When round 3 still fails, stop that worker
(see "Stopping a worker for real") and start a new one with a brief that lists the findings so far,
the current state of the branch (`git log <base>..HEAD`, what passes, what fails) and the decisions
already settled. The new worker works in the same worktree only after the old one is confirmed
stopped; otherwise give it a new child worktree based on the old branch.

Start independent workers together, up to about four at once, then end your turn.

## Watching workers

Orca wakes the coordinator when a worker sends `worker_done`, asks a question, or stops without
reporting. Between those events the coordinator ends its turn and waits.

- **Never poll.** A script that runs a plain `orca orchestration check` marks the mail as handled,
  so the coordinator never sees it and Orca has nothing to wake it with. If a script must watch
  the inbox, it uses `check --peek` (optionally `--peek --wait`) and never `--ack`.
- **Read a worker without its terminal**: `orca orchestration worker-read --dispatch <id>`. Not
  every worker has a terminal.
- **Check a worker's state**: `orca orchestration worker-show --dispatch <id>`. Its
  `observation.agentWait` names a worker parked on a prompt only a person can answer. A waiting
  worker is healthy.
- **Refuse a permission prompt** with `orca orchestration deny --dispatch <id> --prompt <approval id>
  --reason "<why>"`; the worker carries on without that action.
- **Answer a question** with `orca orchestration reply --id <message id> --body-file answer.md`.
- **List everything** with `orca orchestration worker-list --run <run id>`; follow any `next` it
  prints.

Silence, a timeout or `unverifiable` liveness proves nothing. Look at `worker-show` before acting.

## Checking a completion report

Before accepting a worker's `worker_done`, confirm its commits exist and its tree is clean
(`git log <base>..HEAD`, `git status --porcelain`). The full review of the delivery is in
`delivery-review`.

## Stopping a worker for real

| Command | What it does | What it does not prove |
|---|---|---|
| `worker-stop --dispatch <id>` | Fences the dispatch and closes its agent terminal and helpers | On `stop_unknown` (exit 1) the agent may still run |
| `worker-abandon --dispatch <id>` | Fences and settles the assignment, keeping its resources | Nothing about the process; it does no process action |
| `worker-release --dispatch <id>` | Closes the terminal of a settled worker | Only acts on settled workers and owned terminals |

After every stop:

- read the receipt. Claim the worker stopped only on a confirmed result; on `stop_unknown`, check
  `worker-show` and report the uncertainty instead of repeating the stop or starting a second
  worker;
- list the processes whose working directory is the worktree, and check they are gone;
- watch file modification times in the worktree for a minute (`find <wt> -newer <mark>`);
- check `git worktree list` and `git branch` for entries you did not create.

Never close a worker's terminal with a broad `orca terminal close`, and never kill a worker
because of a single signal. Confirm it is idle or finished first.

## Closing a task and cleaning up

Every worktree, branch, process and byte a worker created has an owner and an end. The
coordinator closes each task as it accepts the delivery, not in a sweep weeks later.

### On accepting a delivery

1. **Verify the branch is safe.** In the worker's worktree, `git status --porcelain` is empty and
   `git log @{u}..` is empty (everything pushed). Then confirm the work is merged into the target
   branch (`git branch --merged <target>` lists it, or `git merge-base --is-ancestor <branch> <target>`
   exits 0) and that the target is pushed.
2. **Check what the worktree holds.** Run `du -sh <wt>` and list the largest folders
   (`du -sh <wt>/* <wt>/.[!.]* 2>/dev/null | sort -h | tail`). The brief told the worker which
   residue to delete before reporting done (see below); anything left over is deleted now, or
   reported if it is work.
3. **Close the worker.** Finished workers close on their own about two minutes after an accepted
   `worker_done`; do not wait for that. A settled worker: `orca orchestration worker-release --dispatch <id>`.
   A worker still running: `worker-stop --dispatch <id>` and confirm it as in "Stopping a worker
   for real". Leave `--keep-open` to project coordinators only; `worker-keep-open` is for a chat
   the owner wants to read.
4. **Remove the worktree and its branch.**
   `orca worktree rm --worktree path:<wt> --delete-branch`. Orca keeps a branch it cannot prove is
   merged. When the branch is merged into the target but Orca kept it, delete it with
   `git branch -d <branch>` (it refuses an unmerged branch). Use `--force` only on a worktree
   whose changes you inspected and chose to discard.
5. **Measure.** Run `df -h ~` when the task closes and report free space to the owner, with what
   takes it when it falls under the owner's floor.

### Residue the brief assigns and the coordinator checks

Name these in every brief as "delete before you report done", and check them in step 2:

- build folders and caches the worker created (`build/`, `dist/`, `target/`, compiler caches
  beyond the shared one);
- `node_modules` and other dependency folders, including copy-on-write copies made for the
  worktree;
- screenshots, test captures, downloaded media and temporary logs;
- scratch files and `mktemp -d` directories the worker made.

Keep small logs and reports that prove the result, and say where they are in the report. If you
are unsure whether something is still needed, look at what uses it and keep it until you know.

### Periodic sweep

Run it at the end of each phase and before ending a session:

```bash
orca worktree ps --since 7d    # worktrees and their agents
git worktree list              # what Git tracks, including prunable entries
git worktree prune -n          # dry run: entries whose folder is gone
git branch --merged <target>   # worker branches already integrated
```

Look for worktrees with no live agent, worktrees of closed tasks and merged worker branches. Then
for each candidate, before removing anything:

- `git -C <wt> status --porcelain` shows no uncommitted changes, and `git -C <wt> log @{u}..`
  shows no unpushed commits. If either shows something, report it to the owner and leave it;
- no agent in `orca worktree ps` or `worker-list` is working in it. Never remove a worktree with
  a working agent.

Then follow steps 3 and 4 above, and run `git worktree prune` once the entries are gone.

### Before ending a session

- `orca worktree ps` and `orca orchestration worker-list` show only what the owner opened.
- Stop every background job, test run and dev server the session started.

## Multiline text

Write specs, bodies and comments to a file and pass the file (`--spec-file`, `--body-file`,
`--comment-file`, or `-` for stdin). Never use heredocs (`<<EOF`) or here-strings (`<<<`) in Orca
commands: Orca's guide warns they can hang the shell when macOS pipe memory runs low. For commit
messages, use `git commit -F <file>`.

## Checklist

- [ ] Each worker has one worktree, one brief file and a recorded dispatch id.
- [ ] Each worker shows as `<Name> | <task-id>` in its worktree name, task title and terminal tab.
- [ ] No script consumes the coordinator's mail; any watcher uses `check --peek`.
- [ ] Every completion was checked against commits and a clean tree.
- [ ] Every new task went to a new worker; correction rounds stayed in one worker only up to the
      round cap, then a new worker took over with a brief of findings and state.
- [ ] Every stop was confirmed by its receipt, processes, file times, worktrees and branches.
- [ ] Each accepted delivery was pushed and merged before its worktree was removed, with
      `git status --porcelain` and `git log @{u}..` empty, and the worker released or stopped.
- [ ] Each brief named the residue the worker deletes before done, and `du -sh` of the worktree was
      checked before removal.
- [ ] The periodic sweep found no worktree without a live agent, no worktree of a closed task and
      no merged worker branch; nothing with uncommitted work, unpushed commits or a working agent
      was removed.
- [ ] `df -h ~` was measured and reported when each task closed.
- [ ] Integrated worktrees are removed, workers released, and every process the session started is
      stopped.
