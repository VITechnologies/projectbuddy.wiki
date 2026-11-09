# TEST-105

## Stimulus

Run the readiness scan on a guest with a `.runner` file, on one with a `.credentials` file, and on one with an `actions.runner.*` service unit, and offer each readiness receipt to the packager. Boot a clone whose guest shows an `actions.runner.*` unit. Run every lane command offline against a stubbed GitHub API layer that records each requested endpoint.

## Required observation

All three readiness scans fail, the packager refuses each readiness receipt and writes no box receipt, and a clean guest's box receipt records the readiness scan. The clone is refused before the workload starts and is torn down. No lane command requests a `registration-token` or `remove-token` endpoint, and a mutant lane command that requests one makes the test fail.
