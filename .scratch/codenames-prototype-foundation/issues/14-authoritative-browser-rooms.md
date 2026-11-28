# 14: Deliver authoritative browser rooms

**What to build:** Separate browser clients can create or join the same active room, receive a role-appropriate view of one authoritative match, and submit actions that the room validates through the shared rules core before broadcasting updates.

**Blocked by:** 08: Choose the prototype stack and verify Discord Activity feasibility; 12: Make configuration and match history explainable.

**Status:** ready-for-agent

- [ ] A host can create a room and another browser client can join it using the chosen sharing mechanism.
- [ ] Invalid or stale remote commands are rejected by the authoritative room without producing divergent client state.
- [ ] Room integration tests show that both clients converge on the same public progression while each role receives only its allowed projection.
