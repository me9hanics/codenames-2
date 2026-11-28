# 11: Deliver a complete local baseline match

**What to build:** A group sharing one browser can start and complete the conventional two-team word game: each role receives appropriate information, teams take turns giving clues and selecting cards, all valid reveal outcomes work, the match result is clear, and the group can start another match.

**Blocked by:** 06: Freeze the conventional baseline and active configuration; 09: Establish the browser-game foundation and deterministic match seam; 10: Package the approved initial word catalogue.

**Status:** ready-for-agent

- [ ] A local group can complete an ordinary winning game and an immediate losing-card game without manual state changes.
- [ ] Operative views never reveal unrevealed ownership, while a spymaster projection provides the permitted ownership information.
- [ ] Automated command-level tests cover creation, valid turns, rejected commands, every reveal outcome, terminal matches, and new-match behaviour.

## Source awareness

- The clean-room lifecycle/projection matrix retains relevant observations from
  SRC-03, SRC-10, SRC-21 and SRC-23. SRC-24 and SRC-25 also flag the
  shared-board/private-device and pass-the-device privacy boundary. Treat all
  as checklists; implement original commands, views, tests and presentation.
