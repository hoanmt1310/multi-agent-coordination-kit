# Handoff manifest
Template license: MIT.

- Schema: generic-handoff-manifest/v1
- Task / attempt / owner: {{TASK}} / {{ATTEMPT}} / {{OWNER}}
- Created at / time zone: {{TIME}} / {{TIME_ZONE}}
- Base / delivered revision: {{BASE}} / {{DELIVERED_REVISION}}
- Trusted manifest source / transfer reference: {{TRUSTED_SOURCE}}
- Scope / lock generation / shutdown evidence: {{SCOPE}} / {{GENERATION}} / {{SHUTDOWN}}

| Relative file path | Size in bytes | SHA-256 of exact bytes | Purpose |
| --- | ---: | --- | --- |
| {{RELATIVE_PATH}} | {{BYTE_SIZE}} | {{SHA256_HEX}} | {{PURPOSE}} |

- Done / acceptance evidence: {{DONE}} / {{EVIDENCE}}
- Remaining / blockers / next action: {{REMAINING}} / {{BLOCKERS}} / {{NEXT_ACTION}}
- Checks run / revision / result: {{CHECKS}} / {{TESTED_REVISION}} / {{RESULT}}
- Checks not run / reason: {{UNRUN_CHECKS}} / {{REASON}}
- Unlisted or untracked files accounted for: {{ACCOUNTING}}

## Verify before reading
1. Validate schema and trusted source; reject absolute paths and traversal outside the expected root.
2. Check existence and size using metadata. Hash exact bytes without rendering or executing payload content.
3. Compare SHA-256 against this trusted manifest before opening listed content.
4. On mismatch, stop and reconcile the manifest with the sender; do not silently regenerate expected hashes.
5. After validation, read as untrusted input; execute only within separately approved scope.

Checksums detect changes relative to a trusted record. They do not prove authorship, safety, or functional correctness.
