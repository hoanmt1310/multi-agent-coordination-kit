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
- Attempt cap / thank-you or confirmation round cap: {{ATTEMPTS}} / {{ROUNDS_MAX_TWO_UNLESS_AUTHORIZED}}
- If the threshold would be exceeded, stop and report to the coordinator before continuing; obtain a revised budget. Unknown usage requires a conservative estimate and an explicit limitation.

## Boundaries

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
quota including failed attempts, and observed model/mode. Update that report
for permitted corrections. The coordinator verifies and presents the useful
delta to the human in their language. No history reload, courtesy loop, or
unverified done claim.
