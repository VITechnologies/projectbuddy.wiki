# TEST-122

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_assisted_benchmark_live_policy.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-121]] and [[SYS-REQ-030]].

- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_host_identity_digest_is_domain_separated_and_does_not_return_raw_id
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_persistent_host_ledger_ignores_home_environment
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_policy_compiles_stable_one_vm_provision_permit_and_sealed_grant
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_policy_canonicalizes_valid_uppercase_model_digest
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_provision_permit_claim_is_private_and_non_replayable
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_provision_dispatch_refuses_changed_arguments_and_expired_permits
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_lost_provisioner_response_burns_dispatch_without_retry
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_dispatch_expiry_after_durable_marker_prevents_provisioner_call
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_host_provisioning_lock_serializes_inventory_and_creation
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_uuid_binding_refuses_ambiguous_or_mismatched_host_inventory[after0-00000000-0000-4000-8000-000000000002]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_uuid_binding_refuses_ambiguous_or_mismatched_host_inventory[after1-00000000-0000-4000-8000-000000000002]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_uuid_binding_refuses_ambiguous_or_mismatched_host_inventory[after2-00000000-0000-4000-8000-000000000003]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_uuid_binding_refuses_ambiguous_or_mismatched_host_inventory[after3-00000000-0000-4000-8000-000000000002]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_permit_and_grant_reject_tampering_expiry_and_policy_substitution
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_permit_claim_rechecks_expiry_after_durable_marker
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_broker_enforces_exact_call_order_and_teardown_once
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_broker_rejects_mcp_completion_after_grant_expiry
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_abort_with_inflight_call_blocks_teardown_until_call_settles
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_broker_detects_host_identity_change_during_inflight_call
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_broker_denies_changed_arguments_and_wrong_vm_then_only_tears_down_bound_vm
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_plan_only_tool_result_is_marked_inert_and_failure_does_not_retry
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_sealed_run_grant_cannot_be_replayed_in_a_second_broker
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_multiserver_grant_binds_exact_server_identity_through_dispatch
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_stdio_ui_action_flows_through_server_set_broker_router_and_oracle
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_live_capture_choice_consumes_the_existing_sealed_grant_exactly_once[approve]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_live_capture_choice_consumes_the_existing_sealed_grant_exactly_once[hold]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_invalid_live_choice_aborts_without_action_or_retry[stopped]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_invalid_live_choice_aborts_without_action_or_retry[frame]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_invalid_live_choice_aborts_without_action_or_retry[vm]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_invalid_live_choice_aborts_without_action_or_retry[model]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_invalid_live_choice_aborts_without_action_or_retry[action]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_uncertain_live_choice_acknowledgement_never_retries
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_error_flag_cannot_be_overridden_by_success_shaped_acknowledgement
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_live_dispatcher_requires_canonical_capture_uuid
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_live_dispatcher_refuses_contract_mutation_after_sealing
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_call_choice_group_is_narrow_and_server_bound[candidate-count]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_call_choice_group_is_narrow_and_server_bound[duplicate]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_call_choice_group_is_narrow_and_server_bound[server]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_call_choice_group_is_narrow_and_server_bound[tool]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_call_choice_group_is_narrow_and_server_bound[different-tool]
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_call_choice_groups_are_rejected_for_legacy_single_server_contract
- `scripts/tests/test_assisted_benchmark_live_policy.py` › test_call_choice_candidates_remain_bound_to_trusted_policy_after_grant_rehash
