# Planned Successor Decision To ADR-0006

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
