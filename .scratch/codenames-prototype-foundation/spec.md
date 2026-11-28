# Codenames-inspired prototype foundation

Status: ready-for-agent

## Problem Statement

The project has a strong direction—a recognisable Codenames-style social game
that can grow into configurable variants and work naturally in Discord—but it
does not yet have a bounded prototype specification. Without one, the first
implementation could entangle game rules with a visual client, Discord details,
or unvetted data and assets. It would also be too easy to treat ideas from other
repositories as reusable before their licences, provenance, and prototype value
are understood.

The first build needs to establish a playable, word-based two-team match and a
safe, evidence-led way to discover what existing repositories can contribute to
an initial prototype: word packs, picture assets, UI/reference design,
generation approaches, and other reusable material.

## Solution

Create a browser-playable Codenames-inspired vertical slice with a standalone,
authoritative match rules core. The slice starts with a familiar word board,
private spymaster information, two teams, turn-based clues and selections, a
complete ending, and a simple restart path. It records the effective match
configuration and meaningful game events for later export.

Keep the browser UI, remote-room transport, and Discord integration outside the
rules core. This lets the first version be tested locally while retaining a
clear progression to a shared web room and then a Discord Activity.

In parallel, conduct a structured research pass over the candidate repositories
already listed by the project. Publish an inventory that says what each source
could provide, its licence/provenance, integration and attribution conditions,
and whether it is accepted, rejected, or needs follow-up. No external code,
words, images, or designs become prototype inputs merely because they are
listed.

## User Stories

1. As a host, I want to start a familiar word-based Codenames-style match, so that my group can play without learning a novel ruleset first.
2. As a player, I want to join one of two teams and know my role, so that I understand what information and actions are available to me.
3. As a spymaster, I want to see the hidden ownership map, so that I can give my team meaningful clues.
4. As an operative, I want to see only the public board and revealed outcomes, so that hidden information remains meaningful.
5. As a team, I want to give a clue and make selections in turns, so that the game retains the social deduction and association loop of Codenames.
6. As a player, I want valid and invalid actions to be clearly distinguished, so that a stale click or an out-of-turn action cannot silently corrupt a match.
7. As a player, I want the match to end consistently when its win or loss condition is met, so that the result is trusted by both teams.
8. As a host, I want a fresh playable match without rebuilding the application state, so that the group can immediately play again.
9. As a host, I want a sufficiently large initial word catalogue, so that repeated games do not immediately repeat the same board.
10. As a host, I want the chosen board and rule configuration visible before play begins, so that everyone understands the match they are joining.
11. As a player, I want a compact in-match summary and plain-language explanation of enabled settings, so that configurable modes do not require memorising a separate rulebook.
12. As a player, I want the selected words, board generation information, and relevant match events recorded, so that a completed match can later be understood or exported.
13. As a tester, I want a deterministic way to create a match from content and a seed, so that unexpected boards and outcomes can be reproduced.
14. As a future remote player, I want every action to be expressible as a validated match command, so that a room service can safely coordinate several clients.
15. As a future Discord participant, I want the game to remain playable outside Discord, so that Discord improves discovery and participation rather than becoming a rules dependency.
16. As a host, I want configuration to distinguish active options from future ideas, so that setup is clear and only supported variants can be selected.
17. As a game designer, I want content media and game rules to be separable, so that word, picture, emoji, and hybrid packs can evolve without rewriting the match loop.
18. As a researcher, I want every candidate repository assessed for concrete usable material, so that research produces decisions rather than a longer list of links.
19. As a maintainer, I want the provenance, licence, attribution needs, and integration risk recorded for each external candidate, so that the prototype can use material responsibly.
20. As a maintainer, I want to distinguish inspiration/reference design from code or assets approved for reuse, so that a temporary prototype shortcut does not become an undocumented dependency.
21. As a playtester, I want the first extension considered separately from the baseline match, so that its effect on enjoyment, fairness, and start-up friction can be observed.
22. As a future contributor, I want a small evidence-backed content research record, so that later data and asset decisions do not repeat discovery work.

## Implementation Decisions

- The first vertical slice is a word-based, two-team, Codenames-shaped match.
  It prioritises a complete lobby-to-finished-game loop over novel modes.
- The match rules are a pure, serializable domain core. They own creation from
  explicit inputs, legal command validation, state transitions, card
  revelation, turn progression, and match completion.
