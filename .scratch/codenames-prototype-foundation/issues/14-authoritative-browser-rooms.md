# 14: Deliver authoritative browser rooms

**What to build:** Separate browser clients can create or join the same active room, receive a role-appropriate view of one authoritative match, and submit actions that the room validates through the shared rules core before broadcasting updates.

**Blocked by:** 08: Choose the prototype stack and verify Discord Activity feasibility; 12: Make configuration and match history explainable.

**Status:** ready-for-agent

- [ ] A host can create a room and another browser client can join it using the chosen sharing mechanism.
- [ ] Invalid or stale remote commands are rejected by the authoritative room without producing divergent client state.
- [ ] Room integration tests show that both clients converge on the same public progression while each role receives only its allowed projection.

## Source awareness

- See `data/reference-implementations/`: SRC-06, SRC-10, SRC-18, SRC-21,
  SRC-23 and SRC-27 are clean-room references for the match/room boundary,
  lifecycle and role projections. They do not clear Firebase, accounts,
  transport code, commands or dependencies for reuse.
