# Weekly self-measurement
Template license: MIT.

- Week / reviewer / task cohort / evidence: {{WEEK}} / {{ROLE}} / {{COHORT}} / {{EVIDENCE}}

| Metric | Numerator / denominator | Result | Coverage / evidence |
|---|---|---|---|
| Average tokens per task | Total observed tokens / tasks with known usage | {{AVERAGE_OR_UNKNOWN}} | {{KNOWN_OVER_ELIGIBLE_AND_SOURCE}} |
| Rework rate | Tasks reopened within 7 days of reported done / done tasks with full 7-day observation | {{RATE_OR_UNKNOWN}} | {{COHORT_AND_PENDING_TASKS}} |
| Share of tasks over budget | Tasks exceeding approved ceiling / tasks with known usage and budget | {{RATE_OR_UNKNOWN}} | {{COVERAGE_AND_BUDGET_HISTORY}} |
| Share of visual QA claims backed by real artifacts | Claims with complete real artifacts / all visual QA claims | {{RATE_OR_NOT_APPLICABLE}} | {{ARTIFACTS_AND_GAPS}} |

- Budget or lane adjustment / evidence / owner / effective date: {{CHANGE_OR_NONE}} / {{REASON}} / {{ROLE}} / {{DATE}}
- Budget change date / old / new / reason / triggering metric: {{DATE}} / {{OLD}} / {{NEW}} / {{REASON}} / {{METRIC}}

Unknown usage is never zero; disclose missing coverage. No eligible denominator means unknown/not applicable. See `DELTA-REPORTS-AND-LESSONS.md` in the sample tree for cohort and review policy.
