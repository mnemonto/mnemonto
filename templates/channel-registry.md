# Template: Channel Registry

Every Channel is registered with the same four declarations: what it imports, what it can send back, whose identity it carries, and how its liveness is verified.

## Entry fields

- `channel_key`: short unique key (e.g. `wechat`, `phone`, `email`, `x`)
- `platform`: the underlying platform or system
- `direction`: `bidirectional` | `import-only` | `send-only`
- `imports`: data types this Channel brings into the Kernel
- `sends`: message/action types this Channel can deliver back
- `identity`: whose identity sends carry — the operator personally, or the secretary agent explicitly marked as acting on behalf
- `liveness_check`: the concrete test that proves the Channel is alive (an actual read/send test, not "the job ran")
- `liveness_state`: `online` | `degraded` | `offline` | `unknown` — with the date and evidence of the last check
- `host`: where the adapter runs (which machine / cloud)
- `adapter`: link to the adapter (CLI / MCP server / connector) implementing this Channel
- `acceptance`: the three gates every Channel must pass — can import, can send back, liveness is verifiable

## Rules

- A Channel that cannot be verified is `unknown`, never assumed online.
- New Channels are added in phases per the Channel building policy in the Spec (Section 1, L1).
