# Architecture Packet

Satisfies [[Software-Requirements-Specification|repo-standards-review's ARCH gate]]
(`VITechnologies/projectbuddy#10`): architecture description with all 4
required views (Context, Container, Component, Deployment), named
stakeholders and concerns, and retained decision rationale.

## Overview

- System: `VITechnologies/projectbuddy`
- Purpose: a public, project-agnostic engine for provisioning self-hosted
  build/test infrastructure and running native SBOM reporting pipelines
  for downstream consumer repositories.
- Scope: VM provisioning (Windows+LabVIEW, Ubuntu+LabVIEW), native and
  containerized SBOM build/report pipelines, project registration
  (`add-project.yml`), and (new) human-escalation and repo-onboarding
  tooling.

## Stakeholders And Concerns

| Stakeholder | Concern | Viewpoint |
| --- | --- | --- |
| Product (operator/fork owner) | The engine must never assume one fork's private identity/infrastructure | Consumption model, Context View |
| Engineering (agent/contributor) | Changes must be traceable to a requirement and reviewable before merge | [[Software-Requirements-Specification]], Component View |
| Operations (consumer repo maintainer) | Upgrades must be deliberate, never silent/floating | Context View, Deployment View |
| Security | Tokens/secrets must be least-privilege and never leak across repos | Component View (`Enable-RepoIssueTracking.ps1`, `standards-compliance-recheck.yml`'s `persist-credentials: false` fix) |

## Context View

- External actors: the fork owner (operator) dispatching workflows and
  reviewing escalations; contributors opening PRs against `feature/*`
  branches.
- Upstream systems: `svelderrainruiz/repo-standards-review` (the
  authoritative compliance standard this repo is assessed against);
  GitHub itself (Actions, Issues, Releases, Wiki).
- Downstream systems: consumer repositories (e.g.
  `VITechnologies/SandboxSBOMReporting`) that pin this engine's reusable
  workflows/scripts at a specific release SHA; self-hosted runner VMs
  (Windows+LabVIEW, Ubuntu+LabVIEW) this engine provisions; the NI
  LabVIEW/VIPM toolchain those VMs run.

## Container View

| Container | Responsibility | Technology |
| --- | --- | --- |
| VM provisioning (`vm/windows-labview/`, `vm/ubuntu-labview/`) | Create, register, and track self-hosted build/test VMs as GitHub Actions runners | PowerShell, Bash, Python, VirtualBox, NSIS |
| Native SBOM pipeline (root `Run-Pipeline.ps1`, `Build-Sbom.ps1`, `internal/`) | Run the LabVIEW build-and-report pipeline directly on a self-hosted Windows runner (no Linux equivalent exists in this repo; `Run-Pipeline.sh` is a separate, unrelated LabVIEWCLI MassCompile/VI Analyzer tool for NI's own example VIs, not a SBOM pipeline) | PowerShell, Python |
| Containerized SBOM pipeline (`docker/linux-sbom/`, `docker/windows-sbom/`) | Run the same pipeline inside a container image | Docker, PowerShell, Python |
| Project registration (`add-project.yml`, `Add-Project.ps1`) | Validate and upsert a project's pipeline config into a consumer's repository variables | GitHub Actions, Python, PowerShell |
| Human escalation (`New-HumanEscalation.ps1`, `Get-HumanEscalations.ps1`) | Create/update structured, labeled GitHub issues for agent-unsolvable blockers | PowerShell, `gh` CLI |
| Repo onboarding (`Enable-RepoIssueTracking.ps1`) | Idempotently enable Issues + seed the escalation label on a repo | PowerShell, `gh` CLI |
| Standards compliance (`docs/architecture/`, this wiki, `standards-compliance-recheck.yml`) | Stamp and re-check this repo's compliance against `repo-standards-review` | Markdown, GitHub Actions, self-hosted runner |

## Component View

| Component | Container | Responsibility |
| --- | --- | --- |
| `build-virtualbox.ps1`/`.sh` (Windows-LabVIEW) | VM provisioning | Create a VirtualBox VM from an explicit, no-default identity input set |
| `build-virtualbox.ps1`/`.sh` (Ubuntu-LabVIEW) | VM provisioning | Same contract, dual Linux/Windows adapters so either host OS can orchestrate (REQ-021 in [[Software-Requirements-Specification]]) |
| `provision-windows-guest.py` | VM provisioning | WinRM command dispatcher: `shutdown-guest`, `wait-ready` (real round-trip, not bare TCP), `install-vipm`, `install-labview`, `register-runner` |
| `vnc-bootstrap.py`, `vnc-console.sh` | VM provisioning | VNC-based bootstrap/console access to a guest VM; configures WinRM on a fresh Windows guest without relying on `FirstLogonCommands` surviving a restart |
| `winrm-setup-installer.nsi`, `host-bootstrap-installer.nsi` | VM provisioning | NSIS-compiled, non-interactively-runnable bootstrap installers with structural-determinism logging (see `.github/skills/nsis-host-installers/SKILL.md`) |
| `vm/windows-labview/provisioning-manifest.json` | VM provisioning | Versioned schema (`sandbox-sbom-reporting/windows-labview-provisioning@1`) pinning the exact ISO/VIPM/LabVIEW/Actions-runner/PowerShell/NSSM binary hashes this pipeline is proven against |
| `runner-inventory.example.json` | VM provisioning | Versioned schema (`vm-provisioning/windows-labview-runner-inventory@3`) a fork copies to track its own real, fork-local VM/runner fleet |
| `package-vagrant-box.py`, `build-activation-receipt.py`, `verify-*-receipt.py` (Ubuntu-LabVIEW) | VM provisioning | Snapshot-based appliance lifecycle: base -> activated -> package-ready, each transition produces and independently verifies a receipt |
| `Run-Pipeline.ps1` | Native SBOM pipeline | Orchestrate checkout, VIPM manifest/SBOM/scan/publish stages for one project, Windows only ([[Software-Requirements-Specification|REQ-022 through REQ-028]] in the SRS) |
| `Run-Pipeline.sh` | Not part of the SBOM pipeline | A separate, unrelated Linux LabVIEWCLI MassCompile/VI Analyzer tool for NI's own open-source example VIs, analysis-only per its own header comment -- not a native-pipeline counterpart to `Run-Pipeline.ps1`; the Linux-capable SBOM path is the Containerized SBOM pipeline (`docker/linux-sbom/`) |
| `Build-Sbom.ps1` | Native SBOM pipeline | Dot-sourced library: DT-mode resolution/readiness, `pipeline-run.json` lifecycle, VIPM build/package helpers |
| `internal/Pipeline.Stages.ps1` | Native SBOM pipeline | The 8 ordered per-project stage functions (checkout, source-checkout, LVLIBP dependency fetch, manifest, SBOM, Grype scan, policy gate, DT publish) |
| `vipm-exit-codes.json`, `pipeline-config.schema.json` | Native + Containerized SBOM pipeline | Shared VIPM CLI exit-code/remediation lookup and project-config JSON Schema, both mounted into the container images too |
| `linux_sbom_pipeline.py`, `windows_sbom_pipeline.ps1` | Containerized SBOM pipeline | In-container equivalents of the native pipeline's SBOM-producing stages, each with its own complete environment-variable-driven contract ([[Software-Requirements-Specification|REQ-029]]) |
| `Build-LvlibpCandidate.ps1` | Containerized SBOM pipeline | Narrow, single-purpose script building one hosted `.lvlibp` candidate for the `dependencies` repo's own CI, not part of the general pipeline flow |
| `Add-Project.ps1` | Project registration | Local schema/TOML validation + `gh workflow run add-project.yml` dispatch; also calls a consumer-authored credential-reference validator and runtime validator by convention (`.github/scripts/validate-project-registration.py`, `.github/scripts/project_runtime.py`), deliberately not published in this engine itself since each consumer's credential/runtime rules differ (`$WorkspaceRoot`'s own doc comment) |
| `New-HumanEscalation.ps1` | Human escalation | Idempotent create/update of a structured escalation issue |
| `Get-HumanEscalations.ps1` | Human escalation | Cross-repo dashboard of open escalations |
| `Enable-RepoIssueTracking.ps1` | Repo onboarding | Enable Issues + seed the `needs-human-decision` label |

## Deployment View

- Environments: GitHub-hosted `ubuntu-latest` runners (for registration/
  dashboard/escalation logic); self-hosted runners labeled
  `vm-provisioner` (Linux and/or Windows, one per provisioning host) for
  VM-provisioning workflow dispatch; self-hosted runners labeled
  `standards-review-local` for compliance re-checking; the self-hosted
  Windows/Ubuntu LabVIEW VM runners this engine itself provisions, once
  built and registered (consumer-facing build/test capacity, a distinct
  concern from the `vm-provisioner` host that builds them).
- Nodes: VirtualBox VMs provisioned by this engine (Windows 11 + LabVIEW/
  VIPM: single-VM lifecycle, `validate` -> `create-vm` -> `install-vipm`
  -> `install-labview` -> `register-runner`, each phase independently
  dispatch-proven; Ubuntu 24.04 + LabVIEW/VIPM: snapshot-based appliance
  lifecycle -- a base snapshot, an operator-activated snapshot reached only
  after a human completes interactive activation at an operator console
  gate, and an intended package-ready snapshot that would be proven by
  actually building and verifying a signed `.vip` artifact -- **currently
  not reachable**: `provision-ubuntu-vm.yml` has zero successful
  dispatches and its `package-build` phase calls
  `vm/ubuntu-labview/build-vip-package.sh`, which does not exist
  (`VITechnologies/projectbuddy#62`, open)); the physical host machine
  running the `standards-review-local` self-hosted runner (same host
  already running the `VITechnologies/SandboxSBOMReporting` runner, as a
  separate, independently-registered runner instance).
- Runtime dependencies: NI LabVIEW (on provisioned VMs, activated only
  via human-driven interactive steps, never automated -- see
  REQ-018/REQ-019 in [[Software-Requirements-Specification]]) + VIPM
  (LabVIEW-gated: human-activated on Windows; on Ubuntu-LabVIEW, VIPM
  itself is activated non-interactively via `vipm activate
  --direct-vipm-io` as a deliberate, narrower automated exception -- see
  REQ-032 in [[Software-Requirements-Specification]]);
  Docker (for the containerized pipelines); `gh` CLI + GitHub Actions
  (throughout); PowerShell 7+ and Python 3.11+ (cross-platform script
  runtime); VirtualBox + VBoxManage (VM lifecycle control); pywinrm (guest
  command dispatch for the Windows family).
- Active verification, not passive status mirroring: `vm-fleet-status.yml`
  independently re-derives each tracked VM's real GitHub Actions runner
  registration and VirtualBox power state on a 30-minute schedule, rather
  than trusting `runner-inventory.json`'s own self-logged status --
  deliberately designed this way after a live incident where a
  self-reported "success" masked a runner registered under the wrong name
  (REQ-020 in [[Software-Requirements-Specification]]).

## Correspondence And Rationale

- Requirement-to-component notes: see
  [[Requirements-Traceability-Matrix]] for the full `REQ-### -> component`
  linkage.
- Decision rationale: see the ADR Index below.
- Spec-to-CI wiring: `repo-standards-review`'s scanner expects a plain
  checkout, not a separate wiki repo -- resolved in `v0.3.11` by
  `standards-assurance-scan.yml`, which clones this wiki at scan time,
  copies this Architecture Packet to `docs/architecture/overview.md` and
  the SRS/RTM to `docs/requirements/`, then runs the real assurance
  pipeline against that assembled checkout. That copy is ephemeral
  (scan-time only, never committed); this wiki remains the one real
  source of truth.
- Known tradeoffs: `standards-review-local` binds one specific gate
  (compliance re-certification) to one physical machine's private
  credentials and PDF corpus -- deliberately kept off the public
  upstream's own CI token scope (see `docs/architecture/standards-compliance.md`'s
  living re-certification policy), at the cost of that check being
  unavailable on any fork that doesn't set up the same local runner.

## ADR Index

- `ADR-0001`: Adopt GitFlow for release governance (`docs/architecture/adr/ADR-0001-adopt-gitflow-for-release-governance.md`, in the main repo, not this wiki -- see [[Home]] for why ADRs stay there while this packet and the SRS/RTM live here).
