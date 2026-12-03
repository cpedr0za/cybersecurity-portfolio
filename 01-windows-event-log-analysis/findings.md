Finding #1: Windows Authentication Failure
Event ID: 4625 
EVent Type: Failed Logon
Date: December 3, 2026

Observations: 
- The computer logged the failed authentication
- The logon type was 2 (interactive) must've happened on the physical machine
- The authentication package was Negotiate
- The process associated with the event was svchost.exe which stands for service host. Common Windows process.
- The source IP address was 127.0.0.1 which is the computer's loopback IP (localhost)
- Target User field had - which just means there is no target username that was recorded

Initial Analysis:
What we can gather from the observations, it was a login attempt that was made with the local machine especially since the loopback IP address shows that it was a local activity rather than an external network connection.
Although this alone does not mean that there is malicious activity nor does it confirm that the failure was done purposely. 

Next Steps:
  1. Compare the event timestamp with the time of the intentional failed login attempts
  2. Investigate additional Event ID 4625 records
  3. Compare failed and successful authentication events
  4. Determine whether the events are associated with the test login attempts
