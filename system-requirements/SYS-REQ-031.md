# SYS-REQ-031: Independently score live synthetic UI assistance

## Requirement

The #250 evaluation system shall score deterministic Windows 11 synthetic UI tasks using ground truth independent of the model.

## Rationale

Epic [#250](https://github.com/VITechnologies/projectbuddy/issues/250) must show that evidence-grounded assistance improves a real task outcome while LBA capture remains active. Model self-evaluation cannot establish either correct state recognition or successful task completion. P1 issue [#253](https://github.com/VITechnologies/projectbuddy/issues/253) specifies a reproducible Windows 11 UI workload, a harness-only oracle, and a distinct synthetic-UI MCP server.

## Fit Criterion

A fixed workload version and scenario seed produce the same finite UI-state and evidence-event sequence. The model receives only captured UI evidence and approved tool responses; oracle state is available only to the test harness and is absent from model prompts, MCP results, and agent-visible errors. The test harness records capture-active state and monotonic evidence/response/action timestamps. It scores state grounding, action correctness, and oracle-confirmed task completion as separate outcomes. Calibration records the model digest, guest image and resource profile, host reserve, capture settings, mode, scenario seeds, latency definitions, sample count, and uncertainty. Mode-specific p50/p95 latency and grounding/task-success thresholds remain unset until a reviewed calibration dataset is analyzed and the thresholds are frozen before qualification.

## Verification

[[TEST-124]] and [[TEST-126]] are planned fixture and calibration-protocol cases under [issue #253](https://github.com/VITechnologies/projectbuddy/issues/253). No Windows VM, live capture, or model run has been performed for this requirement.

## Source

[[System-Requirements-Specification]]; [epic #250](https://github.com/VITechnologies/projectbuddy/issues/250); [P1 #253](https://github.com/VITechnologies/projectbuddy/issues/253)

## Priority

High

## TestID

[[TEST-124]], [[TEST-126]]

## TestArtifact

Planned only: deterministic workload/oracle fixtures and a calibration-data scorer that reports separate per-mode latency, grounding, and task-success statistics with sample counts and uncertainty. No threshold values or qualification evidence exist yet.

## CodeRef

Planned under issue #253: Windows 11 synthetic workload, harness-only oracle, capture-time event association, and calibration scorer. Implementation paths are not established yet.

## Status

Planned; no workload, oracle, calibration dataset, or live qualification is implemented.
