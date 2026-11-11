# SYS-REQ-033: Preserve active-capture state through local assistance

## Requirement

The live-assistance system shall consume ordered evidence and return bounded local-model responses while preserving the Actor capture's active, incomplete, and terminal lifecycle states.

## Rationale

Epic [#250](https://github.com/VITechnologies/projectbuddy/issues/250) requires on-demand, periodic, and continuous agent interaction while LBA capture remains active. Actor issue [#45](https://github.com/svelderrainruiz/labview-benchmark-actor/issues/45) owns production of the active-capture read contract; ProjectBuddy issue [#255](https://github.com/VITechnologies/projectbuddy/issues/255) owns consuming it. Without a pinned sequenced interface and explicit lifecycle semantics, ProjectBuddy could miss/reorder evidence or mistake a partial capture for a final result.

## Fit Criterion

ProjectBuddy pins and validates the Actor server identity, contract revision/digest, opaque run identity, capture state, event/frame sequence, and monotonic timestamps before using evidence. The three interaction modes share one session/privacy/resource contract and only use the approved local model digest. Bounded queues and cursors expose every gap or overflow; stale, reordered, duplicate, malformed, missing, delayed, cancelled, or over-budget data remains incomplete and cannot produce a final assessment or unapproved UI action. The system never falls back to remote inference or changes the Actor capture lifecycle. Performance/quality thresholds remain unset until reviewed calibration data is available.

## Verification

[[TEST-127]] / [[TEST-128]] specify planned fixture and failure-injection coverage under [issue #255](https://github.com/VITechnologies/projectbuddy/issues/255). The Actor dependency is [issue #45](https://github.com/svelderrainruiz/labview-benchmark-actor/issues/45). No active-capture bridge or live qualification is implemented.

## Source

[[System-Requirements-Specification]]; [epic #250](https://github.com/VITechnologies/projectbuddy/issues/250); [P2 #255](https://github.com/VITechnologies/projectbuddy/issues/255)

## Priority

High

## TestID

[[TEST-127]], [[TEST-128]]

## TestArtifact

Planned fake Actor streams and fake local Ollama responses verify ordered evidence, lifecycle preservation, bounded buffering, cancellation, partial output, and incomplete/failure receipts. No live capture dataset or threshold is claimed.

## CodeRef

Planned ProjectBuddy-side active-capture consumer/orchestrator under #255, pinned to the Actor #45 contract. Actor producer code is out of scope for this requirement.

## Status

Planned; no active-capture consumer/orchestrator or live qualification exists.
