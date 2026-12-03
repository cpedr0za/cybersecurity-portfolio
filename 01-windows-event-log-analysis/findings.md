Initial Observations: Unattributed Failed Logon

Event ID: 4625  
Computer: BOOGIEWOOGIE  
Target User: -  
Logon Type: 2  
Authentication Package: Negotiate  
Process: C:\Windows\System32\svchost.exe  
Source IP: 127.0.0.1  

Observations

- The computer logged a failed authentication attempt.
- The logon type was 2 (interactive), meaning the attempt was associated with an interactive logon session on the local computer.
- The authentication package was Negotiate.
- The process associated with the event was svchost.exe, which stands for Service Host and is a common Windows process.
- The source IP address was 127.0.0.1, which is the computer's loopback address (localhost).
- The Target User field contained -, meaning no target username was recorded.

Initial Analysis

Based on these observations, the failed logon was associated with the local computer, especially because the event recorded the loopback IP address.

However, this information alone does not indicate malicious activity or confirm that the failed login was intentional. Since no target username was recorded, I could not confidently connect this event to my test login attempts.

Next Steps

1. Compare the event timestamp with the time of the intentional failed login attempts.
2. Investigate additional Event ID 4625 records.
3. Compare failed and successful authentication events.
4. Determine whether the events are associated with the test login attempts.

Conclusion

This event provided an opportunity to examine Windows authentication logs and identify the limitations of individual log records. Additional evidence was needed before making a conclusion about the source of the failed authentication attempt.

Finding #1: Windows Authentication Failure

Event ID: 4625 
Account: SOCtest
Logon Type: 2 (interactive)
Status: 0xc000006d
SubStatus: 0xc000006a

Description

A failed login attempt was recorded for the SOCtest account after an intentionally incorrect password was entered during a controlled experiment.

Analysis:

The event confirms that Windows recorded an unsuccessful interactive login attempt. The status code 0xc000006d shows that it is a logon failure and the substatus code 0xc000006a shows it was due to an incorrect password

Security Significance:

Repeated failed login attempts can show a possible attack with force or password guessing. Monitoring event ID 4625 can help security analysts identify unusual authentication activity. 

Recommendation:

If there are repeated failed logins, investigate unusual account activity, and use account lockout policies and strong authentication practices to reduce unauthorized access risks.

Conclusion:

This experiment showed how Windows Event Viewer records failed authentication attempts and how status codes can provide additional context about why a login failed. 
