# TEST-105

## Stimulus

Package a lane box from a guest with a configured runner (a `.runner` file next to a `.credentials` file) and, separately, from a guest with an `actions.runner.*` service unit. Boot a clone whose guest shows an `actions.runner.*` unit. Run every lane command offline against a stubbed GitHub API layer that records each requested endpoint.

## Required observation

Both packaging attempts fail and write no receipt, and a clean guest's receipt records the absence check. The clone is refused before the workload starts and is torn down. No lane command requests a `registration-token` or `remove-token` endpoint, and a mutant lane command that requests one makes the test fail.
