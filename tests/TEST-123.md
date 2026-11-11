# TEST-123

## Stimulus

Use a sealed run grant, pinned synthetic MCP schemas, fake clock, fake model proposals, and a call-recording MCP client. Try correct, unknown, altered, reordered, duplicate, skipped, expired, replayed, wrong-run, wrong-UUID, wrong-effect, and malformed-argument calls. Have model output and MCP responses attempt to add tools, change arguments, modify grants, skip teardown, and return executable-looking text from `plan-only` tools. Inject broker errors during active capture and verify original error/exit preservation.

## Required observation

Only the exact next canonical call in a valid, unexpired, host- and UUID-bound grant reaches the MCP client. All mismatch and model/tool-output expansion attempts are rejected before invocation; returned `plan-only` command text is never executed. A broker error does not weaken policy, leak sensitive text, or suppress the reserved exact-UUID teardown after run termination. These are offline contract tests and do not prove real-time model quality, hardware attestation, or live provider behavior.
