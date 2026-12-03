
# Analyzing SSH Logs Using Splunk SIEM

## Project Overview
A hands-on security monitoring project using Splunk Enterprise to collect, search, analyze, and investigate SSH authentication logs on Ubuntu Linux.

## Environment
- Virtualization: Oracle VirtualBox
- Operating System: Ubuntu 26.04
- SIEM Tool: Splunk Enterprise
- Log Source: /var/log/auth.log
- Sourcetype: linux_secure
- Host: Ubuntu

## Project Objectives
- Monitor SSH authentication activity.
- Identify failed and successful login attempts.
- Detect suspicious authentication patterns.
- Investigate potential brute-force activity.
- Analyze user behaviour and SSH sessions.
- Perform SOC incident investigation.

## Project Phases

1. Environment Preparation
2. Log Preparation and Ingestion
3. Searching and Field Extraction
4. SSH Activity Analysis
5. Anomaly Detection
6. User Behaviour Monitoring
7. SOC Investigation
8. Documentation and Project Presentation

## Investigation Findings

- Investigated username: kiran
- Observed source IP: 127.0.0.1
- Failed login attempts identified: 4
- Successful login attempts identified: 5
- SSH authentication and session events analyzed.
- A brute-force detection search was developed.

**Lab note:** The observed activity originated from localhost in a controlled lab environment. The available evidence does not establish an external attack or confirmed system compromise.

## Tools and Technologies

- Splunk Enterprise
- Search Processing Language (SPL)
- Ubuntu Linux
- SSH
- Linux Authentication Logs
- Oracle VirtualBox

## Project Deliverables

- Project architecture documentation
- Seven saved SPL query files
- Phase-wise project screenshots
- SOC incident investigation report
- Final investigation findings
- SSH Security Monitoring Dashboard

## Skills Practiced

- SIEM fundamentals
- SPL searches and filtering
- SSH security monitoring
- Authentication event investigation
- Brute-force detection concepts
- User behaviour analysis
- SOC incident triage and reporting

## Future Improvements

- Add additional Linux authentication log sources.
- Develop advanced correlation searches.
- Improve alerting and notification workflows.
- Extend monitoring to multiple hosts.
