# Picture, visual, and UI-reference extraction

Status: completed 2026-11-28. This finding assesses the register's picture
sources (SRC-22, SRC-28, and SRC-29) and the assigned UI references (SRC-03,
SRC-18, SRC-19, SRC-24, SRC-25, SRC-30, and SRC-31) at their pinned commits.
It does not amend the source register or ticket answers.

## Result

No external image, font, icon, screenshot, scan, card, logo, word list, UI
copy, or source code was extracted. The useful safe output is instead an
original, non-rendered UI-flow inventory at
`data/ui-reference/source-ui-observations.json`, with its provenance in
`data/ui-reference/provenance-manifest.json`. It records only high-level,
clean-room phase and privacy observations that can guide a temporary original
demo. `data/visual-reference/excluded-assets-manifest.json` supplies the
corresponding negative provenance record.

This is intentionally narrower than copying a visually similar interface. It
preserves the useful loop—setup, role-aware play, resolution, result, and
restart—without importing an external visual identity. The data is not a
runtime asset pack and may not be rendered as source UI copy or attribution.

## Primary-source findings

| Source | Useful retained information | Excluded material and reason | Decision |
| --- | --- | --- | --- |
| SRC-22 | The repository describes configurable paper-play output, so its abstract local/print layout constraint was noted only. [README](https://github.com/dcmouser/cnpaperplay/blob/78d65c3cc95749ae396c2c574d025bc8ea2cd25c/README.md) | GPL-3.0 applies to the repository [licence](https://github.com/dcmouser/cnpaperplay/blob/78d65c3cc95749ae396c2c574d025bc8ea2cd25c/LICENSE), while its templates and printable-game content provide no per-asset creator or licence evidence. Do not copy generated sheets, templates, fonts, illustrations, or marks. | Reference only; no asset or UI data extracted. |
| SRC-28 | The README establishes generic board interaction as a reference observation only. [README](https://github.com/samdemaeyer/codenames-pictures/blob/a01b650ecc03fb3b9b535659dd046fcc9d4fd167/README.md) | The pinned tree has no repository licence and contains picture-card and key-card presentation material. [tree](https://github.com/samdemaeyer/codenames-pictures/tree/a01b650ecc03fb3b9b535659dd046fcc9d4fd167) Do not copy cards, key images, screenshots, card names, logos, or branding. | Reference only; assets rejected. |
| SRC-29 | The README confirms a multiplayer interaction reference, but not an asset permission. [README](https://github.com/Schluggi/codenames/blob/1130ebe546d2ccf5485c2423257c83cede07c45d/README.md) | Its MIT [software licence](https://github.com/Schluggi/codenames/blob/1130ebe546d2ccf5485c2423257c83cede07c45d/LICENSE.txt) does not settle the rights in generated images; the README also instructs users to scan an original game. Reject generated, imported, scanned, and bundled picture assets, plus Codenames presentation. | Reference only; assets rejected. |
| SRC-03 | Recorded the generic local sequence: board, clue, outcome, result, restart. [README](https://github.com/Pbatch/Codenames/blob/4495585ef9a5770162ef5ff3e7c2f760e23ecb32/README.md) | Although the code has an MIT [licence](https://github.com/Pbatch/Codenames/blob/4495585ef9a5770162ef5ff3e7c2f760e23ecb32/LICENSE), screenshots and the source presentation are only UI reference material; do not import visual treatment or data/model files. | Clean-room flow metadata only. |
| SRC-18 | Recorded room entry, readiness, team/role assignment, active match, and result/history states described by the [README](https://github.com/hbx-luv/codetango/blob/f6164e8fedf16620743beb4d242c3326c2301d02/README.md). | The repository is [GPL-3.0](https://github.com/hbx-luv/codetango/blob/f6164e8fedf16620743beb4d242c3326c2301d02/LICENSE); bundled characters, emoji derivatives, memes, and icons lack the per-asset provenance and moderation route required here. Firebase/auth/AI integrations are out of scope. | Clean-room flow metadata only. |
| SRC-19 | Recorded only generic join, board, role-control, and completion states, supported by the source [README](https://github.com/benjamintd/codegame.cards/blob/5c8bfc84737bf3e227dde4ef920b6b8e89a4b20b/README.md) and its pinned [tree](https://github.com/benjamintd/codegame.cards/tree/5c8bfc84737bf3e227dde4ef920b6b8e89a4b20b). | No repository licence was found. The README credits a Freepik icon; emoji files, icons, audio, and card media therefore have no clear reusable licence. | Clean-room flow metadata only. |
| SRC-24 | Recorded the shared-board/private-role and turn-status constraints described by the [README](https://github.com/raphaelaleixo/Codewords/blob/2f2cdd0a27be4663533c17d7f4eef1a6f00ed14b/README.md). | No repository licence was found at the pinned [tree](https://github.com/raphaelaleixo/Codewords/tree/2f2cdd0a27be4663533c17d7f4eef1a6f00ed14b). The README credits Unsplash and Codrops resources, so its backgrounds, icons, social image, screenshots, and styling are excluded. | Clean-room flow metadata only. |
| SRC-25 | Recorded the narrow local privacy constraint of pass-the-device/private-key play from the [README](https://github.com/jthemphill/codenames/blob/0cde1ee877ac2d807b48043b8b56bcbdae7cf003/README.md). | The pinned [tree](https://github.com/jthemphill/codenames/tree/0cde1ee877ac2d807b48043b8b56bcbdae7cf003) has no licence. No safe visual asset candidate was found; no code or words are extracted. | Clean-room flow metadata only. |
| SRC-30 | Recorded generic configuration explanation, private information, and turn-record affordances from the [README](https://github.com/wahlstedt/codebook/blob/bda12263ff4e03130f5ce366c83f2a07afaeb3bc/README.md). | The pinned [tree](https://github.com/wahlstedt/codebook/tree/bda12263ff4e03130f5ce366c83f2a07afaeb3bc) has no licence. Its printable layouts, word lists, and Duet-specific presentation are not inputs. | Clean-room flow metadata only. |
| SRC-31 | Recorded setup, playing, end, and replay phases from the [README](https://github.com/egorfedorov/gamestol/blob/3a90e8edb3ab91a4587f129c64db8618f71af544/README.md). | The README says MIT, but the pinned [tree](https://github.com/egorfedorov/gamestol/tree/3a90e8edb3ab91a4587f129c64db8618f71af544) has no licence file. Its only simple candidate, `public/favicon.svg`, is a `GS` monogram, so it is source branding and excluded even for a demo. | Clean-room flow metadata only; declared licence is uncertain. |

## Extraction boundaries

- The JSON observations are project-authored factual metadata, not an external
  derivative asset. Every record names its source URL, immutable commit,
  original path, licence state, and intended demo use.
- No simple non-branded author-created visual asset was demonstrated by the
  inspected pins. The potential simple SVG from SRC-31 was inspected and
  rejected because it is the source's lettermark; this was not a conservative
  rejection based solely on the earlier assessment.
- The source-specific exclusions are retained in the visual manifest so a
  future contributor cannot mistake a public repository, a software licence,
  or a README link for permission to redistribute its visual media.

## Future-ticket awareness

1. A UI implementation ticket may consume the flow metadata only to write an
   original temporary interface. It should not deserialize it into game rules,
   copy source wording, or reproduce a source layout/trade dress.
2. A future picture/emoji ticket needs a new asset-level manifest before adding
   any pixels: asset identifier, creator, explicit licence/distribution right,
   required credit, content/moderation decision, and replacement plan for
   branded treatment.
3. A future demo-only asset proposal may be accepted when it is genuinely
   non-branded and author-created or separately licensed. It must still record
   its exact source path, immutable pin, licence evidence, and a demo-only or
   release-ready decision; do not infer permission from repository visibility.
4. A future room/Discord ticket can use the recorded generic lifecycle and
   privacy observations, but must make its own auth, transport, and data
   decisions rather than importing Firebase/Discord implementations from the
   references.
