# TEST-109

## Stimulus

Member commit: projectbuddy `4113c9deed252cc7f7b9380cc768ad2c105bbb5e`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_lane_box.py scripts/tests/test_lane_channel.py scripts/tests/test_lane_placement.py scripts/tests/test_lane_docs.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-107]], [[REQ-117]] and [[SYS-REQ-027]].

- `scripts/tests/test_lane_box.py`
- `scripts/tests/test_lane_channel.py` › test_the_access_property_is_the_one_the_guest_reads
- `scripts/tests/test_lane_channel.py` › test_a_generated_client_key_is_one_the_guest_accepts
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_checks_what_ssh_keygen_wrote
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_key_it_did_not_expect[public0-416-group or others access]
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_key_it_did_not_expect[public1-384-commented with the instance's name]
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_key_it_did_not_expect[public2-384-commented with the instance's name]
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_key_it_did_not_expect[public3-384-one ed25519]
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_key_it_did_not_expect[ssh-rsa AAAAC3NzaC1lZDI1NTE5AAAAIGtra2tra2tra2tra2tra2tra2tra2tra2tra2tra2tr pb-lane-0123456789ab\n-384-one ed25519]
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_key_it_did_not_expect[public5-384-not an ed25519 public key]
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_key_it_did_not_expect[ssh-ed25519 \xff\n-384-not ASCII]
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_before_it_runs_ssh_keygen
- `scripts/tests/test_lane_channel.py` › test_generate_client_key_refuses_a_failed_or_unexpected_ssh_keygen
- `scripts/tests/test_lane_channel.py` › test_key_blob_takes_only_the_68_characters_of_an_ed25519_key[]
- `scripts/tests/test_lane_channel.py` › test_key_blob_takes_only_the_68_characters_of_an_ed25519_key[AAAAC3NzaC1lZDI1NTE5AAAAIGtra2tra2tra2tra2tra2tra2tra2tra2tra2tr]
- `scripts/tests/test_lane_channel.py` › test_key_blob_takes_only_the_68_characters_of_an_ed25519_key[AAAAC3NzaC1lZDI1NTE5AAAAIGtra2tra2tra2tra2tra2tra2tra2tra2tra2tra2trAAAA]
- `scripts/tests/test_lane_channel.py` › test_key_blob_takes_only_the_68_characters_of_an_ed25519_key[AAAAC3NzaC1lZDI1NTE5AAAAIGtra2tra2tra2tra2tra2tra2tra2tra2tra2tra2t=]
- `scripts/tests/test_lane_channel.py` › test_a_ready_plan_names_the_guest
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan0-only a ready plan]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan1-does not name]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan2-does not name]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan3-run directory or SSH port]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan4-run directory or SSH port]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan5-run directory or SSH port]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan6-not an ed25519]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan7-not an ed25519]
- `scripts/tests/test_lane_channel.py` › test_a_plan_that_does_not_name_a_guest_is_refused[plan8-not an ed25519]
- `scripts/tests/test_lane_channel.py` › test_a_session_runs_one_quoted_command_as_root_with_only_the_runs_key
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_command_that_is_not_an_argument_vector[argv0]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_command_that_is_not_an_argument_vector[argv1]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_command_that_is_not_an_argument_vector[argv2]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_run_directory_that_ssh_would_expand[a%h]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_run_directory_that_ssh_would_expand[a b]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_run_directory_that_ssh_would_expand[~a]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_run_directory_that_ssh_would_expand[a'b]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_run_directory_that_ssh_would_expand[a"b]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_run_directory_that_ssh_would_expand[a,b]
- `scripts/tests/test_lane_channel.py` › test_a_session_refuses_a_run_directory_that_ssh_would_expand[a\\b]
- `scripts/tests/test_lane_channel.py` › test_openssh_reads_the_session_argv_as_written
- `scripts/tests/test_lane_channel.py` › test_connect_waits_for_the_host_key_and_the_login_then_returns_a_root_session
- `scripts/tests/test_lane_channel.py` › test_connect_refuses_an_existing_known_hosts_file
- `scripts/tests/test_lane_channel.py` › test_connect_gives_up_when_the_host_key_never_matches
- `scripts/tests/test_lane_channel.py` › test_connect_checks_the_enrolled_key_itself[[127.0.0.1]:2299 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIG9vb29vb29vb29vb29vb29vb29vb29vb29vb29vb29v\n]
- `scripts/tests/test_lane_channel.py` › test_connect_checks_the_enrolled_key_itself[[127.0.0.1]:2300 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGtra2tra2tra2tra2tra2tra2tra2tra2tra2tra2tr\n]
- `scripts/tests/test_lane_channel.py` › test_connect_checks_the_enrolled_key_itself[127.0.0.1 ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIGtra2tra2tra2tra2tra2tra2tra2tra2tra2tra2tr\n]
- `scripts/tests/test_lane_channel.py` › test_connect_checks_the_enrolled_key_itself[line3]
- `scripts/tests/test_lane_channel.py` › test_connect_checks_the_enrolled_key_itself[line4]
- `scripts/tests/test_lane_channel.py` › test_connect_refuses_a_login_that_is_not_root[logins0-exit code 255]
- `scripts/tests/test_lane_channel.py` › test_connect_refuses_a_login_that_is_not_root[logins1-exit code 124]
- `scripts/tests/test_lane_channel.py` › test_connect_refuses_a_login_that_is_not_root[logins2-not user ID 0]
- `scripts/tests/test_lane_channel.py` › test_an_instance_with_a_runner_unit_stops_the_run
- `scripts/tests/test_lane_channel.py` › test_a_runner_unit_query_that_fails_stops_the_run[results0]
- `scripts/tests/test_lane_channel.py` › test_a_runner_unit_query_that_fails_stops_the_run[results1]
- `scripts/tests/test_lane_channel.py` › test_a_runner_unit_query_that_fails_stops_the_run[results2]
- `scripts/tests/test_lane_placement.py`
- `scripts/tests/test_lane_docs.py` › test_every_command_and_option_is_documented
- `scripts/tests/test_lane_docs.py` › test_the_allow_list_table_is_the_code
- `scripts/tests/test_lane_docs.py` › test_the_vboxmanage_commands_are_documented
- `scripts/tests/test_lane_docs.py` › test_receipt_fields_and_outcomes_are_documented
- `scripts/tests/test_lane_docs.py` › test_paths_names_and_timeouts_are_documented
- `scripts/tests/test_lane_docs.py` › test_exit_codes_are_documented
- `scripts/tests/test_lane_docs.py` › test_the_declaration_table_is_the_code
- `scripts/tests/test_lane_docs.py` › test_the_refusal_table_is_the_code
- `scripts/tests/test_lane_docs.py` › test_the_plan_fields_are_the_code
- `scripts/tests/test_lane_docs.py` › test_the_step_table_is_the_code
- `scripts/tests/test_lane_docs.py` › test_plan_timeouts_are_documented
- `scripts/tests/test_lane_docs.py` › test_the_output_disk_is_documented
- `scripts/tests/test_lane_docs.py` › test_the_guest_phases_are_documented
- `scripts/tests/test_lane_docs.py` › test_the_guest_unit_commands_are_the_code
- `scripts/tests/test_lane_docs.py` › test_the_guest_rules_are_documented
- `scripts/tests/test_lane_docs.py` › test_the_client_key_property_is_documented
- `scripts/tests/test_lane_docs.py` › test_the_ssh_channel_is_the_code
- `scripts/tests/test_lane_docs.py` › test_the_workload_placement_is_the_code
