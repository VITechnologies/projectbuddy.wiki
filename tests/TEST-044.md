# TEST-044

## Stimulus

Old file records, wrong VM/attempt/boot, service restart, full guest reboot, and an existing key of unverified volatility

## Required observation

Reject stale or mismatched records and unverified key lifetime; service restart retains the boot ID and full reboot changes it; old-attempt boot output is diagnostic only.
