# SYS-REQ-003: Supported VM hosts and verified media

## Requirement

The system shall restrict VM provisioning to supported host/guest combinations with verified base-OS media.

## Rationale

Host OS and guest OS are independent capability dimensions.

## Fit Criterion

Windows guest provisioning uses the documented Linux-host path; Ubuntu public provisioning supports its documented Linux and Windows hosts; a missing or mismatched ISO checksum blocks creation.

## Verification

Planned host/guest integration verification; `TEST-013`, `TEST-021`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-013]], [[TEST-021]]

## TestArtifact

Planned host/guest integration

## CodeRef

[[REQ-013]], [[REQ-021]]

## Status

Planned
