---
description: End-to-end feature/fix workflow for git-history — understand, explore generate.ts, decide whether to hive at all, build with parallel agents in this one checkout (never worktrees), verify with --dry-run, then commit-by-path and push master.
argument-hint: <what you want built or fixed, plain language> [+ reference URL(s)]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, SendMessage, TaskCreate, TaskUpdate, TaskList, Skill, WebFetch
---

# /feature

A small **Bun + TypeScript toy**: `generate.ts` backdates "fun" commits across date ranges to fill a contribution graph. This repo's own history is fake and deliberately so — don't treat it as real work, don't try to "fix" it.

**Done means merged and pushed — nothing less counts.** No deploy, nothing to roll out: understand → explore → build → dry-run verified → committed → **pushed to `master`**. Code that typechecks but was never exercised with `--dry-run` is not done. When you report, say which of those you actually ran rather than which you assume worked.

## Request
$ARGUMENTS

**The prompt is the context — read the intent.** Autonomy, scope, whether to confirm before pushing: infer it from the words. "Just do it" / "ship it" → run start to finish, pick the flag names and defaults yourself, commit and push on green, no check-ins; surface decisions in the commit message instead of asking. A tentative ask ("could we…", "what would it take to…") → clarify what's genuinely ambiguous and let the user look before you push. Small repo: "just do it" is the default. **Always stop for a true blocker** — anything that would rewrite or fabricate history in a repo that isn't this toy, any code path that could `git push` from inside `generate.ts`, or a run without `--dry-run` against a tree the user cares about.

**No PR habit here** — no GitHub CI, so the normal path is commit to `master` and push; if the user wants review, a branch and plain `gh pr create` (no `claudetm` flow, there are no checks to wait on). The reviewability cap still applies, scaled to five source files: **more than ~15–20 files is not one change.** Split it along the boundaries you'd have given agents, even if the user asked for one commit, and say why — a reviewer can't hold it, one broken piece holds every other fix hostage, and a later bisect lands on one enormous commit instead of a slice.

## Work as a hive mind, in one checkout

**Whether to hive is a judgement call, not a ritual — and here the honest answer is usually no.** Two things justify it: **searching** (a sweep where you want conclusions, not file dumps) and **scale** (independent, path-separable work that would take hours serially). `generate.ts` is one 11 KB file. A new flag, a sampling tweak, a date-parser bug: do it yourself. Three agents on a two-file change cost more in briefing, collision management and report-reading than the change is worth, and you pay it in the one context that must survive to the commit.

When a task *is* big enough (splitting `generate.ts` into modules, plus tests, plus README), it's a **team sharing one working tree** with you coordinating:

- **Never git worktrees** — no `isolation: worktree`, no per-agent directories, ever. One `node_modules`, one `bun.lock`, one `activity.log` — and **`generate.ts` writes commits into the repo it runs in**, so a second working tree of this repo is an actively dangerous place to point it.
- **You coordinate; you do not code.** You own git, the ledger and the commit, and are the only participant who must survive to the end — spend that context on routing, not on reading files an agent will report back. Editing `generate.ts` yourself means you took a slice from someone who had room for it.
- **The file set is the lock.** Every brief names that agent's exclusive paths *and* the paths every other live agent holds. An agent needing a file it doesn't own **stops and reports the collision** — never edits across the line, never negotiates peer-to-peer. You mediate: hand it to the owner, or re-cut the boundary.
- **Agents are long-lived teammates.** New work in an area someone holds goes to them via `SendMessage`, keeping their context and their file lock. A second agent on the same paths is two writers and a lost fix.
- **Work in waves; each wave re-tasks the next.** Wave 1's findings decide wave 2's slices. Don't plan wave 3 before wave 1 reports; it will be wrong.
- **Keep a visible ledger** (`TaskCreate`/`TaskUpdate`) so ownership survives a context handoff.
- **Expect the hive to contradict you.** A good agent reports "your premise is false, here is the line." Drop the premise — that's it working correctly.

### Who runs which checks

No test suite, no CI — the gate is small, which makes it easy to run N times and waste the whole point of parallelism.

