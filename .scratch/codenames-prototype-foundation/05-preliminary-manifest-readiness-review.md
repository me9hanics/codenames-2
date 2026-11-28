# Preliminary ticket-05 manifest readiness review

Status: preliminary review, 2026-11-28. This is a readiness assessment for
ticket 05, not the approved prototype-input manifest requested by that ticket.
It neither approves an external input nor changes ticket 05's status or
acceptance checks.

## Scope and evidence reviewed

This review considers the prototype specification, the complete external-source
assessment register, ticket-02 word/semantic findings, ticket-03
implementation/UI findings, and ticket-04 visual findings at their recorded
pinned revisions. It is limited to whether those records are sufficient to
truthfully publish ticket 05's manifest.

## Finding: an approved-input manifest is not yet supportable

It would be misleading to publish an approved-input manifest now. The
deterministic baseline requires at least 100 usable words with explicit source,
licence, and language metadata, but ticket 02 approves none of the assessed
word or semantic-data candidates as an input:

- SRC-11, SRC-14, and SRC-20 are rejected as word inputs; SRC-17 is reference
  only.
- SRC-04, SRC-08, SRC-12, and SRC-26 remain awaiting follow-up, because word
  rights, provenance, or reproducibility evidence is incomplete.
- No semantic-relatedness source is approved. The specification also makes
  relatedness optional, so the baseline must not wait for it.

The assessments likewise provide no visual, picture, or emoji input: SRC-22,
SRC-28, and SRC-29 are reference-only, and ticket 04 defers visual content to
an asset-level manifest. Implementation/UI findings are also reference-only;
they permit study of general interaction patterns, not code, words, media,
screenshots, or visual identity as prototype inputs.

The register still has entries outside the completed 02--04 assessment scopes
(SRC-16 and SRC-32--SRC-34), and several assessed entries remain awaiting
follow-up (including SRC-07, SRC-13, and SRC-15). None has a named follow-up
owner in the register. Therefore the first ticket-05 acceptance condition is
not evidenced either.

## Minimum missing evidence and decisions

Before a human can approve a truthful manifest, the following must be settled
for the selected initial catalogue, rather than inferred from a repository or
from a permissive software licence:

1. Select one route: a newly project-authored catalogue or a separately vetted
   external catalogue. Record its exact revision or authored release, at least
   100 actual usable words, intended language coverage, and a reproducible
   inclusion/exclusion record.
2. Establish provenance and distribution permission for the catalogue as a
   dataset, not merely for code which happens to contain it. Retain the licence
   text/link, copyright or author evidence, and every required notice or
   citation.
3. Record the content-review policy and its result: unsuitable/sensitive terms,
   duplicate and variant handling, spelling/capitalisation policy, and a named
   human reviewer accountable for that review.
4. Decide whether the baseline manifest contains **no** relatedness experiment
   (the presently supported option) or assess a separate experiment with its
   model/dataset licences, pinned versions, runtime, attribution, and a small
   repeatable quality evaluation.
5. Explicitly reject or give an owner and due decision for every remaining
   unfinalised register source. This includes the out-of-scope entries and
   sources marked awaiting follow-up; they must not become implied inputs.

## Candidate route to a legitimate 100-plus-word baseline

The clearest current route is a new project-authored English catalogue of at
least 100 independently selected, reviewed words. It must not be copied from
the registered repositories, an official game list, or an unlicensed
compilation. The accountable author/reviewer should retain the selection record
and the review described above, then publish the catalogue with its own
provenance and licence metadata. This is a candidate route, not approval of a
word list that does not yet exist.

An alternative is a separate external catalogue assessment that produces the
same evidence at one immutable revision and shows an explicit redistribution
right. Neither route is supplied by the 02--04 findings, so neither can be
named as the approved manifest input yet.

## Attribution and replacement obligations

No third-party input should be packaged or attributed as approved under the
current evidence. If a later decision proposes reuse, the manifest must carry
the selected catalogue's required notice/citation and distribution terms.
Future code reuse would additionally need an explicit adaptation decision and
the applicable MIT or Apache notice obligations; GPL or unlicensed material is
not cleared by this review. All external UI/interaction references must be
clean-room re-authored before any durable product release. Visual sources,
screenshots, picture cards, branding, fonts, and generated or scanned assets
remain excluded until a separate asset-level manifest proves creator,
licence, moderation, attribution, and replacement treatment.

## Questions for the human reviewer

1. Do you approve a project-authored, English-only initial catalogue as the
   intended route, or do you want a new external-catalogue assessment first?
2. Who is the named owner for word provenance/content review and for each
   presently unresolved register entry?
3. Is the initial manifest to state that semantic relatedness and all visual
   inputs are absent/deferred, as the current evidence supports?
4. What content policy should govern sensitive terms, regional spelling,
   inflectional variants, and duplicate treatment for the first catalogue?
5. Which licence and attribution policy must a future external catalogue meet
   before it can replace or supplement the project-authored route?

## TDD applicability

TDD is inapplicable: this review changes neither application behaviour nor an
executable public seam. Verification is documentary: the conclusion above is
traceable to the cited assessment records and preserves their restrictions.
