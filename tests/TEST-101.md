# TEST-101

## Stimulus

Approve one no-op request; reject one with a comment and one without; let one expire. Then delete the runs' logs and read the tracking issue.

## Required observation

The requester receives `approved`, `rejected` with the comment, `rejected` with the missing reason flagged, and `expired`. Each decision has a tracking-issue record holding the request ID, digest, run, reviewer, decision, comment, timestamps, and outcome, and every record is still readable after the logs are deleted.
