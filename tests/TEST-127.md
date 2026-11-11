# TEST-127

## Stimulus

Use a pinned fake Actor MCP server with opaque runs in `capturing`, `finalizing`, `stopped`, and `failed` states. Feed records with exact run/VM identities, sequence numbers, monotonic timestamps, frame hashes, and event links. Inject wrong server/revision/run/VM, stale cursor, duplicate/reordered records, partial frame writes, altered hashes, absent hashes, cursor gaps, overflow, and path/secret canaries.

## Required observation

Only ordered, complete, identity-bound records from the pinned server/run enter the session. Gaps, overflow, path leakage, malformed/partial frames, or stale/out-of-order records fail closed with explicit incomplete status. `capturing`, `finalizing`, `failed`, and unknown states cannot produce a final assessment. The consumer never reads Actor host paths or mutates capture lifecycle. This is a planned fixture test; the Actor #45 producer contract is not yet implemented.
