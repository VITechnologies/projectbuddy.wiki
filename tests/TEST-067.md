# TEST-067

## Stimulus

Exact transaction retry, same ID with altered contents or expected head, lost deduplication history, and non-idempotent backend

## Required observation

An exact committed retry returns the original result without another state change; altered reuse is rejected; unproven deduplication or retention prevents blind retry.
