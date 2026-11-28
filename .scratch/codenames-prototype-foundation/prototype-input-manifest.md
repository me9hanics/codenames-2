# Approved prototype-input manifest

Status: approved for the local word-demo route, 2026-11-28. This manifest
defines the external-input boundary for the prototype. It does not approve
source-repository code, models, images, visual identity, word packs, or data
other than the project-authored demo catalogue below.

## Approved demo catalogue

| Input | Path | Language | Recorded provenance | Integrity | Permitted use |
| --- | --- | --- | --- | --- | --- |
| Project-authored demo catalogue | `data/words/en/demo.txt` | English (`en`) | Created and supplied by the project maintainer for this demo on 2026-11-28; it is not represented as a third-party or official game word list. | 250 non-empty, distinct entries; LF-normalized SHA-256 `0d32a7287c8e841e159e6c60b080f753239e8a770916f7452ce340ae900f546f` | Deterministic local-demo boards only. |

`data/words/en/LoL_words.txt` contains 137 distinct entries (LF-normalized
SHA-256 `c991728dc4543b5fcd4dcb2312aaac3222fc2436724d072ce6394fcabd678ac6`)
but remains retained research material, not catalogue input, until ticket 20
records its provenance and content-quality review.

## Explicitly absent or deferred inputs

- **Semantic relatedness:** absent from the demo. No embedder, Word2Vec model,
  vector archive, API, or semantic board-selection profile is included.
  Tickets 19 and 18 own independent research and any later evaluation.
- **Picture, emoji, and visual assets:** absent from the demo. Ticket 17 may
  add project-created media through a UI/content seam later; it does not clear
  any referenced source asset for use.
- **External word packs and source data:** absent from the demo. The captured
  files under `data/words/` are research evidence only and must not become
  catalogue input without a later provenance and quality decision.

## Registered-source disposition

Every registered source has a final decision for this initial manifest: it is
**not approved as a prototype input**. No source is implicitly cleared merely
because it was inspected, public, simple, or useful as a reference.

| Registered IDs | Initial-manifest decision | Future route, if any |
| --- | --- | --- |
| SRC-01, SRC-02, SRC-03, SRC-05, SRC-06, SRC-07, SRC-09, SRC-10, SRC-13, SRC-15, SRC-16, SRC-18, SRC-19, SRC-21, SRC-23, SRC-24, SRC-25, SRC-27, SRC-30, SRC-31, SRC-32, SRC-33, SRC-34 | No code, commands, design, media, or data enters the demo. These are reference-only or non-actionable implementation/game-design records. | Tickets 17 and 19 may use the project-authored reference notes only; any source reuse needs a separate approval. |
| SRC-04, SRC-08, SRC-11, SRC-12, SRC-14, SRC-17, SRC-20, SRC-26 | No word list, embedding, model, corpus, or semantic data enters the demo. | Ticket 19 researches choices independently; ticket 18 evaluates only a separately approved candidate. |
| SRC-22, SRC-28, SRC-29 | No images, picture cards, fonts, templates, screenshots, branding, or generated assets enter the demo. | Ticket 17 may take high-level original-design inspiration; a later asset decision needs creator, licence, attribution, moderation, and replacement metadata. |

## Content-quality boundary

The approved demo catalogue has not yet received a release-grade review for
sensitive terms, duplication beyond the exact count above, inflections,
spelling variants, or language coverage. Ticket 20 owns that policy and review
before a catalogue is promoted beyond the demo route.

## Required notices

No third-party material is approved as an input, so this demo manifest carries
no third-party attribution notice. Future approved inputs must add their source,
immutable revision or authored release, licence/distribution evidence, required
credit, language metadata, and content-review record here before use.