| | Agent (per iteration) | Coordinator (once, at the end) |
|---|---|---|
| typecheck | `bunx tsc --noEmit` **once, when otherwise done** — tsc is project-wide by nature, so this is the floor; not on every edit | `bun run typecheck` |
| tests | `bun test <its own test file>`, named explicitly | `bun test` |
| behaviour | `--dry-run` only, always with `--seed N` | `bun generate.ts --range … --dry-run --seed 1` |

An agent owns *its own files and its own checks*; whole-repo green is the coordinator's job and nobody else's.

**The repo-specific hazard: `generate.ts` mutates the tree it runs in.** Without `--dry-run` it writes `activity.log` and creates real commits — in a hive that means an agent silently committing every other agent's uncommitted work under a backdated author. Agents dry-run only, always with `--seed N` so two previews are comparable rather than both random. If something must be proven live, the coordinator does it once in a throwaway clone under `/tmp`, never here.

### Two things only the coordinator can do

- **Every slice you NAME, you must dispatch.** Briefs tell each agent who else is live on which paths, so a named-but-unlaunched slice makes agents defer work to a teammate who does not exist, and it vanishes. Reconcile roster against dispatched set *before* reading reports.
- **Reserve an "unowned" bucket and expect to fill it mid-run.** The real fix often lands where no slice covers — `index.ts`, `tsconfig.json`, the README flag table, `.gitignore`. A homeless finding is the one most likely to be quietly dropped: when a report says "the real fix is outside my set", assign it immediately rather than filing it.
- **Look for causal chains across reports.** Only you see all of them. One pass of "does A explain B?" after the reports land — in a script this small, one wrong assumption about the arg parser explains half the downstream symptoms at once. It changes what you fix and what you can drop.

## The flow

1. **Understand.** Restate the goal in a line. Most changes are a new flag or a change to how days and commits are sampled. If the ask cites a URL, `WebFetch` it, take the *mechanism*, translate it onto this stack (a Bun CLI script, `Bun.$` for git, no framework).

2. **Distrust the paperwork.** The README flag table is the only spec, and it drifts. Check each claimed flag and default against `parseArgs` in `generate.ts` and against `git log` before planning off it. State plainly which claims you falsified, so nobody re-implements a working flag or "fixes" a correct default.

3. **Explore.** `generate.ts` is short — read it end to end, plus the README table. Grep the flag-parsing block (`parseArgs`, `collect`) before adding a flag: repeatable flags go through `collect`, single ones through the `indexOf` lookup, and mixing them up is the classic bug here. Any Explore agent gets a disjoint area and must give every finding a `file:line`, a one-sentence defect statement, and a **concrete failure scenario** (inputs → wrong outcome). **Protect your own context** — don't read what an agent will report back.

4. **Fold in live user reports as first-class findings.** A pasted bad `--dry-run` preview, a wrong-looking `git log`, a graph screenshot: that is *observed behaviour* and outranks anything derived from reading alone. Reproduce with the same flags and `--seed`, root-cause, rank it above equal-severity read-only findings. If an in-flight agent owns those files, extend its brief with `SendMessage` rather than spawning a second agent onto the same paths.

