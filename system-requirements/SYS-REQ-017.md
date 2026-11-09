# SYS-REQ-017: Same-VM runner registration and probe

## Requirement

The system shall bind runner registration and its known-answer job to the same freshly provisioned VM.

## Rationale

A job on another runner cannot prove the VM lifecycle.

## Fit Criterion

Registration identity, runner ID, VM UUID and generation, committed Ubuntu snapshot/start when applicable, fresh challenge, and terminal job are independently matched.

## Verification

Planned end-to-end verification; `TEST-038`, `TEST-058`, `TEST-071`, `TEST-072`, `TEST-079`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-038]], [[TEST-058]], [[TEST-071]], [[TEST-072]], [[TEST-079]]

## TestArtifact

Planned end-to-end verification

## CodeRef

[[REQ-038]], [[REQ-058]], [[REQ-071]], [[REQ-072]], [[REQ-079]]

## Status

Planned
