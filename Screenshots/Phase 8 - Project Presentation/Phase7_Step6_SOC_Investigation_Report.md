# SOC Incident Investigation Report

## 1. Incident Overview

- Incident: SSH Authentication Activity Investigation

- Tool: Splunk Enterprise

- Operating System: Ubuntu 26.04

- Log Source: /var/log/auth.log

## 2. Investigation Findings

- Username: kiran

- Source IP: 127.0.0.1

- Failed login attempts: 4

- Successful login attempts: 5

- SSH session events: Opened and closed sessions were identified.

## 3. Investigation Analysis

Splunk was used to investigate SSH authentication activity. The searches identified failed password attempts, successful authentication events and SSH session activity.

The source IP 127.0.0.1 indicates that the activity originated from the same machine through its loopback interface.

## 4. Evidence

- SSH authentication events.

- Failed and successful login records.

- Source IP and username information.

- Session-opened and session-closed events.

- Session duration results.

## 5. Conclusion

The investigation successfully identified SSH authentication activity using Splunk Enterprise.

The observed activity was generated in our controlled local lab. The available evidence does not establish an external attack or confirmed system compromise.

## 6. Recommendations

- Monitor repeated failed SSH login attempts.

- Investigate successful logins following repeated failures.

- Use SSH key-based authentication where appropriate.

- Restrict SSH access to trusted networks.

- Review authentication logs regularly.

## 7. Severity Assessment

- Severity: Low

- Classification: SSH activity in a controlled local lab.

- Reason: The activity came from localhost (127.0.0.1). No confirmed external attack or system compromise was identified.

## 8. Incident Closure

The investigation is completed for this lab scenario. SSH authentication and session evidence was reviewed and documented.

