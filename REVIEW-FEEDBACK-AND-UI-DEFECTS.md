# Review feedback and UI defects

Disclosure: A paid kit is being validated; it does not exist yet. Nothing is for sale, and no waitlist or email collection is offered.

## Make each finding testable

Review feedback should connect a specific claim to observable evidence and a bounded correction. Separate defects from preferences. A reviewer who cannot reproduce an issue should state the uncertainty instead of presenting a guess as a confirmed failure. Review the actual proposed revision and record its identifier.

For every finding, capture:

- [ ] File and line or range in the reviewed revision.
- [ ] Severity and concrete user or maintenance impact.
- [ ] Claim describing the observed defect.
- [ ] Evidence, reproduction steps, or failing check.
- [ ] Requested change expressed as a result.
- [ ] Acceptance check that can demonstrate resolution.

Use stable identifiers for findings. Line numbers move as edits accumulate; include a symbol or short context anchor when practical. Keep each finding focused on one issue so it can be accepted, disputed, or closed independently.

## Agree on severity and rounds

Use a small severity scale. Critical findings prevent safe acceptance; major findings break required behavior; minor findings affect polish or limited cases. Suggestions are optional improvements, not blockers unless the brief makes them requirements. Explain severity through impact instead of labels alone.

Agree on a round cap before implementation, with two rounds as a reasonable default. One round consists of consolidated feedback, a response, and verification of the resulting changes. Group related findings rather than opening a new round for every sentence. At the cap, close accepted work and explicitly block or defer unresolved requirements. Never silently downgrade a defect merely to finish.

The author should respond with the change reference or a reasoned disagreement supported by evidence. The reviewer then checks the stated acceptance condition. Avoid acknowledgement loops that consume budget without changing the result.

## Capture a UI defect at the element

A screenshot is useful evidence but rarely enough to reproduce a layout problem. Record the route or screen using generic sample data, a selector that identifies the element, and a minimal sanitized outer HTML snippet. Remove user content, hidden input values, sensitive attributes, and unrelated page markup.

Include computed styles that explain the symptom: display, position, dimensions, overflow, spacing, font properties, and relevant color values. Label these as observed computed values rather than assumed design tokens. Capture the viewport in CSS pixels, device pixel ratio when relevant, browser environment, zoom, theme, and interaction state.

A useful report also includes:

- [ ] Initial state and exact reproduction steps.
- [ ] Expected behavior and its design or requirement reference.
- [ ] Actual behavior and practical impact.
- [ ] Screenshot reference tied to the captured state.
- [ ] Whether the problem persists on reload.
- [ ] Any animation, focus, loading, or timing dependency.

## Retest the same conditions first

After a correction, reproduce the original steps at the same viewport, theme, and state. Compare the same element and relevant computed styles. Confirm that the correction addresses the expectation rather than hiding the symptom. Then check nearby responsive widths and other required themes if the change could affect them.

For keyboard or focus defects, use the original input sequence and verify visible focus as well as behavior. For content overflow, keep the same fictional content length. Do not replace difficult sample content with shorter text merely to make a screenshot look correct.

## Visual QA artifact gate

Visual QA only counts as verified when backed by real artifacts captured from the actual runner or browser:

- [ ] Desktop and mobile screenshots captured from the actual runner/browser (sanitized sample data only).
- [ ] Measured horizontal-overflow numbers for each tested width (for example, `scrollWidth - clientWidth`; any value above 0 is a defect).
- [ ] A concise log of the key interactions exercised (such as clicks, toggles, form or modal states, and reload/refresh checks).
- [ ] Explicit viewport width/height, theme, and interaction state named for each artifact so a reviewer can retest the exact same conditions.

Without these artifacts, visual QA cannot be claimed as done; report the check as `not yet checked` / `unverified` in the verification checklist and delta report.

### Interaction log and overflow

Default breakpoints: desktop 1440px, mobile 390px. Horizontal overflow is `scrollWidth - clientWidth`; any value above 0 is a defect. Capture real screenshots and measurements at each width, labeled with viewport, theme, and state.

Log primary CTA click; menu/modal/drawer open and close; form submit with valid input and one invalid field; theme switch if available; navigation between two main pages. Each entry: action / expected / actual / pass-fail. An absent interaction is logged "not present" and never counts as passed.

| Action | Expected | Actual | Pass-fail | Viewport/theme/state and artifact |
|---|---|---|---|---|
| {{ACTION_OR_NOT_PRESENT}} | {{EXPECTED}} | {{ACTUAL_OR_NOT_PRESENT}} | {{PASS_FAIL_OR_NOT_PRESENT}} | {{REFERENCE}} |

## Failure modes and closure

Selectors can match multiple elements. HTML snippets can become stale after rerendering. Computed styles may reflect an intermediate animation frame. Screenshots can hide horizontal overflow outside the crop. Document these limits and recapture evidence when necessary.

Close a finding only after recording the tested revision, environment, and result. A screenshot that looks better supports a visual claim; it does not prove accessibility, performance, or all responsive behavior. Leave those claims unmade unless their checks actually ran. If the defect cannot be reproduced, keep the uncertainty visible and agree on the next diagnostic step within the remaining review budget.
