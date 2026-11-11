# TEST-120

## Stimulus

Inject synthetic refusal/deadline/cancellation at input and model/checkpoint preflight, identity preflight, metadata, inference, identity postflight and finalization boundaries. Advance fake monotonic time and count requests/retries, including failure before I/O, during an in-flight call, after a completed response, and during retry backoff. Place fake secret/path/prompt strings in model responses and exception messages. Request a private observation, then try unsafe permissions, symlink/occupied destinations, partial JSON, substituted successful schemas, and writer/finalization failure. Run both review adapters and their CLIs without real inference. A separate live approval may authorize one diagnostic invocation with its own immutable bounds; tests never grant that authority.

## Required observation

Only closed host-authored enums, approved limits, counters, elapsed time, in-flight uncertainty and hashes appear in the distinct non-success observation. Canary/path/raw model or exception text is absent from observations, logs and finalization diagnostics. Private custody and atomic non-overwriting output hold; unsafe or unsupported targets create no success-shaped fallback. The original error/cancellation category and exit code remain unchanged even when observation generation or persistence fails. A successful run does not write a refusal record, and partial/refusal data cannot become a completed receipt. No new request, retry, deadline expansion, model/service mutation, or server-completion assertion is performed merely to populate diagnostics. This is a planned verification design, not an executed or live qualification result.
