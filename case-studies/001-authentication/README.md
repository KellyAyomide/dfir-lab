# Case 001: Synthetic authentication investigation

Scenario: A fictional workstation recorded failed logins followed by a successful login. Determine what the evidence supports; a successful login does not prove compromise.

1. Hash the supplied CSV using SHA-256 and record the digest.
2. Work on a copy and preserve the original.
3. Sort UTC timestamps and count failures by account and source.
4. Identify the successful event and correlate it with surrounding records.
5. Document alternative explanations, missing evidence and recommended containment if warranted.

All records are fictional. The IP addresses are reserved for documentation. No investigation findings have been asserted.