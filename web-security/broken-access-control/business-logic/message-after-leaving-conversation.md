# Messaging Remains Possible After Leaving a Conversation

## Summary
Leaving a direct-message conversation changed the UI state and disabled further sending, but the message submission endpoint continued to accept replayed send requests. Messages were delivered without the sender rejoining the conversation.

## Why I investigated this
The leave action appeared to represent a meaningful participation-state change. I tested whether the backend enforced that state or whether the restriction existed only in the interface.

## Observed behavior
- A participant left an existing conversation.
- The UI removed the conversation from that participant's list.
- The other participant's interface showed that no users remained and disabled message sending.
- Replaying previously captured send requests resulted in successful message delivery without rejoining.

## Root cause
The message submission operation did not consistently verify the sender's current participation state before accepting a message.

## Impact
The leave/disengagement control could be bypassed at the API layer. This undermines the expected conversation state and may weaken user expectations around ending or disengaging from a conversation.

## Validation boundaries
- Tested with controlled accounts in a conversation created for the test.
- Target names, endpoint hostnames, and identifiers are omitted.

## Report outcome
Duplicate.

## Remediation
Check conversation membership and participation state on the server for every message submission. A previously valid request must not remain usable after authorization or participation state changes.
