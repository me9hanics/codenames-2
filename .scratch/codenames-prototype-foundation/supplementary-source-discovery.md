# Supplementary external-source discovery

Status: discovery shortlist, 2026-11-28. This is a supplement to, not a
change to, the external-source assessment register. It records newly found
public sources outside the 34 GitHub URLs in
[`notes/raw/gh_sources.md`](../../notes/raw/gh_sources.md). It is an
assessment queue only: nothing below is approved to copy, import,
redistribute, adapt, or otherwise reuse.

## Method and boundaries

- Searched public non-GitHub forges, prioritising GitLab, then retained only
  repositories for which the forge itself exposed a canonical project URL and
  an immutable Git commit. The cited project, commit, tree, raw README, and
  raw licence URLs are the primary evidence for this note.
- The listed commit is the public default-branch `HEAD` observed on
  2026-11-28. It is a pin for later inspection, not a claim that the branch
  will remain unchanged.
- “Visible licence file” reports only what is present at the cited pin. It is
  not a licence, provenance, trademark, asset-rights, dependency, or
  compatibility conclusion. In particular, a later assessment must inspect
  all relevant source, data, and media notices at that same pin.
- I did not retain search-result clones, projects whose primary source did not
  establish a Codenames-related implementation, or results without sufficient
  repository-level evidence. A checked GitLab result for
  `androidcodenames/androidcodenames.gitlab.io` was excluded as a device-code
  name lookup rather than a board-game implementation.

## Curated candidates

### DISC-01 — Richarz/codenames

