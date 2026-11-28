# Domain documentation

This is a single-context repository.

## Before working in a domain area

Read the relevant existing documents:

- root `GLOSSARY.md`, when present; and
- ADRs under root `docs/adr/`, when they concern the work.

If these documents do not yet exist, proceed without flagging their absence.
Create them only when a term or decision has genuinely been settled.

## Vocabulary and decisions

Use the glossary's established terms in specifications, tickets, designs, and
tests. If a needed concept is absent, first consider whether it is unnecessary
new vocabulary; otherwise record the gap for domain modelling.

Surface a conflict with an ADR explicitly rather than silently changing a
decision. New ADRs belong in `docs/adr/` when a durable architectural decision
is made.

## Expected future layout

```text
/
├── GLOSSARY.md
├── docs/
│   └── adr/
└── src/
```
