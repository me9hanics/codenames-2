# Open questions and research

Status: initial decision register, 2026-11-28. None of these questions should
be silently answered by implementation work.

## Decisions needed before a build backlog

| Topic | Question | Why it affects early work |
| --- | --- | --- |
| Baseline rules | Which Codenames rule set and card counts define the first playable match? | Determines state model, end conditions, and test cases. |
| Scope | Does the first milestone include local hot-seat, remote browser rooms, Discord Activity, or only a progression between them? | Determines whether a room service is part of the initial vertical slice. |
| First extension | Is map voting the first novel mode, and what exact fairness/timing rules apply? | Keeps the backlog focused on one demonstrable differentiator. |
| Content | Which initial languages and word packs are allowed, and who can distribute them? | Licensing, moderation, and generation depend on it. |
| Relatedness data | Is semantic relatedness needed in the first release; if so, which embedding/data source and license are acceptable? | Affects bundle size, runtime cost, and offline behaviour. |
| Visual assets | Are pictures/emoji initial content or a later pack type? What licences and safety review apply? | Prevents an unbounded asset/search project. |
| Configuration | Which options are host-selectable at launch, and which are merely future configuration hooks? | Avoids exposing unfinished rules in setup UI. |
| Logs and privacy | Who may export a log, which player identity is recorded, and how long do active-room logs live? | Needed before Discord identity or persistence is added. |
| Platform | What is the target Discord experience and hosting budget for a private test? | Validates authentication, URL mapping, and room lifecycle assumptions. |

## Research tracks

### Content and semantic maps

Research word-list sources, licences, language coverage, sensitive-word
handling, deduplication, and suitable relatedness data. Evaluate map quality
with a small repeatable sample rather than assuming embedding similarity creates
good Codenames boards.

### Discord feasibility

Verify current official Activity requirements, testing workflow, URL mappings,
participant identity, networking restrictions, and any free-tier hosting limits.
The existing Discord text is a useful starting lead but must be checked when
this work starts because platform requirements change.

### Reference implementations

[`raw/gh_sources.md`](raw/gh_sources.md) contains candidate repositories for
ideas, word packs, UI patterns, and AI experiments. Each must be assessed for
licence, activity, provenance, security, and fit before copying code or assets.
The list is not an endorsement and no repository has been imported.

### Playtesting

Define a short test protocol for the baseline and each extension: player count,
mode/configuration, objective observations, feedback questions, outcome, and
rule ambiguities. Collecting this early is more valuable than tracking win rates
without context.

## Working assumptions to revisit

- A database is unnecessary for the first playable version.
- An AI spymaster is deferred.
- The game should work outside Discord as well as within it.
- Configuration and logging should be designed in early, even if only a few
  settings are initially active.

These are current intent statements from the source notes, not irreversible
technical decisions.

## Sources

[`raw/main_goals.md`](raw/main_goals.md),
[`raw/gh_sources.md`](raw/gh_sources.md), and
[`raw/ai_briefings.md`](raw/ai_briefings.md).
