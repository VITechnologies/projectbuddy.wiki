# TEST-122

## Stimulus

Use a pinned synthetic policy, fake clock, fixture provisioner and before/after VM inventories. Verify the one-use create permit binds the expected host-identity digest and exact host/profile/resource arguments; reject another host digest, changed policy digests, duplicate runs, expired/replayed permits, extra/missing VM inventory entries, mismatched returned UUID, and attempted model policy edits. Advance time across expiry after the durable dispatch marker but before the adapter callback and assert the callback is not invoked. Inject success, workload failure, cancellation, lost creation response, ambiguous UUID, and teardown failure; assert the durable dispatch marker precedes the callback, a lost response burns the run ID without retry, no model/MCP call precedes UUID sealing, no second VM is created, and cleanup targets remain exact.

## Required observation

Only a policy-valid, unexpired, non-replayed create permit for the current host digest authorizes one provisioning request. The machine-id digest is a replay-scope control, not hardware attestation. The created UUID is independently bound before a sealed run grant can be issued. The grant reserves one teardown capability for that exact UUID on success or failure, and forbids workload retry; these tests verify the capability target, not a real teardown invocation. Ambiguous identity, stale state, or teardown failure halts with explicit unresolved cleanup and no broadened action. Offline tests named in [[REQ-121]] exercise inventory ambiguity, one-shot dispatch, expiry at claim/dispatch and lost-response no-retry. These tests do not prove live latency, model usefulness, or VM-provider behavior.
