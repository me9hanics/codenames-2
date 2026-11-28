# Issue tracker: Local Markdown

Issues and specs for this repo live as Markdown files in `.scratch/`.

## Conventions

- One feature per directory: `.scratch/<feature-slug>/`.
- The feature spec is `.scratch/<feature-slug>/spec.md`.
- Implementation issues are one file per ticket at
  `.scratch/<feature-slug>/issues/<NN>-<slug>.md`, numbered from `01`; do not
  use one combined tickets file.
- Record triage state in a `Status:` line near the top of each issue file; see
  `triage-labels.md` for the configured state strings.
- Append comments and conversation history under a `## Comments` heading at the
  bottom of the relevant file.

## Publishing and reading work

When a skill says to publish to the issue tracker, create the feature directory
and its requested Markdown file under `.scratch/`. When it says to fetch a
ticket, read the referenced Markdown file; users will normally provide its path
or issue number.

## Wayfinding convention

The `/wayfinder` map is `.scratch/<effort>/map.md`; its child tickets are
`.scratch/<effort>/issues/<NN>-<slug>.md`.

- A child ticket has a `Type:` line (`research`, `prototype`, `grilling`, or
  `task`) and a `Status:` line (`claimed` or `resolved`).
- A `Blocked by: NN, NN` line names prerequisites. A ticket becomes unblocked
  when every listed ticket is `resolved`.
- To find the frontier, scan for the first numbered ticket that is open,
  unblocked, and unclaimed.
- Claim a ticket by setting `Status: claimed` before work starts.
- Resolve it by adding an `## Answer` section, setting `Status: resolved`, and
  adding a short context pointer to the map's Decisions-so-far section.
