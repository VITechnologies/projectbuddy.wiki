# SYS-REQ-008: Protect credentials and evidence

## Requirement

The system shall protect credentials and sensitive provisioning evidence throughout their lifecycle.

## Rationale

Provisioning evidence must not expose secrets or private VM material.

## Fit Criterion

Temporary credentials have the required permissions and cleanup; published summaries omit prohibited fields; raw captures, credentials, and VM media remain private.

## Verification

Planned evidence-lifecycle verification; `TEST-016`, `TEST-017`, `TEST-059`, `TEST-062`, `TEST-065`, `TEST-107`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-016]], [[TEST-059]], [[TEST-065]]

## TestArtifact

Planned evidence-lifecycle checks

## CodeRef

[[REQ-016]], [[REQ-017]], [[REQ-059]], [[REQ-062]], [[REQ-065]], [[REQ-105]]

## Status

Planned
