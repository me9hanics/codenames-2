# 16: Run the game as a Discord Activity in a private test server

**What to build:** The shared game can be launched as a Discord Activity in a private test server: Discord participants enter the same server-scoped game through a narrow platform adapter and complete a multi-participant smoke test, while ordinary browser rooms continue to work.

**Blocked by:** 08: Choose the prototype stack and verify Discord Activity feasibility; 15: Handle room join, reconnect, and completed-match visibility.

**Status:** ready-for-human

- [ ] The Discord application, private-test access, Activity URL mappings, and any required credentials are configured by the authorised account owner.
- [ ] Discord participant context is translated by an adapter and does not introduce Discord branches into match rules.
- [ ] At least two participants launch, join, play, reconnect or refresh, and complete a match in the private test server.

## Source awareness

- SRC-06 is a bot-lifecycle reference only. It reinforces keeping Discord
  identity, tokens and membership handling in an adapter; do not copy its
  commands, credential handling or old dependencies. Use the clean-room
  reference matrix for the generic lifecycle, then verify current Discord
  requirements independently.
