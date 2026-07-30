---
description: End-to-end feature/fix workflow for git-history — understand, explore generate.ts, decide whether to hive at all, build (parallel agents in this one checkout, never worktrees), verify with --dry-run, then commit-by-path and push master.
argument-hint: <what you want built or fixed, plain language> [+ reference URL(s)]
allowed-tools: Read, Write, Edit, Glob, Grep, Bash, Agent, SendMessage, TaskCreate, TaskUpdate, TaskList, Skill, WebFetch
---

# /feature

This is a small **Bun + TypeScript toy**: `generate.ts` backdates "fun" commits across one or more date ranges to fill a contribution graph. The repo's own commit history is fake and deliberately so — don't treat it as real work, and don't try to "fix" it.

**Done means merged and pushed — nothing less counts.** There is no deploy here and nothing to roll out; the arc is understand → explore → build → dry-run verified → committed → **pushed to `master`**. A change that typechecks but was never exercised with `--dry-run` is not done, and an uncommitted working tree is not done. When you report, say which of those you actually ran rather than which you assume worked.

## Request
$ARGUMENTS

**The prompt is the context — read the intent.** How autonomous to be, how big the scope, whether to confirm before pushing: infer it from the words. "Just do it" / "ship it" → run start to finish, decide the flag names and defaults yourself, commit and push on green, no check-ins — surface the decisions in the commit message instead of asking. A tentative or exploratory ask ("could we…", "what would it take to…") → clarify what's genuinely ambiguous and let the user look before you push. Small repo, small changes: "just do it" is the sane default. The flow below is a map, not a checklist to recite.

**Always stop for a true blocker**: anything that would rewrite or fabricate history in a repo that isn't this toy, any code path that could `git push` from inside `generate.ts`, or a run without `--dry-run` pointed at a working tree the user cares about. Those are irreversible; ask.

## PR mode and the file cap

This repo has **no GitHub CI and no PR habit** — the normal path is commit straight to `master` and push. If a change is big or risky enough that the user wants review, open a branch and a PR with plain `gh`; there is no `claudetm` flow here because there are no checks to wait on.

The reviewability cap still applies in spirit, scaled to a repo of five source files: **if a change would touch more than ~15–20 files, it is not one change.** Split it along the same boundaries you'd have given agents. The reasons are the same ones that make a 279-file PR useless — a reviewer cannot hold it, one broken thing holds every other fix hostage, and a later bisect lands on one enormous commit instead of a slice. Split even if the user asked for one commit, and say why.

## Work as a hive mind, in one checkout

**You decide whether to hive at all — it is a judgement call, not a ritual, and in this repo the honest answer is usually no.** Two things justify it: **searching** (a sweep where you only want the conclusions, not file dumps) and **scale** (enough independent, path-separable work that serialising it would take hours). `generate.ts` is one 11 KB file. A new flag, a sampling tweak, a bug in the date parser — do it yourself. Fanning out three agents onto a two-file change costs more in briefing, collision management and report-reading than the change is worth, and you pay it in the one context that has to survive to the commit.

When a task *is* big enough (a rewrite that splits `generate.ts` into modules plus tests plus README, say), it is a **team sharing one working tree**, with you as the coordinator:

- **Never use git worktrees** — no `isolation: worktree`, no per-agent directories, ever. One checkout, many hands. Here that rule is not just hygiene: there is one `node_modules`, one `bun.lock`, one `activity.log` — and above all **`generate.ts` writes commits into the repo it runs in**, so a second working tree of this repo is an actively dangerous place to point it. The file set is the only lock.
- **You coordinate; you do not code.** You own git, the ledger and the commit, and you are the only participant who must survive to the end. Spend that context on routing, not on reading files an agent will report back. If you're editing `generate.ts` yourself, you took a slice away from someone who had room for it.
- **The file set is the lock.** Every brief names that agent's exclusive paths *and* the paths every other live agent holds. An agent that needs a file it does not own **stops and reports the collision** — never edits across the line, never negotiates peer-to-peer. You mediate: hand the change to the owner, or re-cut the boundary.
- **Agents are long-lived teammates, not one-shot jobs.** New work in an area someone already holds goes to them via `SendMessage` — they keep their context, their reasoning and their file lock. A second agent on the same paths is two writers and a lost fix.
- **Work in waves; each wave re-tasks the next.** Wave 1's findings decide wave 2's slices. Don't plan wave 3 before wave 1 reports; it will be wrong.
- **Keep the ledger visible.** `TaskCreate` / `TaskUpdate` per slice, so ownership survives a context handoff and the user can see the shape of the run without asking.
- **Expect the hive to contradict you.** A brief built from a quick read contains claims the code disproves; a good agent reports "your premise is false, here is the line." Drop the premise — that is the agent working correctly.

