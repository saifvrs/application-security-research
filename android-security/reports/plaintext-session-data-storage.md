# Plaintext Storage of Reusable Authentication Session Data

## Summary

During authorized Android application security testing, reusable authentication session material and account-related metadata were found in an application's local DataStore preferences without an application-level encryption layer or Android Keystore-backed protection.

The recovered session material was replayed in a controlled test against an authenticated service endpoint and was accepted. This confirmed that the stored material could act as a reusable session credential.

## Affected Component

- **Platform:** Android
- **Storage mechanism:** Jetpack DataStore preferences
- **Storage location:** Application-private internal storage
- **Data category:** Authentication session material and account-related metadata

The application name, organization, package identifier, application version, report identifiers, exact storage path, preference keys, endpoint names, account identifiers, and credential values are intentionally omitted.

## Technical Details

The inspected preferences data contained several categories of information:

- Reusable authentication session material.
- Account identifiers and profile metadata.
- Third-party service identifiers.
- Service endpoint configuration.

The session material was recoverable from the application's private storage. In a controlled test, the recovered material was replayed against an authenticated service endpoint and the request was accepted.

No credential values, personal information, target-specific identifiers, or service URLs are included in this public write-up.

## Preconditions and Limitations

- Access to the application's private storage was obtained on an authorized rooted test device.
- Testing used an authorized test account.
- Root-level device access was required for the demonstrated extraction.
- This does not establish that an ordinary unprivileged application can directly read another application's private storage.
- The practical impact depends on the device-compromise scenario and the permissions and lifetime of the recovered session.

## Security Impact

An attacker who already obtains sufficient access to a device containing an authenticated application may be able to recover locally stored session material and reuse it against authenticated services.

Depending on the session's permissions and validity, this could enable:

- Authenticated requests without knowing the account password.
- Access to account data available to the session.
- Session impersonation until the credential expires or is revoked.

The impact must be assessed in the context of the required device access and the application's server-side session lifecycle.

## Recommended Mitigations

- Avoid persisting reusable session credentials where possible.
- Protect necessary locally stored secrets using Android Keystore-backed cryptographic keys.
- Minimize sensitive account data stored on-device.
- Clear locally stored session material on logout.
- Apply appropriate server-side session expiration and revocation.
- Consider session rotation and invalidation after security-sensitive account events.

## Disclosure Status

**Program outcome:** Duplicate; not eligible for a bounty reward.

The program confirmed that the submission duplicated an existing report. The public write-up therefore records the outcome as a duplicate and does not imply that the finding was accepted for a bounty.

All target identity, report identifiers, technical values, credentials, and other identifying details are omitted.

## Research Notes

This is a sanitized summary for educational and portfolio purposes. It documents the observed behavior, controlled validation, prerequisites, and limitations without identifying the target or exposing sensitive data.