5. **Build — branch first, then fan out.** For anything beyond a small change, get off `master` while the tree is clean:

   ```sh
   git fetch origin && git status --short   # expect a clean tree
   git checkout -b <type>/<slug>            # fix/ feat/ docs/ refactor/
   ```
   Do it now — by commit time the tree is dirty enough that you won't want to think about branches. Then fix slice boundaries **before launching anyone**, each file set disjoint from every other. Two agents that must edit `generate.ts` are **one slice** — which here is most of the time. For a change touching several flags the same way, land one reusable helper first, then each flag adopts it.

   Every brief carries all nine:
   - **its exclusive file set**, and never edit outside it;
   - **which other agents are live on which paths**, so a collision is *reported*, not silently resolved;
   - each finding with `file:line`, the defect and the concrete failure scenario — plus **permission to drop any finding the code contradicts**;
   - **evidence first, diagnosis second** — symptom, failing flags, wrong output; *then* your hypothesis, explicitly labelled unverified, to confirm or kill *before* building. A brief leading with a confident root cause sends the agent to the wrong function;
   - **the house constraints binding its area**, from `CLAUDE.md`: Bun-first everywhere — `bun <file>` not `node`, `bun test` not jest/vitest, `Bun.$` not execa, `Bun.file` over `node:fs`, `bun:sqlite`/`Bun.redis`/`Bun.sql` over npm equivalents, built-in `.env` loading (never `dotenv`);
   - **tests ship with the code, failure case first** — for a bug, a `bun test` case that fails before the fix;
   - **checks narrowed to its own files** (§Who runs which checks) — never a repo-wide loop;
   - **no git operations at all** — no branch, commit, checkout, stash, and no un-dry `generate.ts`. The coordinator owns all git; work is left uncommitted;
   - **never tell an agent to "ask me" — it cannot.** A subagent has no channel to the user; a question is a dead end that blocks or guesses. Give it the two legal moves: **decide and flag it** (act on the most defensible reading, state the assumption in its report), or **stop and report** with evidence when either choice would be unsafe. Then *you* take the question to the user and re-task with `SendMessage`.

   Keep the CLI surface honest: every new flag gets a README row with its default, in the same commit.

6. **Verify — always dry-run first.**

   ```sh
   bun install && bun run typecheck
   bun generate.ts --range 2024-01-01:2024-01-31 --dry-run --seed 1   # writes nothing
   bun test                                                            # if the change has tests
   ```
   Run it twice with the same `--seed` and confirm the plan is identical — the cheapest regression test this repo has. Only run without `--dry-run` in a throwaway repo, or when explicitly asked. **Never point it at a repo with real history.**

7. **Commit and push.** Let every agent finish first — never commit while agents are still writing. **Sweep their leftovers before staging**: scratch `.ts` probes at the repo root, debug `console.log`s, a mutated `activity.log`, a stray `/tmp` clone path.

   ```sh
   git fetch origin
   git add generate.ts README.md          # name the paths — never `git add -A`
   git status --short                     # then READ it
   git commit && git pull --rebase origin master && git push
   ```
   Naming paths on `git add` is all the selectivity you need. **Never `git stash`** — one global stack shared with every concurrent agent; use `git diff` or a `cp` backup. **Never `--force`**; if the push is rejected after a clean rebase, stop and report rather than forcing. **`master` moves under you**: before committing, `git fetch` and intersect *files changed on master* with *files changed locally*. A real overlap gets a three-way merge (`git merge-file -p ours base theirs`), never taken wholesale — a naive overwrite drops the remote's lines silently, with no conflict marker.

8. **Leave the trail straight.** Update the README flag table and the `usage` string in `generate.ts` in the same commit. No deploy step, no tracker — the arc ends at pushed.

## Hard rules (from CLAUDE.md)

Bun-first: `bun <file>` not `node`/`ts-node`; `bun install`/`bun run`/`bunx`; `bun test` not jest or vitest; `Bun.serve()` not express; `bun:sqlite` not better-sqlite3; `Bun.redis` not ioredis; `Bun.sql` not `pg`; built-in `WebSocket` not `ws`; `Bun.file` over `node:fs`; `Bun.$` not execa; no `dotenv`. Never `--force`, `--no-verify`, `reset --hard` without permission. Never `git stash`. Never run `generate.ts` without `--dry-run` against a repo whose history matters, and never write a code path that pushes.

Defaults: `--min 1`, `--max 4`, `--density 0.7`, weekends off, `--file activity.log`, `--repo` = cwd. Commits carry a `Co-Authored-By: Claude` trailer by default (`--no-claude` drops it, `--coauthor` adds, `--author` overrides).

## Output

```
Change:    <one line — the mechanism, not the intent>
Files:     <files touched>
Agents:    <n slices, or "none — did it directly">
Dry run:   <flags used, and what the preview showed>
Checks:    typecheck <pass/fail>  tests <pass/fail/none>
Deferred:  <n> — <what, and why not now>          [never omit this line]
Falsified: <README/usage claims that were wrong, now corrected>
Git:       <sha> — pushed to master / local only (<why>)
```
