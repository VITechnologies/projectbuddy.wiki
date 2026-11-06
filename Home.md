# projectbuddy Wiki

This wiki is the home for `projectbuddy`'s spec-driven design documentation
(Software Requirements Specification, Requirements Traceability Matrix,
Architecture Packet), per operator direction. It satisfies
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

- [[Software-Requirements-Specification]]
- [[Requirements-Traceability-Matrix]]
- [[Architecture-Packet]]

## Process

Spec-first going forward: a new `REQ-###` requirement should be added (via
a local git branch in this wiki repo, reviewed, then pushed to `master`)
*before* the corresponding code change is made in the main repo -- not
only retroactively documenting what already exists.

## Related (lives in the main repo, not this wiki)

- `docs/architecture/adr/ADR-0001-adopt-gitflow-for-release-governance.md`
- `docs/architecture/standards-compliance.md`
