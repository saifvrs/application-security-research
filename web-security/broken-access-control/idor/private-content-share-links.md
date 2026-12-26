# Private Content Exposed Through Shareable Links

## Summary
A shareable link to content inside a restricted area rendered the full content to a viewer who did not have access to the parent area. The page simultaneously indicated that the viewer could not access the restricted area.

The content was present in the server-rendered page response, so protecting only the related API would not address this exposure.

## Why I investigated this
The application provided a built-in sharing flow for content in restricted areas. I tested whether sharing a specific item preserved the access restrictions of its parent area and whether the server-rendered page independently enforced authorization.

## Observed behavior
- Direct navigation to the restricted parent area was denied.
- Opening a shared item link displayed the item's content and related engagement data.
- The page still indicated that the viewer lacked access to the parent area.
- The content was present in the server-rendered response.

## Root cause
The share-link rendering path did not consistently enforce the parent resource's access policy before including its content in the response.

## Impact
A person with a shareable link could view content that the parent area's access rules were intended to restrict. Server-rendered HTML may remain exposed even if separate API endpoints are secured.

## Validation boundaries
- Tested using a non-member account.
- Link values, resource identifiers, organization names, and target URLs are omitted.
- No claim is made about the feasibility or scale of identifier enumeration beyond the behavior documented in the original report.

## Report outcome
Duplicate.

## Remediation
Authorize access to the underlying content before rendering server-side HTML. Treat share links as references, not authorization credentials, unless the product intentionally implements a secure public-sharing model.
