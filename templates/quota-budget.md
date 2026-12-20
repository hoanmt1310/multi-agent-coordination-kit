# Quota budget
Template license: MIT.

- Task / owner / time zone: {{TASK}} / {{OWNER}} / {{TIME_ZONE}}
- Model / route / rationale: {{MODEL_OR_UNKNOWN}} / {{light|balanced|heavy}} / {{RATIONALE}}
- Quota source / observed at / windows: {{SOURCE}} / {{TIME}} / {{WINDOWS}}
- Remaining quota / reliability: {{PERCENT_OR_UNKNOWN}} / {{RELIABILITY}}
- Warning thresholds: {{PRIMARY_DEFAULT_50_PERCENT}} / {{SECONDARY_DEFAULT_5_PERCENT}}
- Dispatch decision / warning evidence: {{DECISION}} / {{WARNING}}
- Input / output / total estimate: {{INPUT_EST}} / {{OUTPUT_EST}} / {{TOTAL_EST}}
- Usage or cost ceiling / review reserve: {{CEILING}} / {{RESERVE}}
- Setup estimate / steady-state estimate: {{SETUP}} / {{STEADY_STATE}}
- Attempt cap / review round cap: {{ATTEMPT_CAP}} / {{ROUND_CAP_DEFAULT_2}}
- Stop conditions / required evidence: {{STOP_CONDITIONS}} / {{EVIDENCE}}

| Attempt | Outcome | Reported usage and source | Setup or steady state |
| --- | --- | --- | --- |
| {{ATTEMPT}} | {{OUTCOME_INCLUDING_FAILURE}} | {{ACTUAL_OR_UNKNOWN_AND_SOURCE}} | {{CATEGORY}} |

- Final quota observation / time: {{FINAL_QUOTA}} / {{TIME}}
- Estimate versus actual / accounting semantics: {{VARIANCE}} / {{SEMANTICS}}
- Failed attempts included: {{FAILURE_COUNT}}
- Unknown measurements / next estimate adjustment: {{UNKNOWNS}} / {{ADJUSTMENT}}

Checklist: unverifiable quota means no heavy dispatch. Count failures and retries. Do not infer zero usage from an unchanged rounded display. End acknowledgement loops after agreed rounds; report unresolved work honestly.
