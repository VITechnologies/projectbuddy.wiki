# TEST-098

## Stimulus

Run the submission tool authenticated as an eligible reviewer. Run the readiness check against environments that each lack one of required reviewers, prevent-self-review, and disallowed administrator bypass; against a requester identity with direct write permission on a target; and against a fully separated configuration.

## Required observation

The tool refuses to submit as a reviewer. Each misconfigured environment is reported with the missing setting. The write-capable requester makes the readiness check report advisory, and only the fully separated configuration reports enforcing.
