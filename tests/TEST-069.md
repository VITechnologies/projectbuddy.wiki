# TEST-069

## Stimulus

Ambiguous intent registration, rolled-back local intent, competing writer fences, stale identities, and writes racing the fence

## Required observation

An unverifiable intent or fence remains `UNKNOWN`; a proven authority fence either follows a recorded earlier commit or rejects the stale write. Authority fencing alone does not establish VirtualBox quiescence.
