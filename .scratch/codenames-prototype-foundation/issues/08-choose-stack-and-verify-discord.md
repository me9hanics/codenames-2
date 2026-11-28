# 08: Choose the prototype stack and verify Discord Activity feasibility

**What to build:** A current, evidence-backed technical decision for the browser client, rules-core test environment, room transport, and low-cost private Discord Activity test route. It confirms the adapter boundaries needed to keep ordinary browser play working without Discord.

**Blocked by:** None (can start immediately).

**Status:** ready-for-human

- [ ] The decision identifies the chosen browser and room technologies, their local-development commands, and the verification command for the rules core.
- [ ] Current official Discord Activity requirements for a private test, URL mappings, participant context, and external connectivity are recorded.
- [ ] The selected design keeps game rules independent of rendering, transport, Discord SDK calls, and credentials.

## Source awareness

- See `data/reference-implementations/` and its provenance manifest. SRC-06
  (bot lifecycle) and SRC-27 (room concerns) are clean-room reference
  checklists only: platform identity, tokens, transport and persistence stay
  outside the portable rules core. Do not copy commands, dependencies or code.
