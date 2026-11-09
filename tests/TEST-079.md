# TEST-079

## Stimulus

Public provisioning ends powered off; use an uncommitted snapshot, changed UUID, wrong SSH key, or correct current snapshot and same VM.

## Required observation

Only the verified same VM starts for registration after the snapshot is committed; no implicit restore or replacement occurs.
