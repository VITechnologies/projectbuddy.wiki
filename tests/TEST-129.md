# TEST-129

## Stimulus

Build the per-user NSIS installer from a run-bound payload manifest and transient read-only share. Exercise valid vendor files, altered hashes, invalid VS Code signature, missing Guest Additions/share, existing setup claim, interrupted PowerShell step, and non-interactive `Start-Process -Wait -PassThru` execution.

## Required observation

The installer never requests elevation, binds every copied file to the manifest hash, persists its step/exit log, returns nonzero on any failed step, and does not create a success receipt on partial setup. This test remains planned until executed on the native Windows guest.
