# Verification checklist — {{PROJECT_NAME}}

Use before claiming “done”. Mark unverified items as unverified; do not upgrade claims without evidence.

## Scope

- [ ] Only approved files/paths changed.
- [ ] No other agent was writing the same scope at the same time.
- [ ] Do-not-touch list respected.

## Evidence

- [ ] Diff read by coordinator.
- [ ] Tests/checks run: {{COMMANDS}} → {{RESULT}}.
- [ ] Live/read-back check done where applicable: {{CHECK}}.
- [ ] Failed attempts recorded, including quota/cost.

## Visual QA artifact gate (when UI changes)

Visual QA only counts with real artifacts from the actual runner/browser. If any artifact is missing, do not claim visual QA as done — mark it `not yet checked` / `unverified`.

- [ ] Desktop + mobile screenshots captured from the actual runner/browser, labeled with viewport, theme, and state: {{SCREENSHOT_ARTIFACTS}}.
- [ ] Measured horizontal-overflow numbers recorded per tested width (`scrollWidth - clientWidth`; any value above 0 is a defect): {{OVERFLOW_MEASUREMENTS}}.
- [ ] Log of key interactions exercised (clicks, state transitions, reload checks), tied to viewport/theme/state: {{INTERACTION_LOG}}.
- [ ] Visual QA status: {{VERIFIED_WITH_ARTIFACTS_OR_NOT_YET_CHECKED_UNVERIFIED}}.

### Interaction log and overflow

Default breakpoints: desktop 1440px, mobile 390px. Horizontal overflow is `scrollWidth - clientWidth`; any value above 0 is a defect. Capture real screenshots and measurements at each width, labeled with viewport, theme, and state.

Log primary CTA click; menu/modal/drawer open and close; form submit with valid input and one invalid field; theme switch if available; navigation between two main pages. Each entry: action / expected / actual / pass-fail. An absent interaction is logged "not present" and never counts as passed.

| Action | Expected | Actual | Pass-fail | Viewport/theme/state and artifact |
|---|---|---|---|---|
| {{ACTION_OR_NOT_PRESENT}} | {{EXPECTED}} | {{ACTUAL_OR_NOT_PRESENT}} | {{PASS_FAIL_OR_NOT_PRESENT}} | {{REFERENCE}} |

## Sanitization

- [ ] No passwords, tokens, API keys, cookies, verification codes, or payment data.
- [ ] No company/personal names, hostnames, private paths, or account names in shared examples.
- [ ] Third-party names are examples only; no logos, no implied endorsement.

## State files

- [ ] `CURRENT.md` updated from verified evidence only.
- [ ] `HANDOFF.md` / `CHANGELOG.md` updated if session detail/history changed.
- [ ] Session report written with agent/model/mode/quota.
- [ ] Git status checked; commit local only unless push was approved.

## Decision gate

- [ ] Next step is inside approved scope, or human approval requested for publishing/accounts/spending/irreversible action.
