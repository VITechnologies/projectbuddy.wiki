# TEST-091

## Stimulus

Run a valid configured project on native Windows and each supported Docker SBOM path with applicable modes; exercise Grype enabled and, where supported, disabled.

## Required observation

Each successful path produces the documented CycloneDX 1.5 SBOM and per-project run record. An enabled Grype scan produces its documented result; a supported disabled scan is recorded as skipped. Policy differences remain explicit, and no native Linux SBOM path is claimed.
