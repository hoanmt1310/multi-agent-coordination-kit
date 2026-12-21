# Routing matrix and busy-lock protocol

*Free reference from the Multi-Agent Coordination Kit sample. I am validating
whether a paid full version is worth building; it does not exist yet. Guide
text is copyrighted by the author — see `NOTICE.md`. The templates this page
refers to are MIT-licensed.*

Keep this page next to your `AGENTS.md`. It answers three questions before
every dispatch: **which agent, is anyone already writing, and can we afford
it?**

## Decision priority and approvals

Decision priority: safety and public-exposure risk > fit to the task > quota health > token cost > speed. Record every rule conflict as one decision log line using `templates/decision-log.md`: date / task ID / rules in conflict / rule applied / reason.

Always confirm with the human before deploying to production, deleting data, changing payment/billing logic, publishing content publicly, using a new or unknown credential, changing access control/permissions, or spending beyond the task budget. Existing account, contact, spending, and irreversible-action gates still apply. Everything else inside granted authority runs without manual approval.

A quota warning with no answer leaves the task blocked: do not dispatch or switch agents silently. Below the configured quota threshold, routine work enters `waiting-for-quota` until the recorded reset time; urgent work needs explicit human approval. See `QUOTA-AND-TOKEN-BUDGET.md`.

## 1. Route by fit, not by habit

| Task type | Route to | Why |
|---|---|---|
| Mechanical edits, formatting, simple scripts | Cheapest fast model | Low risk, easy to verify |
| Normal feature work, tests, refactors | Balanced model | Best cost/quality default |
| Architecture, security, data-loss risk, hard debugging | Strongest model | Failure cost exceeds token cost |
| UI polish, screenshots, copy, assets | Agent with the best visual/tooling fit | Fit beats raw reasoning |
| Long research with sources | Agent with the best browsing/search fit | Evidence quality matters |
| Review of another agent's diff | A different agent than the author, when possible | Independent eyes catch optimistic claims |

Write your own version of this matrix into `AGENTS.md`, naming the agents and
model tiers you actually have. A matrix that names tools you do not use is
decoration.

## 2. Quota guardrails

Quota decides whether work finishes today. Check it **before** dispatch, and
set thresholds you will actually obey. A starting point:

| Quota remaining | Behaviour |
|---|---|
| Above 50% | Normal routing. |
| 20–50% | Warn; below the configured threshold, wait for reset. Urgent work requires explicit human approval. |
| Below 20% | No routine dispatch; record waiting-for-quota and reset time. Ask the human for urgent work. |
| Unknown / unverifiable | Do not dispatch heavy work. "Probably fine" is how a session dies halfway through a migration. |

Log model/mode and quota used after every session, **including failed
attempts**. Setup failures, sandbox errors, and permission refusals consume
real quota. Keep setup/testing burn separate from steady-state burn, or your
forecasts will lie to you.

Your percentages may differ. The non-negotiable rule is: unverifiable quota
means no heavy dispatch.

## 3. The one-writer busy lock

Default rule: **one agent writes to the project at a time.** Other agents may
read, research, or prepare briefs, but they do not edit the same tree.

Before dispatching, record the lock in `CURRENT.md`:

| Agent | Task | Scope/files | Started | Expected evidence |
|---|---|---|---|---|
| Agent A | Add rate-limit headers | `src/api/`, `tests/api/` | 09:15 | Test output, diff summary |

Then check, in order:

1. **Is another agent already writing?** If yes, the coordinator must say so
   plainly before any new dispatch: who is busy, with what, and whether the
   new task queues, splits ownership, or waits. Never silently dispatch
   overlapping work.
2. **Does the new scope overlap the lock?** Overlap means same files, same
   module, or shared config/generated files — not just the same directory.
3. **Is the lock stale?** A task that looks "running" but shows no file
   changes, log movement, or timestamp progress is false-running. Name it,
   diagnose from evidence, then resume it or close it honestly. Do not let
   approved work sit in a false-running state.

Release the lock only after verification, not when the agent says "done".
Update `CURRENT.md` from verified evidence, then dispatch the next task.

## 4. When parallelism is worth it

Split explicitly, and record the split in the lock table:

- **By file ownership:** Agent A owns `src/api/`, Agent B owns `docs/`;
  neither touches the other's paths, including shared config.
- **By worktree/branch:** each agent gets an isolated checkout; the
  coordinator merges only after verification.
- **By phase:** Agent A produces a plan or sample; Agent B implements only
  after coordinator approval.

If you cannot state the split in one line per agent, you do not have a split —
you have a future merge conflict. Run sequentially instead.

## 5. Pre-dispatch checklist

- [ ] Task routed by fit (matrix above), not by habit.
- [ ] Quota checked; heavy work estimated; guardrail respected.
- [ ] Busy lock checked: no overlapping writer, or split recorded.
- [ ] Brief written: goal, scope, do-not-touch list, backup/rollback,
      acceptance criteria, evidence required.
- [ ] Approval gates respected: no destructive, publishing, account, or
      spending action without human approval.
- [ ] Lock recorded in `CURRENT.md` with expected evidence.

## 6. Post-session checklist

- [ ] Evidence verified independently: diff read, tests/checks run,
      live/read-back check where applicable, neighbouring behaviour checked.
- [ ] Session report written: agent, model/mode, quota used including failed
      attempts.
- [ ] `CURRENT.md` updated from verified evidence only; lock released.
- [ ] `HANDOFF.md` / `CHANGELOG.md` updated if detail or history changed.
- [ ] Next task starts from `CURRENT.md`, not from chat memory.

---

*Where would this fail in your workflow? Open a Feedback issue in this
repository. Sanitized examples only — no secrets, hostnames, or
company/personal identifiers.*
