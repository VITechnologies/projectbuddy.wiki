# SYS-REQ-032: Bind each synthetic UI action to its MCP server

## Requirement

The live synthetic UI action system shall dispatch an action only through the exact MCP server, tool, and arguments authorized for the current run and VM.

## Rationale

The pinned LBA MCP server does not expose desktop-control tools. P1 issue #253 specifies a separate test-only synthetic-UI MCP server. Binding only a tool name and arguments would allow an identically named tool on another server to receive the action.

## Fit Criterion

The deterministic grant binds each action to the synthetic-UI server identity and pinned contract digest, canonical tool name and closed-schema arguments, call order, run and policy digests, host, VM UUID, and expiry. The broker rejects server substitution, contract drift, altered/reordered/duplicate actions, wrong target, stale or cross-run grant before dispatch. The model cannot add a server or change the granted call, and the UI-control server does not expose oracle state.

## Verification

[[TEST-125]] specifies planned fake-server identity substitution, same-name tool collisions, contract drift, argument alteration, and wrong-run/VM rejection under [issue #253](https://github.com/VITechnologies/projectbuddy/issues/253). It has not been implemented or exercised live.

## Source

[[System-Requirements-Specification]]; [epic #250](https://github.com/VITechnologies/projectbuddy/issues/250); [P1 #253](https://github.com/VITechnologies/projectbuddy/issues/253)

## Priority

High

## TestID

[[TEST-125]]

## TestArtifact

Planned fake MCP clients record dispatches and assert that every mismatched server identity, contract digest, tool, argument, sequence, run, or VM is denied without client invocation.

## CodeRef

P0 single-contract primitives are in `scripts/assisted_benchmark_live_policy.py` and `scripts/assisted_benchmark_contract.py`; multi-server identity binding and dispatch checks are planned under issue #253 and are not implemented.

## Status

Planned; current P0 validates one pinned contract and does not implement the synthetic-UI MCP server.
