# 02: Assess word, language, and semantic-data candidates

**What to build:** An evidence-backed assessment of the registered candidates that may supply a word catalogue, language coverage, word/picture metadata, or semantic-relatedness approach. The result identifies which inputs may support the initial word-based game and which cannot be used without more evidence.

**Blocked by:** 01: Create the external-source assessment register.

**Status:** ready-for-human

- [x] Every candidate in the assigned category has a recorded revision, licence and upstream-provenance finding.
- [x] The assessment records language coverage, sensitive-content handling, deduplication considerations, and any attribution or distribution condition.
- [x] Semantic-relatedness material is judged separately from the initial deterministic word catalogue and is not allowed to delay it.

## Answer

All eight word/semantic-data candidates in the source register were checked at
their pinned revisions. The evidence and decisions are recorded in the
[ticket-02 assessment](../source-assessment-register.md#ticket-02-assessment-word-language-and-semantic-data).

No candidate is approved as an initial word or semantic-data input. The
deterministic initial catalogue needs a separate, explicitly licensed source
with documented provenance and a content-review policy. Semantic relatedness
is optional experimental work, subject to its own model/data licence, version
pin, attribution, runtime, and small repeatable board-quality evaluation; it
does not delay the catalogue.

TDD is inapplicable: this ticket changes no application behaviour or public
code seam. Its verifiable outputs are source links, pinned-revision findings,
and the register decisions above, so no invented tests were added.

## Comments

- 2026-11-28: Assessed SRC-04, SRC-08, SRC-11, SRC-12, SRC-14, SRC-17,
  SRC-20, and SRC-26 from their pinned public commits. `notes/raw/gh_sources.md`,
  named by the register as the historical intake list, is absent from this
  checkout; no extra provenance was inferred from it.
