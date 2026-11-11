# TEST-125

## Stimulus

Give the broker a sealed fixture grant spanning a pinned LBA server and a distinct synthetic-UI server. The policy's final `decision` group contains exactly the task-bound `approve` and `hold` candidates for `click_target`. Include same-name tools under different server identities. Attempt each valid candidate, an altered candidate, server substitution, contract digest drift, wrong order, selecting twice, retry after failure, expired grants, another run ID, another VM UUID, and a model-proposed new server. Record whether each fake MCP client was invoked.

## Required observation

Exactly one of the two sealed candidates may reach the pinned synthetic-UI client for the current unexpired run and VM; no other call or second selection is dispatched, and failure does not retry. Every server, contract, tool, argument, order, run, or VM mismatch is denied before dispatch, and no UI MCP result exposes oracle state. These are planned offline tests; the existing P0 broker remains single-contract until this requirement is implemented.
