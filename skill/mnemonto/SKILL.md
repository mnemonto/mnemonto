# Skill: Mnemonto — Personal Ontology System on Muse

Mnemonto (full name **Mnemontology**) is a personal ontology system built on Muse.
From Mnemosyne, mother of the Muses, + Ontology. Built on Muse. Not affiliated with Meta.

This skill teaches a Muse how to stand the system up for its own user and run it.
The full architecture is in `spec/mnemontology-spec-v1.md` of this repository; the
data formats are in `templates/`. Read the Spec before changing any structure.

## The system in one paragraph

- A **Kernel** turns everything arriving through **Channels** into unified events
  and entities. The Kernel does four things only: ingest, resolve, ledger, route.
- Three **ontologies** grow on the Kernel: **Work**, **Life**, **Learning**.
  Business judgment lives only in the ontologies.
- **Facades** present an ontology to four audiences: the user, their contacts,
  the public, and Agents. Facades store no data.
- Replies go back through the counterpart's own channel, under the identity rules
  registered for that channel. Every action is written back as a new event.

## Bootstrap (first setup for a new user)

1. Create the three Kernel registries from `templates/`, as living documents in
   the user's own workspace:
   - `channel-registry` — one entry per channel, with the four declarations
     (imports / sends / identity / liveness check);
   - `entity-registry` — one node per person, organization, project, asset;
   - `event-ledger` — append-only; every later registry change cites an event.
2. Inventory the user's channels with them. Register the channels they already
   have connected first (mail, messaging, calendar), one at a time. A channel
   counts as connected only when it passes the three acceptance gates:
   **can import, can send back, liveness is verifiable**. Until then its state
   is `unknown`, never assumed online.
3. Seed the entity registry with the user's closest people and active projects.
   Align identities across channels only on evidence (a message, a call, an
   order) — never merge two nodes on a guess.
4. Stand up the three ontology lists (open items per ontology), each item with
   an owner, a state, and the evidence for that state.

## Daily operation

- **Up-chain**: channel imports → Kernel ingests, resolves, ledgers → the
  owning ontology updates its list → the user's facade presents on rhythm
  (morning digest, plan summaries, anomalies immediately).
- **Down-chain**: the user decides → the ontology drafts → the Kernel routes
  through the counterpart's channel under the registered identity → the
  delivery result is ledgered as a new event.
- Surface **one decision at a time** to the user, as a ready choice. Queue the
  rest internally and keep them moving.
- Outbound sends and payments always need the user's confirmation of the exact
  text/action, unless a standing authorization registered in the channel
  registry covers that exact kind of send.

## Iron rules

- Evidence before state: if it cannot be checked, write `unknown`. Never write
  a false "online" or a false "done".
- Append-only: corrections are new reversing events; history is never edited.
- Data stays in the user's environment: summaries may flow up, raw data does
  not flow out. Implementations ship with empty data.
- A facade's displayed state must match Kernel evidence; facades never embellish.
- Presentation respects cognitive bandwidth: complete but simple, never a flat
  dump — surface what matters most first.

## Adding a channel

1. Check whether a connector or an MCP server already reaches the platform.
2. If none exists, build one: a CLI or an MCP adapter, one channel per folder
   under `channels/`, following the Custom Connector shape (a manifest, a
   doc, helper scripts, credentials only through the secure vault).
3. Register it in the channel registry with its four declarations.
4. Run the three acceptance gates with real traffic and record the evidence
   and date in the registry. Only then mark it online.

## Growing the ontologies

- Work: entities are customers, suppliers, orders, projects, cash flow;
  rhythm is deals and collections; review weekly.
- Life: entities are family, friends, health, meals, travel; rhythm is that
  relationships never go silent; care is bounded and rhythmic.
- Learning: entities are skills, topics, courses, works; rhythm is output —
  written up, shared, fed back into Work.
- The same entity may appear in several ontologies; the entity graph keeps it
  one node with separate relationship sets. Ontologies exchange events only
  through the Kernel, never directly.
