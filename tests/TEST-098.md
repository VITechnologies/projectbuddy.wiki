# TEST-098

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_approval_gate_record.py scripts/tests/test_approval_gate_cli.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-096]] and [[SYS-REQ-028]].

- `scripts/tests/test_approval_gate_record.py` › test_verdicts_map_to_the_four_decisions[verdict0-expected0]
- `scripts/tests/test_approval_gate_record.py` › test_verdicts_map_to_the_four_decisions[verdict1-expected1]
- `scripts/tests/test_approval_gate_record.py` › test_verdicts_map_to_the_four_decisions[verdict2-expected2]
- `scripts/tests/test_approval_gate_record.py` › test_verdicts_map_to_the_four_decisions[verdict3-expected3]
- `scripts/tests/test_approval_gate_record.py` › test_verdicts_map_to_the_four_decisions[verdict4-expected4]
- `scripts/tests/test_approval_gate_record.py` › test_verdicts_map_to_the_four_decisions[verdict5-expected5]
- `scripts/tests/test_approval_gate_record.py` › test_verdicts_map_to_the_four_decisions[verdict6-expected6]
- `scripts/tests/test_approval_gate_record.py` › test_runs_without_a_verdict_are_still_decided
- `scripts/tests/test_approval_gate_record.py` › test_rejection_with_reason_round_trips_through_the_comment
- `scripts/tests/test_approval_gate_record.py` › test_rejection_without_reason_and_leaking_comments_are_flagged
- `scripts/tests/test_approval_gate_record.py` › test_records_without_request_or_reviews_and_executed_records
- `scripts/tests/test_approval_gate_record.py` › test_request_details_are_withheld_when_they_match_the_leak_scan
- `scripts/tests/test_approval_gate_record.py` › test_parse_comment_ignores_foreign_or_corrupt_data
- `scripts/tests/test_approval_gate_record.py` › test_a_forged_payload_above_the_real_one_is_never_parsed
- `scripts/tests/test_approval_gate_record.py` › test_content_ref_and_path_are_leak_scanned_before_they_are_recorded
- `scripts/tests/test_approval_gate_record.py` › test_find_records_trusts_only_the_actions_bot_and_filters_by_run
- `scripts/tests/test_approval_gate_record.py` › test_upsert_edits_this_attempts_record_or_posts_a_new_one
- `scripts/tests/test_approval_gate_record.py` › test_decided_at_uses_the_gated_job_times
- `scripts/tests/test_approval_gate_record.py` › test_a_fully_protected_class_for_a_read_only_requester_is_enforcing
- `scripts/tests/test_approval_gate_record.py` › test_a_requester_that_can_push_makes_the_class_advisory_unless_a_ruleset_blocks_it
- `scripts/tests/test_approval_gate_record.py` › test_wildcard_and_writable_targets_are_advisory_findings
- `scripts/tests/test_approval_gate_record.py` › test_missing_settings_make_the_class_not_ready[setup0-admin-bypass-allowed]
- `scripts/tests/test_approval_gate_record.py` › test_missing_settings_make_the_class_not_ready[setup1-requester-is-reviewer]
- `scripts/tests/test_approval_gate_record.py` › test_missing_settings_make_the_class_not_ready[setup2-reviewer-membership-unknown]
- `scripts/tests/test_approval_gate_record.py` › test_missing_settings_make_the_class_not_ready[setup3-requester-is-admin]
- `scripts/tests/test_approval_gate_record.py` › test_missing_environment_and_unknown_requester_are_not_ready
- `scripts/tests/test_approval_gate_record.py` › test_private_repositories_need_an_enterprise_plan[repo0-None-plan-unsupported]
- `scripts/tests/test_approval_gate_record.py` › test_private_repositories_need_an_enterprise_plan[repo1-org1-plan-unsupported]
- `scripts/tests/test_approval_gate_record.py` › test_private_repositories_need_an_enterprise_plan[repo2-None-plan-unknown]
- `scripts/tests/test_approval_gate_record.py` › test_private_repositories_need_an_enterprise_plan[repo3-org3-None]
- `scripts/tests/test_approval_gate_record.py` › test_can_write_treats_unknown_access_as_writable
- `scripts/tests/test_approval_gate_record.py` › test_only_checks_the_named_class
- `scripts/tests/test_approval_gate_record.py` › test_token_order_and_gh_cli_fallback
- `scripts/tests/test_approval_gate_record.py` › test_identify_names_users_bots_actions_and_declared_requesters
- `scripts/tests/test_approval_gate_record.py` › test_app_jwt_is_signed_by_openssl_and_fails_closed
- `scripts/tests/test_approval_gate_record.py` › test_app_jwt_signature_verifies_with_a_real_key
- `scripts/tests/test_approval_gate_record.py` › test_app_installation_token_is_scoped_to_the_request_repositories
- `scripts/tests/test_approval_gate_record.py` › test_authenticate_prefers_the_app_and_requires_both_settings
- `scripts/tests/test_approval_gate_cli.py` › test_run_titles_round_trip_and_match_the_workflow_run_name
- `scripts/tests/test_approval_gate_cli.py` › test_remote_registry_defaults_parses_and_rejects_corruption
- `scripts/tests/test_approval_gate_cli.py` › test_stage_paths_must_be_plain_relative_non_workflow_files
- `scripts/tests/test_approval_gate_cli.py` › test_stage_creates_an_orphan_commit_and_never_overwrites
- `scripts/tests/test_approval_gate_cli.py` › test_find_runs_matches_titles_newest_first
- `scripts/tests/test_approval_gate_cli.py` › test_dispatch_returns_the_run_or_correlates_by_title
- `scripts/tests/test_approval_gate_cli.py` › test_status_reports_waiting_reviewers_and_self_approval_risk
- `scripts/tests/test_approval_gate_cli.py` › test_completed_status_reads_the_decision_record[comments0-expected0]
- `scripts/tests/test_approval_gate_cli.py` › test_completed_status_reads_the_decision_record[comments1-expected1]
- `scripts/tests/test_approval_gate_cli.py` › test_completed_status_reads_the_decision_record[comments2-expected2]
- `scripts/tests/test_approval_gate_cli.py` › test_completed_status_reads_the_decision_record[comments3-expected3]
- `scripts/tests/test_approval_gate_cli.py` › test_completed_status_reads_the_decision_record[comments4-expected4]
- `scripts/tests/test_approval_gate_cli.py` › test_completed_run_without_a_title_issue_has_no_record
- `scripts/tests/test_approval_gate_cli.py` › test_wait_polls_until_completed_or_timeout
- `scripts/tests/test_approval_gate_cli.py` › test_queue_lists_waiting_requests_soonest_expiry_first
- `scripts/tests/test_approval_gate_cli.py` › test_sweep_cancels_only_expired_waiting_requests
- `scripts/tests/test_approval_gate_cli.py` › test_entry_script_runs_the_cli
- `scripts/tests/test_approval_gate_cli.py` › test_whoami_and_classes
- `scripts/tests/test_approval_gate_cli.py` › test_validate_reads_files_and_stdin
- `scripts/tests/test_approval_gate_cli.py` › test_readiness_exit_codes[permissions0-None-0]
- `scripts/tests/test_approval_gate_cli.py` › test_readiness_exit_codes[permissions1-None-21]
- `scripts/tests/test_approval_gate_cli.py` › test_readiness_exit_codes[permissions2-env2-22]
- `scripts/tests/test_approval_gate_cli.py` › test_readiness_unsupported_and_unknown_class
- `scripts/tests/test_approval_gate_cli.py` › test_submit_dispatches_and_reports_the_pending_request
- `scripts/tests/test_approval_gate_cli.py` › test_submit_waits_through_confirmation_to_the_decision
- `scripts/tests/test_approval_gate_cli.py` › test_submit_withdraws_when_the_requester_could_approve
- `scripts/tests/test_approval_gate_cli.py` › test_submit_says_when_self_approval_could_not_be_confirmed
- `scripts/tests/test_approval_gate_cli.py` › test_submit_refuses_unprotected_or_self_reviewable_classes[change0-not protected]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_refuses_unprotected_or_self_reviewable_classes[change1-is an eligible reviewer]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_refuses_unprotected_or_self_reviewable_classes[change2-cannot confirm]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_refuses_unknown_identity_drift_reuse_and_non_enforcing_classes
- `scripts/tests/test_approval_gate_cli.py` › test_submit_dry_run_stops_before_any_write
- `scripts/tests/test_approval_gate_cli.py` › test_submit_rejects_invalid_requests_before_anything_leaves[argv0-missing --class]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_rejects_invalid_requests_before_anything_leaves[argv1-unknown action class]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_rejects_invalid_requests_before_anything_leaves[argv2-the request is invalid]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_rejects_invalid_requests_before_anything_leaves[argv3-the request is invalid]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_rejects_invalid_requests_before_anything_leaves[argv4-does not exist]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_with_wildcard_class_needs_explicit_targets
- `scripts/tests/test_approval_gate_cli.py` › test_submit_stages_files_and_binds_the_staged_commit
- `scripts/tests/test_approval_gate_cli.py` › test_submit_stage_file_binds_its_sha256_and_checks_it
- `scripts/tests/test_approval_gate_cli.py` › test_submit_refuses_leaking_staged_content
- `scripts/tests/test_approval_gate_cli.py` › test_submit_scans_staged_files_that_are_not_utf8[powershell-utf-16]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_scans_staged_files_that_are_not_utf8[cp1252]
- `scripts/tests/test_approval_gate_cli.py` › test_submit_binds_an_existing_commit
- `scripts/tests/test_approval_gate_cli.py` › test_submit_from_a_request_file_and_an_issue_precondition
- `scripts/tests/test_approval_gate_cli.py` › test_status_withdraw_queue_and_sweep
- `scripts/tests/test_approval_gate_cli.py` › test_error_handlers_map_exit_codes
- `scripts/tests/test_approval_gate_cli.py` › test_ci_commands_need_the_run_context
- `scripts/tests/test_approval_gate_cli.py` › test_preflight_publishes_the_summary_and_outputs
- `scripts/tests/test_approval_gate_cli.py` › test_preflight_failures_are_annotated_and_leaks_withheld
- `scripts/tests/test_approval_gate_cli.py` › test_execute_verifies_then_runs_the_executor
- `scripts/tests/test_approval_gate_cli.py` › test_execute_refuses_without_approval_and_reports_executor_errors
- `scripts/tests/test_approval_gate_cli.py` › test_record_writes_the_decision_from_the_verdict
- `scripts/tests/test_approval_gate_cli.py` › test_record_without_a_verdict[extra0-not-run:preflight]
- `scripts/tests/test_approval_gate_cli.py` › test_record_without_a_verdict[extra1-not-run:withdrawn]
- `scripts/tests/test_approval_gate_cli.py` › test_record_without_a_verdict[extra2-not-run:failure]
- `scripts/tests/test_approval_gate_cli.py` › test_record_without_a_verdict[extra3-not-run:preflight]
- `scripts/tests/test_approval_gate_cli.py` › test_record_tolerates_unreadable_history_and_registry_errors
- `scripts/tests/test_approval_gate_cli.py` › test_record_skips_invalid_inputs_and_withholds_leaks
- `scripts/tests/test_approval_gate_cli.py` › test_unreadable_local_inputs_are_refused_as_invalid
