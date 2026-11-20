# TEST-037

## Stimulus

Member commit: projectbuddy `e6bf4d2b1b106294cf0e70cc6b66cb6736ec4fcd`. Run these steps in a clean checkout of it, on linux-x64:

1. `python3.11 -m venv .venv`
2. `.venv/bin/python -m pip install pytest==9.2.0 pyyaml==6.0.3 pillow==12.1.1 httpx==0.28.1`
3. `.venv/bin/python -m pip install --require-hashes -r tools/assisted-benchmark/requirements-synthetic-ui.txt`
4. `.venv/bin/python -m pytest -p no:cacheprovider scripts/tests/test_decode_lba_capture.py`

## Required observation

Each test case below passes at the member commit. Linked requirements, not verified here: [[REQ-037]] and [[SYS-REQ-016]].

- `scripts/tests/test_decode_lba_capture.py` › test_find_latest_run_dir_picks_highest_timestamp
- `scripts/tests/test_decode_lba_capture.py` › test_find_latest_run_dir_ignores_non_matching_entries
- `scripts/tests/test_decode_lba_capture.py` › test_find_latest_run_dir_raises_if_root_missing
- `scripts/tests/test_decode_lba_capture.py` › test_find_latest_run_dir_raises_if_no_run_dirs
- `scripts/tests/test_decode_lba_capture.py` › test_load_json_checked_matching_schema_has_no_warning
- `scripts/tests/test_decode_lba_capture.py` › test_load_json_checked_mismatched_schema_warns_but_still_parses
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_computes_cpu_ram_disk_min_max_avg
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_handles_empty_frames_gracefully
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_finds_peak_write_disk_and_frame
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_ignores_disk_entries_with_no_name
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_per_disk_stats_cover_every_named_disk
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_representative_frames_first_and_last
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_dhash_uniformly_null_is_not_an_anomaly
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_dhash_uniformly_populated_is_not_an_anomaly
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_dhash_mixed_population_is_flagged
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_null_screen_is_not_an_anomaly
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_authoritative_dual_packet_is_not_flagged
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_degraded_dual_packet_is_flagged_with_frame_indices
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_stopped_status_is_not_flagged
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_failed_status_is_flagged_with_error
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_capturing_status_is_flagged
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_unrecognized_status_state_is_flagged
- `scripts/tests/test_decode_lba_capture.py` › test_summarize_capture_missing_status_beacon_is_not_flagged
- `scripts/tests/test_decode_lba_capture.py` › test_cmd_summarize_missing_capture_json_fails_closed
- `scripts/tests/test_decode_lba_capture.py` › test_cmd_summarize_writes_json_file
- `scripts/tests/test_decode_lba_capture.py` › test_cmd_summarize_prints_to_stdout_when_no_json_path
- `scripts/tests/test_decode_lba_capture.py` › test_cmd_summarize_includes_status_beacon_when_present
- `scripts/tests/test_decode_lba_capture.py` › test_cmd_summarize_warns_on_capture_json_schema_mismatch
- `scripts/tests/test_decode_lba_capture.py` › test_cmd_summarize_warns_on_capture_status_schema_mismatch
- `scripts/tests/test_decode_lba_capture.py` › test_cli_explicit_run_dir_end_to_end
- `scripts/tests/test_decode_lba_capture.py` › test_cli_missing_explicit_run_dir_fails_closed
- `scripts/tests/test_decode_lba_capture.py` › test_cli_default_discovery_picks_latest_run_dir_under_captures_root
- `scripts/tests/test_decode_lba_capture.py` › test_cli_default_discovery_fails_closed_on_empty_captures_root
- `scripts/tests/test_decode_lba_capture.py` › test_default_captures_root_ends_with_expected_path_segments
- `scripts/tests/test_decode_lba_capture.py` › test_default_captures_root_on_windows
- `scripts/tests/test_decode_lba_capture.py` › test_default_captures_root_on_macos
