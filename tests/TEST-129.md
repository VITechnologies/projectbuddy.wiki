# TEST-129

## Stimulus

Build the per-user NSIS installer from a run-bound payload manifest and transient read-only share. Exercise valid vendor files, altered hashes, invalid VS Code signature, missing Guest Additions/share, existing setup claim, interrupted PowerShell step, and non-interactive `Start-Process -Wait -PassThru` execution.

## Required observation

The installer never requests elevation, binds every copied file to the manifest hash, persists its step/exit log, returns nonzero on any failed step, and does not create a success receipt on partial setup. The read-only share is attached to one VM UUID and removed before capture; paths, ACLs, package version, and installed VSIX are checked independently. This test remains planned until executed on the native Windows guest.
