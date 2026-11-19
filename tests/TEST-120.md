# TEST-120

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_assisted_benchmark_contract.py scripts/tests/test_assisted_benchmark_review.py scripts/tests/test_assisted_benchmark_run.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-119]] and [[SYS-REQ-029]].

- `scripts/tests/test_assisted_benchmark_contract.py` › test_checked_in_contract_matches_actor_core_and_optional_grid_surface
- `scripts/tests/test_assisted_benchmark_contract.py` › test_core_only_server_is_supported_but_reports_missing_optional_grid
- `scripts/tests/test_assisted_benchmark_contract.py` › test_protocol_and_server_drift_fail_closed[<lambda>0]
- `scripts/tests/test_assisted_benchmark_contract.py` › test_protocol_and_server_drift_fail_closed[<lambda>1]
- `scripts/tests/test_assisted_benchmark_contract.py` › test_protocol_and_server_drift_fail_closed[<lambda>2]
- `scripts/tests/test_assisted_benchmark_contract.py` › test_missing_core_tool_fails_closed
- `scripts/tests/test_assisted_benchmark_contract.py` › test_unknown_tool_fails_closed_without_echoing_its_description
- `scripts/tests/test_assisted_benchmark_contract.py` › test_schema_drift_and_partial_optional_group_fail_closed
- `scripts/tests/test_assisted_benchmark_contract.py` › test_per_run_approval_allows_only_named_tools_and_never_executes_plan_text
- `scripts/tests/test_assisted_benchmark_contract.py` › test_plan_only_grid_tool_does_not_require_vm_lifecycle_authority
- `scripts/tests/test_assisted_benchmark_contract.py` › test_lifecycle_and_ppl_failure_cleanup_are_bound_to_the_approved_vm
- `scripts/tests/test_assisted_benchmark_contract.py` › test_invalid_authorization_fields_fail_closed
- `scripts/tests/test_assisted_benchmark_contract.py` › test_exactly_one_call_choice_authorizes_only_two_pinned_candidates
- `scripts/tests/test_assisted_benchmark_contract.py` › test_invalid_choice_candidate_is_rejected[candidate-count-exactly two candidates]
- `scripts/tests/test_assisted_benchmark_contract.py` › test_invalid_choice_candidate_is_rejected[duplicate-duplicate or already approved candidate]
- `scripts/tests/test_assisted_benchmark_contract.py` › test_invalid_choice_candidate_is_rejected[server-MCP server ID is not in the pinned server set]
- `scripts/tests/test_assisted_benchmark_contract.py` › test_invalid_choice_candidate_is_rejected[tool-unknown MCP tool]
- `scripts/tests/test_assisted_benchmark_contract.py` › test_call_choice_is_not_available_for_legacy_single_server_contract
- `scripts/tests/test_assisted_benchmark_contract.py` › test_source_revisions_must_be_full_git_shas
- `scripts/tests/test_assisted_benchmark_review.py`
- `scripts/tests/test_assisted_benchmark_run.py` › test_cli_refusal_observation_preserves_original_outcome_without_canaries[deadline-2-inference]
- `scripts/tests/test_assisted_benchmark_run.py` › test_cli_refusal_observation_preserves_original_outcome_without_canaries[cancelled-130-inference]
- `scripts/tests/test_assisted_benchmark_run.py` › test_cli_refusal_observation_preserves_original_outcome_without_canaries[finalization-2-finalization]
- `scripts/tests/test_assisted_benchmark_run.py` › test_failed_refusal_persistence_does_not_replace_primary_deadline
- `scripts/tests/test_assisted_benchmark_run.py` › test_success_does_not_write_a_refusal_observation
- `scripts/tests/test_assisted_benchmark_run.py` › test_refusal_writer_is_private_non_overwriting_and_rejects_unsafe_data
- `scripts/tests/test_assisted_benchmark_run.py` › test_orchestrator_binds_mcp_capture_model_and_ppl_receipts
- `scripts/tests/test_assisted_benchmark_run.py` › test_orchestrator_rejects_bad_ppl_proof_before_mcp_calls
- `scripts/tests/test_assisted_benchmark_run.py` › test_orchestrator_rejects_capture_and_authorization_run_mismatch
- `scripts/tests/test_assisted_benchmark_run.py` › test_stdio_mcp_client_performs_handshake_and_serial_calls
- `scripts/tests/test_assisted_benchmark_run.py` › test_entrypoint_does_not_echo_private_paths_in_errors
- `scripts/tests/test_assisted_benchmark_run.py` › test_plan_only_cli_uses_no_mcp_ollama_or_output_side_effects
- `scripts/tests/test_assisted_benchmark_run.py` › test_plan_only_cli_rejects_live_options_without_refusal_output
- `scripts/tests/test_assisted_benchmark_run.py` › test_plan_only_cancellation_does_not_claim_unknown_server_completion
- `scripts/tests/test_assisted_benchmark_run.py` › test_receipt_writer_is_private_atomic_and_does_not_overwrite
- `scripts/tests/test_assisted_benchmark_run.py` › test_receipt_writer_refuses_a_public_directory
- `scripts/tests/test_assisted_benchmark_run.py` › test_partial_checkpoint_cannot_masquerade_as_final_receipt[projectbuddy/assisted-review-checkpoint@1]
- `scripts/tests/test_assisted_benchmark_run.py` › test_partial_checkpoint_cannot_masquerade_as_final_receipt[projectbuddy/assisted-benchmark-run@1]
- `scripts/tests/test_assisted_benchmark_run.py` › test_invalid_checkpoint_cli_options_fail_before_external_work[missing-checkpoint]
- `scripts/tests/test_assisted_benchmark_run.py` › test_invalid_checkpoint_cli_options_fail_before_external_work[same-output]
