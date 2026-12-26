# Cross-Account Playlist Metadata Exposure Through Identifier Manipulation

## Summary

An object-level authorization weakness allowed an authenticated user to retrieve playlist metadata associated with other accounts by changing a playlist identifier supplied to a playlist-related request.

The behavior included metadata for private playlists that should have been restricted to their owners. Depending on the playlist's visibility, the response exposed information such as the playlist name, creator display name, and video count.

## Security Impact

- Private playlist metadata could be disclosed to users who were not authorized to view it.
- Playlist identifiers could be tested to discover metadata associated with other accounts.
- The behavior bypassed the expected owner-level access restriction for private playlists.

The confirmed impact was metadata disclosure. This report does not claim access to the underlying videos or full playlist contents.

## Reproduction Overview

1. Authenticate with a standard user account in an authorized test environment.
2. Capture a request that references a playlist through a client-supplied identifier.
3. Replace the identifier with one belonging to a playlist associated with a different test account.
4. Submit the modified request.
5. Observe whether the response returns metadata for a playlist that the authenticated account is not permitted to view, including a private playlist.

Testing should use controlled accounts and playlists created for validation. Do not enumerate unrelated users' resources.

## Information Exposed

The response disclosed playlist metadata, including:

- Playlist name
- Creator display name
- Number of videos

## Expected Behavior

The server should enforce object-level authorization for every playlist request. A private playlist's metadata should only be returned to its owner or another explicitly authorized principal. Visibility rules should be checked server-side and must not rely on the client interface hiding a resource.

## Recommended Remediation

- Enforce authorization checks against the authenticated principal and requested playlist on every server-side operation.
- Deny access to private playlist metadata unless the requester is the owner or has an explicit authorization grant.
- Apply consistent visibility rules across API endpoints and related workflows.
- Add regression tests covering cross-account access to private, public, and unlisted resources.

## Validation Outcome

The system owner confirmed the reported behavior, and the report was accepted for a bounty award.

## Publication Notes

This write-up is sanitized for public research purposes. Target identity, service URLs, endpoint paths, report identifiers, correspondence, account details, and payment information have been omitted.
