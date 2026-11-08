# projectbuddy Wiki

This wiki is the home for `projectbuddy`'s spec-driven design documentation
(System Requirements Specification, Software Requirements Specification,
Requirements Traceability Matrix, Architecture Packet), per operator direction. It satisfies
`repo-standards-review`'s REQ and ARCH gates
([VITechnologies/projectbuddy#9](https://github.com/VITechnologies/projectbuddy/issues/9),
[#10](https://github.com/VITechnologies/projectbuddy/issues/10)).

It is also structured as an Obsidian vault (`.obsidian/` config committed
alongside these pages) -- clone this wiki repo
(`git clone https://github.com/VITechnologies/projectbuddy.wiki.git`) and
open the resulting folder directly in Obsidian for graph/backlink views.
Links use standard `[[Wiki Link]]` double-bracket syntax, which both
Obsidian and GitHub's own wiki renderer (Gollum) understand natively
(unlike the main repo, where GitHub does not render `[[...]]` and
`repo-standards-review`'s own `lychee`-based link checker does not support
it either -- see each page's own cross-links to the main repo for why ADRs
and the compliance stamp stay there instead of here).

## Specs

- [[System-Requirements-Specification]]
- [[Software-Requirements-Specification]]
- [[Requirements-Traceability-Matrix]]
- [[Architecture-Packet]]

## Process

Spec-first going forward: a new `SYS-REQ-###` or `REQ-###` requirement
should be added *before* the corresponding code change is made in the
main repo -- not only retroactively documenting what already exists.
**In practice, every
wiki commit to date has been pushed directly to `master`** (confirmed via
`git log --all`: zero branches other than `master` exist in this wiki's
history) -- the branch-then-push-reviewed model this page originally
described has not actually been exercised, since this is currently a
solo-maintainer workflow with no second reviewer for wiki changes.

## Related (lives in the main repo, not this wiki)

- `docs/architecture/adr/ADR-0001-adopt-gitflow-for-release-governance.md`
- `docs/architecture/adr/ADR-0002-adopt-ephemeral-container-lunit-release-gate.md` (superseded by ADR-0003)
- `docs/architecture/adr/ADR-0003-ephemeral-container-lunit-release-gate-revised.md`
- `docs/architecture/standards-compliance.md`
