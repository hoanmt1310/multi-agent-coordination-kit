# Propose, probe, compose

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Use comparison selectively

Use this method for hard work with meaningful uncertainty or previously failed work whose failure is documented. Buy a small amount of evidence before committing to expensive implementation. Comparison adds context, setup, execution, and evaluation costs. It guarantees neither better results nor a percentage reduction in tokens.

Do not use it for routine, small, reversible work with a clear path and narrow check. Available agents alone do not justify alternatives. A direct fast-lane edit usually suffices for internal wording or mechanical template changes. Choose a lane first using `FAST-LANE-AND-HEAVY-LANE.md`; this method never bypasses heavy controls or approval gates.

## Entry checklist

- [ ] State the unresolved question and evidence from previous failures, if any.
- [ ] Explain why one direct bounded attempt leaves material uncertainty.
- [ ] Define the same acceptance target and evaluation criteria for both approaches.
- [ ] Reserve tokens for comparison, integration, verification, and the final delta report.
- [ ] Set a total ceiling, per-probe branch caps (at most 15 minutes, 3 files, and 20,000 tokens), attempt cap, and stop-and-report threshold.
- [ ] Confirm isolated scopes, writer ownership, and prohibited external effects.

If probes cannot discriminate within those limits, narrow the question or let the coordinator reconsider the method. Two speculative full implementations are not narrow probes.

## Propose two narrow approaches

Describe exactly two candidates briefly. Each proposal states its assumption, smallest observable test, expected evidence, failure signal, and bounded cost estimate. Prefer meaningful differences in mechanism or dependency; cosmetic variations rarely justify separate runs.

For a generic local parser with ambiguous separators, one approach might use explicit parsing states and another a constrained existing parsing facility. Probe a small synthetic fixture set against agreed output and error-handling requirements. Use invented fixtures without private records or copied third-party material. A small fixture result does not establish whole-system readiness.

## Probe in isolation

Give each probe a separate scratch scope or worktree, fixed inputs, and a minimal artifact. Keep shared acceptance criteria read-only. Use one probing agent by default and run probes sequentially; allow parallel probes only for production/public work or previously failed work, with explicit coordination and non-overlapping ownership. Agents must not rewrite project rules, lower acceptance criteria, broaden permissions, or alter evaluation fixtures to manufacture a pass.

### Probe branch hard cap

Enforce a hard cap on every probe branch:

- Maximum **15 minutes** wall-clock execution time.
- Maximum **3 files** touched per probe branch.
- Maximum **20,000 tokens** per probe branch.
- **One probing agent** by default; run parallel probes only for production/public work or previously failed work.
- Exceeding any cap immediately stops that probe branch and reports status plus evidence to the coordinator before any further spend. Do not silently widen the budget or start another probe.

- [ ] Record starting state and cleanup or rollback steps.
- [ ] Restrict execution to the approved local environment and fixture set.
- [ ] Record checks, observed results, failures, and usage visibility.
- [ ] Stop at the probe budget, repeated identical failure, unsafe effect, or scope escape.
- [ ] Stop and report before the total task threshold would be exceeded.
- [ ] Treat unknown usage as uncertainty requiring a conservative bound, never zero.

File isolation does not isolate live services, external accounts, or network actions. A probe cannot publish, spend, contact anyone, or touch production without separate authorization. Never put secrets in evidence. Follow `PARALLEL-WORKTREES-AND-MERGE-GATE.md` for isolation and integration, and `QUOTA-AND-TOKEN-BUDGET.md` for accounting.

## Compose from evidence

Compare results against the original criteria, including correctness, complexity, operational risk, and remaining verification cost. Choose the better-supported approach, not the longest output or most confident explanation. Composition usually implements the winner with constraints learned from both probes. Combine components only when compatible and check the combination independently.

If neither passes, stop with a partial result and discriminating evidence. Do not silently start a third probe. If both pass, document a tie-breaker such as lower maintenance burden. A successful probe is not automatically a complete implementation; run final acceptance checks on the composed result.

## Decision record checklist

Keep this short record in the agreed task ledger or evidence artifact rather than requiring another template:

- [ ] Question, task identifier, lane, and reason for using the method.
- [ ] Approaches A and B, assumptions, budgets, and evidence locations.
- [ ] Observed pass/fail results and usage, with unknowns labeled.
- [ ] Winner or no winner, rationale, discarded assumptions, and remaining risks.
- [ ] Composition scope, integration checks, next owner, and stop status.

Use `templates/delta-report.md` for the single task report. Propose a lesson only when evidence supports reuse; follow `DELTA-REPORTS-AND-LESSONS.md`.

## Failure modes

Duplicate context can consume the budget before learning starts. Unfair fixtures can manufacture a winner. Combining partial successes can import both defects. Repeated exploration can become an unbounded retry loop. Small probes can miss scale and integration failures. Keep comparisons narrow, preserve failed evidence, and require final checks without silently expanding the budget.
