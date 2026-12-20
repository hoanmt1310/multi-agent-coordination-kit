# Lane decision — {{TASK_ID}}

- Goal / acceptance: {{BOUNDED_GOAL_AND_CHECK}}
- Owner / write scope: {{AGENT_ROLE}} / {{RELATIVE_PATHS}}
- Lane / reason: {{FAST_OR_HEAVY}} / {{BLAST_RADIUS_AND_REVERSIBILITY}}
- Token budget: {{PER_TASK_CEILING_AND_ESTIMATE_BASIS}}
- Stop-and-report threshold: {{LOWER_THRESHOLD_WITH_REPORT_RESERVE}}
- Usage source / uncertainty: {{SOURCE_OR_UNKNOWN_AND_CONSERVATIVE_BOUND}}
- Attempts / review or confirmation round cap: {{ATTEMPTS}} / {{ROUNDS}}

## Fast eligibility — all required

- [ ] One agent; no overlapping writer.
- [ ] Small behavioral scope; reversible with known rollback.
- [ ] No production/public surface, security sensitivity, or irreversible effect.
- [ ] Ledger entry, narrow test/read-back, and one delta report agreed.

## Heavy triggers — any one escalates

- [ ] Large scope or multi-agent integration.
- [ ] Production, public, security-sensitive, or irreversible effect.
- [ ] Firewall/mail/shared configuration change, even one line.
- [ ] Growing blast radius, overlap, unclear rollback, or unknown consequence.

Heavy controls: writer lock, isolated worktree + merge gate, manifest, line feedback, public audit, desktop/mobile visual QA for UI. Inapplicable checks with reasons: {{APPLICABILITY}}. Approvals / rollback: {{REQUIRED_AUTHORITY_AND_RECOVERY}}.

Fast skips plan review, separate worktree, manifest, and line-diff feedback. A long isolated internal document edit can be fast. File count alone never decides.

On a trigger or before exceeding the threshold: stop, preserve work, report to coordinator; continue only with revised budget/scope and required approvals. Downgrade requires coordinator decision and evidence all fast conditions hold: {{DECISION_DATE_REASON_OR_NONE}}.
