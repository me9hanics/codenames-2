# 15: Handle room join, reconnect, and completed-match visibility

**What to build:** Shared browser rooms provide predictable player-facing handling for joining late, refreshing or reconnecting, disconnecting, and viewing a completed match. The behaviour preserves role visibility and maintains one authoritative event history.

**Blocked by:** 14: Deliver authoritative browser rooms.

**Status:** ready-for-agent

- [ ] The chosen policy for late join, reconnect, and disconnect is visible to players and covered by room-level tests.
- [ ] A reconnecting client receives the correct current projection without learning hidden card ownership it was not entitled to see.
- [ ] A completed room remains viewable according to the policy and does not accept further gameplay commands.

## Source awareness

- SRC-10, SRC-18, SRC-21, SRC-23 and SRC-27 are useful only as clean-room
  prompts: reconnect must receive a censored current projection, and room
  lifecycle must remain separate from terminal match state. The ticket defines
  the actual policy and tests independently.
