# TEST-104

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_lane_teardown.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-102]] and [[SYS-REQ-027]].

- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[running-poweroff]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[paused-poweroff]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[poweroff-delete]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[aborted-delete]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[livesnapshotting-None]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[onlinesnapshotting-None]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[snapshotting-None]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[saved-None]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[stopping-None]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[teleporting-None]
- `scripts/tests/test_lane_teardown.py` › test_decide_is_the_req_102_allow_list[a-state-teardown-does-not-know-None]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_prints_the_plan_and_changes_nothing[running-steps0]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_prints_the_plan_and_changes_nothing[paused-steps1]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_prints_the_plan_and_changes_nothing[aborted-steps2]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_of_an_absent_vm_without_a_run_directory_plans_no_command
- `scripts/tests/test_lane_teardown.py` › test_dry_run_refuses_a_state_outside_the_allow_list[livesnapshotting]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_refuses_a_state_outside_the_allow_list[onlinesnapshotting]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_refuses_a_state_outside_the_allow_list[snapshotting]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_refuses_a_state_outside_the_allow_list[saved]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_refuses_a_state_outside_the_allow_list[stopping]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_refuses_a_state_outside_the_allow_list[teleporting]
- `scripts/tests/test_lane_teardown.py` › test_dry_run_refuses_a_state_outside_the_allow_list[a-state-teardown-does-not-know]
- `scripts/tests/test_lane_teardown.py` › test_teardown_from_each_allowed_state[running-commands0]
- `scripts/tests/test_lane_teardown.py` › test_teardown_from_each_allowed_state[paused-commands1]
- `scripts/tests/test_lane_teardown.py` › test_teardown_from_each_allowed_state[poweroff-commands2]
- `scripts/tests/test_lane_teardown.py` › test_teardown_from_each_allowed_state[aborted-commands3]
- `scripts/tests/test_lane_teardown.py` › test_teardown_waits_until_the_poweroff_is_observed
- `scripts/tests/test_lane_teardown.py` › test_snapshotting_and_unknown_states_fail_closed[livesnapshotting]
- `scripts/tests/test_lane_teardown.py` › test_snapshotting_and_unknown_states_fail_closed[onlinesnapshotting]
- `scripts/tests/test_lane_teardown.py` › test_snapshotting_and_unknown_states_fail_closed[snapshotting]
- `scripts/tests/test_lane_teardown.py` › test_snapshotting_and_unknown_states_fail_closed[saved]
- `scripts/tests/test_lane_teardown.py` › test_snapshotting_and_unknown_states_fail_closed[stopping]
- `scripts/tests/test_lane_teardown.py` › test_snapshotting_and_unknown_states_fail_closed[teleporting]
- `scripts/tests/test_lane_teardown.py` › test_snapshotting_and_unknown_states_fail_closed[a-state-teardown-does-not-know]
- `scripts/tests/test_lane_teardown.py` › test_a_target_that_is_not_a_uuid_is_rejected_before_any_query[pb-lane-0123456789ab]
- `scripts/tests/test_lane_teardown.py` › test_a_target_that_is_not_a_uuid_is_rejected_before_any_query[golden-appliance]
- `scripts/tests/test_lane_teardown.py` › test_a_target_that_is_not_a_uuid_is_rejected_before_any_query[{0a0a0a0a-1111-4222-8333-444444444444}]
- `scripts/tests/test_lane_teardown.py` › test_a_target_that_is_not_a_uuid_is_rejected_before_any_query[0a0a0a0a111142228333444444444444]
- `scripts/tests/test_lane_teardown.py` › test_a_target_that_is_not_a_uuid_is_rejected_before_any_query[]
- `scripts/tests/test_lane_teardown.py` › test_a_target_that_is_not_a_uuid_is_rejected_before_any_query[urn:uuid:0a0a0a0a-1111-4222-8333-444444444444]
- `scripts/tests/test_lane_teardown.py` › test_an_uppercase_uuid_is_canonicalized
- `scripts/tests/test_lane_teardown.py` › test_two_requests_for_one_uuid_run_one_after_the_other
- `scripts/tests/test_lane_teardown.py` › test_a_held_lock_refuses_after_the_wait
- `scripts/tests/test_lane_teardown.py` › test_a_symbolic_link_lock_file_is_refused
- `scripts/tests/test_lane_teardown.py` › test_a_run_directory_that_does_not_bind_the_uuid_is_refused[no-machine-id-has no Vagrant machine ID]
- `scripts/tests/test_lane_teardown.py` › test_a_run_directory_that_does_not_bind_the_uuid_is_refused[other-vm-names a different VM]
- `scripts/tests/test_lane_teardown.py` › test_a_run_directory_that_does_not_bind_the_uuid_is_refused[unreadable-cannot read the run directory's Vagrant machine ID]
- `scripts/tests/test_lane_teardown.py` › test_a_run_directory_that_does_not_bind_the_uuid_is_refused[linked-vagrant-dir-has a symbolic link: .vagrant]
- `scripts/tests/test_lane_teardown.py` › test_a_run_directory_that_does_not_bind_the_uuid_is_refused[not-private-mode 700 or stricter]
- `scripts/tests/test_lane_teardown.py` › test_a_run_directory_that_does_not_bind_the_uuid_is_refused[linked-run-dir-is not a directory]
- `scripts/tests/test_lane_teardown.py` › test_a_run_directory_that_does_not_bind_the_uuid_is_refused[a-file-is not a directory]
- `scripts/tests/test_lane_teardown.py` › test_a_present_vm_without_a_run_directory_is_refused
- `scripts/tests/test_lane_teardown.py` › test_an_absent_vm_without_a_run_directory_is_reported_absent
- `scripts/tests/test_lane_teardown.py` › test_a_rerun_after_the_vm_is_gone_removes_the_run_directory
- `scripts/tests/test_lane_teardown.py` › test_a_vm_that_is_not_a_lane_instance_is_refused
- `scripts/tests/test_lane_teardown.py` › test_a_failed_poweroff_leaves_the_vm
- `scripts/tests/test_lane_teardown.py` › test_a_poweroff_that_times_out_is_recorded
- `scripts/tests/test_lane_teardown.py` › test_a_vm_that_does_not_stop_is_left_in_place
- `scripts/tests/test_lane_teardown.py` › test_a_state_outside_the_allow_list_after_poweroff_is_refused
- `scripts/tests/test_lane_teardown.py` › test_a_vm_that_disappears_after_poweroff_is_reported_absent
- `scripts/tests/test_lane_teardown.py` › test_a_delete_that_does_not_remove_the_vm_fails[delete-fail-VBoxManage unregistervm failed: exit code 1]
- `scripts/tests/test_lane_teardown.py` › test_a_delete_that_does_not_remove_the_vm_fails[delete-noop-the VM is still registered after the delete]
- `scripts/tests/test_lane_teardown.py` › test_a_changed_box_fails_after_removal
- `scripts/tests/test_lane_teardown.py` › test_a_receipt_that_cannot_be_written_is_reported[running-1]
- `scripts/tests/test_lane_teardown.py` › test_a_receipt_that_cannot_be_written_is_reported[saved-2]
- `scripts/tests/test_lane_teardown.py` › test_a_receipt_that_appears_during_teardown_is_kept
- `scripts/tests/test_lane_teardown.py` › test_run_directory_and_box_errors_after_removal_are_recorded
- `scripts/tests/test_lane_teardown.py` › test_a_rerun_finishes_an_interrupted_run_directory_delete[error0]
- `scripts/tests/test_lane_teardown.py` › test_a_rerun_finishes_an_interrupted_run_directory_delete[error1]
- `scripts/tests/test_lane_teardown.py` › test_a_stale_leftover_is_deleted_with_the_run_directory
- `scripts/tests/test_lane_teardown.py` › test_a_suspicious_leftover_is_not_deleted[symlink-the leftover run directory is not a directory]
- `scripts/tests/test_lane_teardown.py` › test_a_suspicious_leftover_is_not_deleted[file-the leftover run directory is not a directory]
- `scripts/tests/test_lane_teardown.py` › test_a_suspicious_leftover_is_not_deleted[not-private-mode 700 or stricter]
- `scripts/tests/test_lane_teardown.py` › test_a_box_that_cannot_be_hashed_is_recorded
- `scripts/tests/test_lane_teardown.py` › test_query_problems_change_nothing[list-fail-failed-cannot list the registered VMs]
- `scripts/tests/test_lane_teardown.py` › test_query_problems_change_nothing[show-fail-failed-cannot read the VM state]
- `scripts/tests/test_lane_teardown.py` › test_query_problems_change_nothing[wrong-uuid-failed-VirtualBox reported a different UUID]
- `scripts/tests/test_lane_teardown.py` › test_query_problems_change_nothing[no-state-failed-VirtualBox reported no VM state]
- `scripts/tests/test_lane_teardown.py` › test_query_problems_change_nothing[vanish-on-show-absent-]
- `scripts/tests/test_lane_teardown.py` › test_query_and_command_errors_are_named
- `scripts/tests/test_lane_teardown.py` › test_input_refusals[overrides0---run-dir must be an absolute path]
- `scripts/tests/test_lane_teardown.py` › test_input_refusals[overrides1---box must be an absolute path]
- `scripts/tests/test_lane_teardown.py` › test_input_refusals[overrides2---receipt-out must be an absolute path]
- `scripts/tests/test_lane_teardown.py` › test_input_refusals[overrides3---box-sha256 must be 64 lowercase hexadecimal digits]
- `scripts/tests/test_lane_teardown.py` › test_input_refusals[overrides4-box file is missing]
- `scripts/tests/test_lane_teardown.py` › test_input_refusals[overrides5---run-dir must not contain '..']
- `scripts/tests/test_lane_teardown.py` › test_placement_refusals
- `scripts/tests/test_lane_teardown.py` › test_missing_vboxmanage_exits_127
- `scripts/tests/test_lane_teardown.py` › test_the_default_lock_directory_is_private_under_xdg_runtime_dir
- `scripts/tests/test_lane_teardown.py` › test_invoke_lane_entry_point
- `scripts/tests/test_lane_teardown.py` › test_a_receipt_that_claims_removal_without_the_absence_observation_fails
- `scripts/tests/test_lane_teardown.py` › test_every_accepted_receipt_binds_the_uuid_states_and_absence
- `scripts/tests/test_lane_teardown.py` › test_the_verifier_checks_the_hash_file_and_the_expected_values
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[extra-field-unexpected or missing fields]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[schema-unexpected schema]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[credential-holds a credential field]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[uuid-not a canonical UUID]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[name-type-the instance name is not a string]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[allow-list-the allow-list differs from REQ-102]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[steps-type-the steps are not a list]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[malformed-step-step 1 is malformed]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[step-after-absence-follows the absence observation]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[other-uuid-step 1 is not a poweroff or delete of the instance UUID]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[delete-while-running-step 1 runs delete without an observed state that allows it]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[command-after-command-step 2 runs delete without an observed state that allows it]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[bool-result-step 1 has a result that is neither an exit code nor]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[float-result-step 1 has a result that is neither an exit code nor]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[steps-after-failure-step 1 failed, but steps follow it]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[not-a-lane-a command was run against a VM that is not a lane instance]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[box-digest-the expected box digest is not a SHA-256]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[run-directory-unknown run directory state]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[failures-type-failures is not a list of strings]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[outcome-unknown outcome]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[removal-with-failures-a removal claim carries failures]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[absent-after-delete-the outcome does not match the delete commands]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[run-directory-kept-the run directory was not removed]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[box-changed-the box digest after teardown differs]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[failed-without-failure-a failed receipt names no failure]
- `scripts/tests/test_lane_teardown.py` › test_receipt_rules[refused-but-absent-a refusal must end with an observation of a VM that is still present]
- `scripts/tests/test_lane_teardown.py` › test_a_failed_receipt_with_no_steps_is_consistent
