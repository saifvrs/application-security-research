# Application Security Research

A curated portfolio of sanitized application security research, vulnerability analysis, and reproducible security testing notes.

**Research focus:** Web application security · API security · Android application security · Broken access control · IDOR · Authentication and authorization · Business logic · AI application security

## Research Areas

| Area | Coverage |
|---|---|
| [Web Security](web-security/README.md) | Authentication, API authorization, and access-control testing |
| [Android Security](android-security/README.md) | Mobile application security research, testing workflow, and [report template](android-security/report-template.md) |
| [Broken Access Control](web-security/broken-access-control/README.md) | Authorization boundaries and unintended access |
| [IDOR](web-security/broken-access-control/idor/README.md) | Object-level authorization and cross-user access |
| [Business Logic](web-security/broken-access-control/business-logic/README.md) | Workflow and state-transition enforcement |
| [AI Application Security](ai-application-security/README.md) | Context boundaries and application-level AI controls |

## Selected Research

| Research topic | Category | Report outcome |
|---|---|---|
| Restricted-resource comments returned by an API | IDOR / Broken Access Control | Duplicate |
| Cross-user trip ownership reassignment | IDOR / Broken Access Control | Duplicate; unresolved in platform record |
| Restricted-feature profile data exposed through APIs | Broken Access Control | Duplicate |
| Private content exposed through shareable links | Access Control | Duplicate |
| Cross-account playlist metadata exposure through identifier manipulation | IDOR / Broken Access Control | Bounty awarded |
| Messaging after leaving a conversation | Business Logic / Broken Access Control | Duplicate |
| Conversation context restriction bypass by request replay | AI Application Security | Duplicate |
| [Reusable OTPs after successful verification](web-security/authentication/reusable-otp-after-verification.md) | Authentication / OTP replay | Bounty awarded |
| Session invalidation and account recovery state weaknesses | Authentication / Session management | Duplicate |

## Testing Methodology

1. Understand the intended security boundary and expected behavior.
2. Identify the relevant application workflow and server-side operation.
3. Compare normal UI behavior with direct API behavior where appropriate.
4. For Android testing, inspect app behavior, platform interactions, local data handling, and network communication within the authorized scope.
5. Validate using controlled accounts and minimal test data.
6. Record reproducible evidence, impact boundaries, and limitations.
7. Stop testing once the behavior is sufficiently confirmed.

## Responsible Research & Publication

- Target, organization, account, report, and direct URL identifiers are omitted from public write-ups.
- Secrets, credentials, and user-specific data are excluded.
- Findings distinguish verified behavior from assumptions and unverified impact.
- Report outcomes are represented as recorded; duplicate status is not presented as an accepted vulnerability.
- Published material is sanitized for educational and portfolio purposes.

## About

**Saif Walied**  
Application Security Researcher | Bug Bounty Hunter

Focused on manual and automated security testing across web, API, and Android applications, combining hands-on vulnerability analysis with automation to assess authorization boundaries, application behavior, and security weaknesses.

[GitHub Profile](https://github.com/saifvrs)

## Additional Resources

- [Application Security Testing Methodology](methodology/README.md)
- [Vulnerability Reporting Standard](methodology/reporting/README.md)
- [Portfolio Website Source](portfolio-website/README.md)
