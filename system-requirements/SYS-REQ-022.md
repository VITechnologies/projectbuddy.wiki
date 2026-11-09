# SYS-REQ-022: Reconcile ambiguous managed effects

## Requirement

The system shall reconcile an ambiguous managed release effect before authorizing dependent writes or success.

## Rationale

A lost response does not prove that the remote effect stopped.

## Fit Criterion

Independently recoverable intent, attribution, terminality, and late-effect risk are resolved or the result remains `UNKNOWN`; no blind retry occurs.

## Verification

Planned reconciliation verification; `TEST-082`, `TEST-085`, `TEST-086`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-082]], [[TEST-085]], [[TEST-086]]

## TestArtifact

Planned reconciliation verification

## CodeRef

[[REQ-082]], [[REQ-084]]

## Status

Planned
