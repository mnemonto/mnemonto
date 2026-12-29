# Template: Event Ledger

The Event Ledger is append-only. It is the Kernel's single source of truth. Corrections are written as new reversing events; history is never edited.

## Event fields

- `event_id`: unique, monotonically assigned
- `timestamp`: ISO 8601 with timezone
- `channel`: Channel registry key (see channel-registry.md)
- `direction`: `in` | `out`
- `entity_refs`: one or more entity IDs (see entity-registry.md)
- `scene`: ontology scene tag — `work` | `life` | `learning` (an event may carry several)
- `summary`: one-line human-readable summary
- `content_ref`: pointer to the raw archive item (never a copy of private raw data in shared contexts)
- `evidence_ref`: link or record proving the event (message ID, order number, call log entry)
- `reverses`: optional — event_id this event corrects

## Rules

- Evidence before state: an event without evidence is marked `unverified`.
- State is always derived from the ledger; if derived state and ledger disagree, the ledger wins.
