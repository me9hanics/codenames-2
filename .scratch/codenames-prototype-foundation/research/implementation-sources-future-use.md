# Clean-room future use of implementation sources

Status: research finding, 2026-11-28.

This finding completes a forward-looking pass over the implementation, bot,
and adjacent game-host sources in the register. It supplements, rather than
changes, the existing [implementation assessment](../implementation-ui-source-assessment.md)
and [source register](../source-assessment-register.md). All named sources
remain **reference only**. The companion
[`data/reference-implementations`](../../../data/reference-implementations/)
files are researcher-authored fact matrices, not imported code or data.

## Decision

Use the sources only to sharpen a small set of already-planned seams:

- Tickets **09, 11, 14, and 15** need one authoritative match state and
  role-specific projections. The client must never receive hidden ownership
  merely because it is convenient to render or reconnect.
- Tickets **11, 14, and 15** need an explicit lifecycle: prepare membership
  and roles; play validated turns; reach a terminal, read-only result; then
  create a new match. This is a checklist, not borrowed command design.
- Tickets **10, 12, and 13** should record only approved configuration,
  catalogue/generation provenance, meaningful events, and outcome. Timers,
  accounts, statistics, AI lists, and media boards are intentionally deferred.
- Tickets **08 and 16** must keep Discord/platform identity, credentials, and
  membership transport in an adapter. Rules validation and hidden-information
  policy belong to the portable match core.

## Source-to-ticket findings

| Source | Exact later ticket(s) | Narrow clean-room lesson |
| --- | --- | --- |
| SRC-03 | 11, 12 | A local slice needs a comprehensible board → turn completion → result → new-match flow, with result and reset distinct. |
| SRC-06 | 08, 14, 16 | Treat lobby preparation, role selection, start, turn actions, and stop as lifecycle concerns; translate platform participants outside the rules core. |
| SRC-10 | 11, 14, 15 | Separate pre-game membership/preferences from the active-game interaction period. Reconnect policy must be designed independently. |
| SRC-18 | 12, 14, 15 | Model room status separately from match status; separately record optional settings and board-source provenance; do not inherit Firebase, accounts, stats, bots, or media modes. |
| SRC-21 | 09, 11, 14, 15 | A leader’s hidden board and an operative’s public board are separate projections; reports/accounts/TLS are out of scope. |
| SRC-23 | 09, 11, 14, 15 | Derive role projections from authoritative state, and validate which role may make the next move. Implement independently; do not borrow implementation, test cases, or rule wording. |
| SRC-24 | 11, 12 | Treat the public display and an authorised private device as distinct delivery contexts; do not use its visual design, Firebase, QR flow, translations, or credited assets. |
| SRC-25 | 11 | A pass-the-device local key is a privacy boundary that needs an explicit handoff policy, not a UI toggle that exposes a shared key. |
| SRC-27 | 08, 14, 15 | Room technology brings persistence, authentication, and transport concerns; preserve the match/room seam before choosing them. |
| SRC-30 | 12, 13 | Put concise help beside supported settings and keep private information out of the public view; its duet-specific content is not a baseline rule source. |
| SRC-31 | 09, 11, 12 | A lightweight demonstration can make setup, active play, and a result legible. It is useful for demo staging only—not authority, randomness, or visibility rules. |

### Primary-source basis

