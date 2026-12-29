# Distribution form: a Space is a rebuild prompt

A Muse Space is not distributed as a package. It is distributed as a **prompt**:
you write the prompt that specifies the Space (its records, views, rules and seed
data), hand that prompt to the receiving user's own Muse, and their Muse rebuilds
the Space inside their own account. The prompt is the source code; the Space is
the build artifact.

## What a rebuild prompt must contain

- Purpose: what this Space is for, in one paragraph
- Records: every record type, its fields, and which fields are stable keys
- Views: every view, what it shows, and how it is computed from the records
- Rules: the operating rhythm (what gets written when, by whom — user, their Muse, a schedule)
- Seed data policy: what ships empty, what ships with examples, and what must never ship (private data)
- Acceptance: how the receiving Muse verifies the rebuild (counts, a sample record, a view check)

## Rules

- Self-contained: no local file paths, no private names, no data from the author's own running system.
- The receiving Muse must be able to rebuild in one pass, then verify against the acceptance section.
- Version the prompt, not the Space: when the design changes, ship prompt vNext.
