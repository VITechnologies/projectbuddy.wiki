# TEST-096

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_approval_gate_model.py scripts/tests/test_approval_gate_checks.py scripts/tests/test_approval_gate_cli.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-094]] and [[SYS-REQ-028]].

- `scripts/tests/test_approval_gate_model.py`
- `scripts/tests/test_approval_gate_checks.py` › test_resolve_ref_accepts_full_refs_and_branch_names
- `scripts/tests/test_approval_gate_checks.py` › test_ref_precondition_matches_drifts_and_fails_closed
- `scripts/tests/test_approval_gate_checks.py` › test_issue_precondition_compares_instants[2026-11-10T10:00:00Z-2026-11-10T12:00:00+02:00-True]
- `scripts/tests/test_approval_gate_checks.py` › test_issue_precondition_compares_instants[None-None-True]
- `scripts/tests/test_approval_gate_checks.py` › test_issue_precondition_compares_instants[2026-11-10T10:00:00Z-2026-11-10T10:05:00Z-False]
- `scripts/tests/test_approval_gate_checks.py` › test_issue_precondition_compares_instants[None-2026-11-10T10:05:00Z-False]
- `scripts/tests/test_approval_gate_checks.py` › test_issue_precondition_compares_instants[2026-11-10T10:00:00Z-garbage-False]
- `scripts/tests/test_approval_gate_checks.py` › test_missing_issue_fails_the_precondition
- `scripts/tests/test_approval_gate_checks.py` › test_content_binding_for_every_content_shape
- `scripts/tests/test_approval_gate_checks.py` › test_read_environment_reports_each_missing_protection
- `scripts/tests/test_approval_gate_checks.py` › test_reviewer_eligibility_is_unknown_unless_team_membership_is_readable
- `scripts/tests/test_approval_gate_checks.py` › test_offline_checks_pass_for_a_valid_request
- `scripts/tests/test_approval_gate_checks.py` › test_offline_checks_report_each_policy_failure
- `scripts/tests/test_approval_gate_checks.py` › test_offline_checks_refuse_expired_unknown_class_and_digest_only
- `scripts/tests/test_approval_gate_checks.py` › test_invalid_request_is_scanned_before_its_problems_are_shown
- `scripts/tests/test_approval_gate_checks.py` › test_leaks_in_any_published_field_block_the_request[rationale-see /home/alice/secret]
- `scripts/tests/test_approval_gate_checks.py` › test_leaks_in_any_published_field_block_the_request[requester-internal-host7]
- `scripts/tests/test_approval_gate_checks.py` › test_leaks_in_any_published_field_block_the_request[target-value2]
- `scripts/tests/test_approval_gate_checks.py` › test_online_checks_pass_and_list_staged_content
- `scripts/tests/test_approval_gate_checks.py` › test_online_checks_are_skipped_when_offline_checks_failed
- `scripts/tests/test_approval_gate_checks.py` › test_online_failures_name_each_problem
- `scripts/tests/test_approval_gate_checks.py` › test_unreadable_team_membership_is_noted_but_not_fatal_in_preflight
- `scripts/tests/test_approval_gate_checks.py` › test_staged_listing_inlines_small_utf8_files_and_reports_errors
- `scripts/tests/test_approval_gate_checks.py` › test_staged_content_the_gate_cannot_scan_whole_is_refused_without_fetching_it
- `scripts/tests/test_approval_gate_checks.py` › test_every_staged_file_is_leak_scanned_whatever_its_encoding_or_size[utf-16]
- `scripts/tests/test_approval_gate_checks.py` › test_every_staged_file_is_leak_scanned_whatever_its_encoding_or_size[cp1252]
- `scripts/tests/test_approval_gate_checks.py` › test_every_staged_file_is_leak_scanned_whatever_its_encoding_or_size[too-large-to-inline]
- `scripts/tests/test_approval_gate_checks.py` › test_a_staged_digest_bound_file_is_leak_scanned
- `scripts/tests/test_approval_gate_checks.py` › test_a_failed_blob_fetch_publishes_no_staged_path_or_preview
- `scripts/tests/test_approval_gate_checks.py` › test_the_summary_shows_staged_content_only_after_a_passing_content_scan
- `scripts/tests/test_approval_gate_checks.py` › test_staged_paths_render_as_unbreakable_code_spans
- `scripts/tests/test_approval_gate_checks.py` › test_leaking_staged_content_withholds_the_whole_summary
- `scripts/tests/test_approval_gate_checks.py` › test_summary_for_an_invalid_request_uses_a_valid_input_id_only
- `scripts/tests/test_approval_gate_checks.py` › test_summary_rows_cover_every_inspection_link
- `scripts/tests/test_approval_gate_checks.py` › test_a_valid_approval_verifies_and_the_noop_executor_runs_exactly_once
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup0-environment-mismatch]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup1-re-run]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup2-re-run]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup3-untrusted-ref]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup4-untrusted-ref]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup5-requester-mismatch]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup6-environment-unprotected]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup7-rejected]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup8-self-approved]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup9-no-approval]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup10-expired]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup11-drift]
- `scripts/tests/test_approval_gate_checks.py` › test_every_refusal_stops_before_execution[setup12-digest-mismatch]
- `scripts/tests/test_approval_gate_checks.py` › test_unreadable_run_or_review_history_refuses
- `scripts/tests/test_approval_gate_checks.py` › test_executor_lookup_fails_closed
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
