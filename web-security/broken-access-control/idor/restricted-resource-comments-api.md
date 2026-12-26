# Restricted-Resource Comments Accessible Through an API

## Summary
A comments retrieval endpoint returned a post's comment thread to an authenticated user who was not authorized to access the parent restricted resource. The resource page denied access, but the API did not apply the equivalent membership check.

## Why I investigated this
The normal page flow blocked access to a restricted area. I checked whether the underlying data API enforced the same authorization boundary rather than relying on the UI restriction.

## Observed behavior
- The normal page flow denied access to a restricted resource.
- A comments API request using a known post identifier returned the associated comment thread.
- The behavior was reproduced with separate authenticated test sessions.
- The response included comment content and associated professional/profile metadata.

## Root cause
The API appeared to authorize the request based on authentication without also verifying access to the parent resource.

## Impact
An authenticated user without the required membership could retrieve comment information associated with restricted content, creating a confidentiality risk. The testing established unauthorized retrieval of the returned fields, not broader access beyond the tested resource.

## Validation boundaries
- Controlled authenticated sessions were used.
- Session tokens, target identifiers, hostnames, organization names, and sample user content are omitted.

## Report outcome
Duplicate.

## Remediation
Enforce parent-resource authorization on every comments retrieval request. Verify access to the post's containing resource before returning comments or related metadata.
