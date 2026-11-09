# SYS-REQ-006: Identity-bound and safe VM mutation

## Requirement

The system shall bind VM-control mutations to the verified VM identity and a safe operation state.

## Rationale

Names and point-in-time observations cannot safely authorize mutations.

## Fit Criterion

The UUID is revalidated, mutations are serialized, shutdown acknowledgement is distinguished from observed poweroff, and snapshotting or unknown state blocks mutation.

## Verification

Planned identity, shutdown, and snapshot verification; `TEST-014`, `TEST-041`, `TEST-055`, `TEST-057`, `TEST-064`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-041]], [[TEST-057]], [[TEST-064]]

## TestArtifact

Planned identity and snapshot checks

## CodeRef

[[REQ-014]], [[REQ-041]], [[REQ-055]], [[REQ-057]], [[REQ-064]]

## Status

Planned
