# Sample chapter — The coordinator loop

*Free sample chapter from the Multi-Agent Coordination Kit. Disclosure: I am
validating whether a paid full version is worth building; it does not exist
yet, and there is nothing to buy. The templates referenced below are in
[`templates/`](templates/) and are MIT-licensed; this guide text is
copyrighted by the author (see [`NOTICE.md`](NOTICE.md)). Third-party tool
names, where mentioned, are examples only and do not imply endorsement.*

Most people do not have an agent problem. They have a coordination problem.

One agent is fast but forgetful. Another is careful but expensive. A third is great at UI and terrible at migrations. Used one at a time, each is useful. Used together without an operating system, they overwrite each other, duplicate work, claim “done” without evidence, and burn quota while the human becomes an unpaid dispatcher.

The fix is not a longer prompt. The fix is a coordinator loop:

1. **Route** each task to the agent/model that fits it.
2. **Lock** the write scope so only one agent writes at a time.
3. **Brief** in writing, with boundaries and evidence required.
4. **Verify** independently before believing “done”.
5. **Record** state, cost, and handoff so the next agent starts from truth.

This chapter gives you the minimum loop that makes two agents feel like a team instead of a group chat.

## 1. Separate rules, state, detail, and history

Agents fail when every session reloads everything. Keep four files with four jobs:

- `AGENTS.md` — immutable rules: scope, permissions, prohibitions, coordination, reporting. No temporary status.
- `CURRENT.md` — true current state, active work, next step, decisions, risks. Short enough to read every session.
- `HANDOFF.md` — session detail when an agent needs depth.
- `CHANGELOG.md` — history and evidence trail.

Read order matters: `AGENTS.md`, then `CURRENT.md`, then detail only when needed. If a tool needs its own bridge file, make it a pointer, not a duplicate rulebook. Duplicated rules drift, and drift is where collisions are born.

A useful test: if `CURRENT.md` cannot be read in two minutes, it is no longer current state. Archive old handoff/changelog sections instead of deleting them, leaving a pointer and index.

## 2. Route by fit, not by habit

Do not send every task to your favourite agent. Route by fit:

| Task type | Route to | Why |
|---|---|---|
| Mechanical edits, formatting, simple scripts | Cheapest fast model | Low risk, easy to verify |
| Normal feature work, tests, refactors | Balanced model | Best cost/quality default |
| Architecture, security, data loss risk, hard debugging | Strongest model | Failure cost exceeds token cost |
| UI polish, screenshots, copy, assets | Agent with best visual/tooling fit | Fit beats raw reasoning |
| Long research with sources | Agent with browsing/search fit | Evidence quality matters |

Write your routing matrix into `AGENTS.md`. When an agent is busy, the coordinator must say so before dispatching overlapping work: who is busy, with what, and whether the new task queues, splits ownership, or waits.

## 3. Quota guardrails are part of quality

Quota is not an accounting detail. It decides whether work finishes today.

Before dispatch, check quota. Set thresholds you will actually obey, for example:

- Above 50%: normal routing.
- 20–50%: warn, prefer balanced/light models, estimate heavy tasks before starting.
- Below 20%: stop heavy dispatch, finish in-flight work, do read-only prep, or ask the human.

Your numbers may differ. The rule that matters is: **if quota cannot be verified, do not dispatch heavy work.** “Probably fine” is how a session dies halfway through a migration.

Log cost after every session, including failed attempts. Setup failures, sandbox errors, permission refusals, and wake-up attempts consume real quota. Separate setup/testing burn from steady-state burn, or your forecasts will lie to you.

A session report should always include agent, model/mode, and quota used. Without that, you cannot learn which routing choices are cheap and which are bonfires.

## 4. The one-writer rule

Parallel agents are safe only when write scopes do not overlap.

Default rule: **one agent writes to the project at a time.** Other agents may read, research, or prepare briefs, but they do not edit the same tree.

When parallelism is worth it, split explicitly:

- By file ownership: Agent A owns `src/api/`, Agent B owns `docs/`; neither touches the other's paths.
- By worktree/branch: each agent gets an isolated checkout; coordinator merges after verification.
- By phase: Agent A produces a plan/sample; Agent B implements only after coordinator approval.

