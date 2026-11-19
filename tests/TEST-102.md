# TEST-102

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_approval_gate_docs.py scripts/tests/test_approval_gate_record.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-100]] and [[SYS-REQ-028]].

- `scripts/tests/test_approval_gate_docs.py` › test_the_example_registry_is_the_builtin_noop_class
- `scripts/tests/test_approval_gate_docs.py` › test_every_readiness_finding_is_documented_with_its_fix
- `scripts/tests/test_approval_gate_docs.py` › test_every_refusal_reason_is_documented_in_order
- `scripts/tests/test_approval_gate_docs.py` › test_every_registry_key_is_documented
- `scripts/tests/test_approval_gate_docs.py` › test_the_documented_staged_scan_limits_match_the_gate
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
