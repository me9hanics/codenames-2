# Game design catalogue

Status: organised from the initial idea notes, 2026-11-28. Entries are
candidate directions, not commitments or balanced rules.

## Baseline to preserve

The recognisable baseline is a shared board of cards, two opposing teams,
private spymaster information, constrained clues, operative selections, turn
order, and a win/loss condition. It is the control case for all early playtests.

Before a variant is built, specify four things: what players know, what action
changes, how it ends, and why it creates a different decision rather than more
bookkeeping.

## Candidate extension families

| Family | Candidate ideas | Design question to answer first |
| --- | --- | --- |
| Content and presentation | Multiple languages; word/picture hybrid; emoji or drawings; themed packs; associative, random, or relatedness-based boards. | How is content licensed, classified, and made comprehensible to every player in the room? |
| Board and victory structure | Configurable rectangular boards; custom team/neutral/losing-card counts; multiple boards; best-of-three or points across boards; spatial/tetris-like information mechanics. | Is the board change still readable at a glance, and can the normal turn loop remain intact? |
| Clue and selection rules | Spymaster marks intended cards, including strong/weak intent; target-only scoring; random forbidden/required clue counts; mandatory minimum selections. | Does it reward clearer communication without reducing operatives to executing instructions? |
| Hidden-information choices | Blind/previous picks; betting that a card is not yours; delayed revelation; rewards for correctly identifying enemy cards. | What information is revealed to whom and when, and can either side exploit timing ambiguities? |
| Setup and shared agency | Pre-game operative votes to replace cards; spymaster map shuffling for balance; map-generation styles. | Can it finish quickly and prevent one participant from blocking the start? |
| Roles and team shapes | Three-player or three-colour modes; changing alliances; intermediary player; chameleon/uncertain-loyalty roles. | What is each participant's objective each turn, especially when alliances change? |
| Cross-game inspirations | Tic-tac-toe, crossword, Minecraft/content themes, WordChess/NumberChess, hidden-rule games. | Is this still a Codenames mode, or a separate game that only shares components? |

## Promising early experiments

These candidates are comparatively self-contained and align with the stated
first goals. They are not yet scheduled:

1. **Map vote before readiness.** Operatives have a brief, bounded window to
   replace a small number of undesirable cards before the game starts.
2. **Configurable board composition.** Let a host choose the grid dimensions
   and red/blue/neutral/losing-card counts, subject to validation.
3. **Content generation profiles.** Compare random boards with topic-clustered
   or relatedness-informed boards, while recording the generation method in the
   game log.
4. **Word/picture hybrid boards.** Treat card media as content-pack data so the
   core rules do not need to distinguish word cards from picture cards.

The map-vote idea is the only extension called out as especially certain in the
initial goals. It is still worth validating against start-up friction and
spymaster fairness before it becomes the first feature task.

## Ideas needing a design brief before coding

The following have unresolved rule or incentive gaps in the source notes:

- betting/not-ours and delayed-revelation choices;
- clue stealing or trading;
- blind picks;
- extra roles and uncertain team affiliation;
- three-player/dynamic-alliance modes;
- geometry and tetris-like pieces; and
- ticking-bomb mechanics.

For each, write a one-page mode brief before implementation: objective,
participants, setup, turn sequence, private information, state transitions,
win/lose conditions, UI implications, abuse cases, and one playtest question.

## Source notes

This catalogue consolidates the overlapping
[`raw/ideas_en.md`](raw/ideas_en.md) and
[`raw/ideas.md`](raw/ideas.md), with priorities and UI constraints from
[`raw/main_goals.md`](raw/main_goals.md).
