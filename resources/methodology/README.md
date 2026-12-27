# Application Security Testing Methodology

A practical, evidence-driven workflow for assessing web applications, APIs, and Android applications within an explicitly authorized scope.

## 1. Scope and Rules of Engagement
- Confirm written authorization, in-scope assets, permitted accounts, test windows, and prohibited actions.
- Use researcher-controlled accounts and data wherever possible.
- Avoid destructive testing, unnecessary data access, and broad enumeration.

## 2. Application Mapping
- Identify application roles, key workflows, trust boundaries, and sensitive operations.
- Observe normal user journeys before modifying requests.
- Map client-side actions to the server-side requests that implement them.

## 3. Authentication and Session Testing
- Review login, logout, recovery, verification, and session lifecycle behavior.
- Check whether sensitive state changes invalidate sessions and tokens as expected.
- Verify that authentication state is enforced server-side.

## 4. Authorization Testing
- Identify object-level, function-level, and role-level access boundaries.
- Compare access using controlled accounts with different permissions.
- Test direct API requests as well as UI workflows.
- Validate both read and write operations without accessing unrelated users' data.

## 5. Business Logic Testing
- Model expected workflow states and transitions.
- Test replay, ordering, duplication, ownership, and boundary conditions.
- Distinguish intended product behavior from a security control failure.

## 6. API Testing
- Review input handling, object references, authorization, response data, and error behavior.
- Compare equivalent requests across authorized test identities.
- Use automation to repeat controlled checks, not to perform uncontrolled enumeration.

## 7. Android Application Testing
- Static review: inspect manifest, exported components, permissions, resources, and application code.
- Dynamic review: observe runtime behavior, storage, IPC, and network communication in a controlled lab.
- Validate platform security assumptions and server-side authorization independently.

## 8. Manual and Automated Validation
- Use manual analysis to form a testable security hypothesis.
- Use small, deterministic scripts to reproduce and compare behavior.
- Recheck findings manually to eliminate false positives.
- Keep test data minimal and preserve reproducibility.

## 9. Impact and Evidence
- State only impacts demonstrated by the evidence.
- Separate confirmed impact from plausible but unverified consequences.
- Capture sanitized requests, responses, screenshots, and concise reproduction steps.
- Remove tokens, personal data, target identifiers, and confidential program details before publication.

## 10. Reporting and Retesting
- Explain summary, preconditions, root cause, reproduction, expected versus actual behavior, impact, and remediation.
- Recommend server-side controls and regression tests.
- Record program outcomes accurately.
- Retest fixes only within the authorized scope.

## Principles
- Authorization first.
- Evidence over assumptions.
- Minimal access and minimal impact.
- Reproducible testing.
- Responsible disclosure.
