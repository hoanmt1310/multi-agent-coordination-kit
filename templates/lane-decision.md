# Lane decision — {{TASK_ID}}

- Decision priority: safety and public-exposure risk > fit to the task > quota health > token cost > speed; log conflicts in `templates/decision-log.md` in the sample tree.
- Goal / acceptance: {{BOUNDED_GOAL_AND_CHECK}}
- Owner / write scope: {{AGENT_ROLE}} / {{RELATIVE_PATHS}}
- Lane / reason: {{FAST_OR_HEAVY}} / {{BLAST_RADIUS_AND_REVERSIBILITY}}
- Token budget: {{PER_TASK_CEILING_AND_ESTIMATE_BASIS}}
- Stop-and-report threshold: {{LOWER_THRESHOLD_WITH_REPORT_RESERVE}}
- Usage source / uncertainty: {{SOURCE_OR_UNKNOWN_AND_CONSERVATIVE_BOUND}}
- Attempts / review or confirmation round cap: {{ATTEMPTS}} / {{ROUNDS}}

## Fast eligibility — all required

- [ ] One agent, one file; no overlapping writer.
- [ ] No config/auth/secret changes.
- [ ] Small behavioral scope; reversible with known rollback.
- [ ] No production/public surface, security sensitivity, or irreversible effect.
- [ ] Ledger entry, known narrow test/read-back, and one delta report agreed.

## Heavy triggers — any one escalates

- [ ] Second file or second agent.
- [ ] Config/auth/secret touched, or narrow test fails twice.
- [ ] Production, public, security-sensitive, or irreversible effect.
- [ ] Firewall/mail/shared configuration change, even one line.
- [ ] Growing blast radius, overlap, unclear rollback, or unknown consequence.

Heavy controls: writer lock, isolated worktree + merge gate, manifest, line feedback, public audit, desktop/mobile visual QA for UI. Inapplicable checks with reasons: {{APPLICABILITY}}. Approvals / rollback: {{REQUIRED_AUTHORITY_AND_RECOVERY}}.

Fast skips plan review, separate worktree, manifest, and line-diff feedback. A long isolated internal single-file edit can be fast only when every eligibility check holds.

At 80% review remaining work; at 100% stop and report. Higher budgets require explicit approval (see `QUOTA-AND-TOKEN-BUDGET.md`).

On a trigger stop fast-lane edits and apply heavy controls before continuing. Before exceeding the threshold: stop, preserve work, report to coordinator; continue only with revised budget/scope and required approvals. Downgrade requires coordinator decision and evidence all fast conditions hold: {{DECISION_DATE_REASON_OR_NONE}}.
