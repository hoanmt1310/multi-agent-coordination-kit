# Delta reports and lessons

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Report the change once

A delta report tells the coordinator what changed during a task and what evidence supports it. Keep one report per task at the agreed location. Update it within permitted correction rounds rather than creating competing completion summaries. Link to it from the ledger without copying its contents. Session history remains separate.

Use `templates/delta-report.md`. Identify the task, agent role, and observed model/mode. Mark unavailable runtime details unknown. The coordinator verifies the result and presents the useful delta to the human in the human's language. Agents need not repeat a long explanation for every audience.

## Minimum report checklist

- [ ] **Done:** concrete completed behavior or deliverables; use partial or blocked status when necessary.
- [ ] **Files:** exact relative paths created, changed, or removed.
- [ ] **Tests:** executed checks, results, and material gaps; separate proposed checks.
- [ ] **Evidence:** sanitized references or reproducible commands supporting each material claim.
- [ ] **Remaining:** blockers, deferred acceptance criteria, next owner, and required decisions.
- [ ] **Tokens used:** actual usage and source or unknown/explicit estimate, across all agents including failures.
- [ ] **Quota:** observed usage, source, and relevant windows, including failed attempts; unknown stays unknown.
- [ ] **Model/mode:** observed runtime identity and mode, or an explicit visibility limit.

An internal template task might report that placeholder consistency passed read-back and integration remains with the coordinator. That supports a draft-completion claim. It does not establish that a public repository changed. Match verification depth to the claim and the lane.

## Keep noise out

Do not reload project history into the report, paste conversations or full command output, add courtesy exchanges, or mark work done without evidence. Avoid unchanged context and whole-document quotations. Link to the smallest relevant evidence. Never include credentials, private paths, personal identifiers, or unsanitized diagnostics.

Set a round cap in the brief. Thank-you messages and acknowledgements do not justify another worker run. Clarification about a risk or missing criterion is substantive but still needs a bounded budget. At the cap or stop threshold, deliver a truthful partial delta and wait for the coordinator's decision. See `QUOTA-AND-TOKEN-BUDGET.md` for accounting and `TASK-LEDGER-AND-RECOVERY.md` for recovery states.

## Propose lessons from evidence

A lesson is a reusable decision aid, not a transcript, permanent rule, or proof that an approach always works. Agents propose lessons using `templates/lesson-record.md`. The coordinator reviews scope, duplication, privacy, and usefulness before accepting them into shared context. Only the authorized rule owner changes operating rules.

Each record needs an identifier, lesson, applicable context, evidence link, owner, usefulness score, reuse count, created date, review date, expiry date, and status. Include limits and an invalidation condition. Evidence can be a sanitized local artifact; publication is unnecessary. Do not preserve sensitive records merely to make a lesson appear complete.

## Score and review checklist

Use this local usefulness scale as an editorial aid, not a measured performance statistic:

- **0:** unsupported, duplicate, or no longer applicable; reject or retire.
- **1:** plausible observation from one task; retain as a scoped candidate.
- **2:** supported observation with a clear trigger and practical action.
- **3:** independently useful across documented reuses, with known limits.

- [ ] Start reuse count at zero on creation.
- [ ] Increment only when a later task actually applies the lesson; link reuse evidence.
- [ ] Choose review and expiry dates matching the expected rate of tool or assumption changes.
- [ ] Review earlier when conflicting evidence or environment changes appear.
- [ ] Exclude expired lessons from active context until reviewed and renewed.

The coordinator maintains a small active set and prunes stale, contradictory, redundant, or low-value lessons. Preserve a short retirement reason when traceability matters without loading archives into every task. Read only lessons whose triggers match the current problem.

## Weekly self-measurement

Review four metrics weekly using `templates/weekly-self-measurement.md`: average tokens per task; rework rate (share of tasks reopened within 7 days after being reported done); share of tasks over budget; share of visual QA claims backed by real artifacts.

Record cohort, numerator/denominator, usage coverage and evidence. Rework uses done tasks with a full 7-day observation window; younger tasks remain pending. Unknown usage is excluded from token calculations with coverage disclosed, never counted as zero. No eligible denominator means unknown/not applicable. Include unsupported visual QA claims in the denominator. Use results to adjust budgets and lane criteria from evidence; record owner, reason and effective date. Budget changes follow `QUOTA-AND-TOKEN-BUDGET.md`.

## Failure modes

Short reports can hide uncertainty; keep material limitations when cutting words. A lesson can overfit one failure, so preserve its context and counterexamples. Popularity can inflate scores; reuse count alone proves neither correctness nor savings. Expiry without enforcement leaves context junk active. Automatic promotion of agent suggestions can silently rewrite rules. Coordinator review and linked evidence keep memory useful without promising a token-saving percentage.
