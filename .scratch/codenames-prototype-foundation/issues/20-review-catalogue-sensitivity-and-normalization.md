# 20: Review catalogue sensitivity and normalization

**What to build:** Promote a demo word catalogue only after a documented human
content-quality review. The work establishes policy and a reproducible report
for sensitive or inappropriate terms, exact and near duplicates, inflections,
spelling/capitalisation variants, language coverage, and source metadata. It
does not silently add words from captured external packs.

**Blocked by:** 10: Package the approved initial word catalogue.

**Status:** ready-for-human

- [ ] A human approves the review policy: audience and sensitive-content
  boundary, regional spelling and diacritic treatment, inflection/compound
  policy, duplicate/near-duplicate threshold, language tags, and the handling
  of disputed entries.
- [ ] A repeatable catalogue report identifies exact duplicates, normalized
  duplicates, format problems, insufficient metadata, and candidate
  near-duplicates; every removal, retention, or escalation is recorded with a
  reviewer and date.
- [ ] The resulting catalogue has immutable provenance, source/release and
  language metadata, a revision/changelog, and enough approved entries for
  reproducible boards. No captured external word pack is promoted unless its
  distribution right and source-specific content review are recorded first.

## Source awareness

- The current `demo.txt` is approved for the local demo only through
  `prototype-input-manifest.md`. Other material under `data/words/` is evidence
  or an unapproved placeholder, not a shortcut around this review.
