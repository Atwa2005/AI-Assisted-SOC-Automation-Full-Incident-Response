# Incident Timeline
## AI-Assisted SOC Automation & Incident Response Validation

**Project:** AI-Assisted SOC Automation  
**SIEM:** Wazuh 4.14.11  
**SOAR:** n8n  
**AI Model:** Ollama – Llama 3.2:3b  
**Endpoint:** SHROUK-WINDOWS (Wazuh Agent 001)  
**Reporting Period:** Project laboratory testing – December 2026

---

## 1. Timeline Overview

This document records the main setup, security testing, workflow validation, and investigation activities performed during the AI-Assisted SOC Automation capstone.

The project involved separate laboratory scenarios. The events below do not represent one continuous real-world security incident.

Where an exact date or timestamp was not recorded, it is explicitly identified as unavailable rather than estimated.

Timestamps from system logs are retained in their original timezone. UTC timestamps are identified as UTC; Egypt local time during the reporting period was UTC+2.

## 2. Chronological Events

| Date / Time | Event | Description | Result / Evidence |
|---|---|---|---|
| Date not recorded – Week 1 | Local AI Model Setup | Ollama was configured with Llama 3.2:3b for local security analysis. | Model downloaded and tested successfully. |
| Date not recorded – Week 1 | AI Login Failure Analysis | A test scenario containing 25 failed login attempts was submitted to the AI model. | AI generated a Medium-severity assessment. Human review identified limitations in the model's interpretation. |
| Date not recorded – Week 2 | Security Log Analysis | Linux logs, Windows Event Logs, network connections, and Wazuh alerts were reviewed. | Evidence was collected and analyzed with AI assistance and human validation. |
| Date not recorded – Week 3 | Brute Force Response Test | A simulated brute-force response scenario was used to test IP-blocking functionality. | Wazuh Active Response recorded a successful simulated blocking command for `203.0.113.50`. |
| Date not recorded – Week 3 | Firewall Verification | The Windows Firewall rule for the simulated IP was checked. | Rule `SOC-CAPSTONE-Block-203.0.113.50` was verified as Enabled, Inbound, and Block. |
| 2 December 2026 – Time not recorded | Phishing Workflow Test | The phishing response workflow was executed in n8n. | Workflow execution #920 completed successfully. The result demonstrated workflow execution and response authorization handling, not verified email removal. |
| 3 December 2026 – Time not recorded | Malware Workflow Execution | A malware-related workflow execution was recorded in n8n. | Workflow execution #964 completed successfully. This execution is documented separately from the synthetic malware validation performed on 4 December. |
| 4 December 2026, 18:19:51–18:21:52 UTC | Suspicious Process Access Alerts | Wazuh generated repeated Rule ID 92910 alerts for Sysmon Event ID 10 involving Docker Desktop Backend and Windows Explorer. | Wazuh recorded process-access telemetry. Successful process injection was not established. |
| 4 December 2026 – Time not recorded | AI-Assisted Process Alert Analysis | Ollama analyzed the Docker-related alert and suggested possible process injection. | AI assigned Medium severity and 60% confidence. These were model-generated assessments, not calibrated measurements. |
| 4 December 2026 – Time not recorded | Human Validation | The executable's digital signature, publisher, SHA256 hash, and process information were checked. | Signature was Valid and publisher was Docker Inc. The activity remained classified as Suspicious Activity – Pending Investigation. |
| 4 December 2026, 22:09:24 UTC | Synthetic Malware Alert Test | A synthetic Wazuh-like alert was submitted to the malware workflow through the n8n webhook. | The alert was normalized and processed as a synthetic test, not a confirmed malware incident. |
| 4 December 2026, 22:16:35 UTC | Synthetic Alert Database Record | The result of the synthetic malware test was stored in the `SOC_Alerts` Data Table. | Classification: Synthetic Test Alert; Severity: Undetermined; Workflow Status: Synthetic Test - No Incident. |
| 4 December 2026 – Time not recorded | Direct Wazuh Manager-to-n8n Connectivity Test | A direct request from the Wazuh Manager environment was sent to the n8n webhook. | HTTP 200 was returned and the n8n workflow was started. |
| 4 December 2026 – Time not recorded | Wazuh Custom Integration Test | The `custom-n8n` integration script was tested through Wazuh. | The integration was enabled in configuration, but script execution failed. Full automatic Wazuh-to-n8n delivery was not confirmed. |
| 4 December 2026 – Time not recorded | Laboratory Cleanup | The temporary firewall rule used for the simulated IP-blocking test was removed. | PowerShell verification confirmed that the rule was no longer present. |
| 4 December 2026 – Time not recorded | Service Availability Verification | Docker Desktop Backend and the Wazuh and n8n containers were checked. | The main project services were confirmed running. |

## 3. Detailed Evidence Timeline

### 3.1 Brute Force Scenario

The project tested a simulated brute-force response using Wazuh Active Response and Windows Firewall.

The Active Response log recorded:

`Soc_ip_block: SUCCESS command=add ip=203.0.113.50 output='Ok.'`

The corresponding firewall rule was verified:

- **Rule:** `SOC-CAPSTONE-Block-203.0.113.50`
- **Status:** Enabled
- **Direction:** Inbound
- **Action:** Block

The test IP `203.0.113.50` is a documentation/test IP address used for the laboratory exercise, not evidence of a real attacker.

The AI analysis context also contained the source IP `192.168.1.100`. This is a separate value from the IP used in the Active Response test.

The available evidence does not establish that the IP identified in the AI analysis was the same IP used in the firewall-blocking test. The alert analysis and the separate blocking test are therefore documented as distinct pieces of evidence.

### 3.2 Phishing Workflow Test

On 2 December 2026, the phishing workflow was executed in n8n.

