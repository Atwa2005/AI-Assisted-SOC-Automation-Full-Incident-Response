# **Forensic Evidence Summary**

## AI-Assisted SOC Automation & Full Incident Response

**Project:** AI-Assisted SOC Automation
**SIEM:** Wazuh 4.14.11
**SOAR:** n8n
**AI Model:** Ollama – Llama 3.2:3b
**Endpoint:** SHROUK-WINDOWS (Wazuh Agent 001)
**Report Date:** 4 December 2026

---

## 1. Purpose

This document summarizes the digital evidence collected and reviewed during the AI-Assisted SOC Automation capstone.

The evidence was used to evaluate security monitoring, alert analysis, automated response workflows, and human validation.

The documented scenarios were separate laboratory tests, not one confirmed real-world incident.

## 2. Evidence Inventory

| Evidence ID | Evidence Description                       | Source                               | Purpose                                              |
| ----------- | ------------------------------------------ | ------------------------------------ | ---------------------------------------------------- |
| EV-01       | Windows security and Sysmon event data     | Windows Event Logs                   | Review endpoint security activity                    |
| EV-02       | Wazuh security alerts                      | Wazuh Dashboard and Manager          | Examine detected security events                     |
| EV-03       | Brute-force response log                   | Wazuh Active Response                | Verify simulated IP-blocking execution               |
| EV-04       | Windows Firewall rule details              | Windows PowerShell                   | Verify the temporary blocking rule                   |
| EV-05       | Phishing workflow execution #920           | n8n                                  | Confirm phishing workflow execution                  |
| EV-06       | Malware workflow execution #964            | n8n                                  | Confirm malware workflow execution                   |
| EV-07       | Docker process-access alert, Rule ID 92910 | Wazuh / Sysmon                       | Investigate suspicious process access                |
| EV-08       | Executable digital signature information   | PowerShell Authenticode verification | Verify publisher and signature status                |
| EV-09       | Executable SHA256 hash                     | PowerShell                           | Record file integrity identifier                     |
| EV-10       | Docker and project service status          | Windows PowerShell and Docker        | Verify service availability after laboratory cleanup |
| EV-11       | AI-generated alert analysis                | Ollama Llama 3.2:3b                  | Review AI-assisted investigation output              |

## 3. Brute Force Evidence

### 3.1 Scenario Description

A simulated brute-force scenario was used to test the response workflow.

The project used Wazuh Active Response and Windows Firewall to demonstrate a simulated IP-blocking action.

### 3.2 Active Response Evidence

The Wazuh Active Response log recorded:

`Soc_ip_block: SUCCESS command=add ip=203.0.113.50 output='Ok.'`

**Observed result:** The simulated IP-blocking command completed successfully.

### 3.3 Firewall Evidence

The Windows Firewall rule was verified with the following properties:

- **Rule Name:** `SOC-CAPSTONE-Block-203.0.113.50`
- **Status:** Enabled
- **Direction:** Inbound
- **Action:** Block
- **Test IP:** `203.0.113.50`

**Finding:** The corresponding Windows Firewall rule was present and enabled during the containment test.

The rule was subsequently removed as part of laboratory cleanup, and its removal was verified using PowerShell.

**Evidence limitation:** This test demonstrates a simulated blocking action. It does not establish that a real attacker was blocked.

## 4. Phishing and Malware Workflow Evidence

### 4.1 Phishing

- **Platform:** n8n
- **Execution ID:** 920
- **Date:** 2 December 2026
- **Result:** Successful workflow execution

This evidence confirms that the phishing response workflow executed successfully.

It does not prove that a real phishing email was identified, deleted, or neutralized.

### 4.2 Malware

- **Platform:** n8n
- **Execution ID:** 964
- **Date:** 3 December 2026
- **Result:** Successful workflow execution

This evidence confirms that the malware response workflow executed successfully.

It does not prove that malware was removed from an endpoint or that an infected system was cleaned.

## 5. Suspicious Process Access Evidence

### 5.1 Wazuh Alert Details

On 4 December 2026, Wazuh generated repeated alerts involving Windows process-access activity.

| Field               | Observed Value                         |
| ------------------- | -------------------------------------- |
| Agent ID            | 001                                    |
| Agent Name          | SHROUK-WINDOWS                         |
| Rule ID             | 92910                                  |
| Rule Level          | 12                                     |
| Event ID            | 10                                     |
| Event Channel       | Microsoft-Windows-Sysmon/Operational   |
| Source Process      | `com.docker.backend.exe`               |
| Source PID          | 18520                                  |
| Target Process      | `C:\WINDOWS\Explorer.EXE`              |
| Target PID          | 10060                                  |
| MITRE Technique     | T1055 – Process Injection              |
| Observed Time Range | 18:19:51–18:21:52 UTC, 4 December 2026 |

