# SYS-REQ-020: Safe qualification cleanup

## Requirement

The system shall require safe cleanup of qualification-owned resources before reporting qualification success.

## Rationale

A successful probe with unresolved resources is not a complete qualification.

## Fit Criterion

Each applicable resource is identity-bound and terminal; pending or failed cleanup blocks `PASS` without touching unrelated resources.

## Verification

Planned cleanup verification; `TEST-074`.

## Source

[[System-Requirements-Specification]]

## Priority

High

## TestID

[[TEST-074]]

## TestArtifact

Planned cleanup verification

## CodeRef

[[REQ-074]]

## Status

Planned
