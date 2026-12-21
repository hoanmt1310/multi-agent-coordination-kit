# Token-Efficient Multi-Agent Coordination Kit — free sample

**Token-efficient multi-agent coordination for coding agents: route work, prevent writer collisions, and verify results with bounded budgets and evidence.**

Use a **fast lane** for small, reversible, single-agent work (no plan review,
worktree, manifest, or line-feedback round) and a **heavy lane** for
multi-agent, production, or public changes (writer lock, isolated worktrees,
merge gate, handoff manifest, public audit, visual QA). A task ledger,
quota-aware routing, a per-task token budget with a stop-and-report threshold,
and one short delta report per task keep agents from re-reading history,
running duplicates, or looping thank-yous. It works with coding agents such
as Codex, Antigravity, and Claude Code. Token savings depend on the task;
no percentage is guaranteed. Tool names are neutral examples only; no
endorsement or affiliation is implied.

> **Honest status:** I am validating whether a paid full version of this kit is
> worth building. **The paid kit does not exist yet.** There is nothing to buy
> here, no waitlist, and no email collection. If the sample is useful, the most
> helpful thing you can do is tell me what breaks in your workflow (see
> [Feedback](#feedback) below).

## Who this is for

Solo developers and indie hackers who already use two or more coding agents on
real projects and are tired of:

- agents overwriting each other's work,
- "done" messages with no tests, diffs, or live checks behind them,
- context dying between sessions, so every agent reloads history and still
  misses decisions,
- quota burning on wrong-fit tasks while the human dispatches by hand,
- parallel work that looks productive until merge time.

The fast lane also helps with occasional single-agent work. The heavier
coordination controls are intended for shared work or changes with wider
consequences.

## Features

- Fast/heavy lanes with automatic escalation; task ledger and busy lock.
- Delta reports; isolated git worktrees and merge gate.
- Quota/token budgets by task type with 80% review and 100% stop-and-report.
- Decision priority and decision log; verify-state-first retries with limits.
- waiting-for-quota with recorded reset and explicit urgent approval.
- Design handoff with read budget/cache; visual QA artifacts and interaction log.
- Probe budget hard cap; weekly self-measurement for evidence-based adjustments.

## What is in this sample

| File | What it gives you |
|---|---|
| [`SAMPLE-CHAPTER.md`](SAMPLE-CHAPTER.md) | The full sample chapter: the coordinator loop — route, lock, brief, verify, record. |
| [`ROUTING-AND-BUSY-LOCK.md`](ROUTING-AND-BUSY-LOCK.md) | Routing, decision priority, critical approvals, quota guardrails, and busy lock. |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Immutable project rules: roles, read order, approval gates. |
| [`templates/CURRENT.md`](templates/CURRENT.md) | True current state, active work, and the busy lock, readable in two minutes. |
| [`templates/HANDOFF.md`](templates/HANDOFF.md) | Session detail for the next agent. |
| [`templates/CHANGELOG.md`](templates/CHANGELOG.md) | History and evidence trail. |
| [`templates/brief.md`](templates/brief.md) | Task brief with scope, do-not-touch list, and evidence required. |
| [`templates/session-report.md`](templates/session-report.md) | Session report with agent, model/mode, and quota used. |
| [`templates/verification-checklist.md`](templates/verification-checklist.md) | Evidence checklist to run before believing "done". |
| [`PARALLEL-WORKTREES-AND-MERGE-GATE.md`](PARALLEL-WORKTREES-AND-MERGE-GATE.md) | Isolated worktrees/branches per writer, with a review and merge gate. |
| [`TASK-LEDGER-AND-RECOVERY.md`](TASK-LEDGER-AND-RECOVERY.md) | Ledger and waiting-for-quota states, verify-state-first recovery, maximum 2 retries, conflict stop. |
| [`REVIEW-FEEDBACK-AND-UI-DEFECTS.md`](REVIEW-FEEDBACK-AND-UI-DEFECTS.md) | Line-level review, real visual QA artifacts, overflow measurements, and interaction log. |
| [`DESIGN-HANDOFF.md`](DESIGN-HANDOFF.md) | Design system and real HTML handoff with shared UI read budget and bounded cache. |
| [`QUOTA-AND-TOKEN-BUDGET.md`](QUOTA-AND-TOKEN-BUDGET.md) | Task-type budgets, 80% review, 100% stop, quota waits, and round caps. |
| [`templates/task-ledger.md`](templates/task-ledger.md) | Ledger row template: owner, lock, heartbeat, state, evidence. |
| [`templates/diff-feedback.md`](templates/diff-feedback.md) | Line-level review finding with acceptance check. |
| [`templates/ui-defect-report.md`](templates/ui-defect-report.md) | UI defect capture: selector, HTML, computed style, viewport, theme. |
| [`templates/design-handoff-brief.md`](templates/design-handoff-brief.md) | Design brief carrying tokens, structure, and original HTML references. |
| [`templates/handoff-manifest.md`](templates/handoff-manifest.md) | File handoff manifest with SHA-256 and size per file. |
| [`templates/quota-budget.md`](templates/quota-budget.md) | Quota/token budget, estimate vs actual, failed attempts included. |
| [`FAST-LANE-AND-HEAVY-LANE.md`](FAST-LANE-AND-HEAVY-LANE.md) | Choose controls by blast radius: fast lane skips ceremony, heavy lane keeps lock/worktree/merge gate/audit. |
| [`DELTA-REPORTS-AND-LESSONS.md`](DELTA-REPORTS-AND-LESSONS.md) | Delta reports with tokens used, scoped lessons with expiry, and weekly self-measurement. |
| [`PROPOSE-PROBE-COMPOSE.md`](PROPOSE-PROBE-COMPOSE.md) | Hard-capped probes for difficult work; one probing agent by default. |
| [`templates/delta-report.md`](templates/delta-report.md) | Compact done/files/tests/evidence/remaining/quota/tokens used report. |
| [`templates/decision-log.md`](templates/decision-log.md) | One line per rule conflict: date, task, rules, applied rule, reason. |
| [`templates/weekly-self-measurement.md`](templates/weekly-self-measurement.md) | Weekly token average, rework, over-budget and visual-artifact coverage metrics. |
| [`templates/lesson-record.md`](templates/lesson-record.md) | Lesson with usefulness score, reuse count, owner, review and expiry dates. |
| [`templates/lane-decision.md`](templates/lane-decision.md) | Lane checklist, escalation triggers, token budget and stop threshold. |

## Quick start (15 minutes)

1. Copy `templates/AGENTS.md` and `templates/CURRENT.md` into your project
   root. Fill in the `{{PLACEHOLDERS}}`.
2. Write your routing matrix and quota thresholds into `AGENTS.md` using
   [`ROUTING-AND-BUSY-LOCK.md`](ROUTING-AND-BUSY-LOCK.md).
3. Choose a lane with [`templates/lane-decision.md`](templates/lane-decision.md)
   and record the task in your ledger: owner, scope, lane, token budget,
   stop-and-report threshold, expected evidence. Fast work needs one owner;
   heavy work needs the writer lock and isolation controls in
   [`PARALLEL-WORKTREES-AND-MERGE-GATE.md`](PARALLEL-WORKTREES-AND-MERGE-GATE.md).
4. Brief every task in writing with [`templates/brief.md`](templates/brief.md),
   pointing at only the relevant rules and active lessons — not whole history
   files.
5. Execute the lane's checks. Fast work keeps a narrow test/read-back; heavy
   work retains the merge gate, handoff manifest, line feedback, public audit,
   and desktop/mobile visual QA where a UI changes. Visual QA requires real
   desktop/mobile screenshots, measured horizontal-overflow numbers
   (`scrollWidth - clientWidth`, any value above 0 is a defect), and an interaction log; without artifacts,
   report it as `not yet checked`
   ([`REVIEW-FEEDBACK-AND-UI-DEFECTS.md`](REVIEW-FEEDBACK-AND-UI-DEFECTS.md)).
6. Accept work from one delta report
   ([`templates/delta-report.md`](templates/delta-report.md)) verified against
   [`templates/verification-checklist.md`](templates/verification-checklist.md);
   keep [`templates/session-report.md`](templates/session-report.md) for
   session-level accounting. Cap review/thank-you rounds as in
   [`QUOTA-AND-TOKEN-BUDGET.md`](QUOTA-AND-TOKEN-BUDGET.md).
7. Use [`PROPOSE-PROBE-COMPOSE.md`](PROPOSE-PROBE-COMPOSE.md) only when a hard
   or previously failed task warrants bounded probing: one probing agent by
   default, hard-capped per branch at 15 minutes, 3 files, and 20,000 tokens
   (parallel probes only for production/public or previously failed work).
   Agents may propose lessons; the coordinator scores, reviews, and prunes them
   ([`DELTA-REPORTS-AND-LESSONS.md`](DELTA-REPORTS-AND-LESSONS.md)).

That is the whole loop. The sample chapter explains why each step exists and
what breaks when you skip it.

## What a paid version would add — only if validation passes

- The full coordinator operating system: routing by fit, risk, context size,
  and quota; busy-lock, file-ownership, and worktree protocols.
- Worked examples: two agents disagreeing, a false "done" caught by
  verification, quota nearly exhausted, parallel work split safely.
- Recovery playbooks for false-running tasks and failed tool routes.
- Filled-in template examples, a session ledger / cost log, and archive rules
  so agents stop reloading hundreds of kilobytes of history.
- Markdown-first, with a PDF export, version-stamped.

Explicitly out of scope, even for a paid version: 1:1 setup or support,
stack-specific rules for every framework, a hosted service, and any promise
that a third-party agent will behave deterministically.

## Feedback

Two issue forms are set up in this repository:

- **Feedback** — where would this fail in your workflow? Worktrees or file
  ownership for parallel agents? How do you verify "done" and log quota/cost
  per session?
- **Price intent** — if a full kit existed, would you buy at **$19**, buy at
  **$29**, use only the free sample, or not be interested? This is a
  validation question only: no payment, no preorder, no email signup.

Please do not include secrets, tokens, private hostnames, or company/personal
identifiers in issues. Sanitized examples only.

## License

The templates in `templates/` are MIT-licensed (see [`LICENSE`](LICENSE)) —
use them in your own projects, commercial or not. The guide text
(`SAMPLE-CHAPTER.md`, `ROUTING-AND-BUSY-LOCK.md`,
`PARALLEL-WORKTREES-AND-MERGE-GATE.md`, `TASK-LEDGER-AND-RECOVERY.md`,
`REVIEW-FEEDBACK-AND-UI-DEFECTS.md`, `DESIGN-HANDOFF.md`,
`QUOTA-AND-TOKEN-BUDGET.md`, `FAST-LANE-AND-HEAVY-LANE.md`,
`DELTA-REPORTS-AND-LESSONS.md`, `PROPOSE-PROBE-COMPOSE.md`, and this README) is
copyrighted by the author; see [`NOTICE.md`](NOTICE.md) for the exact split.

Third-party tool names, where mentioned anywhere in this repository, are
examples only and do not imply endorsement or affiliation. No logos are used.
