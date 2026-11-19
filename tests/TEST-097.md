# TEST-097

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_approval_gate_checks.py scripts/tests/test_approval_gate_record.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-095]] and [[SYS-REQ-028]].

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
