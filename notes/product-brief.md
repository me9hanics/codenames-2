# Product brief

Status: summary of the initial notes, 2026-11-28. This is a direction-setting
brief, not yet an approved implementation specification.

## Product intent

Build a playable, Codenames-inspired social word game that starts familiar and
can grow through clearly selectable variants. The long-term attraction is not
one novelty rule: it is a simple shared deduction game with many understandable
ways to change its content, board, information, and team structure.

The intended social home is Discord. Players in the same Discord server should
be able to enter the same match, while the game should remain usable as an
ordinary web game outside Discord.

## First playable outcome

A first playable version should provide:

- a word-based game with at least 100 available words;
- two teams and the conventional hidden-team-word / neutral / losing-card
  shape, unless a later rules decision deliberately changes it;
- a complete lobby-to-finished-match loop;
- match options that are visible before the game begins and readable during the
  game;
- a configuration path intended to support future language, hybrid-content,
  board, and rule options;
- a useful game event log that can eventually be exported; and
- a credible path to players joining a shared Discord-server game without
  making Discord the only supported surface.

`word2vec`-style relatedness scores are desired for content/map generation,
but are not a reason to delay a deterministic word-only playable game. A
database is not required for the first version.

## User experience direction

Match setup should explain options simply, for example through a nearby help
control. During play, a compact panel should show the active configuration and
allow a fuller explanation on demand. This makes variants discoverable without
requiring players to learn a separate rulebook before every match.

The early visual direction is deliberately close to familiar Codenames board
layouts for recognisability. Any borrowed or reference design used for rapid
prototyping must be isolated and clearly marked as temporary, then replaced
before a durable release.

## Near-term boundaries

The source notes explicitly place these outside the first playable goal:

- an AI spymaster;
- bots as team members or clue-givers;
- persistent accounts, rankings, or server statistics that require storage;
- a finished three-player system or complex asymmetric roles; and
- unvalidated experimental mechanics such as geometry pieces, clue stealing,
  or ticking-bomb rules.

They are retained as candidate extensions, not deleted.

## Product principles inferred from the notes

1. **Familiar before novel.** A conventional Codenames loop provides the
   shared language for testing an extension.
2. **Options must be legible.** Every selectable variant needs a short player
   explanation and a visible in-match summary.
3. **A match must be explainable afterwards.** Capture configuration, timed
   events, clues, selections, and outcome in an exportable log.
4. **Content and rules should vary independently.** A language or picture pack
   should not force a novel board rule, and a board variant should not require a
   particular content source.
5. **Playability comes before platform polish.** Discord integration is a key
   objective, but it should extend a working shared game rather than define the
   rules engine.

## Evidence

This summary is derived chiefly from
[`raw/main_goals.md`](raw/main_goals.md),
[`raw/ui_design.md`](raw/ui_design.md), and the prior exploratory guidance in
[`raw/ai_briefings.md`](raw/ai_briefings.md).
