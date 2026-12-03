# SSH Security Project – Investigation Findings

## 1. Project Overview
- Project: Analyzing SSH Logs Using Splunk SIEM
- SIEM Tool: Splunk Enterprise
- Operating System: Ubuntu 26.04
- Log Source: /var/log/auth.log
- Sourcetype: linux_secure

## 2. SSH Authentication Findings
- Username investigated: kiran
- Source IP observed: 127.0.0.1
- Failed login attempts identified: 4
- Successful login attempts identified: 5
- Authentication events were analyzed using Splunk SPL searches.

## 3. Anomaly Detection Findings
- Repeated failed SSH login attempts were investigated.
- A brute-force detection search was created.
- The detection search used a threshold of at least 3 failed attempts within 5 minutes.
- Authentication activity was grouped by source IP and username.

## 4. User Behaviour Findings
- User authentication activity was examined.
- Successful and failed login events were correlated.
- SSH session-opened and session-closed events were investigated.
- Session duration analysis was performed.

## 5. SOC Investigation Findings
- An SSH incident timeline was prepared.
- Genuine SSH events were filtered.
- Failed-to-successful authentication sequences were investigated.
- Evidence was summarized using Splunk searches.
- Incident severity was assessed as Low for the controlled local lab activity.

## 6. Conclusion
The project demonstrated how Splunk Enterprise can be used to collect, search, analyze and investigate SSH authentication logs.

The observed source IP, 127.0.0.1, represents localhost activity in the controlled lab environment. The available evidence does not establish an external attack or confirmed system compromise.

## 7. Recommendations
- Monitor repeated failed SSH login attempts.
- Investigate successful logins following repeated failures.
- Use SSH key-based authentication where appropriate.
- Restrict SSH access to trusted networks.
- Review authentication logs regularly.
- Investigate unusual authentication patterns.
