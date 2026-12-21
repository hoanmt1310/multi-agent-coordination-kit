# Agent rules — {{PROJECT_NAME}}

This file contains immutable rules only: scope, permissions, prohibitions, coordination, and reporting. Current state lives in `CURRENT.md`; session detail in `HANDOFF.md`; history in `CHANGELOG.md`. Do not record temporary status here.

## Read order

1. Read this file, then `CURRENT.md`, before proposing or executing changes.
2. Read `HANDOFF.md` / `CHANGELOG.md` only when detail or history is needed. Do not load full history by default.
3. If a tool needs its own bridge file, keep it as a short pointer to this file and `CURRENT.md`. Do not duplicate rules there.

## Roles

- **Human approver:** sets goals, approves direction, accounts, spending, publishing, and irreversible actions.
- **Coordinator:** chooses agent/model by fit and cost, writes briefs, verifies evidence, reports results.
- **Worker agents:** execute one scoped brief at a time and report evidence, not vibes.

## One-writer rule

- Only one agent writes to the project at a time unless work is split by explicit file ownership or separate worktrees.
- Before dispatch, record: agent, task, files/paths in scope, start time, expected evidence.
- If another agent is busy, do not dispatch overlapping work. Queue it, split ownership, or wait.

## Routing and quota guardrails

Decision priority: safety and public-exposure risk > fit to the task > quota health > token cost > speed; log conflicts per `ROUTING-AND-BUSY-LOCK.md` and `templates/decision-log.md` in the sample tree.

- Light work: cheapest fast model. Normal work: balanced model. Heavy/risky work: strongest model only.
- Check quota before dispatch. Define thresholds here: warn below {{QUOTA_WARN_PERCENT}}%, stop/ask below {{QUOTA_STOP_PERCENT}}%.
- Estimate cost before heavy tasks. Log model/mode and quota used after every session, including failed attempts.
- If quota cannot be verified, do not dispatch heavy work; do read-only prep or ask the human.

## Brief/report loop

- Every task gets a brief: goal, scope, exact paths, backup step, tests, evidence required, rollback, do-not-touch list.
- Every session returns a report: summary, agent, model/mode, quota used, result, verification evidence, remaining work.
- “Done” requires evidence: diff, test output, live check, file read-back, or equivalent. Unverified claims are reported as unverified.

## Approval gates

Ask the human before: destructive changes, publishing/posting, contacting third parties, opening accounts, spending money, changing credentials/security settings, or anything irreversible.
Apply the critical confirmation list and unanswered-quota-warning rule in `ROUTING-AND-BUSY-LOCK.md` in the sample tree when adapting these rules.
Routine work inside approved scope runs without plan review. After approval, resume the agent immediately so tasks do not sit in a false-running state.

## Safety

- Never put passwords, tokens, API keys, cookies, verification codes, payment data, or sensitive personal data in chat, Markdown, logs, or reports.
- Sanitize examples before sharing: remove company/personal names, hostnames, private paths, account names, and secrets.
- Keep project keys inside the project folder if they belong to the project; review in place, do not move them out.

Third-party tool names are examples only and do not imply endorsement.
