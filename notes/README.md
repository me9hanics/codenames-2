# Codenames 2 notes

Status: initial discovery, 2026-11-28. There is no implementation in this
checkout yet. The documents here organize the current product material without
turning proposals into commitments.

## Reading order

| Document | Use it for |
| --- | --- |
| [Product brief](product-brief.md) | The intended first playable product, constraints, and explicit near-term exclusions. |
| [Game design catalogue](game-design-catalogue.md) | Separating the recognisable Codenames core from extension ideas. |
| [Technical direction](technical-direction.md) | Boundaries that keep a browser game and Discord Activity option open. |
| [Open questions and research](open-questions-and-research.md) | Decisions and evidence still needed before a build backlog is written. |
| [`raw/`](raw/) | Original notes and collected leads. It is source material, not a specification. |

## How to maintain these notes

- Keep `raw/` as an archive of the original thinking. Add a dated raw note
  instead of silently rewriting an earlier one.
- Record a settled product or technical decision in the focused document that
  owns it, including the date and reason if the decision is non-obvious.
- Treat ideas in the catalogue as candidates until they have a concise rule,
  a playtest purpose, and a place in the future backlog.
- When implementation begins, add a small ordered task set with dependencies,
  acceptance criteria, and a definition of the playable vertical slice. Do not
  make the backlog the only record of a design decision.

## Source map

| Raw source | What it contributes |
| --- | --- |
| [`main_goals.md`](raw/main_goals.md) | Product goal, constraints, UI intent, and several modes. |
| [`ideas_en.md`](raw/ideas_en.md) and [`ideas.md`](raw/ideas.md) | English/Hungarian idea catalogue; these substantially overlap. |
| [`ui_design.md`](raw/ui_design.md) | Initial UI direction. |
| [`ai_briefings.md`](raw/ai_briefings.md) | Prior architecture and Discord exploration; treat recommendations as provisional. |
| [`gh_sources.md`](raw/gh_sources.md) | Unvetted implementation and inspiration leads. |
| [`todo.md`](raw/todo.md) | A placeholder only at this point. |
