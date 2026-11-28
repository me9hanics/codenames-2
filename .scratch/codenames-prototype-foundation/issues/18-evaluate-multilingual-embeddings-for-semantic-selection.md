# 18: Evaluate multilingual embeddings for optional semantic board selection

**What to build:** Run a small, reproducible English-first evaluation of
multilingual embeddings for future board-selection profiles and later bot
research. The experiment compares a pinned local multilingual candidate with a
managed or static baseline, records the real quality/cost/licence tradeoff,
and decides whether an opt-in semantic profile is worth a later playtest. It
does not alter the approved catalogue, default seeded board generation, or
match rules.

**Blocked by:** 10: Package the approved initial word catalogue; 19: Research
related-word approaches and an implementation seam.

**Status:** ready-for-human

- [ ] A human selects the candidate models and approves their licence, terms,
  attribution, local-download or API-cost policy, and English/Hungarian scope.
  The experiment compares a pinned local multilingual model with one managed
  or static baseline using the same catalogue-shaped inputs; vector dimension
  alone is not a selection criterion.
- [ ] Every run records a reproducibility manifest: catalogue revision and
  language tags, text normalization, model/provider version and rights,
  runtime/prompt settings, vector dtype/dimension/normalization/hash, and
  ranking/evaluation inputs and outcomes. The first comparison uses normalized
  float32 vectors and exact ranking; it stores the small catalogue-vector cache
  rather than shipping a model in the browser.
- [ ] A recorded rubric tests English and, once a Hungarian catalogue exists,
  Hungarian/mixed-language associations, misleading near-neighbours,
  diversity, safety and game-specific board quality. The outcome either keeps
  semantic selection deferred or specifies a separately labelled opt-in
  profile with deterministic seed behaviour; the baseline random profile stays
  unchanged pending a later adoption decision.

## Source awareness

- Read `research/embedding-options-and-storage.md` before choosing a model.
  `data/source-src14/` is evidence capture only: SRC-14 references a missing,
  unattributable embedding. SRC-26's large embedding archive also remains
  unselected until its lineage and rights are independently established.
