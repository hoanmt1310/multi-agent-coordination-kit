# Task ledger
Template license: MIT. Use fictional data in shared examples.

- Schema: generic-task-ledger/v1
- Task: {{TASK_ID}}
- Objective / acceptance: {{OBJECTIVE_AND_CHECKS}}
- Allowed paths / shared resources: {{SCOPE}}
- Owner / reviewer: {{OWNER}} / {{REVIEWER}}
- State: {{queued|running|blocked|stale|done|failed|cancelled}}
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

Checklist: confirm shutdown AND stable files before reassignment. A ledger edit does not stop a process. Missing heartbeat means investigate; never launch a blind duplicate.
