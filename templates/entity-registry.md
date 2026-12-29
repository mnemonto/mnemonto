# Template: Entity Registry

One node per real-world entity, however many Channels it appears in. Relationships are kept per ontology scene; the node is shared.

## Node fields

- `entity_id`: unique, stable
- `kind`: `person` | `organization` | `project` | `asset`
- `display_name`: the name the operator uses
- `identities`: per-Channel identifiers, one row per Channel
  - `channel`: Channel registry key
  - `handle`: nickname / account / number / address as it appears in that Channel
  - `identity_role`: how the entity appears there (e.g. buyer, supplier, family)
- `scenes`: which ontologies this entity appears in (`work` / `life` / `learning`)
- `relationships`: per scene — relation label, since when, notes
- `preferred_channel`: the Channel replies should go back through
- `last_verified`: date the alignment was last confirmed against a real record

## Rules

- Never merge two nodes on a guess; alignment requires evidence (a message, a call, an order) that the identities are the same entity.
- Display names and spellings follow the operator's own records; unconfirmed spellings are marked as such.
