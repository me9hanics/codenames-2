# 06: Freeze the conventional baseline and active configuration

**What to build:** A concise, player-readable baseline rule decision for the first match: board composition, teams, roles, starting team, clue and selection limits, turn progression, reveal outcomes, terminal outcomes, and the small set of options players may actually choose at launch. It gives the browser game a stable, testable contract without committing to experimental modes.

**Blocked by:** None (can start immediately).

**Status:** ready-for-human

- [ ] The baseline rules answer every ordinary player action and each match-ending outcome without requiring an implementation to guess.
- [ ] Launch configuration distinguishes supported selectable options from future-only hooks and gives each active option a short explanation.
- [ ] At least one worked match scenario can be used as a behavioural acceptance example for the rules core.

## Source awareness

- SRC-30 is a clean-room reminder to distinguish supported configuration from
  private information and to explain settings near setup. It supplies no
  baseline rules, wording, printable layout or implementation; the baseline
  remains a human-owned decision.
