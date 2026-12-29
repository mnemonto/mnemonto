# Mnemontology Spec v1 — Kernel and Three Business Ontologies

Date: 2026-12-29 | Version: v1.1 (public edition) | Status: First public spec
Product: **Mnemonto** (full name **Mnemontology**) — a personal ontology system built on Muse.
Etymology: Mnemosyne, mother of the Muses, + Ontology.

> Public edition note: this document is the methodology layer of Mnemonto, sanitized for open source. It contains no personal data, no business data, and no third-party confidential material. Implementations ship with empty data.

## In one paragraph

- We are not building a pile of features; we are building one system:
  - At the bottom is a **Kernel** that turns data from the outside world, the environment, and every **Channel** into unified events and entities;
  - On top of the Kernel grow three business ontologies: **Work**, **Life** (happy living), and **Learning & Growth**;
  - Each ontology has **facades**; a facade only presents and receives commands;
  - Information flows in through Channels, into the Kernel, is judged by an ontology, and is sent back **through the counterpart's own channel**; every action is written back as a new event. The loop runs continuously.
- This system is itself the showroom: run it yourself first, then teach it, deliver it as FDE (Forward Deployed Engineering), and charge for the service.

## 1. Layered structure

Five layers, bottom to top, plus two cross-cutting concerns.

- **L0 Device & Account Layer**
  - Devices: the operator's computers, phones, NAS;
  - Accounts & credentials: platform accounts, a secure vault;
  - Network: a private mesh (e.g. Tailscale) joining the devices;
  - This layer answers one question only: from which machine, with which identity, and is it reachable.
- **L1 Channel Layer**
  - A Channel is an entity/system through which information enters the system; every Channel is bidirectional: WeChat, Phone (calls + SMS), Email, Feishu/Lark Chat, X, Taobao/Qianniu, Alipay/banks (in progress), and Telegram, WhatsApp, Facebook, LinkedIn, Blogs, Reddit and more (phased);
  - Every Channel must declare four things: what it can import, what it can send back, whose identity it carries (the operator personally / the secretary agent, stated explicitly), and how its liveness is verified;
  - Channels handle transport only; they make no business judgments;
  - **Channel building policy**: inventory every channel and communication platform, then implement them one by one, in order, in phases. Do not be afraid; get them all done. Where no ready-made access exists, write a CLI or an MCP server to bring the channel in and keep it alive.
- **L2 Kernel Layer**
  - The data intake and processing core: ingest, normalization, entity resolution, event ledgering, routing, permission audit;
  - The Kernel knows no business; it knows data: who, when, from which Channel, what happened, and where the evidence is.
- **L3 Ontology Layer**
  - The three business ontologies grow on the Kernel's events and entity graph, each with its own entities, relationships, rhythm and metrics (see Section 3);
  - Business judgment happens only in this layer.
- **L4 Facade Layer**
  - The presentation and interaction surface of an ontology, for four audiences: the operator, contacts, the public, and Agents (see Section 4);
  - Facades store no data; swapping a facade never changes the ontology.
- **Cross-cutting 1: Security & Authorization**
  - Data lives in the operator's own environment;
  - Outbound sends and payments require the operator's confirmation of the exact text and action;
  - Every action is auditable and replayable.
- **Cross-cutting 2: Liveness & Evidence**
  - Every Channel and every scheduled action has a liveness state, established only by actual testing, never by "the job ran";
  - A liveness board is the first facade of this concern.

## 2. Building the Kernel

### 2.1 The Kernel does exactly four things

- **Ingest**: pull raw data in from every Channel; raw archives are kept read-only, never rewritten;
- **Resolve**: align fragments of the same person/event across Channels into one entity — a WeChat nickname, a phone number, an email address and a marketplace buyer ID can all be the same person;
- **Ledger**: write every change as a unified event: time, Channel, direction (in/out), contact, content reference, scene tag, evidence link;
- **Route**: dispatch work to ontology-layer agents by time (schedules) and by event (new message, missed call), and send replies out through the counterpart's channel.

### 2.2 Three core data structures

- **Event Ledger**: append-only history; the system's single source of truth;
- **Entity Graph**: nodes of four kinds — people, organizations, projects, assets; relationships carry scene tags (the same person can hold different relationships in the Work and Life ontologies; the node is one);
- **State Store**: the current state of every entity and business line, derived from the Event Ledger, rebuildable at any time.

### 2.3 Memory in three tiers

