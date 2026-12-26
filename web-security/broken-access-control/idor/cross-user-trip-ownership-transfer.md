# Cross-User Trip Ownership Reassignment

## Summary
A trip creation and update workflow accepted a client-supplied traveller identifier without verifying that the authenticated user was authorized to create or modify a trip for that traveller. Changing the identifier caused a trip to be associated with another user's account, and the response exposed related profile fields.

## Why I investigated this
The workflow accepted an ownership-related identifier from the client. I tested whether the server bound that identifier to the authenticated user's permissions or trusted the supplied value.

## Observed behavior
1. **Trip creation:** changing the traveller identifier caused a new trip to be created under another user's account.
2. **Trip update:** changing the identifier reassigned an existing trip to another user's account.
3. Responses included personal profile information such as name, email, and company details.

## Root cause
The backend did not adequately validate authorization for the supplied traveller identifier during the tested create and update operations.

## Impact
The behavior could violate user isolation, expose personal information, and allow unauthorized reassignment of trip records. Depending on the workflow, reassignment could also affect booking ownership and data integrity.

## Validation boundaries
- Tested using an authenticated researcher account and a controlled second-user identifier.
- Third-party credentials, target names, identifiers, URLs, and proof-of-concept links are omitted.

## Report outcome
The platform record showed the issue as unresolved and marked it as a duplicate of an earlier report.

## Remediation
Derive the acting user from the authenticated session and enforce object-level authorization on every create/update operation. A client-supplied traveller identifier is not proof of permission.
