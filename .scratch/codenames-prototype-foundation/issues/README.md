# Codenames-inspired prototype foundation — ticket index

Status: approved implementation backlog, 2026-11-28.

The feature specification remains the product source of truth. This index groups
the independently runnable tickets into milestones; each numbered Markdown file
is the tracker record for one ticket. Work the dependency frontier rather than
starting a later milestone early.

## M0 — Source evidence

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 01 | [Create the external-source assessment register](01-external-source-assessment-register.md) | — | ready-for-agent |
| 02 | [Assess word, language, and semantic-data candidates](02-assess-word-and-semantic-data.md) | 01 | ready-for-agent |
| 03 | [Assess implementation and UI-reference candidates](03-assess-code-and-ui-references.md) | 01 | ready-for-agent |
| 04 | [Assess picture, emoji, and visual-reference candidates](04-assess-visual-references.md) | 01 | ready-for-agent |
| 05 | [Publish the approved prototype-input manifest](05-approved-prototype-input-manifest.md) | 02, 03, 04 | ready-for-agent |

## M1 — Product and platform decisions

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 06 | [Freeze the conventional baseline and active configuration](06-freeze-baseline-and-active-configuration.md) | — | ready-for-human |
| 07 | [Specify map voting and its playtest protocol](07-specify-map-voting-and-playtest.md) | 06 | ready-for-human |
| 08 | [Choose the prototype stack and verify Discord Activity feasibility](08-choose-stack-and-verify-discord.md) | — | ready-for-human |

## M2 — Local playable baseline

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 09 | [Establish the browser-game foundation and deterministic match seam](09-browser-foundation-and-match-seam.md) | 06, 08 | ready-for-agent |
| 10 | [Package the approved initial word catalogue](10-package-initial-word-catalogue.md) | 05, 09 | ready-for-agent |
| 11 | [Deliver a complete local baseline match](11-complete-local-baseline-match.md) | 06, 09, 10 | ready-for-agent |
| 12 | [Make configuration and match history explainable](12-explain-configuration-and-history.md) | 11 | ready-for-agent |
| 17 | [Refine the original demo UI and preserve a card-media seam](17-refine-demo-ui-and-card-media-seam.md) | 12 | ready-for-agent |

## M2.5 — Optional semantic content experiment

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 19 | [Research related-word approaches and an implementation seam](19-research-related-word-approaches-and-implementation-seam.md) | — | ready-for-agent |
| 18 | [Evaluate multilingual embeddings for optional semantic board selection](18-evaluate-multilingual-embeddings-for-semantic-selection.md) | 10, 19 | ready-for-human |

## M3 — First differentiating mode

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 13 | [Deliver map voting as a local supported option](13-local-map-voting-option.md) | 07, 12 | ready-for-agent |

## M4 — Shared browser play

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 14 | [Deliver authoritative browser rooms](14-authoritative-browser-rooms.md) | 08, 12 | ready-for-agent |
| 15 | [Handle room join, reconnect, and completed-match visibility](15-room-reconnect-and-completion.md) | 14 | ready-for-agent |

## M5 — Discord private prototype

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 16 | [Run the game as a Discord Activity in a private test server](16-discord-private-test-server.md) | 08, 15 | ready-for-human |

## M6 — Catalogue quality hardening

| ID | Ticket | Depends on | Status |
| --- | --- | --- | --- |
| 20 | [Review catalogue sensitivity and normalization](20-review-catalogue-sensitivity-and-normalization.md) | 10 | ready-for-human |

## Frontier

Tickets 01, 06, and 08 have no blockers. Tickets 06 and 08 are deliberately
human-owned decisions; ticket 01 is the first agent-ready ticket.
