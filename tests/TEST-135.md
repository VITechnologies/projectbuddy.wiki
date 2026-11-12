# TEST-135

## Stimulus

Create two same-shaped test VMs with distinct grants and dynamic loopback RDP ports. Open Remmina and the shared browser mirror for one selected run, whose synthetic UI displays the sealed `taskId`. Inject an expired grant, swapped UUID/port, missing or duplicate RDP rules, non-TCP or out-of-range ports, a non-loopback binding, unavailable Remmina, mirror endpoint with an input route, host-window content, and operator disconnect or teardown. Enter a disposable credential interactively and inspect launcher arguments and logs for disclosure.

## Required observation

Remmina connects only to the exact VM UUID and loopback RDP port bound by the selected grant. The sealed synthetic `taskId` is readable in the guest desktop through both Remmina and the shared browser mirror; mirror metadata matches the grant's run ID and UUID, and no host-window content is exposed. The browser surface has no input or action endpoint. Credentials are entered interactively and are absent from process arguments, URLs, logs, receipts, and artifacts. Missing, duplicate, malformed, out-of-range, stale, or non-loopback RDP rules refuse before launch. The mirror writes no frames to disk; after close, its frame-buffer count is zero and its run-scoped temporary directory is empty. Grant expiry or VM teardown closes both views. No capture start, model request, or UI action occurs. Live acceptance is planned and requires separate operator authorization.
