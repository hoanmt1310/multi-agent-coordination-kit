# Task ledger and recovery

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Use the ledger as an index of evidence

A ledger records coordination claims. It does not execute cancellation, prove that a process stopped, or establish that an output is correct. Each task has one accountable owner, even when a reviewer contributes feedback. Record facts separately from assumptions so the next owner can tell what is safe to resume.

Minimum fields include task identifier, objective, owner, state, allowed paths, base revision, writer lock scope, lock generation, start time, heartbeat time, expected heartbeat interval, process reference, blockers, evidence, manifest reference, and next action. Use explicit time zones. Keep process references local and sanitized when preparing public examples.

## Define states and transitions

- **queued:** accepted for consideration; no writer holds its scope.
- **running:** the assigned owner has acquired the writer lock and started work.
- **blocked:** progress requires a named dependency or decision.
- **waiting-for-quota:** no routine dispatch below the quota threshold; resume after recorded reset time with fresh quota and lock checks. Urgent work needs explicit human approval; see `QUOTA-AND-TOKEN-BUDGET.md`.
- **stale:** activity cannot be confirmed within the agreed heartbeat window.
- **done:** acceptance checks passed and evidence identifies the delivered revision.
- **failed:** the attempt ended without meeting acceptance; record what remains.
- **cancelled:** the task was deliberately ended and shutdown was verified.

A crash should produce blocked or stale status while recovery is investigated. Do not mark a task done because an agent stopped responding. Distinguish an attempt from the continuing task: a failed attempt may lead to a new queued attempt with a different owner and preserved history.

## Acquire and maintain the writer lock

Before running, check that no other owner holds overlapping paths or shared resources. Assign a lock generation so old instructions cannot silently regain authority after reassignment. Use an atomic lock mechanism when available. A plain Markdown ledger is advisory; it cannot enforce mutual exclusion between simultaneous processes.

- [ ] Verify the current owner and lock generation.
- [ ] Confirm allowed paths and shared resources.
- [ ] Set a heartbeat interval and stale threshold.
- [ ] Record progress, last verified output, and next action at each heartbeat.
- [ ] Escalate missing heartbeats for investigation rather than automatic takeover.

Choose intervals for the task's runtime and observability. A long check may legitimately produce little output. A heartbeat indicates liveness, not quality; acceptance still needs independent evidence.

## Stop and reassign honestly

Changing a ledger row does not kill a process. A stop request and a verified stop are separate events. Ask the runtime to stop using its supported mechanism, then inspect whether the worker and child processes have exited. Check for background watchers, queued writes, and external jobs within the task's scope.

Observe relevant files after shutdown and compare their state across a suitable quiet interval. File stability alone is insufficient if a sleeping worker could later resume. Require both process shutdown evidence and stable files before releasing the lock. If shutdown cannot be verified, keep the scope blocked and do not authorize another writer there.

Record who requested the stop, when it was acknowledged, how termination was verified, and any incomplete writes. Then advance the lock generation, assign the new owner, and issue a fresh brief.

## Recover from evidence

Start with the handoff manifest. Validate its schema, expected source, relative paths, sizes, and SHA-256 values before reading or executing listed content. A checksum detects changes relative to a trusted manifest; it does not prove authorship or safety.

Compare the manifest with the actual diff and check evidence. Reuse only verified outputs. Run unfinished checks as needed, recording their revision and result. Never blindly rerun a crashed task: it may have already changed files or produced an external effect.

## Retry policy

Never retry blind: verify real state first (process, files, ledger, live service where relevant), because public/production work may have partially applied. A retry is any new dispatch of the same task after a failure. A reformatted-delta request is not a retry but counts in the token budget; a probe timeout counts as one retry.

Maximum 2 retries per task across all causes. Each retry brief carries last known state, verified effects, outstanding checks and cumulative count. A new owner or cause never resets the count; at the cap stop and report. Merge conflict in heavy lane: stop, do not auto-resolve, report.

## Common failure modes

A stale heartbeat can trigger duplicate writers if treated as an expired enforceable lock. An undocumented child process can overwrite recovered work. A manifest from an older revision can make valid files appear corrupt. Resolve these uncertainties before resuming. If evidence is missing, describe the task as blocked and state the smallest inspection needed to recover safely.