### Who runs which checks

There is no test suite and no CI in this repo, so the gate is small — which makes it *easy* to run N times and waste the whole benefit of parallelism. Don't.

| | Agent (per iteration) | Coordinator (once, at the end) |
|---|---|---|
| typecheck | `bunx tsc --noEmit` **once, when otherwise done** — tsc is project-wide by nature, so this is the floor; never on every edit | `bun run typecheck` |
| tests | `bun test <its own test file>`, named explicitly | `bun test` (whole repo, if any tests exist) |
| behaviour | never runs `generate.ts` without `--dry-run`, and never against this checkout | `bun generate.ts --range … --dry-run --seed 1` |

An agent owns *its own files and its own checks*; whole-repo green is the coordinator's job and nobody else's.

**The repo-specific hazard: `generate.ts` mutates the tree it runs in.** Without `--dry-run` it writes `activity.log` and creates real commits — in a hive that means an agent silently committing every other agent's uncommitted work under a backdated author. So: agents run `--dry-run` only, and always with `--seed N` so two agents' previews are comparable rather than both random. If a change genuinely has to be proven against a live repo, the coordinator does it once, in a throwaway clone under `/tmp`, never here.

### Two things only the coordinator can do

- **Every slice you NAME, you must dispatch.** Briefs tell each agent which other agents are live on which paths — so if you name a slice and never launch it, agents dutifully defer work to a teammate who does not exist and it vanishes. Keep the roster and the dispatched set as one list, and reconcile them *before* you start reading reports.
- **Reserve an "unowned" bucket, and expect to fill it mid-run.** The real fix often lands in a file no slice covers — `index.ts`, `tsconfig.json`, the README flag table, the `.gitignore`. A homeless finding is the one most likely to be quietly dropped, so when a report says "the real fix is outside my set", assign it immediately rather than filing it.
- **Look for causal chains across reports.** Only you see all of them. Ask "does A explain B?" in one pass after the reports land — in a script this small, one wrong assumption about the arg parser explains half the downstream symptoms at once. It changes what you fix and what you can drop.

## The flow

1. **Understand.** Restate the goal in a line. Most changes are a new flag, or a change to how days and commits are sampled. If the ask cites a URL, `WebFetch` it and extract the *mechanism*, then translate it onto this stack (a Bun CLI script, `Bun.$` for git, no framework).

2. **Distrust the paperwork.** The `README.md` flag table is the only spec, and it drifts. Before planning off it, check each claimed flag and default against `parseArgs` in `generate.ts` and against `git log`. State plainly which claims you falsified, so nobody re-implements a flag that already works or "fixes" a default that's correct.

3. **Explore.** `generate.ts` is short — read it end to end, plus the README flag table. Grep the flag-parsing block (`parseArgs`, `collect`) before adding a flag; repeatable flags go through `collect`, single ones through the `indexOf` lookup, and mixing them up is the classic bug here. If you do fan out an Explore agent, give it a disjoint area and require of every finding: `file:line`, a one-sentence defect statement, and a **concrete failure scenario** (inputs → wrong outcome). **Protect your own context** — do not read what an agent will report back.

4. **Fold in live user reports as first-class findings.** Mid-run the user may paste a bad `--dry-run` preview, a wrong-looking `git log`, or a contribution graph screenshot. That is *observed behaviour*, and it outranks anything derived from reading the source alone. Reproduce it with the same flags and `--seed`, root-cause it, and rank it above equal-severity read-only findings. If an in-flight agent already owns those files, extend its brief with `SendMessage` rather than spawning a second agent onto the same paths.

