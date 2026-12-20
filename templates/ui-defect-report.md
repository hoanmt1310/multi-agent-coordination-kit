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
- Screenshot reference / capture time: {{SCREENSHOT}} / {{TIME}}
- Fix revision: {{FIX_REVISION}}
- Retest using SAME viewport, theme, data and steps: {{RETEST_EVIDENCE}}
- Adjacent widths / required themes checked: {{ADDITIONAL_CHECKS}}
- Result / remaining limits: {{RESULT}} / {{LIMITS}}

Checklist: no secrets in attributes, input values, screenshots, or snippets; recapture stale element evidence.
