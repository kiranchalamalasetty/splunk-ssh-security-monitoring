# Analyzing SSH Logs Using Splunk SIEM
## Final Project Report

### 1. Project Overview

This project demonstrates the use of Splunk Enterprise to collect, search, monitor and investigate SSH authentication logs in an Ubuntu environment.

The objective was to identify suspicious authentication patterns, analyze SSH user activity, detect repeated failed login attempts and perform a basic SOC investigation.

### 2. Project Environment

- Virtualization: Oracle VirtualBox
- Operating System: Ubuntu 26.04
- SIEM Platform: Splunk Enterprise
- Log Source: /var/log/auth.log
- Log Sourcetype: linux_secure
- Project Focus: SSH Security Monitoring and Investigation

### 3. Project Phases

#### Phase 1 – Environment Preparation
Prepared the Ubuntu virtual machine and Splunk Enterprise environment for SSH log analysis.

#### Phase 2 – Log Preparation and Ingestion
Prepared SSH authentication logs and ingested them into Splunk Enterprise.

#### Phase 3 – Searching and Field Extraction
Used Splunk Search Processing Language (SPL) to search SSH events and extract relevant fields such as usernames, source IP addresses and authentication results.

#### Phase 4 – SSH Activity Analysis
Analyzed SSH authentication activity, including failed logins, successful logins and source IP information.

#### Phase 5 – Anomaly Detection
Investigated repeated failed login attempts, created brute-force detection searches and configured a failed-login alert.

#### Phase 6 – User Behaviour Monitoring
Examined user authentication activity, correlated login events and analyzed SSH session activity and durations.

#### Phase 7 – SOC Investigation
Created an SSH incident timeline, filtered genuine SSH events, investigated failed-to-successful authentication sequences, assessed severity and documented investigation evidence.

#### Phase 8 – Documentation and Project Presentation
Organized project documentation, SPL query files, screenshots and investigation findings for final presentation.

### 4. Key Investigation Findings

- Username investigated: kiran
- Source IP observed: 127.0.0.1
- Failed login attempts identified: 4
- Successful login attempts identified: 5
- Repeated failed login activity was investigated.
- SSH session-opened and session-closed events were examined.
- Authentication evidence was summarized using Splunk SPL searches.

### 5. Detection and Investigation Techniques

The project included:

- SSH authentication event analysis.
- Failed login monitoring.
- Successful login monitoring.
- Brute-force detection using a threshold of at least 3 failed attempts within 5 minutes.
- Failed-to-successful login correlation.
- SSH session analysis.
- User behaviour monitoring.
- SOC incident timeline and evidence preparation.

### 6. Incident Assessment

The observed source IP address, 127.0.0.1, represents localhost activity in the controlled lab environment.

The investigation identified both failed and successful authentication events. The activity was assessed as Low severity for this lab scenario.

The available evidence does not establish an external attack or confirmed system compromise.

### 7. Project Deliverables

The project contains:

- Project architecture documentation.
- Seven saved SPL query files.
- Phase-wise project screenshots.
- SOC incident investigation report.
- Final investigation findings document.
- Final project report.

### 8. Skills and Concepts Practiced

- Splunk Enterprise fundamentals.
- Search Processing Language (SPL).
- Linux authentication logs.
- SSH security monitoring.
- Authentication event investigation.
- Brute-force detection concepts.
- User behaviour analysis.
- Security incident triage and reporting.

### 9. Conclusion

This project provided practical experience in using Splunk Enterprise for SSH security monitoring and investigation.

It demonstrated how authentication logs can be searched, analyzed and correlated to identify unusual login patterns and investigate potential security incidents.

The project also provided hands-on practice with SIEM workflows, SPL searches, evidence collection and SOC investigation documentation.

### 10. Future Improvements

- Add additional Linux authentication log sources.
- Develop more advanced correlation searches.
- Improve alerting and notification workflows.
- Build a comprehensive security monitoring dashboard.
- Extend monitoring to multiple hosts.
