# RSR Summary

<!-- page-kind: note -->
`repo-standards-review` (RSR) is the standard every [ecosystem](Ecosystem) member is assessed against. Its own repository and wiki are private, so this page is the public summary that the ecosystem wiki standard asks a private member to publish.

## Governed Wiki

RSR's wiki is generated from its `docs/` folder by the shared wiki generator in its consumer kit, under `rsr/ecosystem-wiki-standard@8`.

- **Profile:** `rsr/wiki-profile@2`, with a software scope and a test scope.
- **Requirements:** 76 `VHS-REQ` pages, from RSR's specification. 65 are Implemented and 11 Planned.
- **System requirements:** 26, kept on an ordinary specification page rather than as governed pages. RSR numbers its system and software requirements with one `VHS-REQ` prefix, and a wiki profile forbids one prefix in two scopes.
- **Tests:** 83 pages: 37 canonical, with a stimulus and required observation items that the observation check passes against pytest evidence (219 test-case items), and 46 stubs that record no definition yet. The evidence is execution evidence at RSR commit ce2ae825 (131 test cases passed and 1 skipped on linux-x64, and 1 passed on linux-x64-postgres, in the pinned PostgreSQL image); it is not verification. 9 of the 37 canonical pages rest on per-test pytest cases. The other 28 rest on script-level or gate-level cases: each of 4 scripts (two evals, the requirement-quality gate and the canonical validation gate) and the PostgreSQL migration test runs as one case that passes on exit code 0, so these 28 pages say that the script passed, not which check inside it covers the row. 3 of the 37 canonical pages cover only part of what their plan rows ask for; each page names the linked files that did not run.
- **Stub reasons:** each stub has one reason, by name only, and the list is machine-readable in RSR. 16 system-requirement pages not in the wiki, 14 no requirement link, 6 inspection, 5 need PostgreSQL or Docker, 2 not specifically covered, 1 gate command, 1 skipped case, 1 reference-checkout procedure.
- **Traces:** 81 `verifies` edges.
- **Conformance:** the reference checker reports zero findings.
- **Registry:** the wiki is not exported to the RSR requirement registry. The registry reads RSR's source tables, which hold the system scope as well.
