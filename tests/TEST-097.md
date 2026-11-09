# TEST-097

## Stimulus

Submit a valid request; a request whose target already drifted at submission; a request whose summary inputs carry a planted secret-shaped string, a local filesystem path, and a private consumer identifier; and a request whose action-class policy forbids its target.

## Required observation

Before the gate, the valid request's run summary shows the action class, target, diff or digest with an inspection link, rationale, expected effect, rollback, expiry, and check results. Each of the other three requests ends before the gate, and no published summary contains any planted string.
