# Channel: Phone

Status: design v0 (2026-12-29) — first channel to be landed, first code deliverable of Mnemonto.
Registry key: `phone`

## The four declarations

- **Imports**: call history (counterpart, time, duration, answered/missed) and SMS
  metadata, distilled to summaries — never raw dumps into shared contexts.
- **Sends**: a call placed through the user's own phone path — on a Mac, the
  FaceTime dialer handed off to the paired iPhone. The channel reminds and
  pops the dialer; the user speaks.
- **Identity**: the user personally. This channel never carries an agent persona.
- **Liveness check**: the scheduled read actually returned new records (or a
  verified "no new records") with a timestamp — not "the job ran".

## How it works

1. A local coding agent on the user's Mac reads the call-history store
   **read-only**, on a schedule, and writes a distilled summary (per counterpart:
   last contact, direction, answered or not) to a place the user's Muse can read.
2. The Kernel resolves each counterpart against the entity registry (the same
   person may appear as a phone number, a messaging handle and an email) and
   ledgers one event per call.
3. The owning ontology consumes the events: Life for family and friends, Work
   for business contacts. "Days since last successful contact" is derived state.
4. When a follow-up falls due, the facade presents it; at the agreed moment the
   dialer pops on the Mac and hands off to the iPhone.
5. The outcome (answered, duration, or unreachable) is ledgered; the next
   reminder rhythm adjusts from the ledger, not from a fixed timer.

## Acceptance gates (all three, with evidence)

- **Import**: one scheduled read produces a summary that matches the phone's
  own recent-calls list on a spot check.
- **Send back**: one dialer pop + hand-off completes and the call appears in
  the next read.
- **Liveness**: the registry entry shows the last successful read's timestamp
  and evidence; a missed read shows as `unknown`, not `online`.

## Boundaries

- Read-only against the call-history store. Nothing is written back to it.
- Summaries only leave the machine; raw call records stay in the user's
  environment.
- Family follow-up is the first landed loop; the same channel serves Work
  contacts who are better reached by phone than by message.
