# SYS-REQ-019: Protected proof and VM-control continuity

## Requirement

The system shall independently protect qualification evidence and VM-control continuity.

## Rationale

A hash or cooperative lock alone cannot establish integrity or exclude an in-scope competing client.

## Fit Criterion

Evidence integrity, rollback-resistant continuity, and uninterrupted host-specific admission are proven or the result is `UNKNOWN`.

## Verification

Planned adversarial and recovery verification; `TEST-076`, `TEST-077`, `TEST-078`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-076]], [[TEST-077]], [[TEST-078]]

## TestArtifact

Planned adversarial and recovery checks

## CodeRef

[[REQ-076]], [[REQ-077]], [[REQ-078]]

## Status

Planned
