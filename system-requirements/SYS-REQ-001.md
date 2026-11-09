# SYS-REQ-001: Reusable consumer configuration and deliberate pins

## Requirement

The system shall support consumer-specific configuration without committing private deployment identities or automatically changing consumer pins.

## Rationale

A reusable public engine must not silently adopt one consumer's state.

## Fit Criterion

Required VM identities and project configuration are supplied externally; only disclosed narrow-purpose reference templates are exceptions; pin changes remain deliberate.

## Verification

Planned system review; `TEST-001`, `TEST-002`, `TEST-003`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-001]], [[TEST-002]], [[TEST-003]]

## TestArtifact

Planned system review

## CodeRef

[[REQ-001]], [[REQ-002]], [[REQ-003]]

## Status

Planned
