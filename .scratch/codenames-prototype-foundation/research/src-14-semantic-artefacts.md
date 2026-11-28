# SRC-14: semantic artefacts and missing embedding

**Scope:** pinned inspection of
[`LenaFleischer/musical-chainsaw-NPL@1c7d0398fde7425fa5e17bdd03fabaf1b02645d0`](https://github.com/LenaFleischer/musical-chainsaw-NPL/tree/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0),
with a bounded later-ticket inventory of SRC-17 and SRC-26. This finding does
not revise the source register, ticket 02, or the integration worktree's
uncommitted assessment note.

## SRC-14 result

The pinned tree contains one concrete semantic input: a 400-string,
uppercase, English-looking card list at
[`codenames_default.txt`](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/codenames_default.txt)
(upstream blob `5dbb28b4519b4127c9042822d17d9dd983a4396a`). It is retained as
an LF-normalized evidence capture at
[`data/source-src14/codenames_default.txt`](../../../data/source-src14/codenames_default.txt):
400 distinct entries, 2,482 bytes, SHA-256
`f74d823c90279ff6c723ba9e12a0b2a7dfa9b07f0af2883a743d97d74c9e93ee`.
The accompanying [local manifest](../../../data/source-src14/README.md)
records the upstream 2,880-byte CRLF blob and the newline-only normalization.

The source [README](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/README.md)
calls this a Spymaster assignment. Its pinned tree has no licence, list
provenance, language/moderation statement, or model artefact. Thus the list
remains evidence only, consistent with ticket 02's rejected-as-input result.

The code expects a manually supplied root `model.txt`, but the pin has no such
file, URL, model identifier/version, checksum, corpus lineage, or licence.
[`HW3.py`](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/HW3.py)
reads half the header-declared vocabulary and uses 300-element vectors; the
separate [`load_embeddings.py`](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/load_embeddings.py)
defines the token/POS filtering. The manifest records that retrieval contract
instead of fabricating a replacement embedding.

## Later-source inventory

| Source | Concrete finding | Later-ticket pointer | Extraction decision |
| --- | --- | --- | --- |
| SRC-17 [`lukesrw/codenames-assistant@97e552e6e44e49852e72f1b19140bd60336e2a66`](https://github.com/lukesrw/codenames-assistant/tree/97e552e6e44e49852e72f1b19140bd60336e2a66) | GPL-3.0-or-later browser extension. Its [README](https://github.com/lukesrw/codenames-assistant/blob/97e552e6e44e49852e72f1b19140bd60336e2a66/README.md) and [script](https://github.com/lukesrw/codenames-assistant/blob/97e552e6e44e49852e72f1b19140bd60336e2a66/js/script.js) provide grouping/notes UI and make live Merriam-Webster/Wikipedia links. No fixed word catalogue, embedding, trained model, or semantic dataset is committed. | Study the clean-room product seam—classify visible cards, display notes, make outbound references explicit—not its code or data. | None: no in-repo semantic data; ticket 02 already limits it to reference-only. |
| SRC-26 [`allenai/codenames@b130fe49cdfb3474b7ba717f60adedc6eb059dd5`](https://github.com/allenai/codenames/tree/b130fe49cdfb3474b7ba717f60adedc6eb059dd5) | The tree has a 23,940,061-byte `data/au_embeddings.txt.gz`, game/train/evaluation files, and a 103,632-byte Gensim `codenames/gameplay/word2vec.dat`; its [embedding handler](https://github.com/allenai/codenames/blob/b130fe49cdfb3474b7ba717f60adedc6eb059dd5/codenames/embedding_handler.py) implements vector-similarity clue generation. The root has no licence; only nested gameplay code has an MIT file. | A later bot experiment must establish the embedding's ConceptNet lineage, version, terms, attribution, runtime compatibility, and board-quality evaluation before controlled retrieval. The WordNet clue giver is a method reference, not supplied WordNet data. | None: copying the large vector archive or opaque model would not cure unrecorded data licence/lineage. Exact path/blob/size are recorded for later retrieval. |

## Recommended follow-up

For a later semantic/bot ticket, select a model whose source, licence,
attribution, version/checksum, dimensionality, and training-data terms are
independently documented; pin it separately; then run a small recorded board
quality and safety evaluation. Keep that optional experiment separate from the
licensed deterministic catalogue work in ticket 10.
