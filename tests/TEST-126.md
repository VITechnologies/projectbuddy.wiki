# TEST-126

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_assisted_benchmark_synthetic_ui.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-125]] and [[SYS-REQ-031]].

- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_seeded_ui_states_and_event_ids_are_repeatable
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_independent_oracle_scores_seeded_task[99-approve]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_independent_oracle_scores_seeded_task[100-hold]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_independent_oracle_scores_seeded_task[101-approve]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_wrong_action_is_recorded_without_leaking_success_or_expected_target
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_oracle_detects_a_faulty_workload_scenario_generator
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_oracle_scores_model_state_claim_separately_from_task_success
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_invalid_or_duplicate_action_does_not_allow_a_retry
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_scenario_seed_is_strictly_bounded[-1]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_scenario_seed_is_strictly_bounded[4294967296]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_scenario_seed_is_strictly_bounded[True]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_scenario_seed_is_strictly_bounded[1.0]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_http_ui_exposes_public_state_and_has_no_action_write_route
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_summarizes_each_mode_separately_and_never_qualifies
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_rejects_mixed_seeds_and_inconsistent_configuration
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_rejects_malformed_records[missing-field]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_rejects_malformed_records[mode]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_rejects_malformed_records[digest]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_rejects_malformed_records[timestamp]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_rejects_malformed_records[boolean]
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_calibration_single_sample_reports_unestimated_uncertainty
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_stdio_mcp_server_exposes_only_exact_ui_action_and_returns_no_oracle_data
- `scripts/tests/test_assisted_benchmark_synthetic_ui.py` › test_mcp_handlers_reject_wrong_task_malformed_action_and_duplicate_submission