- **Raw archive tier**: Channel raw data and documents, read-only;
- **Working memory tier**: current state, open items, each ontology's lists;
- **Long-term memory tier**: settled facts, rules and ontology knowledge.

### 2.4 Build by re-homing existing parts, not by starting over

- A main chat + role-based side chats = the current form of facade and routing;
- Existing connectors = landed Channel adapters;
- Cron jobs = scheduler v0;
- Memory files and per-line ledgers = long-term memory and State Store v0;
- Workspace dashboards (Spaces) = ontology facades v0.
- **The three v1 gaps**:
  - A unified Event Ledger: today ledgers are scattered per line, with no unified format and no single source of truth;
  - An entity resolution table: cross-Channel identity alignment is done from human memory, not from a table;
  - A Channel registry: each Channel's capabilities, identity and liveness check are not registered uniformly (the liveness board is its embryo).

### 2.5 Kernel iron rules

- Evidence before state: if it cannot be checked, write "unknown"; never write a false "online" or a false "done";
- Append-only, never overwrite: corrections are made with reversing events, history is not edited;
- Data does not leave the operator's environment: summaries may flow up; raw data does not flow out.

## 3. The three business ontologies

All three consume the same Event Ledger and Entity Graph. They differ in entity types, rhythm and metrics.

### 3.1 Work Ontology

- **Entities**: customers, suppliers, orders, projects, cash flow, product lines;
- **Business domains (by function)**: sales & promotion; R&D / design / manufacturing / process engineering; finance / tax / HR / legal;
- **Rhythm**: deals and collections set the beat — daily follow-up, weekly review;
- **Metrics**: qualified leads, closed amount, store GMV, collections;
- **Main Channels**: WeChat, email, Feishu/Lark, marketplace backends, payment/banking channels, and more.

### 3.2 Life Ontology (happy living)

- **Phasing**: phase 1 keeps this ontology minimal; it is fleshed out gradually in phase 4. One pilot is exempt from the phasing: family phone follow-up;
- **Entities**: family, friends, health, meals, travel;
- **Rhythm**: relationships must not go silent — periodic contact, birthdays, morning/evening greetings; care is bounded and rhythmic, never smothering;
- **Metrics**: days since last contact per family member, stability of health indicators, whether promised things actually landed;
- **Main Channels**: Phone, WeChat, iMessage;
- **First landed piece**: family phone follow-up (the Phone Channel).

### 3.3 Learning & Growth Ontology

- **Entities**: skills, research topics, courses, works;
- **Content**: agent-harness research, academic reverse engineering of AI-native software (kept, then gradually taken out of public view), language learning, industry intelligence;
- **Rhythm**: output sets the beat — research written up, shared, and fed back into the Work ontology;
- **Metrics**: research outputs, citations/inbound contacts, self-assessed mastery;
- **Main Channels**: X, Feed, documents.

### 3.4 Ontologies are neither isolated nor directly connected

- The same entity may appear in several ontologies; the Kernel's Entity Graph guarantees it is the same node with separate relationship sets;
- Ontologies exchange events only through the Kernel, never directly: e.g. the Life ontology may subscribe to a large collection event from the Work ontology for family planning — subscriptions and permissions are registered in the Kernel.

## 4. Facades

One ontology may have several facades. There are four audiences.

### 4.1 Facade for the operator (the control surface)

- **Main chat**: the global decision surface — only pending decisions are shown, one decision at a time, settled with a tap;
- **The List**: the global state surface — the master list is aligned with live workspace data, never reported from memory;
- **Workspace dashboards (Spaces)**: the deep-work surface of a single ontology;
- **Feed / Ideas**: the Kernel's proactive surface — what the ontologies judge worth seeing is pushed in front of the operator;
- Design principles: minimal interruption, evidence attached, tap instead of type whenever possible.

### 4.2 Facade for contacts (the identity surface)

- Identity is presented per the counterpart's Channel: in WeChat, the operator personally or the secretary agent (explicitly marked as sent on behalf); in email, the secretary; on the phone, the operator personally. WeChat scenes include small groups of up to 10 people;
- Wording and identity rules are set by the ontology; the Kernel only selects Channel and identity by rule and sends;
- Outbound sends always require the operator's confirmation of the exact text first (the authorized scope widens with trust, item by item, and is registered).

### 4.3 Facade for the public (the image surface)

- Public platforms: an X account, the product site, a GEO content surface, plus Facebook, LinkedIn, Blogs, Reddit, Telegram and more (actively added); public scenes include large groups of over 10 people;
- Image: a hands-on engineer, product manager and entrepreneur in one;
- This is the Work ontology's customer-acquisition facade, and it is also fed by the Learning ontology (research outputs become public content).