5. **Build — branch first if you're branching at all, then fan out.** For anything beyond a small change, get off `master` while the tree is clean:

   ```sh
   git fetch origin && git status --short   # expect a clean tree
   git checkout -b <type>/<slug>            # fix/ feat/ docs/ refactor/
   ```
   Do it now — by commit time the tree is dirty enough that you won't want to think about branches.

   Then fix the slice boundaries **before launching anyone**, and give each agent a file set disjoint from every other agent's. Two agents that must edit `generate.ts` are **one slice**, not two — which, in this repo, is most of the time. For a change that touches several flags the same way, land one reusable helper first, then let each flag adopt it.

   Every brief carries all nine of these:
   - **its exclusive file set**, and an instruction never to edit outside it;
   - **which other agents are live and on which paths**, so a collision is *reported*, not silently resolved;
   - each finding with `file:line`, the defect, and the concrete failure scenario — plus **permission to drop any finding the code contradicts**;
   - **evidence first, diagnosis second** — give the symptom, the failing flags, the wrong output; then your hypothesis, explicitly labelled unverified, and ask the agent to confirm or kill it *before* building. A brief that leads with a confident root cause sends the agent to the wrong function;
   - **the house constraints binding its area**, from `CLAUDE.md`: Bun-first everywhere — `bun <file>` not `node`, `bun test` not jest/vitest, `Bun.$` not execa, `Bun.file` over `node:fs`, `bun:sqlite` / `Bun.redis` / `Bun.sql` over the npm equivalents, and Bun's built-in `.env` loading (never `dotenv`);
   - **tests ship with the code, failure case first** — for a bug, a `bun test` case that fails before the fix;
   - **checks narrowed to its own files** — see §Who runs which checks; never a repo-wide loop;
   - **no git operations at all** — no branch, commit, checkout, stash, and no un-dry `generate.ts`. The coordinator owns all git; work is left uncommitted in the tree;
   - **never tell an agent to "ask me" — it cannot.** A subagent has no channel to the user, so a question is a dead end: it blocks or it guesses. Give it the two legal moves instead: **decide and flag it** (act on the most defensible reading, state the assumption in its report), or **stop and report** with the evidence when either choice would be unsafe. Then *you* take the question to the user and re-task with `SendMessage`.

   Keep the CLI surface honest: every new flag gets a row in the README table with its default, in the same commit.

6. **Verify — always dry-run first.**

   ```sh
   bun install
   bun run typecheck
   bun generate.ts --range 2024-01-01:2024-01-31 --dry-run --seed 1   # preview, writes nothing
   bun test                                                            # if the change has tests
   ```
   Run it twice with the same `--seed` and confirm the plan is identical — that's the cheapest regression test this repo has. Only run without `--dry-run` in a throwaway repo, or when the user explicitly asks. **Never point it at a repo with real history.**

7. **Commit and push.** Let every agent finish first — never commit while agents are still writing; that is the only thing that ever makes this complicated.

   **Sweep the agents' leftovers before staging**: scratch `.ts` probes at the repo root, debug `console.log`s, a mutated `activity.log`, a stray `/tmp` clone path checked in. Agents create these and rarely clean up.

   ```sh
   git fetch origin
   git add generate.ts README.md          # name the paths — never `git add -A`
   git status --short                     # then READ it
   git commit
   git pull --rebase origin master && git push
   ```
   Naming paths on `git add` is all the selectivity you need. **Never `git stash`** — it is one global stack shared with every concurrent agent, and you will pull in someone else's work; use `git diff` or a `cp` backup. **Never `--force`.** If the push is rejected after a clean rebase, stop and report it rather than forcing.

   **`master` moves under you.** Before committing, `git fetch` and intersect *files changed on master* with *files changed locally*. A real overlap gets a three-way merge (`git merge-file -p ours base theirs`), never taken wholesale — a naive overwrite drops the remote's lines silently, with no conflict marker.

8. **Leave the trail straight.** Update the README flag table and the `usage` string in `generate.ts` in the same commit as the change. There is no deploy step and no tracker — the arc ends at pushed.

## Hard rules

Bun-first, per `CLAUDE.md`: `bun <file>` not `node`/`ts-node`; `bun install` / `bun run` / `bunx`; `bun test` not jest or vitest; `Bun.serve()` not express; `bun:sqlite` not better-sqlite3; `Bun.redis` not ioredis; `Bun.sql` not `pg`; built-in `WebSocket` not `ws`; `Bun.file` over `node:fs` read/write; `Bun.$` not execa; no `dotenv`. Never `--force`, `--no-verify`, or `reset --hard` without permission. Never `git stash` (shared global stack). Never run `generate.ts` without `--dry-run` against a repo whose history matters, and never write a code path that pushes.

## Notes

- Commits get a `Co-Authored-By: Claude` trailer by default; `--no-claude` drops it, `--coauthor` adds more, `--author` overrides.
- Defaults worth remembering: `--min 1`, `--max 4`, `--density 0.7`, weekends off, `--file activity.log`, `--repo` = cwd.
- `--seed N` makes a run reproducible. Use it in every verification; without it two previews of the same change never match.

## Output

Report what shipped, and be equally explicit about what didn't.

```
Change:    <one line — the mechanism, not the intent>
Files:     <files touched>
Agents:    <n slices, or "none — did it directly">
Dry run:   <flags used, and what the preview showed>
Checks:    typecheck <pass/fail>  tests <pass/fail/none>
Deferred:  <n> — <what, and why not now>          [never omit this line]
Falsified: <README/usage claims that were wrong, now corrected>
README:    updated / n-a
Git:       <commit sha> — pushed to master / local only (<why>)
```
