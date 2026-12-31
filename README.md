## How it works

Each query looks for a specific attacker behavior in endpoint or sign-in logs, then summarizes the results so an analyst can decide what to investigate.

- **T1059.001_encoded_powershell.spl (Splunk):** Finds Sysmon process-creation events where PowerShell runs with an encoded command, then groups the results by host, user, and parent process to show repeated activity.
- **T1078_offhours_logon.kql (Microsoft Sentinel):** Finds successful sign-ins outside business hours (before 6 AM or after 9 PM), then counts logons per user per day and flags users with more than three.

## Tuning notes
- Adjust the working-hours window and the threshold to match normal behavior in your environment.
- Start with a short time range, then widen it once results look reliable.

## Next steps
- Add a query for suspicious scheduled task creation (T1053)
- Add a query for LSASS access patterns (T1003)
