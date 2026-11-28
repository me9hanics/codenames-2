# 17: Refine the original demo UI and preserve a card-media seam

**What to build:** Make the complete local demo feel intentionally designed:
setup, role-aware play, clue and selection, result, restart, configuration
summary, and history should form one coherent original browser experience. The
text-card presentation must also leave a narrow rendering seam for later
project-created picture, SVG, or generated media, without putting media or
visual rules into the authoritative match core.

**Blocked by:** 12: Make configuration and match history explainable.

**Status:** ready-for-agent

- [ ] The local lobby-to-result loop has an original, coherent visual system
  and remains legible for both public and spymaster/private views; no external
  game artwork, screenshots, marks, source UI code, or copied visual identity
  is bundled.
- [ ] Card rendering accepts the catalogue's text label as a complete fallback
  and has one documented optional media input at the UI/content boundary, so a
  future project-created asset can be shown without changing match rules,
  commands, state visibility, seed behaviour, or the text-only catalogue.
- [ ] The implementation has focused visual/manual acceptance coverage for
  setup, a normal turn, private-role visibility, terminal result, restart, and
  the no-media fallback.

## Source awareness

- SRC-29's AI-generated picture-card *mood* may inspire an original visual
  direction, but none of its images, branding, layouts or code may be copied.
  Use `data/ui-reference/` only as clean-room interaction research and
  `data/visual-reference/excluded-assets-manifest.json` to avoid reintroducing
  excluded media. A later asset decision must carry creator, licence,
  attribution, moderation, and demo-only/release-ready metadata.
