# Embedding options and storage for a later bilingual semantic experiment

**Checked:** 2026-11-28
**Scope:** a 1,000- or 2,000-entry English/Hungarian catalogue for an optional
semantic-board-selection or bot experiment. This is not approval to add an
embedding to ticket 10's catalogue or to change the deterministic baseline.

## Existing evidence and boundary

Ticket 10 requires a provenance-labelled catalogue and deterministic board
generation; it says embeddings are optional bot-experiment material, not a
dependency. The foundation specification likewise lists semantic
relatedness-based board generation as a future candidate, not part of the
baseline. [Ticket 10](../issues/10-package-initial-word-catalogue.md) and
[the foundation specification](../spec.md) therefore control the rollout.

This also preserves the conclusion of
[SRC-14/SRC-26 research](src-14-semantic-artefacts.md): SRC-14 did not supply
a documented embedding and SRC-26's ConceptNet-derived archive has unresolved
lineage/licensing. Neither is an experiment input.

**Non-negotiable:** semantic selection must remain an adapter experiment. It
must not affect the approved catalogue, the deterministic seed-to-board
function, or the default match configuration until a recorded evaluation has
shown that it improves the intended experience and its safety/fairness tradeoff
is accepted.

## Raw vector storage is not the constraint

The table is raw contiguous vector payload only, in binary MiB
(`entries × dimensions × bytes-per-value / 2^20`), rounded to two decimals.
It deliberately excludes item IDs/text, a vector-index structure, compression
metadata, JSON/base64 expansion, and application overhead.

| Dimensions | 1,000 float32 | 1,000 float16 | 1,000 int8 | 2,000 float32 | 2,000 float16 | 2,000 int8 |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 300 | 1.14 MiB | 0.57 MiB | 0.29 MiB | 2.29 MiB | 1.14 MiB | 0.57 MiB |
| 768 | 2.93 MiB | 1.46 MiB | 0.73 MiB | 5.86 MiB | 2.93 MiB | 1.46 MiB |
| 1,024 | 3.91 MiB | 1.95 MiB | 0.98 MiB | 7.81 MiB | 3.91 MiB | 1.95 MiB |
| 1,536 | 5.86 MiB | 2.93 MiB | 1.46 MiB | 11.72 MiB | 5.86 MiB | 2.93 MiB |
| 3,072 | 11.72 MiB | 5.86 MiB | 2.93 MiB | 23.44 MiB | 11.72 MiB | 5.86 MiB |

