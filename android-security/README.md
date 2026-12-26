# Android Application Security

This section contains sanitized notes and write-ups from authorized Android application security research.

## Research Areas

- **Authentication and session management:** login state, logout behavior, token lifecycle, and session invalidation.
- **Insecure data storage:** sensitive data written to local files, preferences, databases, logs, or backups.
- **Authorization:** server-side enforcement of user, role, and resource boundaries.
- **Network communication:** API requests, transport security, and consistency between client-side and server-side controls.
- **Platform and component security:** exported components, intents, deep links, content providers, and WebView configurations.
- **Runtime behavior:** analysis of application behavior during execution, including controlled instrumentation where permitted.
- **Reverse engineering:** static and dynamic analysis to understand security-relevant application logic.

## Testing Workflow

1. Confirm the application and testing activity are within the authorized scope.
2. Record relevant application and test-environment details privately; omit identifying values from public reports.
3. Map authentication, authorization, sensitive data flows, and relevant app components.
4. Establish expected behavior using a normal test account.
5. Test one security boundary at a time using controlled accounts and minimal data.
6. Validate whether the issue is enforced or prevented server-side; do not rely only on client-side observations.
7. Preserve reproducible evidence while removing secrets, personal data, and target-identifying details.
8. Document impact, prerequisites, and limitations separately from assumptions.

## Report Index

| Research topic | Area | Program outcome |
|---|---|---|
| [Plaintext storage of reusable authentication session data](reports/plaintext-session-data-storage.md) | Insecure data storage / Session management | Duplicate |

## Responsible Research

Only test applications and environments for which authorization exists. Avoid accessing other users' data, retain only the minimum evidence needed, and follow the applicable program rules and disclosure requirements.

Public reports intentionally omit target names, organization names, package identifiers, application versions, report IDs, exact file paths, preference keys, endpoint names, credentials, and personal data where those details could identify the target or expose sensitive information.
