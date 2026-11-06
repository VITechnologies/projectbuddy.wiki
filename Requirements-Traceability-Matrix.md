# Requirements Traceability Matrix

Tracks each [[Software-Requirements-Specification|REQ-### requirement]] to
its verification evidence and implementing code. Columns mirror
`repo-standards-review`'s `rtm-template.csv` (`ReqID,Requirement,Source,Priority,TestID,TestArtifact,CodeRef,Status`),
rendered as a table here for wiki/Obsidian readability.

| ReqID | Requirement (short) | Source | Priority | TestID | TestArtifact | CodeRef | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| REQ-001 | Zero pre-committed project config | [[Software-Requirements-Specification]] | High | TEST-001 | Manual code review (no automated check yet) | `README.md` Consumption model section | Verified (manual) |
| REQ-002 | VM identity values have no default | [[Software-Requirements-Specification]] | High | TEST-002 | Manual code review (no automated check yet) | `vm/windows-labview/build-virtualbox.ps1`, `build-virtualbox.sh` | Verified (manual) |
| REQ-003 | Consumers bump pins deliberately, never auto | [[Software-Requirements-Specification]] | High | TEST-003 | Manual code review (no automated check yet) | `README.md` "Upgrade path" bullet | Verified (manual) |
| REQ-004 | Enable-RepoIssueTracking.ps1 never disables | [[Software-Requirements-Specification]] | Medium | TEST-004 | Live smoke test, `svelderrainruiz/projectbuddy#20` | `Enable-RepoIssueTracking.ps1` module | Verified (live) |
| REQ-005 | New-HumanEscalation.ps1 idempotent update-in-place | [[Software-Requirements-Specification]] | High | TEST-005 | Live smoke test, `svelderrainruiz/projectbuddy#18` | `New-HumanEscalation.ps1` module | Verified (live) |
| REQ-006 | add-project.yml rejects invalid config before writing | [[Software-Requirements-Specification]] | High | TEST-006 | Code review of the `Test-Json` validation step | `.github/workflows/add-project.yml` | Verified (manual) |
| REQ-007 | SBOM pipelines fail closed without DEPENDENCY_TRACK_URL | [[Software-Requirements-Specification]] | Medium | TEST-007 | Documented behavior; no regression test yet | `README.md` "Native SBOM reporting" section | Planned (no automated test) |
| REQ-008 | Test-ToolchainPresence.ps1 has no side effects | [[Software-Requirements-Specification]] | Medium | TEST-008 | Code review (script's own docstring) | `scripts/Test-ToolchainPresence.ps1` | Verified (manual) |
| REQ-009 | Test-SbomArtifact.ps1 distinct exit codes 1/2/3 | [[Software-Requirements-Specification]] | Medium | TEST-009 | Code review (script's own docstring); exercised informally in CI history | `Test-SbomArtifact.ps1` | Verified (manual) |
| REQ-010 | Branch governance follows GitFlow per ADR-0001 | [[Software-Requirements-Specification]] | High | TEST-010 | Live: `v0.3.9`/`v0.3.10` cut via full release/* flow | `docs/release/release-procedure.md`, `docs/architecture/adr/ADR-0001-adopt-gitflow-for-release-governance.md` | Verified (live) |
| REQ-011 | Compliance claims carry a version stamp | [[Software-Requirements-Specification]] | High | TEST-011 | Live: `standards-compliance-recheck.yml` run `42196529270` | `docs/architecture/standards-compliance.md` | Verified (live) |
| REQ-012 | Re-certification check never auto-updates the stamp | [[Software-Requirements-Specification]] | High | TEST-012 | Code review (no write path exists) | `.github/workflows/standards-compliance-recheck.yml` | Verified (manual) |

## Status legend

- **Verified (live)**: directly observed working via a real, dispatched run this session (not a unit test suite yet -- see `repo-standards-review`'s Coverage gate, `VITechnologies/projectbuddy#8`, which is tracking adding real automated test coverage).
- **Verified (manual)**: confirmed true by reading the actual code/docs, but no automated regression test exists yet to catch a future regression.
- **Planned**: documented intent, not yet independently verified even manually beyond the doc text itself.