### 4.4 Facade for Agents (the data surface — a design requirement)

- Most authorized work is executed by Agents — Agents are the fourth audience of the facade. This is a design requirement, not an optional optimization;
- Data must be layered and partitioned: the presentation for humans and the data surface for Agents are separate facades;
- Agents need their own facade: structured data interfaces (records first, stable fields, readable and writable), so an Agent operates on data directly instead of reading pages made for humans.

### 4.5 Facade iron rules

- Presentation rule: as complete and as simple as possible, respecting human cognitive bandwidth — a person can only take in a few things at once; never dump everything flat; always surface what matters most;
- Facades present and receive commands only; they store no data — all data lives in the Kernel;
- Swapping a facade (a different app, a different UI) never interrupts business continuity;
- A facade's displayed state must match Kernel evidence; facades may not embellish.

## 5. How they interact

### 5.1 The up-chain (information comes in)

- Channel imports raw data → Kernel ingests, resolves, ledgers → ontologies consume by subscription and update their state → facades present on rhythm (morning digest, plan summaries, anomalies reported immediately).

### 5.2 The down-chain (information goes back)

- The operator decides at a facade (send or not, how much, deal or no deal) → the ontology drafts the action and the text → the Kernel routes by "the counterpart's habitual Channel" and sends under the identity rules → the delivery result is ledgered as a new event → the ontology advances to its next state.

### 5.3 Human / machine division of labor

- The Kernel runs automatically: ingest, resolve, ledger, reminders, liveness sweeps — no human watching;
- Ontology-layer agents judge and draft: follow-ups, drafts, reviews, research;
- The operator does three things only: decide, give final confirmation, handle exceptions.

### 5.4 The loop: PDCA rides on the ontologies

- Every action's result is ledgered → ontologies review periodically (Check) → rules are updated (Act) → back into planning (Plan);
- A PDCA workbench for X marketing is the first ontology component to make this loop into a facade; its structure (records first, snapshot timeline, a "today" desk) serves as the facade template for other ontologies.

### 5.5 One complete example (the Phone Channel)

- Import: a local coding agent on the operator's Mac reads call history and SMS read-only on a schedule and distills summaries into the Kernel Event Ledger;
- Resolve: call counterparts are matched to messaging contacts and address-book entities, filed under the Life ontology (family) or the Work ontology (friends/customers);
- Present: the main chat list shows "Mother — 3 days unreachable";
- Send back: at the right moment, a FaceTime dialer window pops on the Mac (the counterpart's channel is the phone, so the phone is how we reply);
- Ledger: answered or not, and the duration, are written back to the Event Ledger; the next reminder rhythm adjusts automatically;
- Operations: the FDE/ops function maintains this Channel's liveness and anomalies; its state appears on the liveness board.

## 6. Relationship to the North Star

- The North Star (process metric: become the most recognized Muse practitioner in the Chinese-speaking world, to the point where Muse's product and engineering teams reach out; core metric: teach others, deliver FDE with Muse, and earn from FDE — the subscription fee must be earned back from it) is this system's go-to-market;
- This Kernel + ontology system is the prototype of the FDE deliverable: what gets installed for a business owner is not a chatbot, but their own Kernel and three ontologies;
- Product lines inside the system: the algorithm line = this system itself and the FDE service; the compute line = a current business domain of the Work ontology; the data line = making ontology data readable by large models (GEO) — the Kernel's outward data surface.

## 7. v1 rollout order

- Step 1: land the Phone Channel (the Life ontology's first evidence-backed loop), maintained by the ops function;
- Step 2: the Channel registry as a table (built on the liveness board), every Channel's capabilities / identity / verification method registered; and per the Channel building policy (Section 1, L1), a full inventory of channels and platforms, implemented in order, in cycles, in phases;
- Step 3: entity resolution table v0 — family + core business contacts aligned across Channels first;
- Step 4: unified Event Ledger format finalized; per-line ledgers merged in gradually;
- Step 5: turn this Spec into a teachable FDE methodology (public edition) and feed the algorithm line's customer acquisition.

## Appendix: what is NOT open sourced

- The operator's personal and business data (never leaves the operator's environment);
- Customer relationships and delivery know-how of FDE engagements;
- Anything belonging to the underlying platform (Muse is Meta's product; Mnemonto is the layer built on top of it — "Built on Muse. Not affiliated with Meta.").