- The core exposes role-appropriate state projections. A spymaster projection
  may reveal the ownership map; an operative projection may not.
- UI, networking, Discord SDK use, and AI calls remain adapters around the
  core. They must not define separate rule behaviour or become sources of truth
  for a remotely shared match.
- A future room service is authoritative for remote matches: it accepts player
  commands, applies the same rules core, and distributes the resulting state.
  The initial local slice may run without that service.
- Each match carries its effective configuration, a content/map-generation
  profile, and a reproducible seed. Host defaults may later be sourced from
  YAML, but the core receives resolved configuration rather than reading YAML.
- The first log is a structured ordered record of domain events and the final
  configuration. It records match actions rather than raw UI interactions.
- The initial content catalogue must contain at least 100 usable words. Its
  source, licence, and language coverage are explicit metadata, not implicit
  knowledge in the UI.
- Configuration is additive and validated. The baseline game is always an
  available configuration; unsupported experimental modes cannot appear as
  selectable options.
- Map voting is the leading candidate for a first differentiating extension,
  but it remains a separately specified and playtested mode. It is not required
  for the baseline loop to be complete.
- Word/picture hybrids, semantic relatedness-based board generation, custom
  board compositions, multiple boards, three-player structures, special roles,
  blind picks, clue stealing, and geometry mechanics are future candidates.
- AI spymasters, bots, persistent accounts, rankings, durable statistics,
  matchmaking, and database-backed history are outside this prototype.
- Research covers the repositories named in the project's existing source list,
  plus directly relevant linked sources discovered while assessing them. For
  each source, record the exact source revision examined, category of possible
  contribution, licence, provenance, maintenance signal, prototype fit,
  security/integration concerns, attribution obligations, and decision.
- External material is classified as one of: reference only, approved for
  adaptation, approved as an input, rejected, or awaiting follow-up. Approval
  requires a compatible licence and clear provenance; copying code or assets
  requires a later explicit implementation decision.
- Technology selection is intentionally not finalised by this spec. The prior
  exploration makes a typed browser client and a WebSocket-capable service a
  plausible direction, but the implementation should validate the current
  Discord Activity and hosting requirements before committing to the adapter.

## Testing Decisions

- The primary and highest behavioural seam is the public match-command
  transition. Tests create a match with explicit content, seed, configuration,
  and players; submit commands; and assert the resulting role-appropriate state
  and event log. Tests do not inspect reducer internals, UI components, or
  transport implementation.
- The core must have examples covering match creation, role visibility, legal
  turn progression, rejected commands, each reveal outcome, normal victory,
  immediate-loss outcome, deterministic board generation, and restart/new-match
  behaviour.
- Invariants should be checked over generated command sequences where practical:
  a revealed card never becomes hidden, an operative view never exposes the
  ownership map, terminal matches accept no further gameplay commands, and an
  event log reproduces the observed meaningful progression.
- A thin end-to-end acceptance test is appropriate once the browser UI exists:
  a group can enter a local match, complete a short known game, view the result,
  and start another. It verifies the user-visible loop rather than component
  structure.
- Remote-room and Discord integration tests are deferred until those adapters
  exist. Their contract tests must reuse the core behaviours rather than
  duplicate rule scenarios per adapter.
- Research completion is reviewed against a structured inventory: every
  candidate has a source, a category decision, and the required licence and
  provenance evidence. It is not measured by how many repositories are found.
- There is no existing implementation test suite to reuse. The new tests
  establish the precedent that game behaviour is tested through the match
  command seam.

## Out of Scope

- Production Discord Activity deployment, public discovery, payments, and
  permanent hosting.
- AI clue generation or an AI spymaster.
- Bots, persistent player identities, statistics, leaderboards, matchmaking,
  and database-backed storage.
- Final visual identity, a production asset library, or copying an existing
  game's visual design.
- Implementing picture, emoji, multilingual, multi-board, three-player,
  dynamic-alliance, hidden-role, betting, blind-pick, clue-stealing, ticking
  bomb, or geometry modes.
- Declaring a third-party repository, word list, image source, or UI design
  reusable before the research record supports that conclusion.

## Further Notes

The repository currently contains planning notes only; it has no game code,
glossary, ADRs, or test suite. The existing raw notes are evidence and idea
sources, not a product specification. The research work should begin with the
candidate repository list already captured by the project and should update the
planning material with findings before external material is introduced.
