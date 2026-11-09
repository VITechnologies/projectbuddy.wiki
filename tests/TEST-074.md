# TEST-074

## Stimulus

Exercise successful public-only cleanup without a runner; interrupt a probe; deny deregistration; leave a temporary credential or VM; present a running snapshot or wrong resource identity.

## Required observation

Cleanup applies only to qualification-owned resources that exist; pending or failed cleanup blocks a pass, no unrelated resource is touched, and a healthy live snapshot is not interrupted.
