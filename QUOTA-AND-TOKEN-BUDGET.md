# Quota and token budget

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Check capacity before dispatch

Quota and token estimates answer different questions. A token estimate describes the expected size of a task; a quota reading describes reported capacity under a provider's current limits. Neither guarantees successful completion. Record the observation time, source, relevant usage windows, remaining capacity, and uncertainty before assigning expensive work.

Use these operating thresholds as configurable defaults, not provider rules:

- [ ] Below 50% remaining capacity for the primary coding agent: warn the coordinator before dispatch and estimate the task's cost.
- [ ] Around 5% remaining for a secondary agent: warn and reserve capacity for essential recovery or handoff.
- [ ] Any required quota reading unavailable or stale: do not dispatch heavy work.
- [ ] Enough capacity reserved for review, corrections, and a final handoff.

Do not interpret a missing reading as unlimited capacity. These thresholds are examples for a coordination workflow and should be adapted to the actual account and budget.

### waiting-for-quota

Below the configured quota threshold, routine work is not dispatched: record waiting-for-quota, observed reading, reset time and time zone. Resume after the recorded reset time with fresh quota and lock checks. Unknown reset times stay unknown pending verification. Urgent work requires explicit human approval. An unanswered quota warning leaves work blocked; do not switch agents silently.

## Route by task demands

Light work includes short formatting changes, narrow file inspections, and mechanical edits with clear checks. Balanced work includes ordinary implementation, bounded research synthesis, and routine debugging. Heavy work includes complex cross-component reasoning, ambiguous failures, or substantial integration risk.

Use the least expensive suitable route while preserving required quality. Escalate when evidence shows the task exceeds the current route's ability. Do not repeatedly rerun an unsuitable route merely because each individual attempt appears cheap. Model labels are relative; record the actual selected model when the runtime exposes it.

If quota cannot be verified, pause heavy dispatch. Bounded light work may proceed only within the approved budget and with the uncertainty recorded. A coordinator should not manufacture a remaining percentage to fill a report field.

## Put a budget in the brief

Specify an input and output token estimate, total spending or usage ceiling where available, maximum attempts, review rounds, required evidence, and stop conditions. Include the expected source files and limit unnecessary context loading. A short brief that omits essential requirements can create more rework than a longer precise brief.

Separate setup from steady-state work. Initial environment inspection, dependency discovery, and first-run validation may consume more capacity than later tasks. Record that setup cost once rather than presenting it as the normal cost of every future run.

### Per-task ceiling and stop threshold

Default budgets counted across all agents involved (k = 1,000 tokens):

| Task type | Total budget |
|---|---|
| Small fix | 30k |
| Feature | 80k |
| UI screen | 60k |
| Research | 40k |
| Deploy/public | 80k |

At 80% the coordinator reviews remaining work and reserves verification/report capacity. At 100% the task stops and reports before more spend; continuing needs an explicitly approved higher budget. Include context, tool output, failed attempts, probes, design reads, integration and review across all agents without double-counting runtime usage categories.

Record budget changes in the ledger or session report: date / old / new / reason / triggering metric. Missing tokens used is unknown or explicitly estimated, never invented and never locking the budget: approved revisions remain possible. Use conservative estimates and stop early when uncertainty prevents a safe bound; missing telemetry never waives the ceiling. See `templates/quota-budget.md`.

## Compare estimate with actual use

After each attempt, record the reported input, output, and any separately reported usage categories, along with their source. Use the provider's accounting semantics and avoid double-counting categories. When actual token counts are unavailable, mark them unknown; character counts and elapsed time are not equivalent token measurements.

Count failed attempts, timeouts, rejected tool operations, and retries. Their work may consume capacity even when they produce no usable file. An unchanged rounded quota display is not proof of zero usage. Keep observed readings separate from inferred consumption.

Review variance to improve the next estimate. Unexpected context size, tool output, repeated checks, or unclear acceptance criteria can explain overspend. Record the cause without turning uncertain estimates into measured facts.

## Cap rounds and finish cleanly

Default to two agreed review rounds unless the brief says otherwise. Consolidate feedback, make the bounded correction, and verify it. Stop thank-you and acknowledgement loops after the agreed rounds. A closing message should communicate status, evidence, and unresolved work without inviting another empty exchange.

At the cap, deliver accepted work and mark remaining requirements blocked or deferred. Request a new budget only when completing those requirements needs additional authorization. Do not claim completion merely because the budget ended.

Set an explicit cap on thank-you/confirmation rounds in every brief; use at
most two unless the coordinator authorizes a different cap. Do not dispatch an
agent merely to acknowledge a report. Necessary clarification or approval
still follows the applicable gate. Deliver one task delta report using
`templates/delta-report.md`, then stop when no substantive work remains.

## Failure modes

Quota can reset during a task, lag behind usage, or apply to several shared workloads. A percentage without its window can mislead routing. Parallel workers can consume a reserve simultaneously. Record these limits, avoid incompatible dispatches, and retain enough capacity to produce a truthful handoff even when implementation must stop.
