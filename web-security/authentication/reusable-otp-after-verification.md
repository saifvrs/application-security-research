# Reusable One-Time Passwords After Successful Verification

## Overview

A one-time password (OTP) issued during two-factor authentication remained valid after it had already been used successfully. Previously issued OTPs also remained usable after a newer OTP was requested. This allowed the same verification code to authenticate more than once and across separate browser sessions.

## Vulnerability Classification

- **Category:** Authentication / Multi-Factor Authentication
- **Weakness:** Missing OTP single-use enforcement and incomplete OTP revocation
- **Affected flow:** Login verification using email-based OTP
- **Program outcome:** Bounty awarded — **USD 250**

## Summary

The OTP implementation did not consistently enforce single-use semantics. After a code was accepted, it remained valid for additional authentication attempts during its validity period. Requesting a replacement code also did not reliably invalidate previously issued codes.

## Security Impact

An individual who obtains a valid OTP may be able to reuse it for additional authentication attempts, including from a separate browser session. In an account where the attacker also satisfies the other required login conditions, this behavior can weaken the intended protection provided by multi-factor authentication.

The practical impact depends on the surrounding authentication controls and the attacker's ability to obtain a valid code. This report does not assume that OTP reuse alone bypasses every other authentication requirement.

## Reproduction Summary

Testing was performed with controlled accounts and separate browser sessions.

1. Enable two-factor authentication on a test account.
2. Begin a login attempt and obtain an OTP.
3. Submit the OTP and complete authentication successfully.
4. Sign out.
5. Start another login attempt in a separate browser and request a new OTP.
6. Submit the previously used OTP.

**Observed result:** The previously issued OTP was accepted again, allowing authentication to succeed.

Additional cross-browser validation showed that a code could remain reusable after successful authentication and that requesting a newer code did not reliably revoke earlier codes.

## Expected Behavior

- An OTP must be accepted only once.
- Successful verification must atomically invalidate the submitted OTP.
- Issuing a new OTP must revoke all earlier outstanding OTPs for the same authentication challenge or account, as appropriate.
- OTP verification must be protected against concurrent replay attempts.

## Recommended Remediation

1. **Enforce single-use verification:** Mark an OTP as consumed as part of the same atomic operation that verifies it.
2. **Revoke superseded codes:** When issuing a replacement OTP, invalidate all earlier outstanding codes for the relevant challenge.
3. **Bind codes to the intended challenge:** Associate each OTP with its account, purpose, and authentication challenge; enforce expiry and attempt limits.
4. **Prevent race-condition replay:** Use transactional or atomic state changes so two simultaneous requests cannot both consume the same OTP.
5. **Audit verification events:** Log issuance, successful use, expiry, revocation, and rejected replay attempts without logging the OTP itself.

## Validation Notes

The behavior was reproduced across separate browser sessions using controlled test accounts. The report was acknowledged by the program, and a **USD 250 bounty** was awarded.

## Responsible Disclosure

This public write-up intentionally omits the affected organization and product, program identity, contact details, account identifiers, report correspondence, and other target-identifying information. It describes the security behavior and remediation at a generalized level.
