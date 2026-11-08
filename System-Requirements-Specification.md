# System Requirements Specification

## Document Control

- System of interest: `VITechnologies/projectbuddy` and its governed use of
  operator-provided execution infrastructure.
- Version: living system baseline; system-level verification is planned.
- Owner: Engineering and the operator.
- Status: requirements baseline, not a claim that every allocated software
  requirement is implemented or that a release is qualified. The software
  requirements retain their individual statuses in
  [[Requirements-Traceability-Matrix]].

## System Purpose

Provide a public, project-agnostic engine for provisioning LabVIEW build
environments, registering runners, and executing configured SBOM reporting.
The system also provides a governed path for qualifying and releasing the
engine. A consumer supplies its own configuration and infrastructure; the
engine is not a consumer-specific deployment.

## System Scope And Boundary

The system includes ProjectBuddy's scripts, workflows, container definitions,
qualification and release controls, and the lifecycle of resources created
by an authorized invocation. Operators, consumer repositories, provisioner
hosts, VirtualBox, guest operating systems, GitHub, LabVIEW, VIPM, Grype,
Dependency-Track, and other package or source services are external actors or
dependencies. A provisioned VM is a controlled resource, not proof that its
host or external services are trustworthy.

In scope are Windows and Ubuntu VM provisioning, runner registration,
native Windows and containerized SBOM paths, project registration, fleet
observation, operator escalation, documentation governance, and the planned
qualification-to-managed-release boundary. Out of scope are consumer-specific
credentials and project data, a native Linux SBOM pipeline, licensed
activation as an automated LabVIEW phase, direct unmanaged GitHub release
writes, and capabilities not listed in the
[[Architecture-Packet#capability-matrix-and-release-boundary]].

## Stakeholders And Operational Context

| Role | Need | Priority |
| --- | --- | --- |
| Consumer maintainer | Supply project configuration and deliberately pin the engine used by the consumer. | High |
| Operator | Provision and qualify only authorized resources with visible failures and safe recovery. | High |
| Host administrator | Provide supported host tools, capacity, credentials, and a trusted host boundary. | High |
| Engineering | Derive software behavior and tests from the system contract without embedding private infrastructure. | High |
| Verifier | Bind evidence to the candidate, invocation, VM, runner, dependencies, and cleanup. | High |
| Release operator | Prevent an unqualified or ambiguous managed release effect. | High |

Typical operations are: register a configured project; create and prepare a
VM; perform any required human LabVIEW activation; register a runner; run a
configured SBOM pipeline; observe fleet state or escalate a blocker; and,
once implemented and proven, qualify a candidate through the ordered
Docker/VM conveyor before managed release. Each operation has its own
authorization and evidence boundary.

## Assumptions

- Operators supply valid identities, configuration, access, licensing, and
  capacity; those inputs are not precommitted consumer state.
- Host administrators and root are trusted for the VM boundary. A
  noncooperating process using the same host identity remains in scope.
- GitHub, host tools, guest images, and package services are external
  dependencies whose availability or correctness is not implied by a local
  test.
- Existing manual or historical evidence applies only to its recorded
  candidate and environment. Missing current evidence is not a pass.

## Constraints

- Accepted ADRs remain unchanged; stronger qualification and release rules
  require a reviewed successor to `ADR-0006`.
- Never interrupt a healthy live snapshot; a reserved numbered snapshot is
  not the committed current snapshot.
- Credentials, activation values, raw captures, VM disks, saved states, and
  private known-hosts data are not published as qualification artifacts.
- A `FAIL` or `UNKNOWN` qualification result blocks dependent managed
  effects. Direct unmanaged publication is outside that guarantee.
- Windows guest provisioning on a Windows host and Ubuntu runner registration
  from a Windows host are not claimed by the selected release matrix.

## System Requirements

The verification entries below identify the system-level intent. They do
not upgrade the status of an allocated software test: system verification
remains planned until the applicable end-to-end evidence is independently
reviewed.

| ID | Requirement | Rationale | Fit Criterion | Verification |
| --- | --- | --- | --- | --- |
| SYS-REQ-001 | The system shall support consumer-specific configuration without committing private deployment identities or automatically changing consumer pins. | A reusable public engine must not silently adopt one consumer's state. | Required VM identities and project configuration are supplied externally; only disclosed narrow-purpose reference templates are exceptions; pin changes remain deliberate. | Planned system review; `TEST-001`, `TEST-002`, `TEST-003`. |
| SYS-REQ-002 | The system shall provide operator-invoked project onboarding and human-escalation capabilities. | Configuration and unresolved blockers need explicit, observable handling. | Invalid project configuration is rejected before registration writes; upsert, issue enablement, label, and escalation behavior matches the allocated software requirements. | Planned system review; allocated `TEST-004`, `TEST-005`, `TEST-006`, `TEST-030`, `TEST-031`, `TEST-040`. |
| SYS-REQ-003 | The system shall restrict VM provisioning to supported host/guest combinations with verified base-OS media. | Host OS and guest OS are independent capability dimensions. | Windows guest provisioning uses the documented Linux-host path; Ubuntu public provisioning supports its documented Linux and Windows hosts; a missing or mismatched ISO checksum blocks creation. | Planned host/guest integration verification; `TEST-013`, `TEST-021`. |
| SYS-REQ-004 | The system shall establish independently verified authenticated management readiness before dependent Windows guest provisioning. | A port, screenshot, log marker, or unauthenticated response is not readiness proof. | Current VM, attempt, boot, installer identity and exit, encrypted WinRM command, and intended configuration are independently bound as specified by the allocated requirements. | Planned lifecycle verification; allocated `TEST-015`, `TEST-042` through `TEST-050`, and `TEST-063`. |
| SYS-REQ-005 | The system shall preserve unrelated Windows guest service and security settings during bootstrap. | Provisioning must not silently change unrelated guest policy. | Update services, network-profile categories, firewall scope, and local-account token-filter policy satisfy `REQ-051` through `REQ-054`. | Planned configuration comparison; `TEST-051` through `TEST-054`. |
| SYS-REQ-006 | The system shall bind VM-control mutations to the verified VM identity and a safe operation state. | Names and point-in-time observations cannot safely authorize mutations. | The UUID is revalidated, mutations are serialized, shutdown acknowledgement is distinguished from observed poweroff, and snapshotting or unknown state blocks mutation. | Planned identity, shutdown, and snapshot verification; `TEST-014`, `TEST-041`, `TEST-055`, `TEST-057`, `TEST-064`. |
| SYS-REQ-007 | The system shall preserve provisioning continuity across guest reboot and host-local storage rollback. | A rollback must not erase a pending operation or permit an unsafe success claim. | Current boot is revalidated; transaction identity and intent remain recoverable; ambiguous commits are reconciled before dependent mutation. | Planned continuity and recovery verification; `TEST-056`, `TEST-066` through `TEST-069`. |
| SYS-REQ-008 | The system shall protect credentials and sensitive provisioning evidence throughout their lifecycle. | Provisioning evidence must not expose secrets or private VM material. | Temporary credentials have the required permissions and cleanup; published summaries omit prohibited fields; raw captures, credentials, and VM media remain private. | Planned evidence-lifecycle verification; `TEST-016`, `TEST-017`, `TEST-059`, `TEST-062`, `TEST-065`. |
| SYS-REQ-009 | The system shall keep offline inspection of an inaccessible encrypted guest disk non-destructive without separate authorization. | An access limitation is not permission to modify or decrypt evidence. | Inspection reports the limitation without changing or decrypting the disk. | Planned offline negative test; `TEST-060`. |
| SYS-REQ-010 | The system shall leave LabVIEW product activation to an explicit human action where activation is required. | Licensing activation is outside unattended VM provisioning. | No automated provisioning phase performs LabVIEW product activation. | Planned system review; `TEST-018`. |
| SYS-REQ-011 | The system shall provide the documented noninteractive VIPM activation path for Ubuntu completion. | VIPM activation is a narrower exception to the LabVIEW activation boundary. | The Ubuntu completion phase uses the documented VIPM activation mechanism without claiming automated LabVIEW activation. | Planned system review; `TEST-032`. |
| SYS-REQ-012 | The system shall independently observe tracked VM and runner state for fleet reporting. | Committed inventory or an old success report alone is not current state. | Fleet reporting re-derives the applicable VirtualBox and GitHub runner observations and reports missing or conflicting state. | Planned system review; `TEST-020`. |
| SYS-REQ-013 | The system shall execute configured SBOM reporting through the supported native or containerized path. | Consumers need a reproducible output and explicit platform-specific policy. | A successful configured project produces the documented CycloneDX 1.5 SBOM and per-project run record; an enabled Grype scan produces its documented result, while a supported disabled scan is recorded as skipped. Native Windows and Docker paths retain their documented policy differences, and no native Linux SBOM path is implied. | Planned positive-path integration verification; `TEST-091` and allocated `TEST-007`, `TEST-022` through `TEST-029`. |
| SYS-REQ-014 | The system shall provide independent toolchain and SBOM-artifact checks. | Operators need observable prerequisite and failure-category results. | Toolchain inspection has no side effects; artifact checks distinguish build, policy, and reporting failures as specified. | Planned integration review; `TEST-008`, `TEST-009`. |
| SYS-REQ-015 | The system shall require both Windows and Linux LUnit conditions for a managed release candidate. | A single platform result cannot establish dual-platform test capability. | Both candidate-bound LUnit conditions satisfy the accepted baseline and applicable freshness policy before a managed release effect. | Planned release-gate verification; `TEST-033` through `TEST-036`. |
| SYS-REQ-016 | The system shall provide a versioned read-only decoder for supported LabVIEW Benchmark Actor captures. | Operators need diagnostic interpretation without treating a capture as attestation. | The decoder accepts the documented schema, emits its documented summary, and does not mutate the capture. | Planned system review; `TEST-037`. |
| SYS-REQ-017 | The system shall bind runner registration and its known-answer job to the same freshly provisioned VM. | A job on another runner cannot prove the VM lifecycle. | Registration identity, runner ID, VM UUID and generation, committed Ubuntu snapshot/start when applicable, fresh challenge, and terminal job are independently matched. | Planned end-to-end verification; `TEST-038`, `TEST-058`, `TEST-071`, `TEST-072`, `TEST-079`. |
| SYS-REQ-018 | The system shall bind release qualification evidence to one resolved candidate and invocation. | Evidence for another commit or environment cannot qualify the candidate. | The selected lanes, phase identities, resolved dependencies, and applicable LUnit results identify the same candidate and invocation. | Planned cross-platform verification; `TEST-039`, `TEST-061`, `TEST-070`, `TEST-073`, `TEST-080`. |
| SYS-REQ-019 | The system shall independently protect qualification evidence and VM-control continuity. | A hash or cooperative lock alone cannot establish integrity or exclude an in-scope competing client. | Evidence integrity, rollback-resistant continuity, and uninterrupted host-specific admission are proven or the result is `UNKNOWN`. | Planned adversarial and recovery verification; `TEST-076`, `TEST-077`, `TEST-078`. |
| SYS-REQ-020 | The system shall require safe cleanup of qualification-owned resources before reporting qualification success. | A successful probe with unresolved resources is not a complete qualification. | Each applicable resource is identity-bound and terminal; pending or failed cleanup blocks `PASS` without touching unrelated resources. | Planned cleanup verification; `TEST-074`. |
| SYS-REQ-021 | The system shall require current applicable qualification proof for each managed release effect. | Draft creation and later publication need separate readiness checks. | Missing, expired, revoked, mismatched, or unverifiable required proof blocks the effect; an eligible managed draft is revalidated before publication. | Planned managed-gate verification; `TEST-075`, `TEST-081`, `TEST-084`. |
| SYS-REQ-022 | The system shall reconcile an ambiguous managed release effect before authorizing dependent writes or success. | A lost response does not prove that the remote effect stopped. | Independently recoverable intent, attribution, terminality, and late-effect risk are resolved or the result remains `UNKNOWN`; no blind retry occurs. | Planned reconciliation verification; `TEST-082`, `TEST-085`, `TEST-086`. |
| SYS-REQ-023 | The system shall flag a managed release affected by later proof revocation. | A published release can become affected after its initial verification. | The affected release is signaled and later managed releases are blocked pending an authorized response; no automatic withdrawal is claimed. | Planned incident verification; `TEST-083`. |
| SYS-REQ-024 | The system shall qualify a candidate through the ordered Docker-bracketed VM conveyor. | Docker stations make the transitions between guest families observable. | One candidate and conveyor follow `D0`, `V1`, `D1`, `V2`, `D2`; `FAIL` or `UNKNOWN` halts, a restart begins at `D0`, and stations use the same protected candidate-built harness. | Planned conveyor and evidence verification; `TEST-087`, `TEST-088`. |
| SYS-REQ-025 | The system shall retain governed change and standards-version controls for its release documentation. | Reviewers need a stable basis for interpreting release claims. | Branch governance and the exact standards-review version are recorded; a drift check does not silently change the compliance stamp. | Planned governance review; `TEST-010`, `TEST-011`, `TEST-012`. |
| SYS-REQ-026 | The system shall maintain distinct governed system and software requirements specifications. | A software-only scan cannot establish that the system boundary and stakeholder needs are specified. | The canonical wiki contains both specifications; the scan stages them separately as `docs/requirements/syrs.md` and `docs/requirements/srs.md` and rejects missing or untraceable inputs. | Planned documentation-gate verification; `TEST-089`, `TEST-090`. |

## External Interfaces

| Interface | Inputs | Outputs and boundary |
| --- | --- | --- |
| Operator and consumer | Explicit configuration, candidate/ref, VM identity values, authorization, and externally managed credentials. | Plans, redacted results, escalation, and deliberately pinned consumer changes; secret values stay private. |
| VirtualBox hosts and guests | Verified media, host tools, VM UUID, guest bootstrap and runner inputs. | VM lifecycle observations, protected receipts, runner registration, and identity-bound cleanup. |
| GitHub | Repository/workflow identity and authorized API requests. | Workflow/job/runner observations and, only through a separately gated managed path, release effects. |
| LabVIEW, VIPM, Grype, Dependency-Track, source and package services | Configured toolchain, project manifest, source checkout, and service endpoints. | SBOM, scan, reporting, and run records according to the selected supported path. |
| Standards assurance | Canonical wiki system and software specifications, traceability, architecture, and pinned assurance tool. | Separate governed scan inputs and explicit quality/gate results; no silent substitution of one specification for the other. |

## Quality And Life-Cycle Requirements

Safety and security: unknown identities, active snapshots, missing proof,
unresolved effects, and failed cleanup block dependent operations. Secrets
and raw evidence remain private.

Reliability and supportability: errors are reported explicitly, ambiguous
remote effects remain recoverable, and operators receive actionable
escalation rather than a success-shaped fallback.

Maintainability and traceability: system requirements allocate to software
requirements and verification in [[Requirements-Traceability-Matrix]];
[[Architecture-Packet]] describes the realization and unresolved choices.
The wiki is the canonical authoring surface for both specifications.
