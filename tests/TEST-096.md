# TEST-096

## Stimulus

Submit requests with an unknown action class; with the content given as a branch, a tag, or an abbreviated SHA; with no digest, no precondition, or no rationale; and with a target outside the action class's target pattern. Then submit a valid request and move its staged `requests/*` ref to different content before approving it.

## Required observation

Each invalid request ends before the gate, and no pending review is created. For the valid request whose content moved, the executor stops on the digest mismatch and nothing is written.
