# SYS-REQ-005: Preserve unrelated Windows guest settings

## Requirement

The system shall preserve unrelated Windows guest service and security settings during bootstrap.

## Rationale

Provisioning must not silently change unrelated guest policy.

## Fit Criterion

Update services, network-profile categories, firewall scope, and local-account token-filter policy satisfy `REQ-051` through `REQ-054`.

## Verification

Planned configuration comparison; `TEST-051` through `TEST-054`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-051]], [[TEST-052]], [[TEST-053]], [[TEST-054]]

## TestArtifact

Planned configuration comparison

## CodeRef

[[REQ-051]], [[REQ-052]], [[REQ-053]], [[REQ-054]]

## Status

Planned
