# Brief — {{TASK_TITLE}}

Date: {{YYYY-MM-DD}}. Agent: {{AGENT}}. Model/mode: {{MODEL}} / {{MODE}}.

## Goal

{{ONE_SENTENCE_GOAL}}

## Context

- Read first: `AGENTS.md`, `CURRENT.md`.
- Relevant files: {{PATHS}}
- Current state: {{STATE}}

## Scope

Do:
- {{IN_SCOPE}}

Do not touch:
- {{OUT_OF_SCOPE}}

## Lane and budget

- Lane / rationale: {{FAST_OR_HEAVY}} / {{BLAST_RADIUS_AND_REVERSIBILITY}}
- Lane record / escalation triggers: {{LANE_DECISION_PATH}} / {{TRIGGERS}}
- Per-task token budget: {{CEILING_ESTIMATE_AND_USAGE_SOURCE}}
- Stop-and-report threshold / report reserve: {{THRESHOLD}} / {{RESERVE}}
- Default total across all agents: small fix 30k; feature 80k; UI screen 60k; research 40k; deploy/public 80k.
- At 80% coordinator reviews remaining work; at 100% stop and report. Higher budget needs explicit approval; log date/old/new/reason/triggering metric (see `QUOTA-AND-TOKEN-BUDGET.md`).
- Maximum 2 retries across all causes; verify real state first and carry last known state in each retry brief. Probe timeout counts as one retry; delta reformatting only counts toward tokens (see `TASK-LEDGER-AND-RECOVERY.md`).
- Last known state / cumulative retries / verified effects: {{STATE}} / {{RETRIES}} / {{EFFECTS}}
- Attempt cap / thank-you or confirmation round cap: {{ATTEMPTS}} / {{ROUNDS_MAX_TWO_UNLESS_AUTHORIZED}}
- If the threshold would be exceeded, stop and report to the coordinator before continuing; obtain a revised budget. Unknown usage requires a conservative estimate and an explicit limitation.

## Boundaries

Apply the critical human-confirmation list in `ROUTING-AND-BUSY-LOCK.md` in the sample tree.

- No publishing/posting/contacting third parties/opening accounts/spending without human approval.
- No secrets or personal/company identifiers in files, logs, or reports.
- One writer only in: {{WRITE_SCOPE}}

## Backup / rollback

- Backup step: {{BACKUP}}
- Rollback: {{ROLLBACK}}

## Acceptance criteria

- [ ] {{CRITERION_1}}
- [ ] {{CRITERION_2}}
- [ ] Evidence attached: diff/test/log/read-back.

## Report back

Write one task delta report to {{DELTA_REPORT_PATH}} in {{REPORT_LANGUAGE}}
using `templates/delta-report.md`: done, files, tests, evidence, remaining,
quota including failed attempts, tokens used (unknown if unavailable), and observed model/mode. Update that report
for permitted corrections. The coordinator verifies and presents the useful
delta to the human in their language. No history reload, courtesy loop, or
unverified done claim.
