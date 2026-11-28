# 10: Package the approved initial word catalogue

**What to build:** The approved, provenance-labelled initial word catalogue becomes a validated prototype input. A host can create a reproducible word board from it using a seed, with sufficient variety for repeated early matches.

**Blocked by:** 05: Publish the approved prototype-input manifest; 09: Establish the browser-game foundation and deterministic match seam.

**Status:** ready-for-agent

- [ ] The prototype contains at least 100 usable words with source and language metadata preserved.
- [ ] Given the same catalogue, configuration, and seed, board generation returns the same valid board.
- [ ] Validation rejects duplicate, insufficient, or metadata-incomplete input before it can create a match.

## Source awareness

- The captured packs under `data/words/` and SRC-14's
  `data/source-src14/codenames_default.txt` are research evidence, not approved
  catalogue inputs. Use `Sources-assessment.md` and the preliminary manifest
  review when choosing a genuinely provenance-labelled catalogue. Semantic
  embeddings remain optional bot-experiment material, not a dependency here.
- The current approved demo route is the 250-word, project-authored English
  `data/words/en/demo.txt` recorded in `prototype-input-manifest.md`.
  `LoL_words.txt` and every captured external pack remain excluded until a
  later provenance and content-quality decision.
