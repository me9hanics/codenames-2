# 12: Make configuration and match history explainable

**What to build:** Hosts can select only supported options with nearby plain-language help; players can see the active configuration in a compact in-match summary; and the completed match can be exported as an ordered account of configuration and meaningful domain events.

**Blocked by:** 11: Deliver a complete local baseline match.

**Status:** ready-for-agent

- [ ] Match setup makes supported settings understandable before play begins and prevents unsupported experimental choices.
- [ ] The in-match summary identifies the effective configuration and offers a fuller explanation without obscuring the board.
- [ ] An exported history contains the effective configuration, seed/generation information, meaningful match events, and final outcome in order.

## Source awareness

- SRC-18, SRC-30 and SRC-31 provide clean-room reminders to keep room status,
  match status, selected configuration and meaningful events distinct. Use the
  project-authored matrices and UI observations as planning aids only; do not
  adopt their schemas, wording, media or implementation.
