# Session Invalidation and Account Recovery State Weaknesses

## Overview

A set of authentication and session-management weaknesses was reported involving session invalidation, password changes, email changes, and password-reset links. The report described three related behaviors that could undermine account security when authentication state is not consistently revoked after sensitive account events.

**Program outcome:** Duplicate — the program stated that the reported issues had already been submitted by other researchers.

## Vulnerability Categories

- Authentication and session management
- Session invalidation
- Password-reset token lifecycle
- Account recovery and re-authentication controls

## Finding 1: Existing Sessions Remain Active After a Password Change

### Summary

Changing an account password did not invalidate an already authenticated session in another browser.

### Reproduction Summary

1. Sign in to the same controlled test account in two separate browsers.
2. Change the account password in the first browser.
3. Check the session in the second browser.
4. The second browser remains authenticated and can continue using the account.

### Security Impact

A previously established session may remain usable after a password change. If an attacker already possesses a valid session, changing the password may not be sufficient to terminate that access.

## Finding 2: Previously Issued Password-Reset Links Remain Valid After an Email Change

### Summary

A password-reset link issued before an account email change was reported to remain usable after the new email address had been activated.

### Reproduction Summary

The reported test flow involved changing and activating an account's email address, then attempting to use a password-reset link issued before that change. The old link was reported to permit a password reset against the account after the email update.

The original report also described a subsequent email-change and activation flow that appeared to establish account access without a fresh authentication step.

### Security Impact

If recovery tokens remain valid across changes to the account's recovery identity, an older token may retain authority beyond the state for which it was issued. This can undermine account recovery protections and may contribute to account takeover, depending on the token's scope and the surrounding controls.

## Finding 3: Session or Authentication State Can Be Reused After Logout

### Summary

The report described previously established authentication state remaining usable after logout, including attempts to reuse an earlier session or replay authentication responses in another browser or device.

### Reproduction Summary

1. Sign in to a controlled test account.
2. Sign out from one browser or device.
3. Attempt to reuse the previously established authentication state in a separate controlled browser or device.
4. Check whether the account remains accessible and whether sensitive account actions are available.

The reported behavior included continued access to account-management flows after logout. The exact behavior should be evaluated separately for each session and token type.

### Security Impact

If logout does not revoke server-side session state, a copied or otherwise exposed session may remain usable. The severity depends on what the retained session can access and whether sensitive actions require additional verification.

## Expected Behavior

- Password changes should revoke existing sessions according to the application's security policy.
- Logout should invalidate the corresponding server-side session and refresh-token family, not merely clear local browser state.
- Email changes should invalidate recovery tokens issued for the previous account state.
- Password-reset tokens should be single-use, short-lived, purpose-bound, and invalidated after successful use or relevant account changes.
- Sensitive account changes should require appropriate re-authentication or step-up verification.
- Account activation should not silently create an authenticated session unless that behavior is an explicit, securely designed part of the flow.

## Recommended Remediation

1. **Centralize session revocation:** Maintain server-side session or token-family state and revoke it after logout, password changes, and other security-sensitive events.
2. **Version authentication state:** Use an account-level session or credential version so older sessions can be rejected after security events.
3. **Bind recovery tokens to account state:** Associate reset tokens with the intended account, purpose, and relevant recovery identity; revoke outstanding tokens when that identity changes.
4. **Enforce single-use reset tokens:** Consume tokens atomically after successful use and reject replay attempts.
5. **Require step-up verification:** Re-authenticate users before changing credentials, recovery addresses, or deleting accounts.
6. **Review activation flows:** Ensure email verification proves control of the new address without unintentionally bypassing authentication requirements.
7. **Audit security events:** Record session creation, revocation, password changes, email changes, and recovery-token use without logging secrets.

## Validation and Disclosure Notes

The behaviors were retested in controlled browser sessions before submission. The program acknowledged the submission and later classified the reported issues as duplicates of earlier reports submitted by other researchers.

This write-up consolidates the three related behaviors described in the original submission. It does not claim that every possible account-takeover scenario was independently demonstrated.

## Responsible Research

This public report omits the affected organization and product, domains, program and report identifiers, private email correspondence, account details, and evidence links that could identify the target. No credentials, personal data, or target-specific implementation details are included.