- **Canonical source:** [GitLab project](https://gitlab.com/richarz/codenames)
- **Pinned revision:**
  [`f68e30e29cb2077089e047e9d005056a2216efef`](https://gitlab.com/richarz/codenames/-/commit/f68e30e29cb2077089e047e9d005056a2216efef).
- **Apparent category and boundary:** the pinned
  [README](https://gitlab.com/richarz/codenames/-/raw/f68e30e29cb2077089e047e9d005056a2216efef/README.md)
  describes a local-multiplayer, touch-oriented Codenames application. Treat
  it as a direct board/UI behaviour reference only pending an assessment.
- **Licence-file visibility:** a root
  [`LICENSE`](https://gitlab.com/richarz/codenames/-/raw/f68e30e29cb2077089e047e9d005056a2216efef/LICENSE)
  is publicly visible and identifies itself as MIT. Its scope, attribution,
  third-party material, and compatibility remain to be assessed.
- **Maintenance signal:** the pinned commit is dated 2024-01-08; that is a
  modestly stale signal, not a maintenance verdict.
- **Why later assessment may be worthwhile:** it is the most compact retained
  direct-game candidate with a visible licence file, so a later ticket could
  compare its board interaction and local-match boundaries while separately
  examining all assets and notices.

### DISC-02 — RobinTrassard/codenames-microservices

- **Canonical source:**
  [GitLab project](https://gitlab.com/RobinTrassard/codenames-microservices)
- **Pinned revision:**
  [`059f8054518d59decf303e81062df72c13d84f71`](https://gitlab.com/RobinTrassard/codenames-microservices/-/commit/059f8054518d59decf303e81062df72c13d84f71).
- **Apparent category and boundary:** the pinned
  [README](https://gitlab.com/RobinTrassard/codenames-microservices/-/raw/059f8054518d59decf303e81062df72c13d84f71/README.md)
  presents a real-time multiplayer implementation with a Vue frontend, C#
  account/chat services, Rust game service, Java gateway, WebSockets, Docker,
  and tests. It is architecture and multiplayer-flow reference material only;
  it is not a lightweight dependency candidate.
- **Licence-file visibility:** a root
  [`LICENSE`](https://gitlab.com/RobinTrassard/codenames-microservices/-/raw/059f8054518d59decf303e81062df72c13d84f71/LICENSE)
  is publicly visible. It contains MIT text and a Codenames trademark notice;
  a later review must determine the legal effect and all non-code provenance.
- **Maintenance signal:** the pinned commit is dated 2026-04-16; the public
  [project metadata](https://gitlab.com/api/v4/projects/62268695?license=true)
  reports activity on 2026-08-09. Those are favourable recency signals only.
- **Why later assessment may be worthwhile:** it exposes service boundaries,
  real-time concerns, and documented operational components that could inform
  a reference-only architecture review, with particular attention to
  dependencies, credentials, deployed services, and licensed game material.

### DISC-03 — dronda/codenames-duet

- **Canonical source:**
  [GitLab project](https://gitlab.com/dronda/codenames-duet)
- **Pinned revision:**
  [`394288859d91044cca7715c281591c16e4fd43b1`](https://gitlab.com/dronda/codenames-duet/-/commit/394288859d91044cca7715c281591c16e4fd43b1).
- **Apparent category and boundary:** the source identifies a Codenames Duet
  implementation, so it is a cooperative-variant/rules reference rather than
  evidence for the base competitive game. Its pinned
  [tree](https://gitlab.com/dronda/codenames-duet/-/tree/394288859d91044cca7715c281591c16e4fd43b1)
  is the source of that limited categorisation.
- **Licence-file visibility:** a root
  [`LICENSE`](https://gitlab.com/dronda/codenames-duet/-/raw/394288859d91044cca7715c281591c16e4fd43b1/LICENSE)
  is publicly visible and identifies itself as MIT. No reuse implication is
  intended; variant rules and all content provenance need separate scrutiny.
- **Maintenance signal:** the pinned commit is dated 2021-10-11, an old/stale
  maintenance signal.
- **Why later assessment may be worthwhile:** it could help a later,
  reference-only comparison distinguish cooperative-variant mechanics from the
  prototype’s intended base-game behaviour.

### DISC-04 — axells.shvets/codenames-game-with-plain-js-and-faker-library-with-no-server-part

- **Canonical source:**
  [GitLab project](https://gitlab.com/axells.shvets/codenames-game-with-plain-js-and-faker-library-with-no-server-part)
- **Pinned revision:**
  [`875b6ab1125f21d7f774d640acfc5b3d090ba56d`](https://gitlab.com/axells.shvets/codenames-game-with-plain-js-and-faker-library-with-no-server-part/-/commit/875b6ab1125f21d7f774d640acfc5b3d090ba56d).
- **Apparent category and boundary:** the project name and pinned
  [tree](https://gitlab.com/axells.shvets/codenames-game-with-plain-js-and-faker-library-with-no-server-part/-/tree/875b6ab1125f21d7f774d640acfc5b3d090ba56d)
  describe a plain-JavaScript, no-server implementation. It is a
  frontend-only interaction reference pending deeper source inspection.
- **Licence-file visibility:** no root `LICENSE` or `COPYING` file was
  identified in the cited pinned tree. Treat the absence of a visible reuse
  grant as a hard intake boundary: inspection only unless a later review
  finds and verifies a governing notice.
- **Maintenance signal:** the pinned commit is dated 2025-02-03.
- **Why later assessment may be worthwhile:** it offers a comparatively
  recent, constrained client-side contrast to the microservice candidate, but
  only for behavioural/UI study unless provenance evidence changes.

### DISC-05 — JonasdeLaporte/pycodenames

- **Canonical source:**
  [GitLab project](https://gitlab.com/JonasdeLaporte/pycodenames)
- **Pinned revision:**
  [`a346fbbec0cd449911a2951b4d7a6386680916de`](https://gitlab.com/JonasdeLaporte/pycodenames/-/commit/a346fbbec0cd449911a2951b4d7a6386680916de).
- **Apparent category and boundary:** the pinned
  [tree](https://gitlab.com/JonasdeLaporte/pycodenames/-/tree/a346fbbec0cd449911a2951b4d7a6386680916de)
  exposes `src/`, `client_main.py`, and `server_main.py`; classify it
  provisionally as a Python client/server implementation reference only.
- **Licence-file visibility:** no root `LICENSE` or `COPYING` file was
  identified in the cited pinned tree. No reuse grant should be inferred;
  retain it solely for later inspection if its client/server split matters.
- **Maintenance signal:** the pinned commit is dated 2024-05-03.
- **Why later assessment may be worthwhile:** it offers a different,
  relatively small client/server framing for comparison, while the absent
  visible licence file and unknown word/asset provenance keep it strictly
  reference-only at intake.

## Handoff constraints

Each candidate remains **unassessed**. Any follow-up must keep the cited pin
or record a replacement pin; verify code, dependency, model/data, word-list,
asset, and trademark provenance; and make a permitted decision only with
source-backed evidence. This note neither updates the existing register nor
authorises any material from these projects.
