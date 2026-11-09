# SYS-REQ-024: Ordered Docker-bracketed conveyor

## Requirement

The system shall qualify a candidate through the ordered Docker-bracketed VM conveyor.

## Rationale

Docker stations make the transitions between guest families observable.

## Fit Criterion

One candidate and conveyor follow `D0`, `V1`, `D1`, `V2`, `D2`; `FAIL` or `UNKNOWN` halts, a restart begins at `D0`, and stations use the same protected candidate-built harness.

## Verification

Planned conveyor and evidence verification; `TEST-087`, `TEST-088`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-087]], [[TEST-088]]

## TestArtifact

Planned conveyor verification

## CodeRef

[[REQ-085]], [[REQ-086]]

## Status

Planned
