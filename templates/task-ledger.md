# Task ledger
Template license: MIT. Use fictional data in shared examples.

- Schema: generic-task-ledger/v1
- Task: {{TASK_ID}}
- Objective / acceptance: {{OBJECTIVE_AND_CHECKS}}
- Allowed paths / shared resources: {{SCOPE}}
- Owner / reviewer: {{OWNER}} / {{REVIEWER}}
- State: {{queued|running|blocked|waiting-for-quota|stale|done|failed|cancelled}}
- Quota reset time / zone / fresh check / urgent human approval: {{RESET_OR_UNKNOWN}} / {{ZONE}} / {{CHECK}} / {{APPROVAL_OR_NONE}}
- Cumulative retries (maximum 2 retries across all causes) / last known state: {{COUNT}} / {{STATE}}
- Pre-retry process / files / ledger / live-service evidence: {{CHECKS}}
- Budget change date / old / new / reason / triggering metric: {{DATE}} / {{OLD}} / {{NEW}} / {{REASON}} / {{METRIC}}
- Attempt / previous attempt: {{ATTEMPT}} / {{PREVIOUS_ATTEMPT}}
- Base / current revision: {{BASE_COMMIT}} / {{CURRENT_COMMIT}}
- Branch / worktree: {{BRANCH}} / {{WORKTREE_REFERENCE}}
- Lock scope / generation / acquisition evidence: {{LOCK_RECORD}}
- Process and child-process references: {{LOCAL_PROCESS_REFERENCES}}
- Started / heartbeat / time zone: {{START}} / {{HEARTBEAT}} / {{TIME_ZONE}}
- Heartbeat interval / stale threshold: {{INTERVAL}} / {{THRESHOLD}}
- Last verified output / next action: {{OUTPUT}} / {{NEXT_ACTION}}
- Blocker / decision owner: {{BLOCKER}} / {{DECISION_OWNER}}
- Manifest / check evidence: {{MANIFEST}} / {{EVIDENCE}}
- Stop requested / acknowledged: {{STOP_REQUEST}} / {{ACKNOWLEDGEMENT}}
- Shutdown verification / file stability evidence: {{SHUTDOWN}} / {{STABILITY}}
- Lock release / successor generation: {{RELEASE}} / {{NEXT_GENERATION}}

waiting-for-quota: no routine dispatch below threshold; resume after recorded reset with fresh checks. Urgent work needs explicit human approval. Retry definitions and heavy-lane merge-conflict stop rule: `TASK-LEDGER-AND-RECOVERY.md` in the sample tree.

Checklist: confirm shutdown AND stable files before reassignment. A ledger edit does not stop a process. Missing heartbeat means investigate; never launch a blind duplicate.
