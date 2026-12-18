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
