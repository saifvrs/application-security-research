# Vulnerability Reporting Standard

Use this checklist when preparing a sanitized, reproducible security report.

## Report structure
1. Title — concise and behavior-focused.
2. Summary — what security boundary failed.
3. Preconditions — roles, account state, and required setup.
4. Root cause — the control that appears missing or inconsistent.
5. Reproduction — numbered, repeatable steps using controlled test data.
6. Expected behavior — what the application should enforce.
7. Actual behavior — what was observed.
8. Impact — demonstrated consequences, clearly bounded.
9. Evidence — sanitized request/response excerpts or screenshots.
10. Remediation — actionable server-side fixes and regression tests.
11. Outcome — only confirmed program status.

## Publication safety checklist
- [ ] Remove target names, domains, and identifying endpoint paths when disclosure is not authorized.
- [ ] Remove report IDs, private correspondence, email addresses, and payment details.
- [ ] Remove cookies, authorization headers, tokens, API keys, and personal data.
- [ ] Check screenshots, filenames, metadata, and embedded links for identifying information.
- [ ] Do not publish private evidence or unreleased vulnerability details.
- [ ] Do not exaggerate severity or claim unverified impact.
- [ ] Confirm publication is permitted by the program's disclosure policy.
