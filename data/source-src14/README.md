# SRC-14 semantic artefact manifest

This directory is a provenance-preserving research capture, not an approved
runtime input. It records the useful semantic artefact committed to the pinned
source and the exact absence of the embedding file its code expects. The
current source assessment rejects SRC-14 as an input pending separate rights
and provenance review.

## Captured file

| Local path | Upstream immutable path | Git blob SHA-1 | Local SHA-256 | Content |
| --- | --- | --- | --- | --- |
| `codenames_default.txt` | [`codenames_default.txt`](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/codenames_default.txt) | `5dbb28b4519b4127c9042822d17d9dd983a4396a` | `f74d823c90279ff6c723ba9e12a0b2a7dfa9b07f0af2883a743d97d74c9e93ee` | 400 distinct uppercase English card strings; UTF-8, one string per LF-terminated line, 2,482 bytes. |

The upstream blob reports 2,880 bytes. This capture preserves all 400 strings
but normalizes Windows line endings to LF, so its Git blob and SHA-256 differ
from the upstream byte stream. The upstream Git blob hash, pinned path, string
count, and local SHA-256 make the normalization auditable.

## Pin and provenance

- Repository: [`LenaFleischer/musical-chainsaw-NPL`](https://github.com/LenaFleischer/musical-chainsaw-NPL)
- Immutable revision: [`1c7d0398fde7425fa5e17bdd03fabaf1b02645d0`](https://github.com/LenaFleischer/musical-chainsaw-NPL/tree/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0)
- The tree has the list, Python assignment code, and write-up, but no
  `LICENSE`, `COPYING`, model artefact, or model download script. The source
  [README](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/README.md)
  identifies a Spymaster assignment and links an assignment document; it does
  not state the list's origin, author, language/moderation policy, or reuse
  terms.
- Therefore the repository supplies no demonstrated redistribution or runtime
  permission for the list and does not establish its lineage. Retain it only
  as source evidence; do not ship it as a catalogue or claim it is an official
  Codenames list without an independent rights determination.

## Missing embedding: reproducible absence record

No embedding has been invented or substituted. At the pin, root
[`HW3.py`](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/HW3.py)
sets `filename = "model.txt"` and calls `load_embeddings(filename)`, but the
pinned tree contains no `model.txt` (or other embedding/model binary), URL,
checksum, model name/version, training corpus, or licence.

The only reproducible retrieval metadata is the loader contract in
[`load_embeddings.py`](https://github.com/LenaFleischer/musical-chainsaw-NPL/blob/1c7d0398fde7425fa5e17bdd03fabaf1b02645d0/load_embeddings.py)
and `HW3.py`:

1. A caller must manually provide a root-relative `model.txt`; no source code
   fetches it.
2. Its first whitespace-separated field must be an integer vocabulary size.
3. Each following row is a token plus float coordinates. The standalone loader
   uses the lower-cased prefix before `_`, excludes `:` tokens and `_PROPN`
   entries, and retains the remaining floats.
4. The assignment implementation reads only `int(vocabulary_size / 2)` rows
   and later constructs 300-element vectors, so a candidate must be validated
   as a compatible 300-dimensional source before evaluation.

This is insufficient to retrieve the referenced embedding: the model identity,
URL, version, checksum, distribution terms, and training-data lineage are all
unknown. A later semantic experiment must select and pin a separately licensed
model rather than treating this format description as a model provenance record.
