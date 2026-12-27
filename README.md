# Application Security Research

A curated portfolio of sanitized application security research, vulnerability analysis, and reproducible security testing notes.

**Research focus:** Web · API · Android · Authentication · Authorization · IDOR · Business Logic · AI Application Security

## Research Areas

| Area | Coverage |
|---|---|
| [Web Security](web-security/README.md) | Authentication, API security, access control, business logic, and AI application security |
| [Android Security](android-security/README.md) | Mobile application testing, reverse engineering, and [report template](android-security/report-template.md) |
| [Methodology & Resources](resources/methodology/README.md) | Testing methodology, reporting standards, and portfolio website source |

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

## Testing Approach

- Define the security boundary and expected behavior before testing.
- Combine manual analysis with controlled automated checks.
- Validate authorization server-side using controlled test accounts.
- Reproduce findings with minimal test data and clear evidence.
- Separate confirmed impact from assumptions and unverified consequences.

## Responsible Research & Publication

- Target, organization, account, report, and direct URL identifiers are omitted from public write-ups.
- Secrets, credentials, and user-specific data are excluded.
- Findings distinguish verified behavior from assumptions and unverified impact.
- Report outcomes are represented accurately; duplicate status is not presented as an accepted vulnerability.
- Published material is sanitized for educational and portfolio purposes.

## About

**Saif Walied**  
Application Security Researcher | Bug Bounty Hunter

Focused on manual and automated security testing across web, API, and Android applications, combining hands-on vulnerability analysis with automation to assess authorization boundaries, application behavior, and security weaknesses.

[GitHub Profile](https://github.com/saifvrs)
