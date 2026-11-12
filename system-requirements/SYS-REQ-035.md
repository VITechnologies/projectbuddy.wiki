# SYS-REQ-035: Provide a bound Remmina console and shared guest view

## Requirement

For an explicitly authorized native Windows trial, the system shall provide an operator-controlled Remmina RDP session to the exact run-bound guest and a separate read-only live desktop view in the shared browser surface.

## Rationale

Operators need to inspect the actual Windows guest while the shared browser surface lets a remote reviewer observe the same desktop. Both views must identify the same VM and must not silently become a capture, model, or UI-action authority.

## Fit Criterion

The console launcher accepts only a currently valid run grant and verifies the registered VM UUID plus exactly one RDP mapping whose protocol is TCP, host IP is `127.0.0.1`, guest port is `3389`, and host port equals the RDP port sealed for that run. It refuses an expired grant, changed identity, missing or duplicate RDP rule, non-loopback host binding, or port mismatch. Remmina connects only to `127.0.0.1` and that sealed host port; the operator enters any guest credential interactively in Remmina, and credentials never appear in process arguments, URLs, environment dumps, logs, receipts, or evidence. The shared browser view displays only the guest desktop of that same VM, is bound to the same run ID and UUID, listens only on host loopback, and has no keyboard, mouse, or action endpoint. The synthetic UI `taskId` rendered in the guest is the visual marker; the mirror metadata must report the same run ID and VM UUID as the grant. Mirror frames may exist only in volatile memory while the view is open and shall never be written to disk; closing the view or expiring the grant clears its frame buffer and removes its run-scoped temporary directory. Verification observes a zero frame-buffer count and an empty temporary directory after close. Opening or closing either view does not start capture, invoke a model, dispatch an action, or otherwise mutate the guest. Grant expiry, VM teardown, or operator disconnect invalidates both views.

## Verification

[[TEST-135]] verifies exact VM/port binding, Remmina connection, same-session visual identity in the shared view, read-only mirror behavior, credential non-disclosure, and teardown/expiry. System-level integration remains planned until reviewed end-to-end evidence exists.

## Source

[[System-Requirements-Specification]]; [[SYS-REQ-034]]; [epic #250](https://github.com/VITechnologies/projectbuddy/issues/250)

## Priority

High

## TestID

[[TEST-135]]

## TestArtifact

Planned redacted run/VM binding, loopback listener inspection, matching guest-frame marker from Remmina and the browser mirror, negative input-route checks, credential scan, and cleanup record. No screenshots or credentials are published as artifacts.

## CodeRef

Allocation to [[REQ-134]]; an uncommitted local candidate in `scripts/assisted_benchmark_console.py` attempts a grant-bound Remmina launcher and read-only mirror. The candidate is not an integrated or qualified implementation.

## Status

Planned; a local-only candidate has offline tests but its CLI is currently broken. The complete requirement and live console behavior remain unverified and unqualified.
