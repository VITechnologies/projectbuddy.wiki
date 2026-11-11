# SYS-REQ-029: Trust-bounded local model assistance

## Requirement

The system shall use local Ollama assessments only as bounded, evidence-bound advisory results that cannot bypass deterministic validation or operator authorization.

## Rationale

An installed model, a schema-valid answer, or a completed inference request is not proof that the approved model reviewed all relevant evidence or that the underlying build succeeded. [Epic #229](https://github.com/VITechnologies/projectbuddy/issues/229) isolates this trust boundary from model selection, LBA capture tooling, VM lifecycle, and native-build orchestration.

## Fit Criterion

An assessment is eligible for use only after the caller-approved model identity, input authorization, evidence coverage, output validity, and applicable execution limits have been checked. Failed, cancelled, incomplete, ungrounded, and identity-mismatched results are distinguishable from accepted assessments. No result grants tool authority, changes an approval, overrides a deterministic failure, or establishes native-build proof. Advisory does not mean optional: a feature requiring model review, including [[REQ-108]], cannot claim validity when review is absent or invalid. A bounded sample supports conclusions only about that sample. Private evidence and retained results follow the approved disclosure and retention policy; a shared daemon and model store remain intact on failure. Software allocation covers identity, aggregation, budgets, frame attribution, privacy, lifecycle, and resumption without claiming their implementation.

## Verification

Planned cross-adapter integration verification in [[TEST-118]], supported by [[TEST-111]], [[TEST-112]], [[TEST-113]], [[TEST-114]], [[TEST-115]], [[TEST-116]], and [[TEST-117]]. No new execution or end-to-end conformance evidence is claimed by this requirement.

## Source

[[System-Requirements-Specification]]; [epic #229](https://github.com/VITechnologies/projectbuddy/issues/229)

## Priority

High

## TestID

[[TEST-111]], [[TEST-112]], [[TEST-113]], [[TEST-114]], [[TEST-115]], [[TEST-116]], [[TEST-117]], [[TEST-118]]

## TestArtifact

Planned HTTP-boundary and orchestration regression cases in the existing source-config and assisted-benchmark test suites; each allocated software requirement identifies its target artifacts.

## CodeRef

[[REQ-109]], [[REQ-110]], [[REQ-111]], [[REQ-112]], [[REQ-113]], [[REQ-114]], [[REQ-115]]

## Status

Planned; software allocation and test design, not an implemented or qualified system guarantee
