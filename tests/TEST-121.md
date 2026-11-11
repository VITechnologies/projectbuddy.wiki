# TEST-121

## Stimulus

Use approved synthetic/public authorization, contract, stopped-capture metadata and existing public PPL proof. Build a plan, independently build each canonical request with the inference-path builder, and compare request and policy hashes and budget measurements. Invoke plan-only CLI while replacing MCP/Ollama constructors and network-facing functions with fail-fast sentinels. Include unique canaries in input fields that are excluded from output, request-size/context overflow, invalid image cost, expired privacy authorization, and unsafe/inference-only CLI option combinations. Verify JSON output contains only bounded enums, approved limits, field names, counts, costs and hashes.

## Required observation

Planning and inference derive identical canonical request and policy hashes for identical inputs, without sending or storing request bodies. Plan output identifies evidence coverage and conservative budget values while latency estimate is null/unknown, model metadata compatibility is unqueried, and server completion is `not-started`. Canary/source/path/image/prompt contents are absent. Expired or unsupported inputs fail closed without truncation. Plan-only mode starts no MCP/model process, performs no HTTP, build, VM, or receipt/checkpoint/refusal-observation write, and cannot be interpreted as an assessment or successful benchmark. These are offline contract tests; they do not prove CPU latency or model/server behavior.