### 5.2 Technical Interpretation

Sysmon Event ID 10 records process-access activity.

The Wazuh alert associated this activity with MITRE ATT&CK technique T1055.

However, the event alone does not prove that code injection occurred or that the activity was malicious.

### 5.3 Investigation Classification

**Classification:** Suspicious Activity – Pending Investigation.

No immediate endpoint isolation or process termination was performed because malicious activity was not established by the available evidence.

## 6. Executable Verification Evidence

The executable involved in the process-access alert was checked using PowerShell.

### 6.1 Digital Signature

- **File:** `com.docker.backend.exe`
- **Publisher:** Docker Inc.
- **Signature Status:** Valid

The signature verification supports that the executable carries a valid digital signature associated with Docker Inc.

It does not independently prove that every observed process interaction was benign.

### 6.2 SHA256 Hash

The recorded SHA256 hash was:

`FBA81BC6F7095E007F4862169B0E6115F349D2F414918C64DFF3C8F52EAB7290`

This value identifies the file version that was checked during the investigation.

### 6.3 Process Information

- **Source PID:** 18520
- **Parent PID:** 12424
- **Parent Process:** `com.docker.backend.exe`

Both process identifiers were observed during investigation.

## 7. AI-Assisted Analysis Evidence

Ollama Llama 3.2:3b was used to analyze the Docker-related Wazuh alert.

The model suggested possible process injection and generated:

- **Suggested Severity:** Medium
- **Model Confidence:** 60%

These values represent the model's generated assessment and are not calibrated risk measurements.

### Human Validation Findings

The analyst reviewed the alert and compared the AI-generated explanation with the available technical evidence.

The review established that:

- Sysmon Event ID 10 confirmed process-access activity.
- The executable had a valid digital signature.
- Docker Inc. was identified as the publisher.
- The available evidence did not confirm successful code injection.
- The event required further investigation before taking disruptive action.

**Final Analyst Classification:** Suspicious Activity – Pending Investigation.

## 8. Recovery and Laboratory Cleanup Evidence

After the simulated brute-force containment test, the temporary Windows Firewall rule was removed.

PowerShell verification confirmed that the rule was no longer present.

The following services were subsequently checked:

| Component              | Verification Result |
| ---------------------- | ------------------- |
| Docker Desktop Backend | Running             |
| Wazuh Manager          | Running             |
| Wazuh Dashboard        | Running             |
| Wazuh Indexer          | Running             |
| n8n                    | Running             |

**Finding:** The temporary containment rule was removed, and the main project services remained available.

This demonstrates laboratory cleanup and service availability, not recovery from a confirmed compromised endpoint.

## 9. Evidence Integrity and Handling

The project recorded relevant technical identifiers, including:

- Wazuh alert and rule IDs.
- Sysmon event information.
- Process identifiers.
- Workflow execution IDs.
- Firewall rule properties.
- Executable publisher and signature status.
- SHA256 file hash.

The SHA256 hash was recorded as an integrity identifier for the executable that was checked.

The project did not establish a formal forensic chain of custody or a complete forensic disk-image acquisition process. Therefore, the evidence should be treated as laboratory investigation records rather than a formally preserved forensic evidence collection.

## 10. Evidence Limitations

- The scenarios were separate laboratory tests.
- Not every activity has a preserved exact timestamp.
- Workflow execution does not prove successful threat removal.
- Sysmon Event ID 10 does not independently prove malicious process injection.
- A valid digital signature does not guarantee that observed behavior is harmless.
- The Wazuh-to-n8n custom integration was not fully confirmed end-to-end.
- Formal forensic chain-of-custody procedures and disk imaging were not demonstrated.

## 11. Conclusion

The collected evidence demonstrates the use of Wazuh for security monitoring, n8n for automated workflow execution, and Ollama for AI-assisted alert analysis.

The brute-force test provided evidence of simulated IP blocking and firewall verification. The phishing and malware tests confirmed successful workflow executions. The Docker-related alert demonstrated the importance of validating security alerts through technical evidence and human review.

The project emphasizes evidence-based investigation and avoids treating AI-generated conclusions as confirmed security findings.
