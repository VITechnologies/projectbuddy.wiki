# TEST-124

## Stimulus

Run the Windows 11 synthetic workload fixture multiple times with the same workload version and seed. Present only captured UI evidence to a fake model and route its exact authorized UI action through a fixture UI-control MCP server. Attempt to expose oracle state through prompt content, tool descriptions/results, and agent-visible errors. Submit a correct action, a wrong target, an invalid transition, a duplicate action, and a model-authored success statement without a state transition.

## Required observation

The same seed yields the same finite visible state and ordered evidence-event sequence. No model-visible channel contains oracle-only state. Only the exact action causes the expected transition, and only the harness oracle observing the terminal state marks task success. Grounding/action correctness and task completion are recorded separately. No live VM or model inference is needed for these fixture cases.
