# TEST-133

## Stimulus

Feed the native planner exact internal-NVMe available bytes, expected VM import high-water, cached artifact sizes, and operator reserve. Test available capacity below, exactly at, and above the required boundary, including interruption while writing a bounded vendor artifact.

## Required observation

Below-reserve conditions stop before a one-use permit claim, create-dispatch marker, vendor overwrite, or VM import. The result reports required/available/reserved bytes and read-only candidate sizes for operator review. It never deletes or moves a VM, ISO, model, cache, or user file; repeated calls do not silently free space.