Record the lock in `CURRENT.md`: agent, task, scope/files, start time, expected evidence. If a task looks “running” but timestamps, file changes, and logs show no movement, name it plainly: false-running. Diagnose from evidence before assuming progress.

## 5. Briefs that prevent expensive improvisation

A good brief is short, complete, and boring. It contains:

- Goal in one sentence.
- Context: files to read first, current state.
- Scope: exact paths in scope and do-not-touch list.
- Boundaries: no publishing, accounts, spending, contacting third parties, or irreversible actions without approval.
- Backup and rollback.
- Acceptance criteria and evidence required.
- Report format: summary, model/mode, quota, result, evidence, remaining work.

Example:

> Goal: add rate-limit headers to the API. Read `AGENTS.md` and `CURRENT.md` first. Scope: `src/api/` and `tests/api/` only. Do not touch auth, billing, or deployment config. Back up changed files via Git branch. Acceptance: tests pass, header names match spec, diff contains no unrelated formatting. Report evidence: test command/output, diff summary, quota used.

Notice what the brief prevents: scope creep, silent config changes, unverifiable completion, and “helpful” edits in neighbouring systems.

## 6. Evidence-based done

Agents are optimistic narrators. Coordinators must be auditors.

“Done” requires at least one independent evidence type:

- Diff read by the coordinator.
- Test/check command output.
- Live endpoint or UI read-back.
- File existence/content verification.
- Log lines showing the new behaviour and absence of the old error.

Verify neighbouring behaviour, not only the reported case. Fixing albums can break reels; fixing forwarding can break delivery; fixing a template can leak a private hostname. Regression checks are part of done.

If evidence is missing, report the work as unverified and resume the agent with the specific gap. Do not let a task sit in a false-running state after approval or failure. Resume immediately, or close it honestly.

## 7. Approval gates keep automation trustworthy

Automation should remove babysitting, not judgement.

Routine work inside approved scope runs without plan review. Human approval is required before destructive changes, publishing/posting, contacting third parties, opening accounts, spending money, changing credentials/security settings, or anything irreversible.

Write the gates into `AGENTS.md` before you need them. In the moment, every action feels routine. The gate is what stops a fast agent from turning a draft into a public commitment.

## 8. Handoff that survives agent switching

End every meaningful session by updating state from verified evidence only:

- `CURRENT.md`: what is true now, active work, next step, risks.
- `HANDOFF.md`: detail the next agent may need.
- `CHANGELOG.md`: what changed, evidence, agent/model, quota.
- Session report: short, dated, findable.

Name session reports with date, session number, and slug, for example `20261218-s3-validation-prep.md`. Bare numbers and ambiguous dates become unfindable within weeks.

Sanitize before sharing. Examples must not contain company/personal names, hostnames, private paths, account names, secrets, tokens, cookies, or payment data. A template that leaks your infrastructure is not a product; it is an incident.

## The loop in one page

1. Human sets goal and approval gates.
2. Coordinator checks busy state and quota.
3. Coordinator routes by fit and writes a brief.
4. One writer executes inside locked scope.
5. Agent reports with evidence and quota used.
6. Coordinator verifies independently, including neighbours.
7. State files and session report update from verified evidence.
8. Next task starts from `CURRENT.md`, not from chat memory.

That is the whole trick. Two agents stop competing when somebody owns routing, locks, evidence, and memory. The kit turns that somebody into a repeatable system.

---

## Try it on a real project

Copy `templates/AGENTS.md` and `templates/CURRENT.md` into a project, fill in
the placeholders, and run the loop for one week: route by fit, lock the write
scope, brief in writing, verify evidence, record state and cost. The one-page
[`ROUTING-AND-BUSY-LOCK.md`](ROUTING-AND-BUSY-LOCK.md) is the checklist
version of this chapter.

Then tell me where it breaks. Open a **Feedback** issue in this repository
with a sanitized example (no secrets, hostnames, or company/personal
identifiers), or a **Price intent** issue: if a full kit existed, would you
buy at $19, buy at $29, use only the free sample, or not be interested? That
answer decides whether the paid version gets built at all.
