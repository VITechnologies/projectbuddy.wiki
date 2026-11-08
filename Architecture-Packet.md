# Architecture Packet

Satisfies the repo-standards-review ARCH gate with
[[System-Requirements-Specification]] and
[[Software-Requirements-Specification]]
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
  branches (per `ADR-0001`'s documented GitFlow model; in practice, recent
  work has also used more specific topic-branch names like
  `round6-semantic-audit-fixes` for the same `feature/*`-equivalent role).
- Upstream systems: `svelderrainruiz/repo-standards-review` (the
  authoritative compliance standard this repo is assessed against);
  GitHub itself (Actions, Issues, Releases, Wiki).
- Downstream systems: consumer repositories (e.g.
  `VITechnologies/SandboxSBOMReporting`) that pin this engine's reusable
  workflows/scripts -- a release commit SHA for the one genuinely
  `workflow_call`-consumable workflow (`toolchain-smoke-test.yml`) and
  directly-invoked scripts, or a vendored copy for `workflow_dispatch`-only
  workflows (see README's Consumption model); not always a *tagged*
  release specifically -- e.g. `SandboxSBOMReporting`'s separate
  `PROJECTBUDDY_VM_REF` pins a descriptively-labeled, untagged commit SHA;
  self-hosted runner VMs
  (Windows+LabVIEW, Ubuntu+LabVIEW) this engine provisions; the NI
  LabVIEW/VIPM toolchain those VMs run.

## Container View

| Container | Responsibility | Technology |
| --- | --- | --- |
| VM provisioning (`vm/windows-labview/`, `vm/ubuntu-labview/`) | Create, register, and track self-hosted build/test VMs as GitHub Actions runners | PowerShell, Bash, Python, VirtualBox, NSIS |
| Native SBOM pipeline (root `Run-Pipeline.ps1`, `Build-Sbom.ps1`, `internal/`, `Test-SbomArtifact.ps1`, `Test-Environment.ps1`) | Run the LabVIEW build-and-report pipeline directly on a self-hosted Windows runner (no Linux equivalent exists in this repo; `Run-Pipeline.sh` is a separate, unrelated LabVIEWCLI MassCompile/VI Analyzer tool for NI's own example VIs, not a SBOM pipeline) | PowerShell, Python |
| Containerized SBOM pipeline (`docker/linux-sbom/`, `docker/windows-sbom/`, root `Run-LinuxSbom.ps1`/`Run-WindowsSbom.ps1` host-side launchers) | Run the same pipeline inside a container image | Docker, PowerShell, Python |
| Project registration (`add-project.yml`, `Add-Project.ps1`) | Validate and upsert a project's pipeline config into a consumer's repository variables | GitHub Actions, Python, PowerShell |
| Human escalation (`New-HumanEscalation.ps1`, `Get-HumanEscalations.ps1`) | Create/update structured, labeled GitHub issues for agent-unsolvable blockers | PowerShell, `gh` CLI |
| Repo onboarding (`Enable-RepoIssueTracking.ps1`) | Idempotently enable Issues + seed the escalation label on a repo | PowerShell, `gh` CLI |
| Standards compliance (`docs/architecture/`, this wiki, `standards-compliance-recheck.yml`, `standards-assurance-scan.yml`) | Stamp and re-check this repo's compliance against `repo-standards-review` | Markdown, GitHub Actions, self-hosted runner |
| Release automation (`.github/workflows/release.yml`) | Tag and publish a GitHub Release (draft-first) from a matching `CHANGELOG.md` section | GitHub Actions, `gh` CLI |
| Agent orientation (`.github/skills/projectbuddy-identity/`) | Orients an AI coding agent/session on what this repo is, its consumption model, and known open threads | Markdown, YAML (agent-platform skill format) |
| LUnit release gate (planned, `#87`, phased per `ADR-0003`) | Build a fresh, GitHub-hosted-runner ephemeral Windows/Linux LabVIEW container, deploy SHA-256-verified LUnit/LUnit CLI packages (no VIPM), run a pinned-commit `ni/labview-icon-editor` test suite via `LabVIEWCLI`, and gate releases on a passing, commit-bound JUnit report once both a Windows spike and a Linux feasibility spike succeed -- replaces persistent-VM GUI-activation as this engine's proof of real LabVIEW test execution, without retiring the VM families or resolving `#62`'s separate VM-dispatch question | Docker, `nationalinstruments/labview` images, `LabVIEWCLI`, GitHub Actions |
| Agent diagnostics (`#102`, per `ADR-0005`) | Decode `labview-benchmark-actor` VS Code extension capture output (an external, independently-versioned schema this engine does not control) into a structured summary for agent/operator LabVIEW-VM troubleshooting -- read-only, diagnostic-only, never a CI gate | Python |

## Component View

| Component | Container | Responsibility |
| --- | --- | --- |
| `build-virtualbox.ps1`/`.sh` (Windows-LabVIEW) | VM provisioning | Create a VirtualBox VM from an explicit identity input set (`VmName`/`BaseFolder`/`GuestFullName`/`GuestHostname` are mandatory with no default; a few non-identity parameters like the ISO path, guest username, and WinRM port have generic, non-fork-specific defaults) |
| `build-virtualbox.ps1`/`.sh` (Ubuntu-LabVIEW) | VM provisioning | Same contract, dual Linux/Windows adapters so either host OS can orchestrate (REQ-021 in [[Software-Requirements-Specification]]) |
| `provision-windows-guest.py` | VM provisioning | WinRM command dispatcher: `shutdown-guest`, `wait-ready` (real round-trip, not bare TCP), `install-vipm`, `install-labview`, `register-runner`. Its current shutdown helper can report a request as sent even when a transport exception precedes transmission; the planned contract separates that from observed poweroff. |
| `vm/ubuntu-labview/install-actions-runner.sh`, `complete-runner-registration.sh` | VM provisioning | Ubuntu-LabVIEW's `register-runner` phase (REQ-038): SSH/systemd analog of `provision-windows-guest.py`'s `register-runner`, achieving functional parity -- dedicated non-privileged service account, pinned+verified actions-runner tarball, `config.sh` + `svc.sh` registration, and a live `gh api` cross-check of the registered runner (status + labels) rather than trusting the registration command's own exit code alone (REQ-020's discipline) |
| `vnc-bootstrap.py`, `vnc-console.sh` | VM provisioning | VNC-based delivery of the Windows guest installer without relying on `FirstLogonCommands` surviving a restart. Current success uses an unauthenticated HTTP response and does not capture the installer exit; it is not proof of the planned contract below. |
| `winrm-setup-installer.nsi`, `host-bootstrap-installer.nsi` | VM provisioning | NSIS-compiled bootstrap installers with per-step logging (see `.github/skills/nsis-host-installers/SKILL.md`). The current guest installer logs failed steps but does not propagate their failures as its overall result. |
| `vm/windows-labview/winrm-service-bootstrap-installer.nsi` | VM provisioning | Research prototype (not yet wired into any workflow) for a genuine Windows-Service-based WinRM bootstrap alternative to `FirstLogonCommands`/RunOnce, which issue #191's own closing comment found did not survive a Windows-Update-triggered restart |
| `Test-RunnerAdministrator.ps1` | VM provisioning | Windows-only helper checking whether the current identity is a local Administrator; no current caller anywhere in this repo (standalone utility) |
| `vm/windows-labview/provisioning-manifest.json` | VM provisioning | Versioned schema (`projectbuddy/windows-labview-provisioning@1`) pinning the exact ISO/VIPM/LabVIEW/Actions-runner/PowerShell/NSSM binary hashes this pipeline is proven against |
| `runner-inventory.example.json` | VM provisioning | Versioned schema (`vm-provisioning/windows-labview-runner-inventory@3`) a fork copies to track its own real, fork-local VM/runner fleet |
| `vm/windows-labview/batch-provision.sh` | VM provisioning | Serially provisions every `"status": "queued"` entry in `runner-inventory.json` through `register-runner`, with bounded per-VM retry and automatic VNC-console pop-open at `ready-for-activation`; does not yet pass per-VM `guest_hostname`/`guest_full_name` (`VITechnologies/projectbuddy#69`, open) |
| `Register-WindowsRunner.ps1` | VM provisioning | Re-registers a Windows self-hosted GitHub Actions runner service (plan-by-default, requires explicit authorization + `-Run` to mutate) |
| `Register-WslRunnerKeepAlive.ps1` | VM provisioning | Creates a WSL-instance keep-alive scheduled task/shortcut on the runner host |
| `package-vagrant-box.py`, `build-activation-receipt.py`, `verify-*-receipt.py` (Ubuntu-LabVIEW) | VM provisioning | Snapshot-based appliance lifecycle: base and activated transitions each produce and independently verify a receipt (`verify-base-receipt.py`, `build-activation-receipt.py`/`verify-activation-receipt.py`); the intended package-ready transition has no corresponding receipt verifier and `package-build` is non-functional in this engine repo (`VITechnologies/projectbuddy#62`) |
| `Run-Pipeline.ps1` | Native SBOM pipeline | Orchestrate checkout, VIPM manifest/SBOM/scan/publish stages for one project, Windows only (REQ-022 through REQ-028 in [[Software-Requirements-Specification]]) |
| `Run-Pipeline.sh` | Not part of the SBOM pipeline | A separate, unrelated Linux LabVIEWCLI MassCompile/VI Analyzer tool for NI's own open-source example VIs, analysis-only per its own header comment -- not a native-pipeline counterpart to `Run-Pipeline.ps1`; the Linux-capable SBOM path is the Containerized SBOM pipeline (`docker/linux-sbom/`) |
| `Build-Sbom.ps1` | Native SBOM pipeline | Dot-sourced library: DT-mode resolution/readiness, `pipeline-run.json` lifecycle, VIPM build/package helpers, plus the `build.packages` VI-package stage (`Resolve-PackageBuildPlan`) |
| `internal/Pipeline.Stages.ps1` | Native SBOM pipeline | The 6 ordered per-project stage functions (checkout, source-checkout, LVLIBP dependency fetch, manifest, SBOM, Grype scan); `Publish-DependencyTrack` runs upload/metrics then calls the `Test-PipelinePolicyGate` helper as its own last step (not a separate preceding stage) |
| `Test-SbomArtifact.ps1` | Native SBOM pipeline | Verifies a downloaded pipeline artifact against its run record, project config, and `vipm.toml` (REQ-009/REQ-025 consumer); real Pester fixture tests cover all 3 documented failure classes (`scripts/tests/Test-SbomArtifact.Tests.ps1`) |
| `scripts/Test-ToolchainPresence.ps1`, `.github/workflows/toolchain-smoke-test.yml` | Native SBOM pipeline | Reports whether named command-line tools are present/resolved on PATH; `toolchain-smoke-test.yml` is this engine's one `workflow_call`-consumable workflow and the canonical `uses:@sha` pin example (REQ-008) |
| `scripts/Convert-VipbJson.py` | Native SBOM pipeline | Inspects/declaratively patches `.vipb` XML without hand-editing; unit-tested (`scripts/tests/test_convert_vipb_json.py`) |
| `Test-Environment.ps1` | Native SBOM pipeline | Enterprise environment/toolchain auditor validating PowerShell, SVN, Git, VIPM, Syft, Grype, and critical API credentials against minimum version thresholds; no current caller anywhere in this repo (standalone operator utility) |
| `vipm-exit-codes.json`, `pipeline-config.schema.json` | Native + Containerized SBOM pipeline | Shared VIPM CLI exit-code/remediation lookup and project-config JSON Schema, both mounted into the container images too -- actually validated against by `Run-Pipeline.ps1`, `Add-Project.ps1`, and `docker/windows-sbom/windows_sbom_pipeline.ps1`; `docker/linux-sbom/linux_sbom_pipeline.py`'s `load_config()` does its own separate, narrower inline validation instead of validating against this schema |
| `linux_sbom_pipeline.py`, `windows_sbom_pipeline.ps1` | Containerized SBOM pipeline | In-container equivalents of the native pipeline's SBOM-producing stages, each with its own complete environment-variable-driven contract (REQ-029 in [[Software-Requirements-Specification]]) |
| `scripts/Decode-LbaCapture.py` | Agent diagnostics | Decodes a `labview-benchmark-actor` capture directory (schema `labview-benchmark-actor/launch-capture@1`/`.../capture-status@1`) into a structured summary -- per-resource/per-disk stats, peak I/O, `dualPacket` integrity, and source-verified anomaly flags (`ADR-0005`'s Addendum); unit-tested with synthetic fixtures (`scripts/tests/test_decode_lba_capture.py`), 99% coverage |
| `Run-LinuxSbom.ps1`, `Run-WindowsSbom.ps1` | Containerized SBOM pipeline | Host-side launchers: build the respective container image fresh (no cache) from a resolved digest, mount this repository, and run the in-container pipeline; no project is selected by default |
| `docker/windows-sbom/Install-VerifiedNugetPackage.ps1` | Containerized SBOM pipeline | Generic, reusable SHA-512-verify-then-extract helper for any `.nupkg`; restored in `VITechnologies/projectbuddy#76` after an incorrect v0.3.24 removal (a real consumer, `SandboxSBOMReporting`, independently depends on it); real Pester tests (`scripts/tests/Install-VerifiedNugetPackage.Tests.ps1`) |
| `Build-LvlibpCandidate.ps1` | Containerized SBOM pipeline | Narrow, single-purpose script building one hosted `.lvlibp` candidate for the `dependencies` repo's own CI, not part of the general pipeline flow |
| `Add-Project.ps1` | Project registration | Local schema/TOML validation + `gh workflow run add-project.yml` dispatch; also calls a consumer-authored credential-reference validator and runtime validator by convention (`.github/scripts/validate-project-registration.py`, `.github/scripts/project_runtime.py`), deliberately not published in this engine itself since each consumer's credential/runtime rules differ (`$WorkspaceRoot`'s own doc comment) |
| `New-HumanEscalation.ps1` | Human escalation | Idempotent create/update of a structured escalation issue; verifies an existing-issue match against the real issue body client-side (not just GitHub's search index) before treating it as "the" existing escalation |
| `Get-HumanEscalations.ps1` | Human escalation | Cross-repo dashboard of open escalations |
| `Enable-RepoIssueTracking.ps1` | Repo onboarding | Enable Issues + idempotently seed (via `gh label create --force`) the `needs-human-decision` label; a label-create failure is a real, surfaced error, never silently swallowed |
| `.github/workflows/release.yml` | Release automation | `workflow_dispatch`-only: validates `vX.Y.Z` format, rejects a tag that already exists on the remote (via `git ls-remote`, not a local check -- `actions/checkout` doesn't fetch tags by default), extracts the matching `CHANGELOG.md` section to a file, and calls `gh release create --notes-file` (never splicing untrusted content into a `run:` script expression) |
| `.github/skills/projectbuddy-identity/` | Agent orientation | `SKILL.md` + `agents/openai.yaml`: orients an AI agent on what this repo is, its consumption model, and known open threads (issue #188/#191/#280); kept in sync with the real workflow phase lists and `Run-Pipeline.sh`'s real identity as findings in this session's semantic audit repeatedly caught it drifting out of sync |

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
  -> `install-labview` -> `register-runner`; this draft does not establish
  fresh lifecycle proof, and runner-registration proof remains open under
  `VITechnologies/projectbuddy#110`;
  Ubuntu 24.04 + LabVIEW/VIPM: snapshot-based appliance
  lifecycle -- a base snapshot, an operator-activated snapshot reached only
  after a human completes interactive activation at an operator console
  gate, and an intended package-ready snapshot that would be proven by
  actually building and verifying a signed `.vip` artifact. Every phase
  of this lifecycle previously failed immediately via an unconditional
  "Validate Dispatch Contract" step (no `if:` guard) calling
  `.github/scripts/validate-vm-provisioning-dispatch.py`, a genuinely
  generic script dropped during the original engine extraction -- this
  workflow had zero total runs, ever, on either
  `VITechnologies/projectbuddy` or `svelderrainruiz/projectbuddy` before
  `v0.3.28` restored the missing script. **Dispatch-proven as of
  `v0.3.28`**: the restored script's own phase/UUID/path/port validation
  logic now reliably passes a `validate`-phase dispatch and proceeds
  into the real dry-run adapter plan (the reproducible mechanism is the
  restored script's own code, verifiable via `provision-ubuntu-vm.yml`
  re-dispatch any time -- a one-off historical run ID is not cited here
  as the proof, consistent with this SRS's own evidence-citation
  principle; one real `validate`-phase dispatch did confirm this
  live the same day the script was restored). `package-build`
  remains blocked by design, not by a missing file: it calls
  `vm/ubuntu-labview/build-vip-package.sh`, which hardcodes a real
  VI-Technologies project and is deliberately consumer-vendored, never
  part of the generic engine (`VITechnologies/projectbuddy#62`); the
  intermediate phases (`provision-public`, `complete-activation`, etc.)
  have not yet each been individually re-dispatch-proven the same way
  the `validate` phase has; the physical host machine
  running the `standards-review-local` self-hosted runner (same host
  already running the `VITechnologies/SandboxSBOMReporting` runner, as a
  separate, independently-registered runner instance).
- Runtime dependencies: NI LabVIEW (on provisioned VMs, activated only
  via human-driven interactive steps, never automated -- see
  REQ-018 in [[Software-Requirements-Specification]]) + VIPM
  (human-activated on Windows; on Ubuntu-LabVIEW, VIPM itself is
  activated non-interactively via `vipm activate --direct-vipm-io` as a
  deliberate, narrower automated exception, invoked unconditionally
  whenever a VIPM env file is supplied -- this is **not actually gated**
  on LabVIEW's own activation state at runtime, only on an operator
  convention documented in the phase's usage text -- see REQ-032 in
  [[Software-Requirements-Specification]]);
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
  (REQ-020 in [[Software-Requirements-Specification]]). This requires a
  consuming fork's own real, committed `runner-inventory.json`; in this
  public engine repo itself, where no real inventory is ever committed by
  design, the schedule finds nothing to verify and cleanly no-ops rather
  than failing (live-verified: `VITechnologies/projectbuddy` run
  `42338120277`, success, empty matrix). The fork
  (`svelderrainruiz/projectbuddy`) hits a different, distinct gap on the
  same schedule: it has no `vm-provisioner`-labeled self-hosted runner
  registered at all (only `standards-review-local`), so each scheduled
  run queues and GitHub cancels it before it ever starts -- the same
  root cause as the already-documented `standards-review-local`/
  `standards-compliance-recheck.yml` pattern, just for a different
  runner label and workflow, and not yet disclosed anywhere for this
  specific workflow before now.

## Planned Windows Bootstrap Proof Contract

**Status:** planned under `VITechnologies/projectbuddy#114`; no implementation
or fresh live proof is implied. This is a target design for a Windows 11
guest provisioned from the current Linux-hosted workflow. Windows-host
support, including that host's VNC limitation, is a separate follow-up.
`REQ-014` changes the existing automatic hard-poweroff behavior only when
its replacement is implemented. `REQ-039` and the consumer's documented
Linux/Windows live-proof gates for enabling workflow mutation are not
relaxed.

The previous VBox-log marker, screenshot-size, and unauthenticated HTTP
checks can yield false confidence; those findings are not a diagnosis of a
particular failed VM. The old installer also attempts to disable update
services, change Public profiles, enable Basic and unencrypted WSMan, and
set the machine-wide remote-admin token-filter policy. None of those
settings is assumed to be the cause of the historical failure.

### Boundaries And Inputs

- Every action after creation uses the verified VirtualBox UUID, not a name
  alone. For an existing VM, the caller supplies the expected UUID. For a
  new VM, the host captures the creation result and independently verifies
  the registered UUID before continuing.
- `allow_hard_poweroff` is a boolean, false by default and explicitly
  supplied per run. `authorize_bootstrap_reapply` is a separate boolean,
  false by default, for each post-initial repair attempt. Initial
  `create-vm` authorizes its first attempt, not later automatic retries.
- The host creates a new UUIDv4 attempt ID and verifies VM state before
  mutation. Snapshotting or unknown state blocks mutation even when a
  destructive fallback was authorized. The existing graceful and ACPI
  budgets remain 300 and 120 seconds; longer retries are not the remedy.
- An exclusive host lock keyed by the verified UUID serializes all
  ProjectBuddy mutations of that VM, including attempts invoked under
  different names. For initial creation, serialize by the requested name
  until the newly created UUID is verified and its lock acquired. An
  unsafe or unavailable lock fails closed. The lock is held for the whole
  operation, including evidence finalization, and must be shared by all
  participating engine processes on the host. It does not govern third-party
  VirtualBox clients. UUID and state are checked immediately before each
  mutation, but that recheck alone cannot close a concurrent third-party
  snapshot race; a verifiable interlock or exclusive-control mechanism is a
  feasibility gate for live mutation.
- Before starting a powered-off VM, the host prepares a fresh serial file
  in an owner-only directory and configures VirtualBox UART1/COM1 to write
  to it. A port conflict, unsafe path, permission failure, or inability to
  verify the actual attachment is a failure; an existing unrelated UART1
  is never overwritten. For an in-guest reboot while the VM remains
  running, the same serial file remains in use and the host records a fresh
  byte boundary before the reboot. For a new host power-on, prepare a new
  protected file while powered off. If a running VM has no verifiable
  COM1/file attachment, report unknown rather than changing live hardware
  or inventing a serial result.
- VNC may deliver the first launcher, but a screenshot, UI input, log
  marker, or HTTP response is not a success signal. Before starting NSIS,
  the launcher checks an elevated interactive Windows session, an Explorer
  process in that session, `SystemSetupInProgress=0`, `OOBEInProgress=0`,
  and `ImageState=IMAGE_STATE_COMPLETE`; missing or contradictory evidence
  is unknown and prevents NSIS configuration. These predicates require
  validation on the actual Windows image. VNC must be authenticated and
  bound to host loopback before it accepts connections, with the effective
  binding independently checked; inability to enforce that order fails
  closed. No specialize-pass or RunOnce injection is introduced.
- The host forwards the selected guest's TCP 5985 to `127.0.0.1` on the
  configured host port. The client uses NTLM with message encryption
  required, and the guest rejects unencrypted WSMan and disables Basic
  authentication. There is no silent protocol downgrade. This does not
  claim TLS certificate-based peer authentication: the host, VirtualBox,
  and guest are trusted, and identity correlation is not remote attestation.
  The host independently verifies that the forward belongs to the selected
  VM and adapter.
- The authorized remote identity must already have the necessary
  privileges. The installer never changes network-profile categories,
  `LocalAccountTokenFilterPolicy`, or the startup/running state of
  `wuauserv`, `UsoSvc`, or `InstallService`.

#### VirtualBox Control And Snapshot Interlock: Source Findings

The public [VirtualBox Main API](https://www.virtualbox.org/sdkref/index.html)
and the versioned [7.1.12 SDK reference](https://download.virtualbox.org/virtualbox/7.1.12/SDKRef.pdf)
document the following capabilities. The target host's installed version
was not queried in this checkpoint; the SDK's applicability and behavior
on each supported host remain separate proof gates.

- [`lockMachine`](https://www.virtualbox.org/sdkref/interface_i_machine.html#af28da645b00a821547d9cb8e92f8b7b0)
  documents a write lock for exclusive settings changes, but a `Shared`
  request can link to an existing session for VM control, including
  snapshots. If there is no existing lock, that request can instead obtain
  a write lock; the actual session type must be inspected. The
  [`ISession` documentation](https://www.virtualbox.org/sdkref/interface_i_session.html)
  explicitly permits multiple sessions to control a running VM. Neither a
  ProjectBuddy UUID lock nor a VirtualBox session lock alone establishes
  exclusive VM control against other clients.
- [`unlockMachine`](https://www.virtualbox.org/sdkref/interface_i_session.html#a87571b3c87d705ee013b24f135f43715)
  is required for a locked session; its documentation warns that failure
  to unlock can result in an `Aborted` machine and lost settings changes.
  It also says the session need not become `Unlocked` immediately after
  the call. Neither condition proves that an already accepted VM operation
  has stopped; session-type and failure behavior need host-specific proof.
- [`takeSnapshot`](https://www.virtualbox.org/sdkref/interface_i_machine.html#ab39f2d35139941c3c2eb1afcc1b5a319)
  can initiate a live snapshot of a running VM and returns both the UUID of
  the snapshot to be created and an `IProgress` object. The snapshot UUID
  and the progress object's task ID identify different things and must not
  be interchanged. A successful snapshot becomes the current snapshot; a
  reserved numbered inventory entry alone is not completion evidence.
  [`powerDown`](https://www.virtualbox.org/sdkref/interface_i_console.html#a6c075ddcc92517eff59fbd17db7f54e5)
  also returns an `IProgress` for its asynchronous operation.
- [`IProgress`](https://www.virtualbox.org/sdkref/interface_i_progress.html)
  describes asynchronous tasks, a `completed` flag, and a result code
  valid only after completion. `waitForCompletion(timeout)` limits the
  wait; it does not itself establish that the operation was canceled.
  The distinct `IProgress.timeout` property can automatically cancel a
  cancelable task, and `cancel()` fails when the task is not cancelable.
  A cancellation request or a timed-out wait is not terminal evidence
  without independently confirmed completion and result.
- [`findProgressById`](https://www.virtualbox.org/sdkref/interface_i_virtual_box.html#a63c678334dd2ee7fe809c495249c324b)
  can find a progress object currently known to VBoxSVC and returns an
  error for an unknown ID. The API also exposes a
  [`progressOperations` array](https://www.virtualbox.org/sdkref/interface_i_virtual_box.html#a7fe92d79c4a1473561ced90d05fbb068).
  The reviewed documentation does not establish their completeness,
  retention, VM/operation identity binding, or recovery after a client
  failure, storage rollback, or server restart. An absent ID or lookup
  error alone therefore cannot prove that a possibly accepted command did
  not run or will not complete.
- [`IMachine::state`](https://www.virtualbox.org/sdkref/interface_i_machine.html#a9653e9d996d60fc54e8bed22179d92b2)
  and [`currentSnapshot`](https://www.virtualbox.org/sdkref/interface_i_machine.html#ac785dbe04eccc0793d949d6940202767)
  are observations. The latter can change on take, delete, or restore.
  The cited APIs do not establish an atomic interlock spanning a state
  read, a dependent mutation, and other clients. The documentation reviewed
  also does not establish whether an already accepted operation survives
  client exit; neither survival nor cancellation may be assumed.

Before dependent mutation, a separately proven resource-side boundary must
cover the verified VM, exclude or coordinate relevant competing clients,
and account for previously accepted operations throughout the protected
interval. Even a successfully completed known task and matching current
snapshot are insufficient to exclude a later competing operation. If the
boundary, the terminal outcome, or quiescence is unproven, remain `UNKNOWN`
and do not mutate, including by hard poweroff. No control-boundary mechanism
is selected by this research.

#### Candidate Control-Admission Boundaries: Source Limits

The [Oracle 7.1 component documentation](https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/TechnicalBackground.html#technical-components)
describes local clients of a particular VBoxSVC process as running under the
same host account. This is an architectural description, not proof that
other principals or all control paths are excluded. The deployed release,
host identities, endpoints, and effective permissions have not been checked.
The following are unselected candidates or shortcuts, not proven controls.

| Candidate or shortcut | Documented building block | Limit and required proof |
| --- | --- | --- |
| Cooperative UUID file lock | Linux [`flock(2)`](https://man7.org/linux/man-pages/man2/flock.2.html) normally provides advisory locking; remote filesystems can have different semantics. Locks follow open file descriptions and can remain held by duplicated or inherited descriptors. | A process that does not take the lock can bypass that cooperation. Coordinator exit or lock release does not establish that an already accepted VM command stopped; descriptor inheritance and terminal recovery need separate proof. |
| Separate configuration or web service | Oracle documents [`VBOX_USER_HOME` configuration selection](https://docs.oracle.com/en/virtualization/virtualbox/7.1/user/TechnicalBackground.html#vboxconfigdata-global); the [7.1.12 SDK](https://download.virtualbox.org/virtualbox/7.1.12/SDKRef.pdf) describes both the web service and direct COM/XPCOM access. | Selecting a configuration directory is not a documented exclusive-control fence. Disabling or authenticating the web service alone does not prevent local Main API clients. |
| Linux identity, broker, and endpoint permissions | Linux [pathname permissions](https://man7.org/linux/man-pages/man7/path_resolution.7.html) and [Unix sockets](https://man7.org/linux/man-pages/man7/unix.7.html) provide possible building blocks. | DAC alone does not distinguish processes with the same filesystem identity; `CAP_DAC_OVERRIDE` can bypass file permission checks, and abstract sockets do not use pathname permissions. The actual VirtualBox transports, other access paths, process identities, and effectiveness of any additional enforcement are unverified. |
| Windows COM access control | Microsoft documents [COM registry access permissions](https://learn.microsoft.com/en-us/windows/win32/com/accesspermission) and [process-wide security configuration](https://learn.microsoft.com/en-us/windows/win32/com/setting-processwide-security-through-the-registry). | A registry ACL is not by itself proof of effective policy: an application can set process-wide security through `CoInitializeSecurity`. The installed VBoxSVC registration, effective policy, alternate routes, and same-identity clients are unverified. |

Any proposed boundary must identify the verified VM, all relevant control
and storage paths, and the participating identities, including whether
same-identity clients and privileged host principals are in scope. It must
demonstrate that in-scope bypasses are denied or coordinated throughout the
protected interval, and independently reconcile operations accepted before
the boundary took effect. Excluding future clients does not drain an old
asynchronous command. Actor and host-compromise boundaries remain operator
decisions; absent a proven applicable boundary, dependent mutation remains
`UNKNOWN`. Investigating or changing actual host permissions, identities, or
services requires separate authorization.

### Guest Components And Boot Identity

The host hashes the intended NSIS executable and supplies that expected
hash with the non-secret attempt metadata. The VNC-delivered launcher
independently hashes the selected executable and refuses to start it on a
mismatch, read failure, or inability to prevent replacement of the checked
file before execution. The executable is launched from verified read-only
media or a protected staging location with a proven same-file check. Any
separately executed helper must also be verified or embedded in the
verified payload. It starts the matching executable with
`Start-Process -Wait -PassThru`, captures the returned process's actual
exit code, and reports it over serial. The source commit and binary hash
are separate identifiers, not a claim of reproducible-build attestation. A
launch request, a zero child exit, and independently verified ready state
are three separate facts. A reboot or
launcher failure before an exit report leaves the attempt unknown. The
launcher and NSIS receive only non-secret VM, attempt, and policy
identifiers as arguments; credentials are not embedded in shell commands,
script bodies, process arguments, serial records, or logs. Post-Setup guest
secrets travel only over an authenticated encrypted input stream; VNC
credentials are not passed as process arguments. The actual protected-input
and VNC-control mechanisms require feasibility proof: the current VNC
client and `VBoxManage` invocation both put the VNC password in process
arguments, and the current console command can print it.

The initial Windows account password is a separate, pre-WinRM case. The
existing unattended template has password fields and the builder supplies
a password file; protected local unattended media may continue to carry
that secret. Protect the host password file, generated answer files and
media with verified owner-only custody before use, and never publish them.
Prove when Setup no longer needs the media, then detach and clean up its
host-side copies without interrupting an active Setup. Preserve interrupted
media privately until it is safe to remove. Guest-side copies and their
access controls also need verification. File removal on SSD is not a
claim of cryptographic erasure.

NSIS owns configuration changes and installs a separate read-only boot
witness **after OOBE**, not during specialize. The witness checks actual
state on boot and upon an authorized recheck; it never repairs drift,
disables itself after success, or treats a completion marker as proof.
Its sole guest-state write is a boot-evidence UUID in a protected
`REG_OPTION_VOLATILE` key under an NSIS-owned registry parent. A service
restart in the same boot reuses the value; a full guest restart must
discard it and cause a new UUIDv4 to be created. Microsoft specifies that
[RegCreateKeyEx](https://learn.microsoft.com/en-us/windows/win32/api/winreg/nf-winreg-regcreatekeyexw)
ignores the volatile option for a key that already exists. The witness
must not assume an existing key is volatile merely because it requested
that option; unverified key provenance or lifetime is unknown, not a
reason to delete it silently. Failure to create or read the key is also
unknown, not a fallback to a timestamp. This evidence-only write is not a
configuration repair. The service identity, required read permissions,
and verification of key lifetime remain feasibility gates; do not silently
elevate it.

The parent stores the non-secret VM UUID, current attempt ID, expected
policy descriptor, and its hash under a restrictive ACL. Before a managed
reboot of a running VM, the host arms the next attempt ID through the
authenticated encrypted channel and confirms that the guest stored it;
failure aborts the reboot. The witness reports that ID after boot. An
authorized recheck on the current boot similarly arms a new attempt and
signals the witness; it does not run NSIS. For the initial attempt, NSIS
establishes this metadata and boot ID after the launcher's Setup and
elevation checks. A standalone recheck produces a `readiness-recheck`
receipt for current state only; it is not fresh-start or reboot proof. If
a prior boot ID is known and has changed, classify the situation as a
possible guest-only reboot and block continuation pending corroboration.

If a VM is already powered off and no new attempt was armed before it
stopped, its first boot report may contain the last attempt ID and is
diagnostic only. After startup, arm the new ID through authenticated
WinRM, or use an explicitly authorized non-repair VNC recheck launcher if
WinRM is unavailable, then record a fresh boundary and request a witness
recheck. Only that new attempt's record can satisfy readiness. An
initially-off VM with no earlier boot baseline can prove a fresh start
after observed off/on and current readback, but not a full Windows kernel
restart or a prior-to-current reboot comparison. Its receipt uses
`fresh-start`, not `managed-restart` or `guest-reboot`, and cannot satisfy
`TEST-061`'s reboot proof.

Windows [Fast Startup](https://learn.microsoft.com/en-us/windows/win32/power/system-power-states)
can restore a hibernated kernel after shutdown. Microsoft documents that an
HKLM volatile key is discarded when its hive unloads on a full shutdown,
not simply whenever a VM is observed off. An off/on transition with an
unchanged or unverifiable boot ID therefore cannot satisfy
`managed-restart`; report the reboot proof as unknown. Do not silently
disable Fast Startup or change the shutdown policy to obtain a pass.
Supported guest behavior and the chosen shutdown path need explicit proof.

An unplanned guest-only reboot cannot be armed in advance. Preserve the
last verified boot baseline; any automatic witness output carrying the old
attempt ID is diagnostic only. After reconnecting, arm a new attempt
through authenticated WinRM or an explicitly authorized non-repair VNC
recheck, record a fresh serial boundary, and request a new witness record.
Compare the independently obtained boot observations against the retained
baseline. If the baseline, new status, or corroboration is unavailable,
the outcome remains unknown; do not relabel it as a fresh start or
automatically rerun NSIS.

The last verified baseline and any known, unresolved reboot-proof
obligation must survive process restarts under protected host custody.
The client must not replace the baseline or treat pending proof as cleared
because an attempt failed or returned `UNKNOWN`. A valid resolution may
already have committed before a response was lost; independently recover
that state rather than overwriting it with the older local baseline.
Omitting a baseline or issuing a readiness-recheck or runner-registration
request must not clear the pending obligation. Lost, corrupt, or
unavailable continuity is unknown, not proof that no baseline ever
existed. The storage format,
integrity checks, atomic recovery, and coordination with the UUID lock are
feasibility gates; they must be specified and tested before implementation.
The separately authorized baseline-free `fresh-start` after observed
off/on never proves an earlier guest-only reboot.

An informational `readiness-recheck` may establish current readiness
without resolving a separate pending reboot obligation. Its `PASS` is
not permission to continue a dependent lifecycle or registration phase.
Those phases must re-read continuity under the UUID lock and remain
`UNKNOWN` while any applicable obligation is pending; they cannot infer
its absence from a recheck receipt, which does not encode pending state.
For such a blocked dependent phase, `checks.boot=UNKNOWN` and the reason
is `REBOOT_PROOF_UNAVAILABLE`, even if the current boot ID is readable.
The affected proof-collection or recovery attempt may still run and may
resolve only the obligation it independently proves. The recheck still
requires the same boot ID when a baseline is known.

#### Candidate Host Continuity Design

The following is a design candidate, not an implemented or approved storage
mechanism. A protected, versioned per-VM journal would retain the verified
VM UUID, a generation, the last accepted boot baseline and any associated
source observation, unresolved obligations and the baseline each depends
on, and the identity and hash of any committed terminal receipt. A new
verified baseline must not erase the historical baseline needed by another
unresolved obligation. An attempt can resolve only obligations whose
specific proof requirements it meets.

A separate, trusted anti-rollback anchor would bind the journal head's VM
UUID, generation, and digest. A checksum, MAC, atomic rename, or protected
directory alone cannot detect restoring an older, otherwise valid journal.
Restoration of older host-local storage is within the required fault model.
The anchor must itself resist the rollback being considered and must not
be restored with the journal; a second file in the same rollback domain is
not sufficient. Candidate authorities, host support, privilege, custody,
durability, recovery, and the boundary against host or guest compromise
remain unproven. If the journal and anchor can both be rolled back, or
their agreement and provenance cannot be verified, continuity is `UNKNOWN`.
A single independently rollback-resistant authority that durably stores
the whole state could meet the same invariant instead. Neither mechanism
is selected; this is not a hardware or remote-attestation claim.

#### Authority Candidates And Source Limits

The following comparisons are read-only research, not a selection, host
capability check, deployment plan, or approval to transmit state to any
third party.

| Candidate | Documented properties | Unresolved proof boundary |
| --- | --- | --- |
| Protected local journal | Linux [`rename`](https://man7.org/linux/man-pages/man2/rename.2.html) atomically replaces an existing pathname; [`fsync`](https://man7.org/linux/man-pages/man2/fsync.2.html) says a separate directory sync is needed for the directory entry. Windows [`FlushFileBuffers`](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-flushfilebuffers) flushes a file's buffers. | These operations do not detect a valid older host-state image. Actual filesystem, storage, crash-recovery, and custody guarantees need host-specific proof. |
| Protected journal plus physical-host TPM counter | TPM tool documentation describes an [eight-byte counter index](https://raw.githubusercontent.com/tpm2-software/tpm2-tools/master/man/common/nv-attrs.md) modified through increment, and an authorized operation can [delete an index](https://tpm2-tools.readthedocs.io/en/latest/man/tpm2_nvundefine.1/). | Physical TPM identity, ownership, authorization, command availability, resource limits, counter lifecycle, journal-digest binding, migration, and crash recovery are unproven. A guest vTPM or any TPM state restored with the journal is not automatically independent. |
| Independently operated transactional authority | As an example, [etcd](https://etcd.io/docs/v3.5/learning/api_guarantees/) documents durable atomic KV transactions and linearizable reads by default. | Its own snapshot can restore older data, so its availability or a larger revision alone is not anti-rollback proof. Independent custody, recovery, identity, network authorization, and confidentiality remain unproven. |
| Retained immutable object versions | As an example, [S3 Object Lock](https://docs.aws.amazon.com/AmazonS3/latest/userguide/object-lock.html) protects specified object versions during their retention or hold. | New versions and delete markers can still be added; retention alone does not establish the latest trusted head. No cloud account, service, or data transfer is assumed or authorized. |

Any eventual backend must meet the same candidate authority contract:

1. A verified read binds the authority identity and epoch, VM UUID,
   generation, complete protected state, and committed receipt history.
   Missing state, unverifiable origin, an unexpected epoch, or an
   unavailable authority is not genesis and remains `UNKNOWN`.
2. Before dispatch, establish that the exact request remains recoverable
   across host-storage rollback through independently durable intent or
   a proven equivalent authority-enumeration and fencing mechanism.
   Ambiguous preparation is `UNKNOWN`, not permission to dispatch.
3. A compare-and-commit binds the expected head and a unique transaction
   ID to the complete proposed transition. It can report committed only
   after the state and any terminal receipt are durably and authentically
   bound. A definite conflict changes no state for that invocation; an
   ambiguous response is `UNKNOWN`. The UUID mutation lock remains
   necessary and is not a third-party VirtualBox interlock.
4. Reconciliation of an ambiguous transaction verifies the exact
   transaction ID and contents against trustworthy current state or
   retained committed history. A retry or a later conflicting request
   does not establish that the earlier request failed. Reusing an ID for
   different contents is rejected, and history needed to settle an
   unresolved transaction cannot be silently discarded.

Microsoft documents that [`ReplaceFileW`](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-replacefilew)
does not support `REPLACEFILE_WRITE_THROUGH`; some failure cases may leave
the replaced pathname absent or renamed. Flags that ignore ACL merge errors
can also report success without preserving ACLs. Therefore neither the
old pathname nor its custody may be assumed after an error or ignored ACL
failure. [`MoveFileExW`](https://learn.microsoft.com/en-us/windows/win32/api/winbase/nf-winbase-movefileexw)
documents cross-volume moves as copy/delete operations; do not equate
those with same-volume atomic replacement. The exact Windows durable
commit protocol remains a feasibility gate.

Windows [TPM Base Services](https://learn.microsoft.com/en-us/windows/win32/tbs/command-blocking)
restricts TPM commands; on Windows 10 version 1809 and later the TPM 2.0
allowlist is fixed in the driver. This source does not establish whether
the required commands are available to the intended identity on a target
host. Microsoft also says a successful
[`Tbsip_Submit_Command`](https://learn.microsoft.com/en-us/windows/win32/api/tbs/nf-tbs-tbsip_submit_command)
submission can still contain a TPM failure response. Both layers must be
checked; do not change platform policy or retry an uncertain increment
blindly. A TPM counter alone does not authenticate a journal's contents.

etcd's [restore procedure](https://etcd.io/docs/v3.5/op-guide/recovery/)
can restore a snapshot with older application data and optionally bump the
store revision. A higher revision therefore cannot prove that pending
obligations or the latest accepted state survived. Likewise, S3
[`If-None-Match`](https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html)
can succeed when a versioned object's current version is a delete marker;
that success is not proof of baseline-free genesis. Both cases require
independently verified continuity or remain `UNKNOWN`.

An authority write or TPM command whose response is lost may have taken
effect. Recover by checking the independently authenticated current state
and the exact intended transaction, rather than assuming failure or
issuing a non-idempotent increment again. The required reconciliation,
authority-restore detection, and multiple-host coordination are
unproven; an ambiguous result cannot release a success receipt.

#### Candidate Ambiguous-Commit State Machine

The operator selected host-storage rollback as an in-scope fault. This
contract does not select an authority, prove protection against authority
compromise or rollback, or authorize a TPM operation or external service.
Unverifiable authority continuity remains `UNKNOWN`. The required
independence, custody, and concurrency guarantees are implementation and
live-proof gates, not assumptions that the local model establishes.

A versioned request must bind the authority identity and epoch, verified VM
UUID, unique transaction ID, operation and target obligation, expected
generation and complete head digest, complete proposed state, any terminal
receipt, and the applicable authorization or fencing context. Its exact
canonical encoding, digest, and authority protocol remain to be specified.
No credential, recovery material, or raw guest evidence may enter the
request or its history.

| State | Required behavior |
| --- | --- |
| Not dispatched | A verified pre-dispatch failure makes no authority transition and authorizes no dependent mutation. If dispatch cannot be excluded, use `UNKNOWN` instead. |
| Intent established | Before sending the transition, prove that its exact identity and contents remain discoverable if host storage rolls back. Independently durable intent is one candidate; complete authority enumeration plus fencing is another. A lost or ambiguous preparation response must itself be reconciled before dispatch. |
| In flight or response uncertain | Treat the affected obligation as blocking and do not release success or overwrite the authority with a cached earlier state. A timeout, malformed response, lost reply, or unverified TPM response is `UNKNOWN`. |
| Committed | Verify the exact ID and contents against a fresh authenticated current state or sufficiently retained authenticated history. A committed result establishes history, not present readiness; re-read current state under the UUID lock and independently satisfy all phase, authorization, and VM-state gates before any dependent action. |
| Conflict | A verified conflict proves only that the particular invocation did not change state. After any earlier ambiguous invocation, do not infer its outcome from a later conflict without independently proving the earlier transaction was closed without commit. |
| Unknown | Retain the effective block and preserve the intent, relevant baselines, and receipt evidence. Missing local intent, missing current state, or an unverifiable authority is neither failure proof nor baseline-free genesis. |

Deduplication must check the transaction ID and exact bound contents before
reapplying a compare-and-commit. The ID is unique within the authority
identity, epoch, and VM UUID. An exact committed retry returns the original
result without advancing the state; the same ID with different contents is
rejected. Retain the binding or a sufficient tombstone until old requests
cannot reappear, including after host rollback. A backend that cannot prove
this behavior, including a bare non-idempotent TPM increment, is not safe
to retry blindly.

A missing transaction in a current read does not prove that an earlier
request failed: the request may still be in flight and commit after that
read. A definite no-commit conclusion requires complete authenticated
history and a proven authority-side closure or equivalent fencing that
prevents that request from committing later. Fencing a request or client
must itself be durable and its result verified. If an intent registration,
authority write, or fence has an ambiguous result, reconciliation must
cover that operation too; local absence is not a substitute.

One candidate for lost local intent is an authority-enforced per-VM writer
fence. An authenticated new session conditionally advances a monotonic
writer generation against the verified current head; every authority
transition atomically checks that generation and its owner. If an old
transaction commits first, the fence conflicts and the current state and
history must be re-read. If the fence commits first, the old writer's later
transition is rejected. A fence whose reply is lost remains uncertain; a
freshly verified state and a new conditional claim may recover only if
the authority proves atomicity, unique session identities, complete
history, and rollback resistance. These semantics are not equivalent to
blindly repeating a TPM increment.

The fence is only an authority-side candidate. It does not stop a VM
command already delivered to VirtualBox, prevent third-party snapshot
operations, or provide a resource-side interlock. A separate proven
quiescence or enforceable VM-control boundary remains necessary before a
dependent mutation; a token that VirtualBox never validates is not such
proof. Cross-host ownership, stale clients, authority recovery, and
fence-counter limits remain unproven.

The authority may already have committed a valid resolution and removed an
obligation before its response is lost. During uncertainty the client
treats that obligation as blocking, but must not overwrite the committed
state with its old local copy or claim the authority retained it. Once
the exact committed transition is proven, its stored receipt may be
returned only as historical. It cannot establish current readiness, and
other unresolved obligations and their baselines remain in force.

An authority's independently verified current head and the necessary
transaction history must survive the specified host-storage rollback.
If the authority and its purported anti-rollback proof are restored
together, or their epoch, freshness, custody, or complete history is
unverifiable, the client remains `UNKNOWN`. The project-local UUID lock
alone does not fence another host, an old in-flight authority operation,
or a third-party VirtualBox snapshot.

Under the verified VM's lock, persist and anchor an obligation before
starting a managed operation that could require reboot proof. For an
unexpected reboot, compare the current boot with the retained baseline and
durably record the obligation before authorizing continuation. If the
process crashes before that observation is recorded, a later attempt must
compare the then-current boot with the retained baseline again; inability
to do so is `UNKNOWN`. This relies on the separate replay and boot-ID
provenance gates, not on the host lock excluding third-party VM actions.

Persist a validated terminal receipt and its state transition together,
then verify the durable journal and anchor before releasing a success
receipt. A crash after commit but before delivery may replay the exact
committed receipt as a historical result; it is not fresh current-readiness
evidence. A crash before commit cannot clear the obligation. A missing,
torn, unanchored, ahead-of-anchor, behind-anchor, or mismatched journal is
`UNKNOWN`; recovery must not silently choose an older valid generation.
How to make the journal and anchor transition crash-safe on each supported
host remains an implementation and live-test gate.

An absent file is not proof of an empty history. Baseline-free
`fresh-start` requires independently established, protected genesis for
that VM, proving that there is no earlier accepted baseline or pending
obligation in the trusted continuity domain. If that distinction cannot
be established, report `UNKNOWN`, even after observing off/on. Initializing
or adopting a VM without trustworthy prior continuity requires a separate
recovery design and authorization; it must not silently erase history.

Treat snapshot or saved-state restoration as capable of replaying
guest-local metadata and boot identity. A fresh attempt ID and serial
boundary alone do not rule out such a replay. Oracle documents that a
running snapshot can retain guest memory and resume execution at the
snapshot point when restored; see [Snapshot Contents](https://www.virtualbox.org/manual/topics/working-with-vms.html#snapshots-contents).
Detecting or excluding a restore, and binding any accepted evidence to the
current VM state, is a feasibility gate; unresolved replay makes the
affected proof `UNKNOWN`.

A changed volatile boot ID alone is insufficient to prove a guest-only
reboot: the volatile key might have disappeared without an OS restart. An
additional independently established boot observation is required, but
its source, comparison rules, failure modes, and receipt representation
remain a feasibility decision. Microsoft describes System-log event ID 12
from `Kernel-General` as an OS-start event in its
[reboot-history guidance](https://learn.microsoft.com/en-us/troubleshoot/windows-server/performance/troubleshoot-unexpected-reboots-system-event-logs).
It is a candidate, not an approved or proven source: availability,
provider identity, log continuity and clearing behavior, and correlation
with the current boot require proof. Windows Event Log
[strict subscriptions](https://learn.microsoft.com/en-us/windows/win32/api/winevt/ne-winevt-evt_subscribe_flags)
can reject a missing bookmark and report missing records, but do not by
themselves establish current-boot identity or exclude snapshot replay. A
partially accepted query cannot establish complete evidence. Until a
suitable source is specified and validated, a guest-only reboot outcome is
`UNKNOWN` and cannot satisfy `TEST-061`.

The candidate observation must be independent of the volatile key, usable
with the verified VM and current boot, and comparable with the retained
pre-reboot baseline. Missing, stale, or inconsistent source data, and
resets or interruptions without independently established cause and
continuity, are `UNKNOWN`. Microsoft documents
[GetTickCount64](https://learn.microsoft.com/en-us/windows/win32/api/sysinfoapi/nf-sysinfoapi-gettickcount64)
as elapsed milliseconds since startup, with typical 10-16 ms resolution.
Its behavior across suspension, VM restore, and a delayed post-reboot sample
requires proof; a new uptime greater than the baseline cannot by itself
rule out a reboot. A boot time calculated from wall-clock time minus uptime
can change when the wall clock changes and is not sufficient on its own.

#### Candidate Guest-Reboot Comparisons

No source in this table is selected or live-proven. All comparisons require
verified VM identity, protected baseline continuity, current-attempt
status and encrypted authenticated readback, known boot-ID provenance, and
an effective guard against snapshot or saved-state replay. The guest and
host are trusted within the documented custody boundary; these observations
do not attest a compromised guest or host.

| Candidate | Potential contribution | Blocking uncertainties |
| --- | --- | --- |
| `QueryUnbiasedInterruptTime` | A strictly lower current counter than a prior verified sample is a possible independent indication of a counter reset. | Reset without reboot, overflow, VM suspension/restore behavior, source access, and binding each sample to its actual boot must be excluded or proven. Equal or higher values are inconclusive, including after a real delayed reboot. |
| `GetTickCount64` | A strictly lower current uptime is another possible reset indication. | It has the same reset, replay, binding, and delayed-sampling concerns; its sleep behavior differs from the unbiased counter and needs target-guest proof. |
| Kernel-General event 12 | A validated new OS-start event may supply an independent observation. | A strict bookmark alone does not establish complete log continuity, current-boot correlation, or protection against replay. Cleared, rotated, incomplete, or ambiguous logs are unknown. |
| `LastBootUpTime` | A restart date/time may aid diagnostics. | It is not documented as a unique or tamper-resistant boot ID; clock changes and replay prevent assuming a comparison is conclusive. |

For the first counter candidate, Microsoft documents
[`QueryUnbiasedInterruptTime`](https://learn.microsoft.com/en-us/windows/win32/api/realtimeapiset/nf-realtimeapiset-queryunbiasedinterrupttime)
as a 64-bit count in 100-nanosecond units that starts at system startup,
advances on clock interrupts while working, excludes sleep and hibernation,
and is unaffected by user or Windows time-service clock adjustments.
Checked Windows builds have a documented approximately 49-day offset.
These documented properties do not prove the target VM's reset, wrap,
restore, or trust behavior.

A possible comparison stores a baseline sample only after verified current
readiness. Obtain each baseline and current sample over the authenticated,
encrypted channel, bracketed by reads of the same protected boot ID; both
bracketing IDs must match the corresponding fresh witness boot ID. The
baseline and current records must identify the same verified VM, and the
current record must bind a newly armed attempt and serial boundary. The
raw counter is independent of the registry UUID; the UUID only labels the
boot being sampled. Counter-query errors, mismatched brackets, stale
attempts, uncertain key lifetime, unproven replay exclusion, or a possible
counter reset or wrap unrelated to reboot remain `UNKNOWN`.

Only if all those guards and the target-specific counter assumptions have
been independently proven could a changed boot ID plus a strictly smaller
unsigned counter support guest-only reboot corroboration. Equal or larger
counts, including a real reboot followed by a sufficiently delayed sample,
remain `UNKNOWN`; waiting longer does not establish a negative result.
Store the protected samples as canonical unsigned 64-bit decimal strings
to avoid lossy JSON-number conversion. A future versioned corroboration
record must be validated and bound to `bootEvidenceSha256`; an arbitrary
digest is not proof. Until that source and record are approved and
validated, guest-only reboot and `TEST-061` remain `UNKNOWN`, even when a
local model's assumed guards produce a conditional match.

#### Candidate Negative-Test Matrix

These are planned expectations, not evidence that the candidate works on
Windows or VirtualBox. A synthetic conditional match never constitutes a
production `PASS`.

| Stimulus | Required result |
| --- | --- |
| Changed boot ID after key deletion in the same boot, with equal or increasing counter | Guest-only proof is `UNKNOWN`; retain the prior baseline. |
| A real reboot followed by an equal or higher sampled counter | Guest-only proof is `UNKNOWN`, not proof that no reboot occurred. |
| Lower counter with unproven key lifetime, source behavior, non-reboot reset, wrap, or restore exclusion | Guest-only proof is `UNKNOWN`, regardless of the changed boot ID. |
| Wrong VM, stale attempt, old serial boundary, failed query, mismatched boot-ID brackets, or malformed unsigned counter | Reject the observation and retain the prior baseline and pending obligations. |
| Observed off/on with unchanged or unverifiable boot ID | Managed-restart proof is `UNKNOWN`; do not infer a full kernel restart. |
| Missing or corrupt continuity, journal and anchor mismatch, or both restored in the same rollback domain | Continuity is `UNKNOWN`; a missing file cannot establish fresh-start genesis. |
| Pending obligation followed by same-boot readiness recheck | Current readiness may pass in that limited phase, but the obligation persists and dependent continuation is blocked. |
| Crash before or during pending-state commit | Do not start a managed mutation without the durable obligation; ambiguous recovery is `UNKNOWN`. |
| Crash after a committed terminal decision but before delivery | Replay only the exact committed receipt as historical, not as current readiness. |
| Two unresolved obligations, with proof satisfying only one | Resolve only the proven obligation; retain the other and its referenced baseline. |
| Windows replacement partially fails, TPM submission returns a TPM error, or an authority-write response is lost | Report `UNKNOWN`; do not assume the previous pathname survived or repeat a non-idempotent increment blindly. |
| A delete marker hides a retained object version, or a restored authority advertises a bumped revision | Do not infer empty genesis or current continuity; require independently verified state. |
| Intent preparation is lost or ambiguous before dispatch | Do not send the transition until exact recoverable intent or an equivalent proven enumeration and fence is established. |
| A pending-obligation commit succeeds but its reply is lost | Block mutation while uncertain; after exact reconciliation, recheck the current obligation and all mutation gates. |
| A resolution commit succeeds but its reply is lost | Treat the obligation as blocking while uncertain; recover the committed state and exact receipt as historical, not fresh readiness. |
| The exact same committed transaction is submitted again | Return the original committed result without a second state change or increment. |
| A transaction ID is reused with different contents or expected head | Reject the reuse and change no state; do not infer the result of a different ambiguous request. |
| A current read has no matching transaction while a prior request may still be in flight | Remain `UNKNOWN`; a later commit must not invalidate an assumed no-commit conclusion. |
| A later invocation conflicts after an earlier response was lost | Reconcile the earlier exact transaction; the later conflict alone proves nothing about its result. |
| A host-local journal and request cache roll back while the independent authority remains current | Do not accept the old cache; independently recover and verify the current state and exact intent or remain `UNKNOWN`. |
| An authority and its anti-rollback proof roll back together | Do not accept their mutual agreement as current continuity; remain `UNKNOWN`. |
| Two coordinators submit different transactions against the same head | At most one transition commits; the other cannot overwrite it and remains blocked until its own outcome is established. |
| Committed history, transaction binding, epoch, custody, or a required fence is missing or unverifiable | Remain `UNKNOWN`; neither a cached receipt nor a larger generation proves safe recovery. |
| An authority-side fence commits before an old in-flight transaction | The old writer's transaction is rejected; verify complete current state before any new action. |
| The old transaction commits before a competing fence | The stale fence conflicts; a fresh fence and read must retain the committed transaction and any obligation. |
| A fence response is lost and the old session identity is unavailable | A new conditional claim may proceed only with independently verified current state and proven authority fencing; never blindly increment a counter. |
| Authority fencing succeeds while a VirtualBox command is already in flight | Do not infer VM quiescence or snapshot exclusion; require a separate proven resource-side boundary. |
| Another control session attaches while a VM session holds a write lock | Do not infer third-party exclusion from the VirtualBox lock; without a separately proven boundary, remain `UNKNOWN`. |
| A snapshot wait times out, cancellation is unavailable, or cancellation has no confirmed terminal result | Do not infer quiescence or interrupt a healthy snapshot; block dependent mutation. |
| A command may have been accepted but its progress ID is lost, lookup fails, or enumeration is unproven | Do not infer that the command failed or stopped; retain the obligation and remain `UNKNOWN`. |
| A snapshot UUID or numbered inventory entry appears while completion is unconfirmed or the current snapshot name and UUID do not match | The reserved entry alone is not proof of commitment or quiescence. Keep mutation blocked unless separately proven completion or quiescence and the required current-snapshot checks establish safety; do not interrupt serialization. |
| A completed snapshot and current-snapshot check are followed by an unexcluded competing client | A past completion and point-in-time read do not establish an interlock for the next mutation. |
| A second control process shares the broker's OS identity but bypasses its protocol | Do not infer its exclusion from owner-only DAC; require a proven boundary for that actor or remain `UNKNOWN`. |
| An alternate `VBOX_USER_HOME` is selected | Configuration selection alone does not establish exclusive control of the VM. |
| The web service is disabled while local COM/XPCOM control remains available | Do not treat web-service isolation as a complete VM-control boundary. |
| Pathname permissions are restricted but an abstract endpoint or a principal with DAC-bypass capability can reach an in-scope path | Do not infer exclusion from the pathname mode; require proof for the actual endpoint and actor. |
| A Linux `flock` candidate has an inherited or duplicated descriptor when the coordinator exits | Do not assume the lock was released; account for all retained descriptors and fail closed if ownership is uncertain. |
| The last engine-lock descriptor closes while a VirtualBox operation may still be active | Lock release or later reacquisition does not prove the earlier VM operation is terminal. |
| A Windows COM registry ACL exists but effective process-wide security or alternate control routes are unverified | Do not infer that competing clients are excluded. |

Each producer serializes access to COM1 with a guest-local named mutex
restricted to the launcher, installer, and witness identities. It writes
one complete UTF-8 JSON line and flushes before releasing the mutex;
the producer closes its COM handle after each record. An unavailable mutex
or serial I/O is a local producer failure; missing channel evidence is
`UNKNOWN` to the host. This design must
be proven with the actual guest and VirtualBox; the serial stream is not
cryptographically authenticated and is never a substitute for the
separate WinRM and host-identity checks.

### Serial Event And Receipt Shapes

Each serial line is a JSON object followed by LF, at most 2048 bytes
including that LF, UTF-8 without a BOM, with exactly these required keys:

| Key | Value |
| --- | --- |
| `schema` | `projectbuddy/windows-bootstrap-event@1` |
| `vmUuid`, `attemptId` | Lowercase canonical UUID strings |
| `bootId` | Lowercase UUID string, or `null` only when boot identity is unavailable |
| `event` | `launcher-start`, `launcher-result`, `installer-start`, `installer-exit`, or `boot-state` |
| `state` | `STARTED`, `PASS`, `FAIL`, or `UNKNOWN` |
| `reason` | `null`, `SETUP_INCOMPLETE`, `NOT_ELEVATED`, `PAYLOAD_INVALID`, `INSTALLER_START_FAILED`, `INSTALLER_FAILED`, `CONFIG_DRIFT`, `READBACK_FAILED`, `UNAVAILABLE`, or `INTERRUPTED` |
| `exitCode` | Signed 32-bit process exit code for `installer-exit`; otherwise `null` |
| `policySha256` | Lowercase SHA-256 of the expected policy descriptor, or `null` when not yet available or unreadable |

The permitted combinations are:

| Event | Permitted state and reason | Exit and identity conditions |
| --- | --- | --- |
| `launcher-start`, `installer-start` | `STARTED`, `reason=null` | `exitCode=null`; neither is success. |
| `launcher-result` | `FAIL` with `NOT_ELEVATED`, `PAYLOAD_INVALID`, or `INSTALLER_START_FAILED`; or `UNKNOWN` with `SETUP_INCOMPLETE`, `PAYLOAD_INVALID`, `INSTALLER_START_FAILED`, `UNAVAILABLE`, or `INTERRUPTED` | `exitCode=null`; a missing child result is never synthesized. |
| `installer-exit` | `PASS` with `reason=null` for exit zero; `FAIL` with `INSTALLER_FAILED` for nonzero | The real child exit code is required. |
| `boot-state` | `STARTED` with `reason=null`; `PASS` with `reason=null`; `FAIL` with `CONFIG_DRIFT`; or `UNKNOWN` with `READBACK_FAILED` or `UNAVAILABLE` | `exitCode=null`; `PASS` requires current non-null `bootId` and matching `policySha256`. |

For an installer attempt, exactly one `launcher-start` precedes either a
terminal `launcher-result` or one `installer-start` followed by the real
`installer-exit` or an interrupted `launcher-result`. After a successful
exit, the launcher requests a fresh witness check; a matching `boot-state`
must occur after that exit record. A definite drift failure cannot become
a pass within the same attempt; a subsequent explicitly authorized recheck
is required. The host rejects duplicate JSON keys, unknown fields, invalid
types, oversized or partial lines at the deadline, mismatched identifiers,
and contradictory or out-of-order installer events. Records before the
current file boundary are never evidence. The host evaluates the latest
complete boot-state for the expected boot and attempt, then performs a
separate current WinRM readback. Guest strings, raw command output, and
exception text are not allowed in these records.

The expected policy descriptor is UTF-8 JSON with sorted keys, no
insignificant whitespace, and these fields: `schema`
(`projectbuddy/windows-winrm-policy@1`), `guestPort` (5985),
`hostAddress` (`127.0.0.1`), `hostPort` (1-65535), `guestAdapterMac`
(12 uppercase hexadecimal digits), `allowedRemoteAddress` (the expected
canonical IPv4 NAT source address), `listenerTransport` (`HTTP`),
`listenerAddress` (explicit `*` or `IP:` followed by the selected canonical
IPv4 address), `serviceStartupType` (`Automatic`), `serviceState`
(`Running`), `firewallRuleName` (`ProjectBuddy-WinRM-HTTP`),
`firewallEnabled` (true), `firewallDirection` (`Inbound`),
`firewallAction` (`Allow`), `firewallProtocol` (`TCP`), `firewallProfile`
(`Any`),
`allowUnencrypted` (false), `basic` (false), and `negotiate` (true). The
host hashes those exact bytes with SHA-256. The expected source comes from
verified host configuration or an explicit operator input, and is checked
against the selected guest adapter and observed NAT path; it is not an
assumed gateway. If that path cannot be proven, readiness fails. The guest
witness and independent host readback compare individual properties as
well as the policy hash.

An authorized installer run may narrow or replace a legacy rule only when
its complete normalized fingerprint matches an engine-created legacy rule:
`VmProvisioning-WinRM-HTTP` / `VM Provisioning WinRM HTTP`, or
`SandboxSbom-WinRM-HTTP` / `Sandbox SBOM WinRM HTTP`, respectively, each
inbound, enabled, allow, TCP 5985, all profiles, with unrestricted address,
interface, program, and service filters. The fingerprint alone is not proof
of provenance: ownership must also be established by protected installation
evidence or an explicit operator attestation identifying the exact rule. A
different fingerprint or an ambiguous owner is not silently modified. The
new owned rule restricts the selected interface and verified NAT source;
the installer does not enable broad built-in rules. An unmanaged rule that
prevents proving the effective restriction blocks success rather than being
silently deleted.

The host emits a redacted JSON receipt with exactly `schema`
(`projectbuddy/windows-bootstrap-receipt@1`), `engineCommit` (full
40-character lowercase commit SHA or `null` if unavailable),
`installerSha256`, `policySha256`, and `bootEvidenceSha256` (lowercase
SHA-256 strings or `null` if unavailable), `vmUuid`, `attemptId`, `bootId`,
and `priorBootId` (lowercase canonical UUID strings or `null` when
unavailable), `phase` (`initial-bootstrap`, `authorized-rerun`,
`readiness-recheck`, `fresh-start`, `managed-restart`, `guest-reboot`, or
`register-runner`),
`outcome` (`PASS`, `FAIL`, or `UNKNOWN`), `reason`
(`null`, `IDENTITY_MISMATCH`, `VM_STATE_UNSAFE`, `LOCK_UNAVAILABLE`,
`SERIAL_UNAVAILABLE`, `SERIAL_INVALID`, `SETUP_INCOMPLETE`,
`NOT_ELEVATED`, `PAYLOAD_INVALID`, `INSTALLER_FAILED`,
`INSTALLER_START_FAILED`, `INSTALLER_INTERRUPTED`, `CONFIG_DRIFT`,
`REPAIR_NOT_AUTHORIZED`, `REBOOT_PROOF_UNAVAILABLE`,
`WINRM_AUTH_FAILED`, `WINRM_ENCRYPTION_FAILED`,
`CONFIGURATION_MISMATCH`, `RUNNER_NOT_AUTHORIZED`,
`RUNNER_API_UNAVAILABLE`, `RUNNER_MISMATCH`, or `EVIDENCE_UNAVAILABLE`),
`installerExitCode` (signed 32-bit integer or `null`), and `checks`.
`checks` contains exactly `identity`, `vmState`, `lock`, `serial`, `boot`,
`rebootCorroboration`, `installer`, `winrmAuth`, `winrmEncryption`,
`configuration`, and `runner`, each `PASS`, `FAIL`, `UNKNOWN`, or
`NOT_APPLICABLE`.

Identity, VM state, lock, serial, boot, WinRM authentication, encryption,
and configuration apply to every phase. Installer applies only to initial
bootstrap and authorized rerun; runner applies only to runner registration;
`rebootCorroboration` applies only to guest-only reboot. Non-applicable
checks must be exactly `NOT_APPLICABLE`, and applicable checks cannot be
`NOT_APPLICABLE`. A managed restart requires a non-null `priorBootId`
different from `bootId` and observed off/on; a guest-only reboot requires
that comparison and a separately verified corroboration record. A
`fresh-start` has no previous boot baseline and is not reboot proof.
A `readiness-recheck` with a known prior boot ID requires the same current
boot ID; without a baseline it establishes current readiness only.

An overall `PASS` requires every applicable check to be `PASS`, a present
engine commit, policy hash, VM UUID, attempt ID and boot ID, and
`reason=null`. Initial bootstrap and rerun additionally require the
installer hash and exit code zero. The installer hash may be absent from
later-phase receipts when no previous installer hash is available; such a
receipt cannot substitute for `TEST-061`'s exact-commit/hash-bound initial
bootstrap proof. `installerExitCode` is `null` in other phases. Once an
independently proven guest-reboot source is specified, its redacted,
schema-validated corroboration record must match `bootEvidenceSha256`;
an arbitrary hash alone is not proof. Until that source is specified,
`rebootCorroboration` is `UNKNOWN` and guest-only reboot cannot pass.

Any applicable `FAIL` makes the overall outcome `FAIL`; otherwise any
applicable `UNKNOWN` makes it `UNKNOWN`. Both require a non-null reason
and return nonzero. A reason must describe an actual blocking condition
with the same outcome, choosing a failure over an unknown if both exist:

| Reason codes | Allowed overall outcome |
| --- | --- |
| `IDENTITY_MISMATCH`, `VM_STATE_UNSAFE`, `NOT_ELEVATED`, `INSTALLER_FAILED`, `CONFIG_DRIFT`, `REPAIR_NOT_AUTHORIZED`, `WINRM_AUTH_FAILED`, `CONFIGURATION_MISMATCH`, `RUNNER_NOT_AUTHORIZED`, `RUNNER_MISMATCH` | `FAIL` |
| `SERIAL_UNAVAILABLE`, `SERIAL_INVALID`, `SETUP_INCOMPLETE`, `INSTALLER_INTERRUPTED`, `REBOOT_PROOF_UNAVAILABLE`, `RUNNER_API_UNAVAILABLE`, `EVIDENCE_UNAVAILABLE` | `UNKNOWN` |
| `LOCK_UNAVAILABLE`, `PAYLOAD_INVALID`, `INSTALLER_START_FAILED`, `WINRM_ENCRYPTION_FAILED` | `FAIL` for an established violation; `UNKNOWN` when the required fact cannot be determined |

Missing required identity or other evidence is `UNKNOWN`, never a pass.
If safe receipt creation or schema validation fails, report a safe error
and return nonzero.

### Lifecycle And Independent Verification

1. Establish verified UUID, attempt ID, protected serial boundary, and
   expected policy. A new VNC attempt may begin only with the Setup and
   elevation checks above. No prior status can establish its completion.
2. Observe the NSIS start and actual child exit. A nonzero exit is failure;
   a missing exit or reboot during execution is unknown. NSIS verifies its
   required steps and actual state before returning zero; repeating an
   explicitly authorized invocation converges the owned configuration
   without duplicates.
3. Require a matching boot-witness record, then perform an authenticated,
   message-encrypted WinRM command. Independently read the listener,
   service, authentication, and firewall properties and compare each with
   the expected descriptor. HTTP 401/503 and bare TCP are never readiness.
4. On subsequent drift or interrupted execution, report failure/unknown.
   The witness does not repair it; only an explicitly authorized installer
   rerun can do so. Do not change unrelated or ambiguously owned state.
5. Before shutdown or media attachment, recheck VM UUID and state. A
   verified WinRM acknowledgement means only `accepted`; a rejection
   means `rejected`, and a disconnect without acknowledgement means
   `unknown`. Poll actual VirtualBox power state independently, then try
   ACPI and, only with this run's separate opt-in, hard poweroff. Never
   mutate while snapshotting or state is unknown; states other than
   `running` and `poweroff` are not silently treated as either. After a
   managed power cycle, require observed off/on, a new boot ID, current
   witness status, and encrypted WinRM readback. A fresh start without a
   prior baseline is reported separately. For a guest-only reboot, require
   an independently proven boot observation in addition to the changed
   boot ID; while the source remains unresolved, report unknown.
6. Only with separately authorized Actions access, obtain a complete
   runner inventory for the intended repository. Confirm one matching
   runner is online with all requested labels, and match its numeric ID to
   the local registration for the running service. Missing permission,
   incomplete pagination, duplicate names, or an ID mismatch is failure.
   Never infer this proof from the registration command's exit alone.

The private serial file and guest logs remain protected local evidence;
only the validated redacted receipt and hashes may be published. A
BitLocker signature is recorded as a signature with protection state
unknown, not as the proven failure cause. Unlocking, decrypting, repairing,
forcing a reader, or mounting media writable requires separate operator
authorization.

### Planned Windows Bootstrap Test Cases

These are planned cases, not test results. Unit fixtures precede any live
work. `TEST-061` additionally needs explicit authorization for a fresh VM
and Actions access.

| Test | Stimulus | Required observation |
| --- | --- | --- |
| TEST-014 | Graceful and ACPI time out, with and without per-run hard-poweroff authorization | Only the authorized run invokes hard poweroff; both honor the 300/120-second budgets and snapshot guard. |
| TEST-041 | Reused name with a different UUID; unknown VM identity | No mutation; the new-VM path verifies the UUID returned on creation. |
| TEST-042 | GUI child returns zero, nonzero, never starts, or is interrupted; witness emits before or after exit | Capture the real exit when available; missing exit is unknown; require a fresh post-exit witness, not zero alone. |
| TEST-043 | Missing, unsafe, disconnected, or malformed serial channel | Non-success without WinRM dependency; protected file mode and attachment are verified. |
| TEST-044 | Old file records, wrong VM/attempt/boot, service restart, full guest reboot, and an existing key of unverified volatility | Reject stale or mismatched records and unverified key lifetime; service restart retains the boot ID and full reboot changes it; old-attempt boot output is diagnostic only. |
| TEST-045 | Old VBox markers, large non-desktop image, open TCP, HTTP 401 and 503 | None alone produces desktop, reboot, or WinRM success. |
| TEST-046 | Reboot with a stale marker, healthy state, drift, or missing witness | Fresh live checks report pass, drift, or unknown without repair. |
| TEST-047 | Run installer twice; inject each required step/readback failure | No duplicate owned rule; actual failures produce nonzero; an old marker cannot bypass verification. |
| TEST-048 | Interrupt an installer or introduce post-bootstrap drift | No automatic repair; one explicitly authorized rerun may converge state. |
| TEST-049 | Encrypted NTLM, unencrypted WSMan, Basic HTTP, and downgrade attempts | Only the authenticated, message-encrypted path succeeds. |
| TEST-050 | Bad credentials, wrong VM, altered listener/service/firewall, and valid policy | Only the matching authenticated current-boot readback passes. |
| TEST-051 | Instrument bootstrap calls with update services in varied initial states | No bootstrap-issued start/stop/startup-type change; compare controlled pre/post state. |
| TEST-052 | Public and Private profiles on multiple adapters | No profile category is changed by bootstrap. |
| TEST-053 | Correct rule, exact legacy fingerprints, mismatched legacy name/shape, and unmanaged broad rule | Only recognized legacy rules are narrowed; ambiguity or unprovable restriction fails without unrelated mutation. |
| TEST-054 | Token-filter policy absent, zero, and one; insufficient remote privilege | No registry write; insufficient privilege is an explicit failure. |
| TEST-055 | Pre-send exception, post-send disconnect, explicit rejection, and acknowledged request | Report unknown, unknown, rejected, and accepted respectively; poweroff is observed separately. |
| TEST-056 | Planned or unplanned reboot; key deletion; equal, lower, or delayed higher counter; source reset or wrap; Fast Startup, clock change, restore, lost or rolled-back journal, crash at each commit boundary, pending obligations, off/on, and an initially-off VM without a baseline | Guest-only proof requires a proven independent source; unresolved replay, counter uncertainty, continuity loss or rollback is unknown. A crash or recheck cannot erase pending obligations. Managed restart requires new boot ID and off/on; fresh-start requires established baseline-free genesis and never proves reboot. |
| TEST-057 | `livesnapshotting`, `onlinesnapshotting`, paused, saved, aborted, unavailable state, and UUID mismatch; competing shared or same-identity sessions, alternate control routes and unproven OS permissions; a timed-out, non-cancelable, failed, or lost progress operation; reserved snapshot entries and distinct snapshot/progress identifiers; crash or rollback before progress-ID recovery | No unsafe VM-control or storage mutation occurs, even with hard-poweroff opt-in. Do not interchange task IDs and snapshot UUIDs; unproven outcome or quiescence, current state, or a third-party interlock blocks mutation. Successful completion and matching current snapshot name and UUID do not exclude later competing operations. |
| TEST-058 | Wrong repo/name/ID/labels, offline runner, duplicate names, incomplete inventory, and correct match | Only the uniquely matched online local/API runner passes; API access is separately authorized. |
| TEST-059 | Unsafe modes, symlinks, raw serial containing a forbidden value, and schema-invalid receipt | Refuse unsafe custody; no raw data or forbidden value reaches a published artifact. |
| TEST-060 | BitLocker signature with unavailable state and a failed offline reader | Report signature and unknown protection state; no force, repair, unlock, or media write occurs. |
| TEST-061 | Fresh disposable Windows guest on Linux host, guest-only reboot, managed power cycle, and runner registration | Exact commit/hash-bound independent live proof passes; preconfigured Vagrant WinRM is insufficient. |
| TEST-062 | Each phase with failed, unknown, missing, or contradictory checks; recheck with a matching baseline and pending obligation; pre/post-exit records; crashes around receipt commit and delivery; unwritable receipt location | No non-pass evidence becomes `PASS`; a recheck never clears reboot proof or authorizes dependent continuation. Only a durably committed receipt may be replayed as historical; invalid event combinations and receipt/schema/custody failure return nonzero. |
| TEST-063 | Matching, mismatching, unreadable, or replaceable NSIS executable | Only the verified same-file payload starts; receipt records source commit and executable hash separately. |
| TEST-064 | Concurrent operations under two names for the same UUID, different UUIDs, and an unsafe lock; if Linux `flock` is considered, duplicated or inherited descriptors across coordinator exit and retained or closed descriptors during `exec` | Same-VM mutations serialize; different VMs can proceed; lock failure does not fall back to unlocked mutation. A retained descriptor can keep a `flock` lock held; lock release or reacquisition alone does not prove an earlier VirtualBox operation stopped. Descriptor cases are conditional on the lock mechanism selected. |
| TEST-065 | Synthetic Setup, guest, and VNC secret canaries through success, failure, and interrupted-Setup paths; VNC listener activation ordering | Values are absent from process arguments, script text, serial records, logs, and receipts; unattended media has verified private custody and safe cleanup; post-Setup guest input uses an authenticated encrypted stream; VNC never accepts connections before authenticated loopback binding is effective. |
| TEST-066 | Older or missing host journal, newer independent head, both copies rolled back, wrong authority identity or epoch, and unavailable protected history | An old or unverifiable view remains `UNKNOWN`; only independently verified current continuity can be recovered, and missing state never proves genesis. |
| TEST-067 | Exact transaction retry, same ID with altered contents or expected head, lost deduplication history, and non-idempotent backend | An exact committed retry returns the original result without another state change; altered reuse is rejected; unproven deduplication or retention prevents blind retry. |
| TEST-068 | Lost replies before and after arm or resolution commit, absent but in-flight request, conflicting retry, multiple obligations, and historical receipt recovery | While the outcome is uncertain, dependent action remains blocked. Reconciliation identifies the exact committed transition without overwriting newer state; a recovered receipt is historical and other obligations remain pending. |
| TEST-069 | Ambiguous intent registration, rolled-back local intent, competing writer fences, stale identities, and writes racing the fence | An unverifiable intent or fence remains `UNKNOWN`; a proven authority fence either follows a recorded earlier commit or rejects the stale write. Authority fencing alone does not establish VirtualBox quiescence. |

Before implementation is called ready, prove serial file semantics and
guest COM access, volatile-key lifetime across service restart and OS
reboot and an independent guest-reboot corroboration source, the
witness's least-privilege identity, Setup/elevation predicates, the NAT
source/firewall scope, the third-party VM-control interlock, same-file
payload execution, NTLM message encryption and protected credential input
without downgrade, unattended-media custody and cleanup, VNC configuration
without secret command arguments, and local/API runner-ID equivalence.
None is established by this draft.

## Planned Cross-Platform Qualification And Release Proof Contract

This section and `REQ-070` through `REQ-086` are **planned**, not evidence
of an implemented gate or successful live qualification. The operator
selected the three lanes and the fresh-VM runner probe below for the
broader provisioning-to-release goal. `ADR-0006` remains accepted and
unchanged; its six checks are a baseline, not evidence that these stronger
conditions are implemented. A reviewed successor ADR is required before
the release policy changes. This draft authorizes no code, VM, service,
host-policy, GitHub Actions, or publication operation.

### Capability Matrix And Release Boundary

| Lane | Guest / VirtualBox host | Required qualification | Non-claims |
| --- | --- | --- | --- |
| `windows-linux` | Windows guest / Linux host | A fresh `create-vm`, current NSIS bootstrap and authenticated WinRM proof, the required guest reboot and managed cycle, VIPM/LabVIEW installation, registration of the same VM, and the known-answer runner job. | A runner job does not prove licensed LabVIEW activation or a production SBOM workload. |
| `ubuntu-linux` | Ubuntu guest / Linux host | A fresh `provision-public`, independently verified public receipt and committed snapshot, safe start of the same VM, registration, and the known-answer runner job. | The job does not prove the separate activation or consumer-specific package-build phase. |
| `ubuntu-windows-public` | Ubuntu guest / Windows host | Fresh public provisioning, independently verified public receipt and committed snapshot, and safe qualification cleanup. | Runner registration and a runner job are not applicable to this public-only lane. |

Windows guest provisioning on a Windows host and Ubuntu runner registration
from a Windows host are not claimed by this release matrix. They need
separate support and proof before being advertised. Ubuntu activation,
licensed workloads, consumer-specific package builds, and private-consumer
adoption remain separately scoped capabilities, not substitutes for these
lanes. A downstream consumer's pinned engine and vendored workflow must be
assessed independently without requiring its private configuration in the
public engine. The Linux `Run-Pipeline.sh` analysis tool is not a native
SBOM pipeline.

The local engine baseline currently routes Windows guest provisioning to a
Linux host and makes Ubuntu `register-runner` Linux-host-only. Ubuntu public
provisioning powers the guest off after making its pre-activation snapshot;
registration requires it running. Thus the same-VM start and lineage above
are planned integration work, not an already demonstrated orchestration.
Historical successful runs establish only their documented, revision-bound
scope; they do not qualify a different candidate commit.

The engine's VM procedure currently describes all five Windows phases as
individually dispatch-proven, while the workflow header describes four
dispatch-proven phases and a manually proven registration procedure.
`ADR-0006` records registration as not yet dispatch-proven at its
authoring time, and `#110` tracks the fresh proof. Reconcile the current
claim with actual run evidence; manual registration and an older
authoring-time statement do not establish that dispatch succeeded. The
Windows workflow also installs `pywinrm` without a version pin, so the
engine commit alone does not identify that resolved dependency. Neither
observation proves the historical WinRM failure's cause.

The current Ubuntu runner installer examines one runner-list response and
suppresses API failures during polling; it does not establish complete
pagination before choosing a matching name. The Windows runner
script instead rejects an incomplete inventory and duplicate names. A
historical Ubuntu registration observation does not establish the
stronger complete-inventory and local-ID matching contract planned here.

### Qualification Lineage And Known-Answer Job

Resolve the engine release target once to a full 40-character lowercase
commit SHA. Each lane uses a new qualification UUIDv4 and a fresh VM and
fresh mutable guest storage created through the candidate's actual
provisioning path from verified inputs. Reusing an already provisioned guest
or restored saved state is not a fresh creation proof. Verify the created
VM UUID independently and bind it and its protected generation to every
later phase. Do not equate a VM name, network port, screenshot, or runner
label with that identity.

For each end-to-end lane:

1. Record the candidate commit, qualification ID, lane, workflow and
   exact phase, run ID and attempt, verified VM UUID and generation, and
   actual dependency identities in protected evidence.
2. Verify the created guest's required bootstrap and checkpoint. For
   Ubuntu, independently confirm the exact current snapshot name and UUID
   and safe power state, then start the same VM; do not restore a snapshot
   or substitute another VM as an implicit shortcut.
3. Under separately authorized Actions access, independently match the
   intended repository, unique online runner ID and expected labels to the
   local runner registration reached through that verified guest. Reject
   duplicate names, incomplete inventories, unavailable permissions, and
   any mismatch. Capture this historical observation before cleanup;
   the runner need not remain online after authorized deregistration.
4. Dispatch a non-secret job to the intended runner and independently
   verify its exact candidate workflow, run ID and attempt, job ID,
   terminal conclusion, runner ID, and challenge response. Labels select
   work but are not proof of runner or VM identity.

Before live execution, the approved proof plan must specify a finite,
positive integer deadline in seconds for cleanup reconciliation in every
lane and, for each end-to-end lane, for runner-online observation, job
queueing, and job execution. No default or increase is assumed by this
draft. Use a monotonic clock and retain the exact run and operation
identities. A missing applicable deadline blocks execution; expiry is
`UNKNOWN`, not proof that a queued or accepted operation stopped. Do not
silently extend a deadline, repeat an ambiguous dispatch, or interrupt a
healthy snapshot to satisfy it. A result observed after the deadline may
reconcile an obligation but cannot retroactively turn that timed-out
attempt into a pass.

For the job, generate a fresh 16-byte cryptographically random challenge
and encode it as exactly 32 lowercase hexadecimal ASCII characters `C`.
If randomness, uniqueness across recoverable qualifications, or the
challenge's provenance is unverified, the result is `UNKNOWN`. The job
computes SHA-256 over the UTF-8 bytes of
`projectbuddy-runner-proof/v1:` followed by `C` and one LF byte. Its
application result is exactly one ASCII line
`projectbuddy-runner-proof/v1:<C>:<64-lowercase-hex-digest>` followed by
LF. The verifier obtains `C` from the protected qualification intent and
computes the expected digest independently; it does not trust a digest
supplied by the job as its own expected value.

For the **offline fixture only**, `C` is
`00000000000000000000000000000001`, the message is 62 bytes, and the
expected digest is
`3f4251ffea125e0eac4da72c5bd16a46249b8da04c040e14dac8c5fe59b53a33`.
This fixed value is never a live challenge. The job receives no guest
password, personal access token, license value, or consumer configuration;
its GitHub token permissions are empty. This probe demonstrates only the
specified calculation on the independently identified runner. A nonce,
hash, runner label, or job exit alone is not guest attestation, an
anti-rollback mechanism, or proof against a hostile host process.

### Evidence, Authority, And Cleanup

The protected evidence envelope retains the qualification and candidate
identities; host/guest lane and actual host build; manifest, image and
installer digests; the source and artifact digest of each applicable
resolved direct and transitive bootstrap dependency; phase and observer
provenance; the verified VM UUID and generation; control-boundary and
continuity evidence; and cleanup outcomes. The two end-to-end lanes also
retain the runner-distribution identity, registration scope and runner ID,
and probe run/attempt/job ID, challenge, and response. Runner and probe
records are not applicable to the public-only lane. Each source and
independent verification result is identifiable. This is a logical
evidence inventory, not yet a complete private wire schema: define its
exact versioned fields, lane applicability, canonicalization, and trust
and transport protocol before implementation. Missing applicable data,
unverifiable origin, fields outside the selected schema, or a cross-record
mismatch cannot become a pass. No credentials, activation values, private
keys, raw guest captures, VM media, or known-hosts contents belong in this
envelope or a summary.

The only publishable qualification summary is a UTF-8 JSON object without
a byte-order mark or duplicate member names and with exactly these fields:
`schemaVersion` = `projectbuddy/release-qualification-summary@1`;
`qualificationId` = a canonical UUIDv4 string; `candidateCommit` = the
full lowercase commit SHA; `lane` = one of the three matrix IDs; `outcome`
= `PASS`, `FAIL`, or `UNKNOWN`; and `reasonCodes` = an array without
duplicates sorted in ASCII lexicographical order. Allowed reason codes are
`INVALID_PROOF`, `MISSING_PROOF`,
`IDENTITY_MISMATCH`, `PROBE_FAILED`, `UNSAFE_BOUNDARY`,
`CONTINUITY_UNKNOWN`, `OPERATION_UNKNOWN`, `CLEANUP_INCOMPLETE`,
`DEPENDENCY_UNKNOWN`, and `DEADLINE_EXCEEDED`. `PASS` requires an empty
array; `FAIL` or `UNKNOWN` requires at least one reason. Reject extra or
mistyped fields. The public-only lane never claims a runner result. A
summary is not itself proof: an independent verifier must authenticate
and reconcile the protected records to which it refers. The storage and
attestation backend are not selected, and summary publication itself
needs approval.

Classify a confirmed failed requirement as `FAIL`; otherwise use `UNKNOWN`
when a required observation, protection, terminal outcome, or cleanup
cannot be established; use `PASS` only when every applicable check passes.
Preserve all applicable reason codes. `FAIL` does not mean an in-flight VM
operation has terminated. Earlier failed or ambiguous attempts remain in
history, and a new qualification cannot proceed past unresolved
obligations merely by generating a new ID.

The same-identity adversary includes deliberate bypass by other processes
under the host identity, including a separate service identity if one is
used. Host administrators/root are trusted not to bypass the boundary.
File modes, ACLs, a cooperative UUID lock, or a configuration-directory
change alone do not prove exclusive access. Establish and independently
verify an enforceable boundary over the VM's relevant control and storage
paths, inherited or transferred handles, and operations already accepted
before the boundary closed. Establish it before the first protected
mutation and maintain it through identity-sensitive observations, runner
proof, cleanup, and evidence finalization; a gap cannot be repaired by a
later healthy observation alone. If admission, continuous coverage,
operation terminality, or snapshot quiescence is unknown, no dependent VM
mutation or qualification pass is allowed. No mechanism is selected or
proven.

Protect continuity against rollback of host-local storage: an older valid
record, missing state, or an untrusted authority cannot establish current
genesis, erase a pending operation, or revive a revoked result. An
independently rollback-resistant authority or equivalent proven design
must preserve the necessary history and obligations. A hash, MAC, local
duplicate, random challenge, or cooperative lock alone is not that proof.
The host-specific access boundary and continuity backend are feasibility
gates for all three qualification lanes.

Plan cleanup before the first live action. After a lane's required
observations, or following a failure or interruption, reconcile in-flight
operations, verify the exact test-owned runner and VM where present, and
deregister, remove qualification-owned temporary credential copies or
secrets, and power off and destroy only the authorized disposable
resources, where present. Do not remove a shared or source credential.
Record independent cleanup evidence.
Never interrupt a healthy live snapshot or infer commitment from a
numbered inventory entry; use `CurrentSnapshotName` and
`CurrentSnapshotUUID` plus terminal-operation evidence. Unsafe or
ambiguous cleanup remains pending and blocks a pass.

### Planned Successor Decision To ADR-0006

The proposed successor would retain the two existing LUnit conditions and
their 90-day artifact limit, add the three selected qualification lanes,
and bind all evidence and the eventual tag to one resolved candidate
commit. Managed draft creation, tag creation, and publication would be
blocked by `FAIL` or `UNKNOWN`. The decision would apply prospectively; it
would not rewrite the accepted `ADR-0006` or retroactively qualify
existing releases.

Separate successful creation and registration runs without protected
same-VM lineage are an insufficient alternative for the end-to-end lanes.
The public-only lane is deliberately narrower and cannot substitute for a
runner proof. Local component tests and the optional cgroup experiment
remain useful diagnostics, not release proofs.

This is a direction for a future reviewed ADR, not an accepted decision.
Select and specify the host-specific enforcement, independently
rollback-resistant authority, and complete private evidence protocol
before production-gate implementation or live qualification. Each live
proof plan also needs approved deadlines. The ADR review and each
subsequent prototype, implementation, lab, Actions, and publication step
require their own operator approval.

### Managed Release Finalization And Open Decisions

The operator selected a guarantee for the ProjectBuddy **managed release
workflow only**. It includes a future managed path to promote an eligible
draft originally created by that workflow, with fresh verification before
publication. The operator selected managed-created drafts only; adoption
of an externally created draft is not part of this path. Direct
publication through a UI, CLI, or API outside that workflow is outside
the guarantee; this draft does not claim to prevent it. The current
`release.yml` implements neither the qualification verifier nor a
managed draft-promotion path.

The managed creation path retains the existing rejection of a version tag
that predates its intent. A promotion may use a tag independently proven
to belong to the same managed draft intent, if a tag exists; it must not
accept an arbitrary pre-existing tag. Resolve the candidate SHA once and
bind both the requested full tag ref and the release to it. Independently
resolve any actual tag to its peeled commit, including an annotated tag
where applicable; an unsupported, broken, mismatched, or unverifiable
reference cannot pass. A concurrent actor creating the same tag remains a
relevant interference with the managed path, even though that actor's
own out-of-band publication is outside the guarantee.

The official [release API](https://docs.github.com/en/rest/releases/releases?apiVersion=2022-11-28#create-a-release)
states that `target_commitish` is unused if the tag already exists.
Passing a resolved SHA as `--target` therefore does not close a tag
check/create race. The inspected sources do not establish when every
draft-creation path creates its tag. Gate draft creation and tag creation
independently, without assuming either order. If a tag is absent during
draft creation, do not claim a binding that has not been established;
before publication, either prove the actual tag target and protect it
through publication, or prove an equivalent atomic create-and-publish
binding. The latter is not established by the inspected sources. A
post-publication readback alone cannot prevent an already incorrect
publication.

The release API's
[get-by-tag endpoint](https://docs.github.com/en/rest/releases/releases?apiVersion=2022-11-28#get-a-release-by-tag-name)
describes published releases; a `404` there does not establish that a
draft is absent. Listing drafts requires sufficient access and complete
pagination, and pagination alone is not proof of a consistent snapshot
while the inventory changes. Unauthorized, incomplete, inconsistent, or
otherwise ambiguous inventories are `UNKNOWN`, not absence. The
[Git reference API](https://docs.github.com/en/rest/git/refs?apiVersion=2022-11-28#create-a-reference)
also uses `422` for validation or abuse conditions; do not interpret
every `422` as an existing tag. The
[CLI release documentation](https://cli.github.com/manual/gh_release_create)
describes separate draft, asset-upload, and publication requests when
assets are attached, and says immutability protections begin only after
publication if enabled. No current repository setting or atomicity across
GitHub and a separate evidence authority is established here.

Before any request that can create a draft, create a tag, or publish a
release, retain an independently durable, recoverable intent. Its logical
inventory includes a unique operation identity; repository identity; full
tag ref; resolved candidate commit; operation kind; managed release ID
when known; required proof identities and policy revision; and workflow
run and attempt provenance. The private schema, authentication, durable
authority, and GitHub-side attribution or exclusion mechanisms remain
unselected. An intent does not itself prove that the remote side effect
occurred or that it was performed by this request.

| State or condition | Required evidence and permitted progress |
| --- | --- |
| `PREPARED` | The exact intent and applicable proof are independently recoverable before dispatch. Missing authority or intent blocks the side effect. |
| `IN_FLIGHT` | A request may have been accepted. A timeout, canceled client, lost response, or indeterminate authorization result does not establish non-commit or terminality. |
| `DRAFT_RECORDED` | An independently identified managed release is confirmed as a draft and linked to its original intent and candidate. Verify any existing tag; do not assume that a draft necessarily created one. |
| `PUBLISHED_RECORDED` | Independently confirm the release ID, published state, actual tag target, and proof link under the selected finalization policy. Readback is necessary but cannot replace prevention of a pre-publication race. |
| `UNKNOWN` or conflict | Preserve the obligation, report it explicitly, and block dependent mutations and success until the exact outcome and possible late effects are reconciled. A confirmed conflict is `FAIL`; ambiguity is `UNKNOWN`. |

A matching tag name and SHA do not by themselves prove that an ambiguous
request created that tag. Another actor may have created an identical
ref. Likewise, a draft with the same tag is not necessarily the intended
draft. No blind retry or new attempt may erase an unresolved request;
retry only under a proven same-intent idempotency and fencing protocol,
and authorize dependent mutations or success only after the outcome and
possible late effects are reconciled. Such a protocol must bind the
operation identity to the complete intended request and prevent duplicate
or substituted effects; GitHub support for it has not been established.
A proven successful earlier side effect still needs current proof
revalidation before a later publication. Protect intent history and
pending obligations against local rollback; a missing journal is not
proof that no request was sent.

Two decisions remain open before a successor ADR or implementation:

1. **GitHub administrator trust.** Decide which GitHub principals can be
   trusted not to alter the managed workflow, tags, evidence, and
   enforcement during finalization. Host root's previously selected
   trust is a separate boundary. Direct unmanaged publication remains
   out of scope under either choice; interference with an in-scope
   managed operation must still be addressed or leave it `UNKNOWN`.
2. **In-flight revocation ordering.** A strict side-effect ordering would
   block an effect if revocation commits first, but needs a proven
   mechanism to order the independent authority and GitHub side effect.
   A committed-authorization cutoff could instead order revocation
   against a durable permit, but its consequences for a revocation
   after that cutoff and before actual publication must be explicitly
   chosen; it must not be silently treated as a post-publication event.
   Neither a preflight check, an ordinary cooperative lock, nor a
   post-publication read proves either policy. Address an LUnit proof
   reaching its existing 90-day limit during finalization as well.

Neither alternative is selected or proven. No production finalization
implementation may be claimed safe until the threat model, ordering,
permissions, recovery and late-request fencing are specified and their
feasibility is verified.

For evidence revoked **after** a managed publication, the selected
response is to record and signal the affected release, block new managed
release operations, and require an operator response. Do not automatically
withdraw the published release. Preserve a protected release-to-proof
history and verify current revocation and incident state before another
managed release; unavailable or unverifiable state is `UNKNOWN`. The
monitoring mechanism, detection latency, operator authorization, and
conditions for clearing the block remain to be decided. Read-only
reconciliation and incident handling remain possible while releases are
blocked; no instantaneous detection or automatic unblock is claimed. The
incident record is separate from the six-field public qualification
summary and must not expose protected evidence or secrets.

The existing release procedure's asset review remains relevant, but this
qualification design does not establish asset provenance, asset integrity,
release-note integrity, or wiki and downstream-consumer promotion. Those
claims require their own scope and evidence.

### Finalization Decision Analysis

The following is an engineering recommendation for operator review, not
an accepted trust model or release policy. It does not authorize an
implementation, prototype, policy change, or live operation.

**Trust recommendation:** trust GitHub's service and the explicitly
identified GitHub principals capable of changing the managed workflow,
its permissions, or its enforcement policy to preserve those controls
during an in-scope finalization. Treat ordinary writers and runner-host
processes without that authority as untrusted; their ability to race a
tag, draft, or evidence must be prevented or leave the result `UNKNOWN`.
Identify the actual privileged principals and the independent evidence
authority before relying on this assumption. This does not claim that a
trusted principal cannot publish outside the managed workflow, which
remains outside the guarantee. Host root's previously selected trust is a
separate assumption. Treating a GitHub administrator who can change the
enforcement itself as adversarial would require an independently proven
boundary not yet identified; it is not shown to be impossible.

**Ordering recommendation:** prefer a strict, evidence-first policy:
an applicable revocation committed before a managed side effect must
prevent that effect, even if an earlier verification or authorization
succeeded. If the necessary ordering and exclusion cannot be proven,
the operation remains `UNKNOWN` and does not start. This is stronger than
a permit cutoff that allows an effect after revocation and is not yet
selected or shown feasible.

**Freshness recommendation:** require the applicable LUnit run to be no
older than 90 days at the actual managed side effect, not merely when an
earlier verifier runs. This strengthens the accepted `ADR-0006` rule and
therefore needs an explicit successor decision and a proven mechanism;
without them, this recommendation is not an implemented requirement.

**Incident-resolution recommendation:** keep the release block until an
authenticated, authorized operator records a disposition and explicitly
approves clearing each affected incident; an acknowledgement alone is not
an unblock. Before another release, also require current authority state
and all proofs for that new release to pass. A disposition must not make
revoked evidence valid again. Give each release, proof, and revocation
combination a stable incident identity so redelivery of the same event
does not silently clear or recreate a resolved incident; a new revocation
or affected proof needs its own disposition. This policy and its operator
authorization remain unselected.

For the following cases, `V` is successful verification, `K` is a possible
durable authorization cutoff, `R` is a committed revocation, `E` is the
actual GitHub commit of one draft, tag, or publication effect, and `X` is
the point at which the applicable LUnit run exceeds the 90-day limit.
Ordering these events across authorities itself requires evidence; client
response order or unrelated wall clocks do not establish it. Where a rule
requires preventing `E`, a history in which `E` actually occurs is a
violation of that rule, not a successful example.

| Sequence | Policy consequence or outstanding decision |
| --- | --- |
| `R` before `V` | Both approaches reject known-revoked evidence before the effect. |
| `V`, then `R`, then `E` | Under the recommended strict rule, the effect must not occur. A cutoff policy must distinguish `R` before `K` from `K`, then `R`, then `E`; the latter is a separate operator decision, not a post-publication event. |
| `V`, then `X`, then `E` | The accepted `ADR-0006` rejects a run older than 90 days when its verifier evaluates it. Requiring it to remain within that age at the actual effect is a stronger, unselected policy and needs enforceable timing; a pre-effect check alone does not establish it. |
| `V`, then a draft or tag `E`, then `R`, before publication | A later managed publication must revalidate and reject the known-revoked proof. The earlier draft or tag is not a published release. |
| `V`, then publication `E`, then `R` | Apply the selected post-publication incident response; do not automatically withdraw the release. |
| Request for revocation arrives while `E` may be in flight | A request is not the same event as a committed revocation. The proposed design records and signals the pending request, does not send new dependent effects while it is pending, and does not infer that an already submitted effect was canceled. Reconcile its actual outcome and ordering. |

For example, after `V` the client can observe a revocation and then
receive a delayed success response in either order of the underlying
`R` and `E` commits. Without trustworthy cross-authority ordering those
histories are indistinguishable to that observer and must remain
`UNKNOWN`; a later readback cannot prevent an earlier unsafe effect.

One possible strict-policy design would serialize revocation commits and
effect authorization in a durable independent authority. It must also
make pending revocation requests visible, avoid dispatching another
effect while one is pending, and retain exclusion until any already sent
GitHub request is terminal or safely fenced. A lease that simply expires
while a request might still commit does not establish safety. Queuing a
request is not the same as committing revocation; its latency and operator
response require an explicit policy. No such mechanism is selected or
proven.

Time expiry is independent of revocation serialization: a lock cannot
pause the 90-day clock. A client timeout, measured typical latency, or
arbitrary safety margin does not prove that a remote side effect cannot
commit after `X`. The inspected documentation does not establish a
conditional GitHub publication tied to an evidence revision or expiry;
this is missing evidence, not proof that no suitable mechanism exists.
Define the clock, precision, and exact age boundary in a reviewed
successor, and separately decide whether the stronger effect-time rule is
required. Artifact availability must be checked; being less than 90 days
old alone does not prove that the artifact is downloadable.

### Fail-Closed Finalization Readiness

The operator requested a fail-closed specification. This selects the
outcome rule below, not the previously listed GitHub administrator trust,
in-flight ordering, age-evaluation boundary, incident-unblock policy, or
an enforcement backend. Those choices still need approval and proof.

Before any managed request that can create a draft, create a tag, or
publish a release, the verifier must establish all applicable readiness
conditions:

- An approved policy for that operation, including the applicable trust,
  revocation, freshness, and incident rules.
- Authenticated repository, workflow, run ID and attempt, candidate, full
  tag ref, authorized principal, and, for promotion, the same
  managed-created draft and release ID.
- All required current LUnit and qualification proof, cleanup, protected
  revocation and incident history, and the authority's current state.
- Proven applicable tag and release controls, recoverable intent, and
  reconciliation or fencing of prior relevant pending operations.

These are logical conditions, not a selected private evidence schema or a
claim that the necessary GitHub controls exist. A missing history is not
proof that no prior request or incident exists.

| Observation | Required response |
| --- | --- |
| A required policy, authority, identity, permission, proof, history, control, or terminal outcome cannot be established before dispatch. | Report `UNKNOWN` with a nonempty redacted reason and issue no GitHub write for that effect. |
| A required condition is independently confirmed violated before dispatch. | Report `FAIL` with a nonempty redacted reason and issue no GitHub write for that effect. |
| A request may already have been accepted and its outcome or possible late effect is unverified. | Preserve the independently recoverable obligation, report `UNKNOWN`, and block dependent writes and success. Do not blindly retry or claim that timeout, cancellation, or a later failed check stopped the remote request. |
| An earlier effect is confirmed and fully reconciled. | Record the attributable result; before any later managed effect, revalidate all then-applicable readiness conditions. A past `PASS` is not a permanent authorization. |
| A conflicting or otherwise unsafe effect is confirmed. | Report the failure, preserve its evidence and unresolved obligations, and signal the operator. Readback cannot undo a published release or establish that a previous race was prevented. |

Failing closed prevents new unauthorized managed dispatches; it cannot
retroactively cancel an accepted remote request. If such a request later
publishes, reconcile the actual result and apply the selected incident
policy where applicable. Do not automatically delete a tag or withdraw a
release merely to make the gate appear clean. Finalization outcomes and
operator signals are separate from the six-field public qualification
summary; they must not disclose credentials or protected evidence.

A different version is not automatically independent of an unresolved
request: a late publication can affect repository-wide release state.
Until noninterference or fencing is proven under an approved policy,
treat other managed release writes in the same repository as dependent
and block them too. Read-only reconciliation and separately authorized
incident handling remain possible.

### Candidate Ambiguous-Release Reconciliation Protocol

This is a candidate refinement of `REQ-082` and `REQ-084`, not a selected
authority, private schema, GitHub capability, or implementation. Reuse
the earlier continuity contract's distinction between durable intent,
exact transaction identity, and fencing of a separate remote operation:
committing or fencing a record in one authority does not itself cancel or
fence a request already accepted by GitHub.

Bind a unique operation ID to the complete intended request and its
expected authority head in independently protected state. The logical
contents include the repository identity, full tag ref, candidate commit,
effect kind, managed draft ID where applicable, workflow run and attempt,
proof and policy identities, and applicable expected prior state. Exact
encoding, canonicalization, custody, authentication, and retention are
still unselected. Reusing an operation ID with different contents must
fail; an exact authority-side repeat must not create another authority
transition. Neither property alone makes a GitHub side effect idempotent.

| Candidate state | Necessary evidence and recovery behavior |
| --- | --- |
| `PREPARED` | The exact intent is independently durable and recoverable. If its preparation response is ambiguous, reconcile it before any GitHub request. |
| `MAY_HAVE_BEEN_SENT` | Durably record this conservative state before dispatch. A crash even before the actual network send leaves the request `UNKNOWN` unless non-dispatch is independently proven; a missing local journal is not proof of no send. |
| `OBSERVED` | Authenticate and retain a response or remote observation, but do not equate an HTTP response, object name, matching SHA, or current absence alone with the exact request's terminal outcome. |
| `TERMINAL_COMMITTED` | Prove the exact attributable effect and its terminality, independently retain the result, and verify any required tag binding. An observed object is insufficient if an additional late effect remains possible. |
| `TERMINAL_NO_COMMIT` | Prove that the request was not sent, or that the provider definitively ended it without the effect, and that no late commit is possible. A missing object, incomplete inventory, or later conflict alone is insufficient. |
| `CONFLICT` or `UNKNOWN` | Preserve the obligation, block writes whose independence is unproven and any success report, and signal the operator. A confirmed conflicting effect is `FAIL`; an unattributable or nonterminal one remains `UNKNOWN`. |

A new attempt after a proven terminal result must revalidate current
readiness and retain the prior history. Retrying an ambiguous request
requires proven same-intent idempotency and fencing at the actual remote
effect, not merely deduplication in the independent intent store. Do not
silently convert an `UNKNOWN` outcome into `TERMINAL_NO_COMMIT` when a
deadline expires or an authority-side lease ends.

Two possible reconciliation approaches need separate feasibility proof:

1. **Exclusive writer and attributable observation.** Independently
   prove that no other actor or earlier accepted operation can create or
   alter the relevant draft, tag, or release throughout the interval;
   then prove the observed effect and terminality belong to this intent.
   The proof must cover combined draft/tag effects and all ways a
   late request can change repository-wide release state. A matching
   object is not attribution if the exclusion has a gap.
2. **Provider-side idempotency and fencing.** Prove that the provider
   binds the exact operation ID and payload to at most one effect and
   exposes authoritative terminal status or an effective fence. A
   transactional outbox or idempotent intent store outside GitHub does
   not by itself establish these provider-side properties.

Neither approach has been demonstrated. The inspected sources do not
establish a GitHub idempotency key or a terminal-cancellation mechanism
for these effects. In particular, if a timed-out request may still
commit and no applicable fence is proven, a complete current read showing
absence remains `UNKNOWN` and can block future managed releases
indefinitely. This is a feasibility constraint, not permission to retry,
guess a timeout, or modify live policy.

### Alternatives, Sequencing, And Gate Semantics

Compare a protected, mediated host controller with OS-enforced admission;
an isolated disposable environment with quarantine-and-recreate rather
than unsafe in-place recovery; and, if warranted, an alternative control
plane. None is automatically sufficient: a separate UID alone does not
protect against untrusted processes under that UID, disposable VMs can
still be raced, and a different hypervisor must independently prove the
same exclusion, rollback, and terminality properties. Quarantine does not
authorize killing or deleting a VM whose operation is still unknown.
Evaluate supported host-specific behavior, operational cost, and evidence
before selecting a design; alternative software or host changes require
separate approval.

1. Finish this specification and traceability; evaluate the Windows NSIS
   and Ubuntu lifecycle independently from control-boundary feasibility.
2. After separate implementation approval, build the bootstrap, lineage,
   probe, evidence, cleanup, and release verifier with offline negative
   tests. A cgroup experiment is a possible subtest, not the product goal.
3. After separate lab and Actions approvals, validate the chosen boundary
   and the component behaviors in disposable environments. A component or
   synthetic result is not a release qualification.
4. Freeze the complete release-candidate commit, including the gate,
   probe, and transition harness, then run both existing LUnit checks and
   all three selected lanes for that exact commit through the ordered
   conveyor below. A later source change creates a different
   candidate and requires matching proof again.
5. Before managed draft creation, tag creation, or publication, independently
   validate the protected lineage, cleanup, both existing LUnit conditions
   including their 90-day artifact limit, and all three lanes. `FAIL` or
   `UNKNOWN` blocks the operation. Revalidate an eligible managed draft
   before promotion and prove the same resolved tag target under the
   selected finalization policy; consumer promotion is a separate,
   deliberately pinned downstream decision.

`ADR-0006` currently gives VM run metadata no age limit. This draft does
not invent a new time limit. Qualification proves the recorded candidate
worked in its recorded environment at the observed time, not that the
environment is healthy now. Required authenticated proof must still be
available and applicable at release time; a changed declared dependency
or environment cannot be silently treated as the recorded one.

### Release Qualification Conveyor

The operator selected an ordered conveyor for release qualification:
Docker is built and checked first, a Docker station sits between the
VirtualBox Linux-guest and Windows-guest stages, and another follows the
Windows guest. Each transition is therefore Docker-to-Docker: the same
harness judges what one VM stage handed off and whether the next may
start. This is planned (`REQ-085`, `REQ-086`), not an implemented gate.

| Station | Kind | Work | Exit condition |
| --- | --- | --- | --- |
| `D0` | Docker | Build the transition harness and the existing LUnit gate images from the candidate commit; record their digests; run both existing LUnit gates. | Both LUnit conditions pass for the candidate, and the harness digest is recorded. |
| `V1` | VirtualBox Linux guest | The `ubuntu-linux` and `ubuntu-windows-public` lanes. | Each lane is terminal with its required proof and completed cleanup. |
| `D1` | Docker | Harness verifies the `D0` record and each `V1` lane's handoff, and that no qualification-owned `V1` resource remains pending. | `PASS` admits `V2`. |
| `V2` | VirtualBox Windows guest | The `windows-linux` lane. | The lane is terminal with its required proof and completed cleanup. |
| `D2` | Docker | Harness verifies the `D1` record and the `V2` handoff, and emits the conveyor summary. | `PASS` makes the summary available to the release gate; it does not publish anything. |

Rationale and constraints:

- **Fail early and cheaply.** `D0` rejects a candidate whose images or
  LUnit checks fail before any scarce VM time is spent. The Linux-guest
  stage precedes the Windows guest because its lanes are shorter and
  exercise the public lifecycle first; this ordering is an efficiency
  choice, not a dependency claim between guest families.
- **Strict order, no borrowing.** A stage starts only after its
  predecessor station reports `PASS` for the same conveyor ID and resolved
  candidate. A record from another conveyor, candidate, or harness digest
  cannot fill a gap. `FAIL` or `UNKNOWN` halts the conveyor; a restart
  begins a new conveyor ID at `D0`. Resuming after a failed station would
  need a separately reviewed rule proving that earlier records remain
  applicable, so it is not part of this direction.
- **One harness, no authority.** `D0` builds the harness image from the
  candidate; `D1` and `D2` run that exact digest with networking disabled,
  read-only inputs, an allowlisted environment, and no hypervisor device,
  Docker socket, or GitHub credential. The launcher must enforce and
  attest that sandbox; the harness's own refusal checks are defense in
  depth and cannot detect every mounted secret or control path. It
  evaluates records; it never starts, stops, restores, or
  cleans up a VM and never writes to GitHub. Lane cleanup remains each
  lane's obligation under `REQ-074`, so a station that sees pending
  cleanup reports `UNKNOWN` rather than performing it.
- **Verified evidence, not assertions.** A station judges handoffs only
  through evidence already verified under `REQ-071` through `REQ-080`:
  lane lineage, invocation binding, known-answer job, dependency
  identities, and cleanup. `D0` likewise requires authenticated LUnit gate
  evidence, including candidate-built image and suite identities, run
  identity, and completion time within the existing 90-day limit. A
  self-asserted `PASS`, `complete`, or syntactically valid digest is not
  evidence; unverifiable evidence is `UNKNOWN`.
- **One record per station.** Station records for a conveyor are
  append-only in the protected authority. A second, different record for
  the same conveyor and station is a fork and fails the conveyor; an
  identical repeat adds no new authority. The harness cannot enforce this
  by itself because a fresh output location would accept a rerun.
- **Chained, not authenticated.** Each station record binds conveyor ID,
  candidate commit, station index, harness digest, and its predecessor
  record digest. The chain detects reordering and substitution only among
  records it is given; it does not authenticate them, resist host-storage
  rollback, or attest a VM. `REQ-076` and `REQ-077` still govern integrity
  and continuity, and the release gate independently revalidates every
  proof under `REQ-075` rather than trusting a `D2` `PASS`.
- **Host placement.** Lanes run on different VirtualBox hosts, so a
  station may run on a different Docker host than its neighbors. The
  harness image is a Linux container and needs no Windows containers.
  Pinning by digest, not by tag, keeps the judgment identical across
  hosts. Another host must receive the `D0` image by content digest; a
  local rebuild is a different harness unless its digest matches, and
  the launcher, not the harness, must bind the running image to the
  recorded digest. The existing LUnit gates keep their current GitHub-hosted
  runner classes (`ubuntu-latest` and `windows-2022`); `D0` orders them,
  it does not move them.
- **Docker-to-Docker conformance.** Because stations consume only records,
  the transition logic can be exercised entirely in Docker with synthetic
  stage records, before any live VM work. Synthetic records stand in for
  verified evidence there and must never be accepted outside conformance. Such a run tests the harness; it
  is not a release qualification and must not be reported as one.

### Planned Cross-Platform Qualification Test Cases

These are planned cases, not test results. Unit and synthetic tests precede
separately approved live proofs.

| Test | Stimulus | Required observation |
| --- | --- | --- |
| TEST-070 | Omit or mislabel each matrix lane; provide Ubuntu public-only evidence from Windows; claim an unselected host/guest pair. | Only all three selected lanes satisfy the matrix; public-only is not runner proof and unselected support is not implied. |
| TEST-071 | Use different VM UUIDs or generations across creation, registration, and job; reuse an old guest; substitute a VM with the same name. | The lineage fails or remains unknown; only one verified fresh instance can satisfy each end-to-end lane. |
| TEST-072 | Use the fixed vector, new challenges, an incorrect digest, a stale attempt, another runner with the same labels, a canceled job, missing or expired deadlines, and an unavailable or incomplete API response. | The exact vector matches; only a terminal job on the independently matched runner with the fresh expected response passes. Missing provenance or an expired deadline is unknown, not proof of termination. |
| TEST-073 | Mix commits, workflows, phases, run attempts, jobs, or qualification IDs while preserving matching display titles. | Every mismatched or unverifiable source is rejected; no title or job conclusion alone establishes lineage. |
| TEST-074 | Exercise successful public-only cleanup without a runner; interrupt a probe; deny deregistration; leave a temporary credential or VM; present a running snapshot or wrong resource identity. | Cleanup applies only to qualification-owned resources that exist; pending or failed cleanup blocks a pass, no unrelated resource is touched, and a healthy live snapshot is not interrupted. |
| TEST-075 | Omit each required lane or LUnit proof; expire an LUnit artifact; present known-revoked evidence; advance the requested branch after SHA resolution; produce a valid different-SHA proof. | Each managed effect requires all applicable proof for the same resolved candidate. An existing tag must target that candidate, and publication additionally requires a protected exact tag binding. |
| TEST-076 | Modify evidence as an in-scope actor; present only a mode-protected file or digest; add duplicate or unknown fields or secret canaries. | Unauthenticated evidence is unknown or rejected; strict summaries contain only allowed fields and no forbidden values. |
| TEST-077 | Roll back a host journal, erase a pending operation, replay a revoked proof, or remove or roll back the independent authority. | Current continuity and all pending obligations remain provable, or the qualification is unknown and blocked; missing state is not genesis. |
| TEST-078 | Race a protected mutation with a noncooperating same-identity API client, inherited handle, media change, snapshot, or already accepted operation; lose boundary monitoring between phases. | No dependent mutation or pass occurs without proven admission, uninterrupted coverage, and quiescence; a later healthy observation cannot fill a gap. Each proposed Linux or Windows host boundary requires its own live proof. |
| TEST-079 | Public provisioning ends powered off; use an uncommitted snapshot, changed UUID, wrong SSH key, or correct current snapshot and same VM. | Only the verified same VM starts for registration after the snapshot is committed; no implicit restore or replacement occurs. |
| TEST-080 | Change or omit a manifest, installer digest, direct or transitive bootstrap artifact digest, runner distribution, host build, image digest, or suite commit. | The evidence records the actual required identities; missing, contradictory, or wrong-candidate inputs cannot pass. |
| TEST-081 | Promote a verified managed draft after its proof expires or is revoked; change its release ID or tag target; remove its intent; present an externally created draft; and exercise an unchanged eligible draft with current proof. | Only the identified, managed-created draft with revalidated applicable proof and a protected exact tag target can proceed. Missing identity or proof is `UNKNOWN`; a confirmed mismatch or external origin fails. Direct unmanaged publication is outside this test's guarantee. |
| TEST-082 | Exercise tag lookup exits 0, 2, 128 and unexpected errors; denied authorization and validation errors; an unrelated draft hidden by get-by-tag; incomplete or changing inventories; wrong or same-SHA concurrent tags; annotated tags; lost responses; late commits; and restored local journals. | A proven absent tag is distinguished from existing or failed lookup. Confirmed conflicts fail; unauthorized or ambiguous state is `UNKNOWN`. An identical tag alone is not attribution, no ambiguous request is blindly retried, and no dependent side effect or success occurs until the exact intent, result, and late-effect risk are reconciled. |
| TEST-083 | Revoke proof after a managed release is published; duplicate a revocation event; lose current authority state; record an operator response without a selected unblock policy. | Record and signal the affected release and block later managed releases without automatic withdrawal. Duplicate events do not erase the incident; unavailable current history is `UNKNOWN`, and a response alone does not imply an unapproved automatic unblock. |
| TEST-084 | Revoke evidence after verification but before a draft, tag, or publication effect commits; submit a revocation request during an in-flight effect; delay or lose the response; cross the LUnit age limit during finalization; present incomparable clocks. | With no accepted and proven ordering, finalization remains `UNKNOWN` and does not start. Under strict ordering, a revocation committed first must prevent the later effect. Under a cutoff design, test each side of the reviewed cutoff without calling a pre-publication revocation post-publication. Verify the selected age-evaluation boundary without silently changing the existing verifier limit. |
| TEST-085 | For each required policy, identity, permission, proof, incident history, authority, tag control, and recoverable intent, inject a missing or unverifiable value or a confirmed violation. Then lose a response after dispatch, attempt a different version, and deliver a late success or conflicting effect. | Each unknown or confirmed failure reports a redacted reason and sends zero new writes before dispatch. After an ambiguous dispatch, preserve the obligation, issue no blind retry or write without proven independence, and reconcile the late effect without claiming it was canceled or reporting premature success. |
| TEST-086 | Crash before send and after remote acceptance; reuse an operation ID with changed contents; restore an older local journal; observe a matching tag from an unexcluded actor; read absence while the original request can still commit; expire an authority-side lease. | Different-content ID reuse fails; all unproven outcomes remain `UNKNOWN`. An authority-side duplicate or fence alone does not deduplicate or stop GitHub, and only attributable terminality or a proven remote fence permits reconciliation and a freshly gated next action. |
| TEST-087 | Start `V1` before `D0` passes; skip `D1`; run `V2` before `V1`; supply a `V1` record from another conveyor or candidate; halt on `FAIL` and on `UNKNOWN`; restart after a failure; rerun a station with a fresh output location and with changed inputs; present a self-asserted lane or LUnit `PASS` without verified evidence. | Only the ordered `D0`, `V1`, `D1`, `V2`, `D2` sequence for one conveyor and candidate can complete. Any halt prevents later stages; a restart uses a new conveyor ID from `D0`; a borrowed record cannot satisfy a station; a second, different record for one station is a fork that fails the conveyor; asserted results without verified evidence are `UNKNOWN`. |
| TEST-088 | Run `D1` and `D2` with a different harness digest, with networking enabled, with a writable input directory or file, with an unexpected environment variable, or with a hypervisor device, Docker socket, or GitHub credential present, including at a path the harness does not check; corrupt, drop, duplicate, or reorder a predecessor record; present pending cleanup; inject secret canaries. | The launcher refuses an unattested sandbox; the station refuses to judge or reports `UNKNOWN`/`FAIL`, binds the last verified predecessor even when it does not pass, never mutates inputs or resources, and emits only redacted allowed fields. A Docker-to-Docker synthetic run passes only for the exact well-formed chain and is labeled as harness conformance, not qualification. |

### Planned Specification And System Contract Test Cases

These are planned cases, not live qualification results.

| Test | Stimulus | Required observation |
| --- | --- | --- |
| TEST-089 | Remove or empty either canonical requirements page, or provide a page without uniquely identified requirement rows. | The scan stops before scoring; a valid SyRS and SRS are staged separately at their governed paths without substituting one for the other. |
| TEST-090 | Duplicate an ID, omit a system allocation, reference an unknown software requirement, leave a software requirement unallocated, or fail either scoped quality check. | The scan reports the specific invalid condition and stops; only complete allocations and successful system and software quality checks permit scoring. |
| TEST-091 | Run a valid configured project on native Windows and each supported Docker SBOM path with applicable modes; exercise Grype enabled and, where supported, disabled. | Each successful path produces the documented CycloneDX 1.5 SBOM and per-project run record. An enabled Grype scan produces its documented result; a supported disabled scan is recorded as skipped. Policy differences remain explicit, and no native Linux SBOM path is claimed. |

## Correspondence And Rationale

- Requirement-to-component notes: see
  [[Requirements-Traceability-Matrix]] for the full `REQ-### -> component`
  linkage.
- Decision rationale: see the ADR Index below.
- Spec-to-CI wiring: `repo-standards-review`'s scanner expects a plain
  checkout, not a separate wiki repo -- resolved between `v0.3.10` and
  `v0.3.13` (commit `c3a36ae`) by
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
  **Evidence-strength caveat**: the physical-host and private-PDF-corpus
  details themselves are operator-attested, not independently
  re-verified by `standards-compliance-recheck.yml`/`standards-assurance-scan.yml`
  -- those workflows verify the private-runner label dependency and
  document ambient-credential use, but do not and cannot confirm which
  specific physical machine or PDF corpus is actually behind the runner
  that picks up the job.

## ADR Index

- `ADR-0001`: Adopt GitFlow for release governance (`docs/architecture/adr/ADR-0001-adopt-gitflow-for-release-governance.md`, in the main repo, not this wiki -- see [[Home]] for why ADRs stay there while this packet and the SRS/RTM live here).
- `ADR-0002`: Adopt ephemeral-container LUnit test execution as a release gate (`docs/architecture/adr/ADR-0002-adopt-ephemeral-container-lunit-release-gate.md`). **Superseded by `ADR-0003`** -- a 3-model pre-implementation consensus review found a factual overclaim about upstream maturity, an internal contradiction on VIPM secrets, an undecided runner class, and an unproven Linux-feasibility assumption treated as a release blocker.
- `ADR-0003`: Revised ephemeral-container LUnit release gate (`docs/architecture/adr/ADR-0003-ephemeral-container-lunit-release-gate-revised.md`). Phases Windows-spike and Linux-feasibility-spike before the dual-platform gate takes effect; GitHub-hosted runners; no VIPM on either platform, no exception; pinned-commit suite with a named, expiring waiver policy; `#62` reopened, not closed by this decision. Both phases implemented and live-dispatch-proven on fork and upstream (`#91`, `#92`/`#93`); `REQ-033` promoted to Active.
- `ADR-0004`: Linux-specific LUnit named waivers (`docs/architecture/adr/ADR-0004-linux-lunit-named-waivers.md`). Formally authorizes the two Linux-specific waivers (`Test Window Position.vi`, `Test INI Settings.vi`) `ADR-0003`'s waiver-scope rule requires a new ADR for, found missing by `#94`'s independent post-implementation verification review; each waiver gets its own follow-up issue (`#95`, `#96`) and pin-update expiry condition.
- `ADR-0005`: Agentic decoding of `labview-benchmark-actor` capture output (`docs/architecture/adr/ADR-0005-agentic-labview-benchmark-actor-capture-decoding.md`). Adopts a dedicated, versioned, read-only `scripts/Decode-LbaCapture.py` tool (schema-pinned to `labview-benchmark-actor/launch-capture@1`) for agent/operator LabVIEW-VM diagnostic use only, grounded in this session's own real-capture analysis (`run-1794072448721`); explicitly excludes automatic PNG-frame image classification from v1. Implementation tracked in `#102`; `REQ-037` added (Planned).
- `ADR-0006`: Release gate requires live VM-creation + runner-registration proof for both platforms (`docs/architecture/adr/ADR-0006-release-gate-vm-creation-and-lunit-enforcement.md`). Revised after 3 independent pre-implementation consensus reviews found `register-runner` alone does not prove VM creation and Windows `register-runner` had never been live-dispatch-proven; `release.yml` gains a `resolve-release-sha` job (fixing an exact-SHA binding gap) and a `verify-release-preconditions` job checking 6 conditions (both LUnit gates re-validated, both VM-creation phases, both `register-runner` phases). Implementation held pending `#110`; `REQ-039` added (Planned).
