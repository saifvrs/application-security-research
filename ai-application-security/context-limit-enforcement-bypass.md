# Conversation Context Restriction Bypass Through Request Replay

## Summary
After the interface indicated that a conversation had reached its context limit and instructed the user to start a new conversation or upgrade, the backend continued processing replayed requests in that same conversation.

The behavior was reproduced by resubmitting an earlier interaction and by modifying the body of an intercepted request.

## Why I investigated this
The interface presented the context limit as a restriction on further use of the conversation. I tested whether the backend independently enforced that restriction or relied on the client to prevent additional submissions.

## Observed behavior
- Testing was performed on the researcher's own free-plan account.
- The UI displayed the context-limit restriction.
- Replaying an earlier interaction produced additional responses.
- Modifying the request body also resulted in additional responses in the same conversation.
- Approximately ten additional responses were observed during the test.

## Root cause
The backend continued processing requests for a conversation after the application had marked it as full. The tested restriction was not consistently enforced at the server-side request boundary.

## Impact and limitations
The behavior allowed additional interaction in a conversation that the UI indicated could no longer continue.

Potential resource-consumption implications were identified, but unlimited usage, quota impact, and additional billing or inference costs were not verified. This write-up does not claim an unlimited-usage bypass.

## Validation boundaries
- Own account only.
- One conversation.
- No automation, parallel requests, or testing against other users.
- Testing stopped after a small number of successful additional requests.

## Report outcome
Duplicate.

## Remediation
Enforce conversation context and usage limits server-side on every request. Validate the current conversation state independently of the client UI and reject requests that exceed the applicable limit.
