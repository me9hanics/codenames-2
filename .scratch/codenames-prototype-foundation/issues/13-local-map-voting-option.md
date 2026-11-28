# 13: Deliver map voting as a local supported option

**What to build:** Players can select the approved map-voting mode during setup, complete its defined voting interaction during a local match, understand the active variation, and see the resulting decisions in the match history.

**Blocked by:** 07: Specify map voting and its playtest protocol; 12: Make configuration and match history explainable.

**Status:** ready-for-agent

- [ ] The option is selectable only when its defined prerequisites are met and remains explainable before and during the match.
- [ ] The local match applies votes, eligibility, timing, ties, and outcomes exactly as specified.
- [ ] Automated behavioural coverage demonstrates the mode's key paths, and its domain events appear in the exported history.
