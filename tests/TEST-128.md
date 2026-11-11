# TEST-128

## Stimulus

Run the same seeded synthetic task through on-demand, periodic, and continuous fake capture streams using a pinned local model identity. Inject slow/partial token streams, queue saturation, repeated events, missing sequences, time-budget exhaustion, cancellation before and during inference, transport failure after partial output, and a late response. Observe every emitted request/token/action and capture-state timestamp.

## Required observation

All modes obey one finite session deadline, request/queue/resource bounds, and zero implicit retries. Evidence order and capture identity remain attached to every response/action. Cancellation settles or leaves an explicit unresolved/incomplete state; partial output never becomes a final assessment or authorizes a UI action. No remote fallback occurs. This is a planned failure-injection suite, not a live latency or quality result.
