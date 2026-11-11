# TEST-126

## Stimulus

Feed a calibration scorer fixed Windows 11 workload seeds and monotonic event/response/action timestamps for on-demand, periodic, and continuous modes. Include first-token, final-token, oracle-action, state-grounding, and task-success outcomes with known sample counts and uncertainty. Attempt to mix modes, use a missing model digest, omit capture configuration, tune thresholds from qualification data, or claim qualification before a reviewed threshold version is frozen.

## Required observation

The scorer reports p50/p95 latency and independent grounding/task-success measures separately for each mode, preserves sample counts and uncertainty, and rejects incomplete or mixed calibration records. Calibration data is marked non-qualifying. No numeric threshold is emitted until reviewed calibration data is available; qualification cannot pass without a separately frozen threshold version. This is a planned protocol test, not a live baseline result.