For this catalogue size, retain normalized **float32** vectors for the first
quality evaluation and use exact cosine/dot-product ranking; no ANN index is
necessary. Float16 halves payload but needs an explicitly tested conversion and
similarity path. Int8 needs the quantization scheme plus calibration/scales and
zero-points; the Sentence Transformers documentation recommends calibration
for int8/uint8 quantization and gives no generic accuracy guarantee for this
catalogue. [Sentence Transformers quantization API](https://www.sbert.net/docs/package_reference/util/quantization.html)
Only introduce either after comparison with the float32 evaluation result.

## Dimensions do not establish SOTA

Dimension counts are storage/compute widths, not quality rankings. For example,
OpenAI's v3 defaults are 1,536 (`text-embedding-3-small`) and 3,072
(`text-embedding-3-large`), but the provider supports requested shorter output
dimensions and reports a 256-dimensional `3-large` result outperforming a
full 1,536-dimensional `ada-002` result on MTEB. That is evidence that width
alone cannot select a model across model families; it is not evidence of
quality for Codenames boards. [OpenAI embedding guide](https://developers.openai.com/api/docs/guides/embeddings)

Use a pinned bilingual, catalogue-shaped evaluation instead: human-rated
related/unrelated word pairs, mixed-language pairs, misleading-but-near
neighbours, morphology/diacritics cases, and representative board sets. Record
ranking quality and the game-specific bad associations, not only a generic
benchmark score. No primary source examined here publishes a Hungarian
Codenames-board evaluation, so no model can honestly be called SOTA for this
use case.

## Current viable options

| Option | Relevant documented properties | Prototype reading |
| --- | --- | --- |
| Hosted: `text-embedding-3-small` / `text-embedding-3-large` | Defaults are 1,536 / 3,072 dimensions; v3 supports `dimensions`. The provider describes the v3 models as having higher multilingual performance; it describes `3-large` as its most capable model for English and non-English tasks. [Embedding guide](https://developers.openai.com/api/docs/guides/embeddings), [3-large model page](https://developers.openai.com/api/docs/models/text-embedding-3-large) | Fastest managed comparison; `3-small` at a declared dimension is the cost-conscious hosted candidate. Hosted aliases do not provide the experiment with an independently frozen weight revision, so retain every returned vector and complete request record. |
| Local dense retrieval: `intfloat/multilingual-e5-small` / `multilingual-e5-large` | The E5 family model cards use the XLM-R language set; the large card documents 1,024 dimensions, support for 100 XLM-R languages, retrieval prefixes (`query: ` / `passage: `) even for non-English text, and an MIT licence. The underlying XLM-R documentation identifies a 100-language multilingual model. [E5-large card](https://huggingface.co/intfloat/multilingual-e5-large), [XLM-R card](https://huggingface.co/FacebookAI/xlm-roberta-large) | Best reproducibility/privacy candidate once a specific Hub revision and all artefact hashes are pinned. Compare the smaller local E5 first if available CPU/RAM is the constraint; select the width from the bilingual evaluation, not the advertised size. Hungarian is in the XLM-R language set, but that is support coverage—not a measured Hungarian quality claim. |
| Local dense retrieval: `BAAI/bge-m3` | Model card: MIT, 1,024-dimensional dense vectors, 100+ languages, plus sparse and multi-vector modes. [BGE-M3 model card](https://huggingface.co/BAAI/bge-m3) | A capable broader retrieval candidate, but dense-only mode is sufficient here. Its hybrid/multi-vector features add implementation surface without a demonstrated board-quality benefit. |
| Static vectors: fastText | Official Common-Crawl/Wikipedia vectors cover 157 languages, include English and Hungarian downloads, are 300-dimensional CBOW word vectors, and are CC BY-SA 3.0. The aligned-vector release explicitly covers English and Hungarian. [fastText crawl vectors](https://fasttext.cc/docs/en/crawl-vectors.html), [aligned vectors](https://fasttext.cc/docs/en/aligned-vectors.html) | A no-service lexical/subword baseline, not the primary semantic choice: it is word-level rather than a trained sentence/retrieval encoder. If used, evaluate language-specific versus aligned EN/HU spaces and comply with CC BY-SA attribution/share-alike terms. |

The 768-dimensional multilingual MPNet and 768-dimensional LaBSE families are
reasonable comparison candidates, but a dimension match is not a selection
criterion. Sentence Transformers documents that its multilingual models place
50+ languages (including `en` and `hu`) in a shared vector space, while warning
that LaBSE is weaker for non-translation sentence-pair similarity. [Sentence
Transformers multilingual models](https://www.sbert.net/docs/sentence_transformer/pretrained_models.html)

## Recommendation: staged and prototype-safe

1. **Do nothing to the baseline.** Ship ticket 10's approved, deterministic
   catalogue and seed-based board generation without any embedder.
2. **Build an offline evaluator behind a semantic adapter.** Start with a
   pinned local multilingual E5 candidate, float32, normalized vectors and
   exact ranking for the 1k/2k catalogue. It makes input, weights and output
   capturable; do not put the model in the browser or match core yet.
3. **Run one controlled comparison.** Compare that local candidate against
   `text-embedding-3-small` at an explicitly recorded dimension, plus fastText
   only as a simple static baseline. Use the same normalized English/Hungarian
   inputs, fixed test set and board-quality rubric. This evaluates the actual
   hosted-vs-local tradeoff instead of presuming either is better.
4. **Gate adoption.** Keep semantic selection opt-in and separately labelled;
   adopt none, one or a later candidate only after the evaluation, licence
   review and playtest record say it is beneficial. Storage is under 24 MiB
   even for 2,000 float32 3,072-dimensional vectors, so compression is not a
   reason to compromise the first evaluation.

## Reproducibility record (required for every run)

Record this as a versioned manifest next to the generated binary vector file;
hash both the manifest and output.

- **Content:** catalogue identifier and immutable revision; ordered entry IDs;
  raw and normalized text; BCP-47 language tag; normalization/transliteration
  algorithm and version; exclusion/moderation decisions; SHA-256 of the exact
  ordered embedding-input JSONL.
- **Model and rights:** provider/publisher; model ID; immutable model/repository
  revision (or explicitly note that a hosted alias is not weight-pinnable);
  resolved model identifier returned by the provider; model card/release URL
  and retrieval timestamp; licence, attribution and training-data/terms links;
  SHA-256 for every downloaded weights, tokenizer, vocabulary and configuration
  file.
- **Execution:** embedding endpoint/base URL or local runtime; API/SDK,
  `transformers`/`sentence-transformers`/ONNX and vector-library versions;
  OS, CPU/GPU and accelerator; tokenizer revision; batching and ordering;
  max tokens/truncation; E5 prefixes or any prompt/template; random seeds and
  deterministic-runtime settings; run timestamp and error/retry policy.
- **Vector representation:** actual dimension, dtype, byte order, shape and
  vector-file SHA-256; pooling; L2-normalization method/order; similarity
  metric. For float16/int8 also store conversion code/version; for int8 store
  symmetric/asymmetric method, per-vector/per-channel scale and zero-points,
  calibration data checksum, and a float32 reference checksum.
- **Ranking and evaluation:** exact versus ANN algorithm and index parameters;
  filter/tie-breaking/threshold rules; query set and expected labels/board sets
  with hashes; rater rubric and identities/roles; per-language and mixed-pair
  results; safety/fairness failures; decision and reviewer/date.

This record resolves the missing model identity/version/checksum/lineage
problem identified for SRC-14 and SRC-26, while keeping a later semantic
experiment reversible.
