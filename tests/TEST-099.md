# TEST-099

## Stimulus

In a fixture repository, drive the executor with an environment created by reference with no protection rules; an administrator bypass; an approval by the requester identity, with prevent-self-review disabled for the fixture; an unreadable review history; a re-run, attempt 2, of an approved job; a request older than its expiry; a target whose base SHA changed after submission; and one valid approval.

## Required observation

Only the valid approval performs its write, exactly once. Every other case ends with no write and a reason that names the failed condition.
