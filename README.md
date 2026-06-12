# SOC-Automation-Lab

## Objective

The SOC Automation Lab project aimed to establish a controlled environment for simulating and detecting cyber attacks and to solve a major issue that SOC Analysts usually face which is log analysis fatigue. The primary focus was to ingest and automatically analyze logs imported by auto alerting system within a Security Information and Event Management (SIEM) system, generating test telemetry to mimic real-world attack scenarios, redirecting the alert's information to auto summarize and suggest remediation technique which should be used by intigration of gemini-API, enrichment if bad reputated IPs are detected and to notify me with the summary in slack and use n8n to connect every node in a workflow. This hands-on experience was designed to deepen understanding of network security, attack patterns, and implementation of SOAR techniques to make job easy for SOC Analysts.

### Skills Learned

- Advanced understanding of SIEM concepts and practical application.
- Proficiency in analyzing and interpreting network logs.
- Ability to generate and recognize attack signatures and patterns.
- Enhanced knowledge of network protocols and security vulnerabilities.
- Development of SOAR tactics.
- Undstanding of workflow construction and implementation.
- Implementing APIs for security solutions.

### Tools Used

- Security Information and Event Management (SPLUNK-SIEM) system for log ingestion and analysis.
- n8n for workflow.
- Slack for communication.
- Ubuntu Server for connection.
- Virtual box for VIrtual-machines.
- Telemetry generation tools to create realistic network traffic and attack scenarios.

## Steps
<img width="598" height="412" alt="Screenshot 2026-06-12 160717" src="https://github.com/user-attachments/assets/1b27c907-baaf-4eba-a95a-984c409773fa" />

creating alert with web-hook redirecting information to n8n.
<img width="1525" height="805" alt="Screenshot 2026-06-11 044701" src="https://github.com/user-attachments/assets/608b9a1c-56f1-4501-8139-1d5306e4a7bf" />
N8N workflow showing how the entire SOAR connection is build.
<img width="1771" height="827" alt="Screenshot 2026-06-11 044727" src="https://github.com/user-attachments/assets/fcb015eb-5cb1-4a94-a6d6-3e2c231a5c97" />
SLACK summarized threat analysis.
<img width="1828" height="935" alt="Screenshot 2026-06-11 044130" src="https://github.com/user-attachments/assets/0abd8fa5-4d2a-40bb-a74b-de5379fa9898" />
AbuseIPDB API used for enrichment.
