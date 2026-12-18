# Multi-Agent Coordination Kit — free sample

**Run two coding agents on the same projects without collisions, false "done", or quota bonfires.**

This repository is a free sample: one full chapter, a one-page routing and
busy-lock reference, and a small set of Markdown templates you can drop into a
real project today.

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

If you use a single agent occasionally, you probably do not need this. The
brief/evidence loop may still help, but the coordination parts assume at least
two agents (or one agent plus a reviewer).

## What is in this sample

| File | What it gives you |
|---|---|
| [`SAMPLE-CHAPTER.md`](SAMPLE-CHAPTER.md) | The full sample chapter: the coordinator loop — route, lock, brief, verify, record. |
| [`ROUTING-AND-BUSY-LOCK.md`](ROUTING-AND-BUSY-LOCK.md) | One-page routing matrix, quota guardrails, and the one-writer busy-lock protocol. |
| [`templates/AGENTS.md`](templates/AGENTS.md) | Immutable project rules: roles, read order, approval gates. |
| [`templates/CURRENT.md`](templates/CURRENT.md) | True current state, active work, and the busy lock, readable in two minutes. |
| [`templates/HANDOFF.md`](templates/HANDOFF.md) | Session detail for the next agent. |
| [`templates/CHANGELOG.md`](templates/CHANGELOG.md) | History and evidence trail. |
| [`templates/brief.md`](templates/brief.md) | Task brief with scope, do-not-touch list, and evidence required. |
| [`templates/session-report.md`](templates/session-report.md) | Session report with agent, model/mode, and quota used. |
| [`templates/verification-checklist.md`](templates/verification-checklist.md) | Evidence checklist to run before believing "done". |

## Quick start (15 minutes)

1. Copy `templates/AGENTS.md` and `templates/CURRENT.md` into your project
   root. Fill in the `{{PLACEHOLDERS}}`.
2. Write your routing matrix and quota thresholds into `AGENTS.md` using
   [`ROUTING-AND-BUSY-LOCK.md`](ROUTING-AND-BUSY-LOCK.md).
3. Before dispatching any task, record the busy lock in `CURRENT.md`: agent,
   task, scope/files, start time, expected evidence.
4. Brief every task in writing with [`templates/brief.md`](templates/brief.md).
5. Before accepting "done", run
   [`templates/verification-checklist.md`](templates/verification-checklist.md)
   and record the session with
   [`templates/session-report.md`](templates/session-report.md).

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
(`SAMPLE-CHAPTER.md`, `ROUTING-AND-BUSY-LOCK.md`, and this README) is
copyrighted by the author; see [`NOTICE.md`](NOTICE.md) for the exact split.

Third-party tool names, where mentioned anywhere in this repository, are
examples only and do not imply endorsement or affiliation. No logos are used.
