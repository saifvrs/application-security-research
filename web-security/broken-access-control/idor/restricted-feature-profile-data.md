# Restricted-Feature Profile Data Exposed Through APIs

## Summary
An account type prevented from enabling a restricted networking feature through both the UI and an activation API could still retrieve networking-related member and company profile data through separate read endpoints.

## Why I investigated this
The feature activation flow appeared to enforce an account-type restriction. I checked whether the read endpoints enforced the same entitlement, because blocking activation does not automatically protect data exposed by the feature.

## Observed behavior
- The restricted account type could not enable the feature.
- The activation request was rejected by the server.
- Using the same authenticated session, separate data-retrieval endpoints returned networking member and company profile information.
- Returned fields included names, job titles, company details, employment/education history, and other profile metadata.

## Root cause
The feature entitlement was enforced in the activation path but was not consistently checked by related data-retrieval endpoints.

## Impact
Users not entitled to the feature could retrieve professional profile information that the feature's access rules were intended to restrict.

## Validation boundaries
- Tested with the restricted account type and its own authenticated session.
- No other users' credentials were used.
- Target identifiers, hostnames, and sample personal data are omitted.

## Report outcome
Duplicate.

## Remediation
Apply the same server-side feature entitlement and resource authorization checks to every read endpoint associated with the restricted feature.