SRC-03 documents a local board whose visible path includes completing a turn,
displaying a terminal result, and beginning again. This supports only the
generic lifecycle checklist. [README](https://raw.githubusercontent.com/Pbatch/Codenames/4495585ef9a5770162ef5ff3e7c2f760e23ecb32/README.md)

SRC-06’s README exposes a channel-scoped configuration/join/role/start/play/
stop lifecycle and declares token/owner configuration; its committed licence
file is Apache-2.0 while the manifest claims ISC, a discrepancy that rules out
casual reuse. [README](https://raw.githubusercontent.com/volenslavchev/codenames-bot/6ac100aa13c00ced2b84981509a9e39cc0b085a5/README.md), [licence](https://raw.githubusercontent.com/volenslavchev/codenames-bot/6ac100aa13c00ced2b84981509a9e39cc0b085a5/LICENSE), [manifest](https://raw.githubusercontent.com/volenslavchev/codenames-bot/6ac100aa13c00ced2b84981509a9e39cc0b085a5/package.json)

SRC-10 explicitly divides its documented controls into pre-game and in-game
groups. [README](https://raw.githubusercontent.com/an-empty-string/codenames/1fbf6adf50eb889c3965acfc6ede853eb278c3ba/README.md)

SRC-18’s pinned types distinguish room preparation/role assignment/active/end
statuses from whose turn the game is in, and its room data includes optional
time settings and a word-list selector. That is evidence for concern
separation, not a schema to adopt. [Types](https://raw.githubusercontent.com/hbx-luv/codetango/f6164e8fedf16620743beb4d242c3326c2301d02/types.ts), [README](https://raw.githubusercontent.com/hbx-luv/codetango/f6164e8fedf16620743beb4d242c3326c2301d02/README.md), [GPL-3.0 licence](https://raw.githubusercontent.com/hbx-luv/codetango/f6164e8fedf16620743beb4d242c3326c2301d02/LICENSE)

SRC-21 states that leaders see card colour while team members act from clues;
SRC-23 has separate spymaster and operative states, with the operative board
derived as a censored view. [SRC-21 README](https://raw.githubusercontent.com/25-Knu-sysprog-17/codenames/07cafe00b74e738784dbf167903dc342f8781001/README.md), [SRC-23 state](https://raw.githubusercontent.com/asaf-kali/codenames/55b3c232ed478caa57383c14483422a42b1ebfb1/codenames/classic/state.py), [SRC-23 runner](https://raw.githubusercontent.com/asaf-kali/codenames/55b3c232ed478caa57383c14483422a42b1ebfb1/codenames/classic/runner.py)

SRC-24 documents a shared screen plus phones; SRC-25 documents a local key
shown only to leaders. [SRC-24 README](https://raw.githubusercontent.com/raphaelaleixo/Codewords/2f2cdd0a27be4663533c17d7f4eef1a6f00ed14b/README.md), [SRC-25 README](https://raw.githubusercontent.com/jthemphill/codenames/0cde1ee877ac2d807b48043b8b56bcbdae7cf003/README.md)

SRC-27 declares a server-side web/API, persistence, authentication, and
WebSocket dependency set—exactly the room-only concerns that must not leak
into the match core. [Backend manifest](https://raw.githubusercontent.com/gokulprathin8/codenames/02d24b03d54e359c47bc157fdff083963fb2d7d3/pyproject.toml), [frontend manifest](https://raw.githubusercontent.com/gokulprathin8/codenames/02d24b03d54e359c47bc157fdff083963fb2d7d3/frontend/package.json)

SRC-30 documents configurable output and private player pages; SRC-31 contains
an intentionally simple three-phase demo. The latter’s README says MIT, but
the assessment did not verify a root licence file, so it remains licence-unclear
and reference-only. [SRC-30 README](https://raw.githubusercontent.com/wahlstedt/codebook/bda12263ff4e03130f5ce366c83f2a07afaeb3bc/README.md), [SRC-31 README](https://raw.githubusercontent.com/egorfedorov/gamestol/3a90e8edb3ab91a4587f129c64db8618f71af544/README.md), [SRC-31 phase component](https://raw.githubusercontent.com/egorfedorov/gamestol/3a90e8edb3ab91a4587f129c64db8618f71af544/src/games/CodenamesGame.tsx)

## Remaining sources: retain or exclude

The bot/AI experiments SRC-01, SRC-02, SRC-05, and SRC-09 have no current
ticket in 08–16. Retain only this future research question: before any
post-M5 bot experiment, make candidate-clue generation reproducible and assess
corpus/model/API rights and clue safety. Their model/data dependencies make
them unsuitable for baseline integration. [SRC-01 README](https://raw.githubusercontent.com/dkirkby/CodeNames/8aabbec84ddb3e7b80118691316fe1263dda1300/README.md), [SRC-02 README](https://raw.githubusercontent.com/T60D/CodenamesAI/4216b83fdcdb244aa627d914e01597aec114d278/README.md), [SRC-05 README](https://raw.githubusercontent.com/rmorain/codenames-ai-client/87208cd0c95528c98a21ca316efe6c2bb2c05345/README.md), [SRC-09 README](https://raw.githubusercontent.com/haeinous/codenames/a7eb7653c6394e1d3614bd8a5f9dc43df4b9af4f/README.md)

SRC-07, SRC-13, and SRC-15 remain non-actionable because their pinned trees
do not establish a usable, licensed pattern. SRC-16 is explicitly an
answer-extraction/XSS-support tool and is excluded: it conflicts with private
role information by design. [SRC-16 README](https://raw.githubusercontent.com/zF4ke/hackcodes/372993bad3965af769ee87ea00dc7bcb540732b8/README.md)

SRC-19 remains temporary visual reference only; no ticket needs it as a
design input. SRC-32 has only a title README at its pin; SRC-33 is an unrelated
game mod; SRC-34 only links to a wiki. None provides a supportable game-design
lesson or data input. [SRC-32 README](https://raw.githubusercontent.com/TomMRiddle/TicTacToe-Codenames/75170e10b8809a1c63776db3e01fb0c27dcd007d/README.md), [SRC-33 README](https://raw.githubusercontent.com/lunarcleint/dustin-mod/35b38bf4361f56a78994d410f391c1e8522b88d1/README.md), [SRC-34 README](https://raw.githubusercontent.com/TasThiluna/Codenames/3df09717b642c0a49231e6f4447251d0d0358f03/README.md)

## Proposed awareness edits (not made)

- Add a short cross-link from issues 08, 09, 11, 12, 14, 15, and 16 to this
  finding when those tickets start; do not change their acceptance criteria.
- In the implementation assessment’s SRC-31 row, reconcile its “no licence”
  finding with the pinned README’s MIT assertion. Until a root licence file is
  verified, keep the operative decision as licence-unclear/reference-only.
- Record SRC-16 as rejected for the prototype’s threat model, not merely
  “awaiting follow-up,” because its stated purpose defeats private information.

## Verification

Every retained fact has an immutable revision and primary-file URL in
`data/reference-implementations/provenance-manifest.json`. The files contain
no source code, external word lists, screenshots, or branded/design assets.
