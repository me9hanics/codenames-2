# 09: Establish the browser-game foundation and deterministic match seam

**What to build:** A runnable browser-game foundation whose screen renders a known seeded developer match from a serializable, independently testable match-command seam. This is the first end-to-end technical slice: the browser can display real match state while the rules remain portable to later rooms and Discord.

**Blocked by:** 06: Freeze the conventional baseline and active configuration; 08: Choose the prototype stack and verify Discord Activity feasibility.

**Status:** ready-for-agent

- [ ] A documented local command starts the browser application and displays a deterministic developer match.
- [ ] The match state, inputs, commands, and resulting events are serializable and exercised through automated behavioural tests.
- [ ] The browser UI does not become the source of truth for rule validation or hidden-information visibility.

## Source awareness

- `data/reference-implementations/lifecycle-and-projection-matrix.json` records
  clean-room observations from SRC-21 and SRC-23: derive separate operative and
  spymaster projections from authoritative state. SRC-31 and
  `data/ui-reference/` may inform a temporary original demo flow only; they do
  not supply rules, tests, styling or authority behaviour.
