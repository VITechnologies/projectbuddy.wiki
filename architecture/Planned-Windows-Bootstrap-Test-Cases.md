# Planned Windows Bootstrap Test Cases

These are planned cases, not test results. Unit fixtures precede any live
work. `TEST-061` additionally needs explicit authorization for a fresh VM
and Actions access.

<!-- table: | Test | Stimulus | Required observation | -->
- [[TEST-014]]
- [[TEST-041]]
- [[TEST-042]]
- [[TEST-043]]
- [[TEST-044]]
- [[TEST-045]]
- [[TEST-046]]
- [[TEST-047]]
- [[TEST-048]]
- [[TEST-049]]
- [[TEST-050]]
- [[TEST-051]]
- [[TEST-052]]
- [[TEST-053]]
- [[TEST-054]]
- [[TEST-055]]
- [[TEST-056]]
- [[TEST-057]]
- [[TEST-058]]
- [[TEST-059]]
- [[TEST-060]]
- [[TEST-061]]
- [[TEST-062]]
- [[TEST-063]]
- [[TEST-064]]
- [[TEST-065]]
- [[TEST-066]]
- [[TEST-067]]
- [[TEST-068]]
- [[TEST-069]]
<!-- /table -->

Before implementation is called ready, prove serial file semantics and
guest COM access, volatile-key lifetime across service restart and OS
reboot and an independent guest-reboot corroboration source, the
witness's least-privilege identity, Setup/elevation predicates, the NAT
source/firewall scope, the third-party VM-control interlock, same-file
payload execution, NTLM message encryption and protected credential input
without downgrade, unattended-media custody and cleanup, VNC configuration
without secret command arguments, and local/API runner-ID equivalence.
None is established by this draft.