- **Workflow Execution ID:** `920`
- **Execution Date:** 2 December 2026
- **Execution Time:** Not recorded
- **Recorded Result:** Successful workflow execution.

The workflow result included analyst authorization and response-command dispatch information.

This confirms workflow execution and response handling. It does not independently prove that a real phishing email was deleted, quarantined, or neutralized.

### 3.3 Malware Workflow Tests

Two malware-related workflow activities are documented separately.

**Earlier workflow execution – 3 December 2026**

- **Workflow Execution ID:** `964`
- **Recorded Result:** Successful workflow execution.
- **Execution Time:** Not recorded.

This is retained as a separate workflow execution record. It must not be confused with the synthetic malware alert validation performed on 4 December.

**Synthetic malware alert validation – 4 December 2026**

A synthetic Wazuh-like alert was submitted to the n8n webhook.

The test payload included:

- **Rule ID:** `100501`
- **Rule Description:** `Malware detection test`
- **Rule Level:** 12
- **Agent ID:** `001`
- **Agent Name:** `SHROUK-WINDOWS`
- **Test Indicator:** `data.test = true`
- **Source:** `SOC-Capstone`
- **Alert Timestamp:** `2026-12-04T22:09:24.7883353Z`

The workflow normalized the alert and passed it to Ollama for analysis.

The result was stored in the `SOC_Alerts` Data Table with the following values:

| Field | Recorded Result |
|---|---|
| Classification | Synthetic Test Alert |
| Severity | Undetermined |
| Workflow Status | Synthetic Test - No Incident |
| Priority | Normal |
| Automation Action | No security action required. Retained for workflow validation and audit. |
| AI Model | llama3.2:3b |

The recorded database row had a creation timestamp of `2026-12-04T22:16:35Z`.

**Result:** The synthetic alert was successfully processed, analyzed, and stored. This validates the tested workflow path from the n8n webhook through AI analysis and database recording.

**Scope Limitation:** The test was synthetic. It does not demonstrate an actual malware infection, containment, or eradication.

### 3.4 Docker Process Access Investigation

On 4 December 2026, Wazuh generated repeated alerts for:

- **Rule ID:** `92910`
- **Rule Level:** 12
- **Sysmon Event ID:** 10
- **Source Process:** `com.docker.backend.exe`
- **Source PID:** `18520`
- **Target Process:** `C:\WINDOWS\Explorer.EXE`
- **Target PID:** `10060`
- **Parent PID:** `12424`
- **MITRE ATT&CK Mapping:** T1055 – Process Injection

The alert timestamps were observed between 18:19:51 and 18:21:52 UTC, corresponding to 20:19:51–20:21:52 Egypt local time.

The AI-assisted analysis suggested possible process injection and assigned Medium severity with 60% confidence. These values are model-generated assessments.

The executable was subsequently checked:

- **Digital Signature:** Valid.
- **Publisher:** Docker Inc.
- **SHA256:**  
  `FBA81BC6F7095E007F4862169B0E6115F349D2F414918C64DFF3C8F52EAB7290`

The source process and its parent process were also identified as Docker Desktop Backend processes.

The investigation did not establish successful malicious code injection. The event remained classified as:

**Suspicious Activity – Pending Investigation.**

No process termination or endpoint isolation was performed.

### 3.5 Wazuh and n8n Integration Validation

Two separate checks were performed on 4 December 2026.

**Direct webhook connectivity**

A direct request from the Wazuh Manager environment to:

`http://n8n:5678/webhook/soc-alert`

returned HTTP 200 and the response indicated that the workflow was started.

This confirms direct connectivity and webhook activation from the Manager environment.

**Wazuh custom integration execution**

The `custom-n8n` integration was enabled in the Wazuh configuration, and the configuration test completed successfully.

However, the integration script later failed during execution. The Wazuh log reported an error running `custom-n8n`.

**Result:** Direct webhook connectivity was demonstrated, but the complete automatic path through the Wazuh custom integration script was not confirmed.

### 3.6 Recovery and Laboratory Cleanup

After the simulated IP-blocking test:

- The temporary firewall rule was removed.
- Its removal was verified using PowerShell.
- Docker Desktop Backend processes were confirmed running.
- Wazuh Manager, Wazuh Dashboard, Wazuh Indexer, and n8n containers were confirmed running.

This verifies laboratory cleanup and service availability only. It does not demonstrate recovery from a confirmed real-world compromise.

## 4. Timeline Limitations

- Exact dates and times were not retained for every Week 1, Week 2, and Week 3 activity.
- The phishing and earlier malware workflow execution dates are documented, but their execution times are unavailable.
- The earlier malware workflow execution on 3 December is distinct from the synthetic malware alert validation on 4 December.
- The Docker alert timestamps are recorded in UTC, with Egypt local time provided for reference.
- The brute-force AI analysis IP and the IP used in the separate firewall-blocking test were different.
- Direct Wazuh Manager-to-n8n webhook connectivity was verified, but the Wazuh custom integration script failed during execution.
- Workflow execution success does not independently prove successful threat eradication.
- The scenarios were conducted separately and must not be interpreted as one continuous incident.
- The timeline records observed actions and available evidence; it does not infer missing events.

## 5. Conclusion

The timeline documents the main setup, testing, workflow validation, investigation, and laboratory cleanup activities performed during the capstone.

It records the progression from local AI model setup and security log analysis to automated workflow testing, synthetic alert validation, suspicious process investigation, human validation, and response testing.

The documented results distinguish between successful workflow executions, verified laboratory actions, partial integration testing, and activities that remain unconfirmed.

This timeline therefore provides an evidence-based record of the project's demonstrated capabilities without presenting separate laboratory exercises as one confirmed real-world incident.