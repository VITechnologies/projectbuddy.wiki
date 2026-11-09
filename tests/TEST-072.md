# TEST-072

## Stimulus

Use the fixed vector, new challenges, an incorrect digest, a stale attempt, another runner with the same labels, a canceled job, missing or expired deadlines, and an unavailable or incomplete API response.

## Required observation

The exact vector matches; only a terminal job on the independently matched runner with the fresh expected response passes. Missing provenance or an expired deadline is unknown, not proof of termination.
