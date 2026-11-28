# 19: Research related-word approaches and an implementation seam

**What to build:** An independent, evidence-backed comparison of ways to find
related words for future Codenames-shaped features: optional board-selection
profiles, semantic diversity checks, and a later spymaster/bot experiment.
The research starts from the retained Codenames/NLP sources but also examines
current primary sources outside that list. It recommends a small, replaceable
implementation seam and an evaluation plan; it does not add Word2Vec,
embeddings, an API, or semantic logic to the demo.

**Blocked by:** None (can start immediately).

**Status:** ready-for-agent

- [ ] The record compares at least: curated lexical/knowledge sources,
  static word vectors, multilingual dense embedders, managed embedding APIs,
  and language-model or hybrid approaches. For each, it records English and
  Hungarian coverage, provenance/licence/terms, cost and privacy model,
  reproducibility, runtime/deployment footprint, and the specific Codenames
  failure modes it creates (misleading associations, unsafe clues, leakage or
  unplayable boards).
- [ ] Existing sources are assessed as evidence rather than the solution set:
  SRC-01, 02, 04, 05, 08, 09, 12, 14, 15, 17 and 26 are followed back to their
  underlying model/data sources where relevant. The result also uses independent
  primary documentation and model/dataset cards; it never treats an upstream
  repository's code licence as a data or model licence.
- [ ] The proposed seam accepts a versioned, provenance-labelled catalogue and
  exposes deterministic, profile-labelled relatedness/selection results outside
  the authoritative match core. It states how the default seeded baseline stays
  unchanged, what is cached, what may call a network service, and which later
  implementation or evaluation ticket should consume the recommendation.
- [ ] The research includes a compact, game-specific evaluation design:
  English-first, later Hungarian and mixed-language cases; related/unrelated
  and deceptive-neighbour examples; semantic diversity of selected boards;
  clue safety/fairness; human review; and a criterion for rejecting an approach.

## Source awareness

- Begin with `research/embedding-options-and-storage.md`,
  `research/src-14-semantic-artefacts.md`, and
  `data/reference-implementations/provenance-manifest.json`, then extend beyond
  this repository's source list. SRC-14 supplies no recoverable embedding and
  SRC-26's archive remains licence/lineage-unresolved; neither is an experiment
  input. Ticket 18 is the consumer for any selected embedding comparison.
