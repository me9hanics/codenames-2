# Technical direction

Status: provisional architecture record, 2026-11-28. The repository contains
no code yet. These boundaries preserve the stated goals; they do not select a
framework or prove feasibility.

## Architectural outcome to protect

The game rules should be independently testable and independent of rendering,
network transport, Discord, and AI services. The same match model should be
able to power a local browser game first, a room-based multiplayer web game
next, and a Discord Activity later.

```text
game rules + state transitions
        │
        ├── content/map generation
        ├── browser UI
        ├── room/transport service
        ├── Discord platform adapter
        └── game-log export
```

This is a boundary diagram, not a directory layout. No modules exist yet.

## Responsibilities

| Area | Owns | Must not own |
| --- | --- | --- |
| Rules core | Valid moves, turn changes, card revelation, win/loss evaluation, serializable match state. | UI events, Discord SDK calls, sockets, or API keys. |
| Content and map generation | Card packs, language/media metadata, deterministic seed/generation profile, board composition. | Match authorization or rendering details. |
| Client UI | Lobby, option help, board rendering, role-appropriate views, interaction feedback. | Authoritative validation for remote matches. |
| Room service | Membership, authoritative command validation, state broadcast, reconnect/disconnect policy. | Rule definitions duplicated from the core. |
| Platform adapter | Current user/participants, invites or sharing, platform-specific lifecycle. | Game-rule branches. |
| Log/export | Configuration and ordered meaningful events, with timestamps where relevant. | Reconstructing intent from UI-only state. |

## State and configuration principles

- Use a serializable match state and explicit player commands. This supports
  repeatable tests, room synchronization, and replay/log export.
- Store a match's effective configuration with the match. Later YAML-backed
  host defaults may produce that configuration, but YAML parsing must not be a
  runtime dependency of the rules themselves.
- Make a random seed and content/map-generation profile part of the match
  record. This permits reproducing surprising games without a database.
- Log domain events such as `match_started`, `clue_given`, `card_selected`,
  `turn_ended`, and `match_finished`, rather than raw clicks alone.
- Treat visibility as a first-class concern: a spymaster and operative receive
  different projections of the same authoritative state.

## Multiplayer and Discord direction

Discord Activities are a web-app target, not the source of game
synchronization. A multi-client match needs an authoritative room owner that
validates commands and distributes new state. For a first local vertical slice,
that owner can be in the browser; for remote play it should be a small service.

Keep Discord calls behind a narrow platform-facing layer. A normal browser
implementation can supply local user/room behaviour, while a Discord
implementation obtains participant context and invokes invites or sharing.
This preserves ordinary web play and limits Discord-specific code.

The raw briefing suggests TypeScript, a browser UI, and a WebSocket-capable
service as a practical route. That is a lead to validate against current Discord
documentation and hosting constraints before it is adopted.

## Persistence stance

The first game should be playable without a database. In-memory active rooms
and downloadable logs are sufficient for an early prototype. Persistent
server/player statistics, accounts, durable matchmaking, and long-lived match
history are later requirements that need an explicit storage and privacy
decision.

## Source notes

The product constraints are from [`raw/main_goals.md`](raw/main_goals.md). The
adapter/core split and web/Discord route summarize prior exploration in
[`raw/ai_briefings.md`](raw/ai_briefings.md); that briefing is not a verified
technical authority.
