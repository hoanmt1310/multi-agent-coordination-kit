# UI defect report
Template license: MIT. Sanitize all captured content.

- Defect / severity / revision: {{ID}} / {{SEVERITY}} / {{REVISION}}
- Screen / selector / match count: {{SCREEN}} / {{SELECTOR}} / {{MATCH_COUNT}}
- Minimal outer HTML, with sensitive values removed:
```html
{{SANITIZED_OUTER_HTML}}
```
- Relevant computed styles: {{PROPERTY_VALUE_PAIRS}}
- Viewport width x height in CSS pixels: {{WIDTH}} x {{HEIGHT}}
- Theme / zoom / device pixel ratio: {{THEME}} / {{ZOOM}} / {{DPR}}
- Browser environment: {{ENVIRONMENT}}
- Initial state / sample data: {{STATE}} / {{FICTIONAL_DATA}}
- Reproduction steps: {{STEPS}}
- Expected / requirement reference: {{EXPECTED}} / {{REFERENCE}}
- Actual / impact: {{ACTUAL}} / {{IMPACT}}
- Timing or animation dependency: {{TIMING}}
- Desktop + mobile screenshot references (actual runner/browser, labeled with viewport, theme, state, capture time): {{DESKTOP_AND_MOBILE_SCREENSHOTS}} / {{TIME}}
- Measured horizontal-overflow numbers (`scrollWidth` vs viewport width per tested width): {{SCROLLWIDTH_VS_VIEWPORT}}
- Key interactions log (viewport, theme, state, and actions exercised): {{INTERACTION_LOG}}
- Fix revision: {{FIX_REVISION}}
- Retest using SAME viewport, theme, data and steps: {{RETEST_EVIDENCE}}
- Adjacent widths / required themes checked: {{ADDITIONAL_CHECKS}}
- Result / remaining limits (without visual artifacts, report `not yet checked` / `unverified`): {{RESULT}} / {{LIMITS}}

Checklist: no secrets in attributes, input values, screenshots, or snippets; name viewport, theme, and state on every artifact; visual QA cannot be claimed as done without real desktop + mobile screenshots, measured horizontal-overflow numbers, and an interaction log; recapture stale element evidence.
