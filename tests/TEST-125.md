# TEST-125

## Stimulus

Give the broker a sealed fixture grant spanning a pinned LBA server and a distinct synthetic-UI server. Include same-name tools under different server identities. Attempt exact and altered calls, server substitution, contract digest drift, wrong order, duplicate calls, expired grants, another run ID, another VM UUID, and a model-proposed new server. Record whether each fake MCP client was invoked.

## Required observation

Only the exact next server identity, pinned contract, tool, and canonical arguments bound to the current unexpired run and VM reach the matching client. Every mismatch is denied before dispatch, and no UI MCP result exposes oracle state. These are planned offline tests; the existing P0 broker remains single-contract until this requirement is implemented.
