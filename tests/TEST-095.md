# TEST-095

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_lane_plan.py scripts/tests/test_lane_placement.py scripts/tests/test_lane_supervisor.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-093]], [[REQ-116]] and [[SYS-REQ-027]].

- `scripts/tests/test_lane_plan.py`
- `scripts/tests/test_lane_placement.py` › test_a_command_that_fails_in_the_instance_is_refused
- `scripts/tests/test_lane_placement.py` › test_standard_input_delivers_every_byte_then_end_of_file
- `scripts/tests/test_lane_placement.py` › test_standard_input_that_is_never_read_does_not_block
- `scripts/tests/test_lane_placement.py` › test_standard_input_reaches_the_command_through_the_real_runner
- `scripts/tests/test_lane_placement.py` › test_create_account_makes_a_new_unprivileged_account_denied_cron_and_at
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_that_exists_or_a_failed_lookup[0]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_that_exists_or_a_failed_lookup[1]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_that_exists_or_a_failed_lookup[255]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_it_did_not_create[pb-workload:x:0:1001::/home/pb-workload:/usr/sbin/nologin\n]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_it_did_not_create[pb-workload:x:1001:0::/home/pb-workload:/usr/sbin/nologin\n]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_it_did_not_create[pb-workload:x:1001:1001::/home/pb-workload:/bin/bash\n]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_it_did_not_create[pb-workload:x:1001:1001::/root:/usr/sbin/nologin\n]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_an_account_it_did_not_create[line4]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_a_step_that_fails[changes0-creating the pb-workload account]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_a_step_that_fails[changes1-denying cron and at]
- `scripts/tests/test_lane_placement.py` › test_create_account_refuses_a_step_that_fails[changes2-checking that /etc/at.deny denies pb-workload]
- `scripts/tests/test_lane_placement.py` › test_a_probe_runs_as_the_workload_account_and_returns_its_result
- `scripts/tests/test_lane_placement.py` › test_a_probe_that_does_not_print_the_declared_version_stops_the_run[result0-'20.0.0']
- `scripts/tests/test_lane_placement.py` › test_a_probe_that_does_not_print_the_declared_version_stops_the_run[result1-None]
- `scripts/tests/test_lane_placement.py` › test_a_probe_that_does_not_print_the_declared_version_stops_the_run[result2-None]
- `scripts/tests/test_lane_placement.py` › test_a_probe_that_does_not_print_the_declared_version_stops_the_run[result3-None]
- `scripts/tests/test_lane_placement.py` › test_the_candidate_archive_is_the_commit_tree_itself
- `scripts/tests/test_lane_placement.py` › test_the_candidate_ignores_the_callers_git_variables_and_replace_refs
- `scripts/tests/test_lane_placement.py` › test_the_candidate_extracts_with_the_guest_command_to_the_commit_tree
- `scripts/tests/test_lane_placement.py` › test_a_submodule_is_refused
- `scripts/tests/test_lane_placement.py` › test_a_path_that_is_not_utf8_is_refused
- `scripts/tests/test_lane_placement.py` › test_a_link_target_that_is_not_utf8_leaves_no_archive
- `scripts/tests/test_lane_placement.py` › test_the_candidate_refuses_a_bad_commit_run_directory_or_existing_archive
- `scripts/tests/test_lane_placement.py` › test_git_that_fails_or_cannot_run_is_refused
- `scripts/tests/test_lane_placement.py` › test_cat_file_output_that_is_not_the_blob_is_refused[-did not return blob]
- `scripts/tests/test_lane_placement.py` › test_cat_file_output_that_is_not_the_blob_is_refused[aa missing\n-did not return blob]
- `scripts/tests/test_lane_placement.py` › test_cat_file_output_that_is_not_the_blob_is_refused[aa tree 0\n\n-did not return blob]
- `scripts/tests/test_lane_placement.py` › test_cat_file_output_that_is_not_the_blob_is_refused[aa blob x\n\n-did not return blob]
- `scripts/tests/test_lane_placement.py` › test_cat_file_output_that_is_not_the_blob_is_refused[aa blob 3\nab-truncated]
- `scripts/tests/test_lane_placement.py` › test_cat_file_output_that_is_not_the_blob_is_refused[aa blob 2\nabc-truncated]
- `scripts/tests/test_lane_placement.py` › test_blobs_are_read_in_order_even_when_one_repeats
- `scripts/tests/test_lane_placement.py` › test_the_reader_reads_what_is_left_when_no_size_is_given
- `scripts/tests/test_lane_placement.py` › test_transfer_candidate_extracts_as_the_workload_account_into_a_new_directory
- `scripts/tests/test_lane_placement.py` › test_transfer_candidate_refuses_a_failed_step[results0-creating /home/pb-workload/candidate]
- `scripts/tests/test_lane_placement.py` › test_transfer_candidate_refuses_a_failed_step[results1-extracting the candidate]
- `scripts/tests/test_lane_placement.py` › test_the_output_device_is_the_disk_the_plan_attached
- `scripts/tests/test_lane_placement.py` › test_an_output_disk_slot_that_is_not_the_plans_is_refused[changes0-has a snapshot]
- `scripts/tests/test_lane_placement.py` › test_an_output_disk_slot_that_is_not_the_plans_is_refused[changes1-has a snapshot]
- `scripts/tests/test_lane_placement.py` › test_an_output_disk_slot_that_is_not_the_plans_is_refused[changes2-has a snapshot]
- `scripts/tests/test_lane_placement.py` › test_an_output_disk_slot_that_is_not_the_plans_is_refused[changes3-SATA-1-0 does not hold the plan's output disk]
- `scripts/tests/test_lane_placement.py` › test_an_output_disk_slot_that_is_not_the_plans_is_refused[changes4-SATA-1-0 does not hold]
- `scripts/tests/test_lane_placement.py` › test_an_output_disk_slot_that_is_not_the_plans_is_refused[changes5-is not a medium UUID]
- `scripts/tests/test_lane_placement.py` › test_an_output_disk_slot_that_is_not_the_plans_is_refused[changes6-is not a medium UUID]
- `scripts/tests/test_lane_placement.py` › test_the_guest_root_is_the_working_directory_in_the_candidate
- `scripts/tests/test_lane_placement.py` › test_the_guest_spec_is_one_the_supervisor_accepts
- `scripts/tests/test_lane_placement.py` › test_a_guest_spec_the_supervisor_would_refuse_is_refused
- `scripts/tests/test_lane_placement.py` › test_the_guest_files_are_this_engines_supervisor_and_launcher
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_places_each_file_in_a_new_directory_and_checks_it
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes0-creating /run/projectbuddy-lane]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes1-placing supervisor.py]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes2-is not root's own directory]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes3-is not root's own directory]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes4-is not root's own file with mode 0644]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes5-is not root's own file with mode 0644]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes6-printed an unexpected form]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes7-printed an unexpected form]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes8-checking the guest files]
- `scripts/tests/test_lane_placement.py` › test_place_guest_files_refuses_files_that_are_not_what_it_sent[changes9-SHA-256 is not the SHA-256 of what the engine sent]
- `scripts/tests/test_lane_placement.py` › test_a_short_file_is_refused_by_its_size
- `scripts/tests/test_lane_placement.py` › test_run_fetch_runs_the_supervisors_fetch_mode_for_the_fetch_timeout_plus_the_grace
- `scripts/tests/test_lane_placement.py` › test_a_fetch_that_does_not_exit_0_stops_the_run[result0-fetch: exited 1]
- `scripts/tests/test_lane_placement.py` › test_a_fetch_that_does_not_exit_0_stops_the_run[result1-no result]
- `scripts/tests/test_lane_placement.py` › test_a_fetch_that_does_not_exit_0_stops_the_run[result2-more]
- `scripts/tests/test_lane_placement.py` › test_a_fetch_that_does_not_exit_0_stops_the_run[result3-no result]
- `scripts/tests/test_lane_placement.py` › test_the_secrets_payload_is_each_declared_name_and_value_in_order
- `scripts/tests/test_lane_placement.py` › test_a_missing_empty_or_nul_secret_is_named_and_its_value_is_not[environ0-VSCE_PAT is missing or empty]
- `scripts/tests/test_lane_placement.py` › test_a_missing_empty_or_nul_secret_is_named_and_its_value_is_not[environ1-VSCE_PAT is missing or empty]
- `scripts/tests/test_lane_placement.py` › test_a_missing_empty_or_nul_secret_is_named_and_its_value_is_not[environ2-VSCE_PAT holds a NUL byte]
- `scripts/tests/test_lane_placement.py` › test_place_secrets_sends_the_payload_on_standard_input_only
- `scripts/tests/test_lane_placement.py` › test_place_secrets_places_an_empty_file_when_no_secret_is_declared
- `scripts/tests/test_lane_placement.py` › test_place_secrets_refuses_a_file_that_is_not_what_it_sent[changes0-placing the secrets failed]
- `scripts/tests/test_lane_placement.py` › test_place_secrets_refuses_a_file_that_is_not_what_it_sent[changes1-is not root's own file with mode 0600]
- `scripts/tests/test_lane_placement.py` › test_place_secrets_refuses_a_file_that_is_not_what_it_sent[changes2-the sent size]
- `scripts/tests/test_lane_placement.py` › test_place_secrets_refuses_a_file_that_is_not_what_it_sent[changes3-is not root's own file with mode 0600]
- `scripts/tests/test_lane_placement.py` › test_start_build_runs_the_supervisors_start_build_mode
- `scripts/tests/test_lane_placement.py` › test_a_build_that_does_not_start_stops_the_run[result0]
- `scripts/tests/test_lane_placement.py` › test_a_build_that_does_not_start_stops_the_run[result1]
- `scripts/tests/test_lane_placement.py` › test_a_build_that_does_not_start_stops_the_run[result2]
- `scripts/tests/test_lane_placement.py` › test_guest_paths_need_no_quoting_in_the_joined_command
- `scripts/tests/test_lane_supervisor.py`
