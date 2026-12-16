# Containment and Recovery Plan
## AI-Assisted SOC Automation & Full Incident Response

**Project:** AI-Assisted SOC Automation  
**SIEM:** Wazuh 4.14.11  
**SOAR:** n8n  
**AI Model:** Ollama – Llama 3.2:3b  
**Endpoint:** SHROUK-WINDOWS (Wazuh Agent 001)  
**Report Date:** 4 December 2026

---

## 1. Purpose

This document describes the containment, eradication, and recovery procedures used or proposed for the AI-Assisted SOC Automation capstone.

The plan focuses on three main security scenarios:

- Simulated brute-force activity.
- Phishing response workflow.
- Malware response workflow.

It also includes safe handling of suspicious Windows process-access alerts.

The project distinguishes between actions successfully tested in the laboratory and actions recommended for a real security incident.

## 2. Incident Response Strategy

The response process follows the main incident response phases:

1. Detection – Identify suspicious security events through Wazuh.
2. Triage – Analyze alerts using AI assistance and human validation.
3. Containment – Limit the potential impact of confirmed threats.
4. Eradication – Remove the confirmed threat and its persistence mechanisms.
5. Recovery – Restore affected systems and verify normal operation.
6. Post-Incident – Document findings and improve detection and response procedures.

**Important:** AI-generated recommendations must be reviewed by a human analyst before consequential response actions are approved.

## 3. Brute Force Scenario

### 3.1 Detection and Triage

Wazuh was used to monitor security events and support the simulated brute-force response scenario.

The alert-handling process was evaluated to identify repeated authentication failures and initiate the response workflow.

### 3.2 Containment

A simulated IP-blocking action was executed through Wazuh Active Response.

The recorded result was:

`Soc_ip_block: SUCCESS command=add ip=203.0.113.50 output='Ok.'`

The corresponding Windows Firewall rule was verified:

- **Rule:** `SOC-CAPSTONE-Block-203.0.113.50`
- **Status:** Enabled
- **Direction:** Inbound
- **Action:** Block

**Test Result:** Simulated containment was successfully executed and verified.

The address `203.0.113.50` was used as a documentation/test IP, not as evidence of a real attacker.

### 3.3 Eradication and Cleanup

After testing, the temporary firewall rule was removed from the laboratory environment.

PowerShell verification confirmed that the rule was no longer present.

**Result:** Laboratory cleanup was completed.

This action does not represent malware removal or eradication of a real attacker.

### 3.4 Recovery

The main project services were checked after cleanup:

- Docker Desktop Backend.
- Wazuh Manager.
- Wazuh Dashboard.
- Wazuh Indexer.
- n8n.

All listed services were confirmed running.

**Result:** Laboratory service availability was verified.

## 4. Phishing Scenario

### 4.1 Detection and Triage

The phishing response workflow was executed in n8n.

The workflow execution was successful on 2 December 2026 (Execution #920).

### 4.2 Containment Recommendations

For a confirmed phishing incident, the recommended response actions are:

- Identify the affected email and recipient accounts.
- Quarantine or remove the malicious message using an authorized email security system.
- Block confirmed malicious sender addresses and URLs where appropriate.
- Notify affected users.
- Reset credentials if account compromise is suspected or confirmed.
- Review sign-in activity for suspicious access.

### 4.3 Eradication and Recovery Recommendations

- Remove malicious email content from affected mailboxes.
- Revoke compromised sessions and credentials when necessary.
- Check affected endpoints for malicious downloads or execution.
- Restore normal access after validating account security.
- Monitor affected accounts for repeated suspicious activity.

**Test Limitation:** The n8n workflow execution confirms automation functionality only. Actual email removal, account remediation, and recovery were not demonstrated.

## 5. Malware Scenario

### 5.1 Detection and Triage

The malware response workflow was executed successfully in n8n on 3 December 2026 (Execution #964).

The workflow test demonstrated the execution of the automation process.

### 5.2 Containment Recommendations

For a confirmed malware incident, the recommended actions are:

- Isolate the affected endpoint using an approved response mechanism.
- Preserve relevant logs and security evidence.
- Identify affected files, processes, and network connections.
- Prevent further communication with confirmed malicious infrastructure.
- Obtain analyst approval before destructive or disruptive actions.

### 5.3 Eradication Recommendations

- Identify and remove confirmed malicious files.
- Investigate and remove persistence mechanisms.
- Check scheduled tasks, startup entries, and suspicious services.
- Perform an authorized security scan.
- Reimage the endpoint if system integrity cannot be trusted.

### 5.4 Recovery Recommendations

- Restore the endpoint from a known-good backup or clean image.
- Apply security updates and required configuration changes.
- Reconnect the endpoint only after validation.
- Monitor Wazuh alerts and endpoint activity for recurring indicators.

**Test Limitation:** The malware workflow executed successfully, but actual endpoint isolation, malware removal, and system restoration were not demonstrated.

## 6. Suspicious Windows Process Access

Wazuh generated Rule ID 92910 alerts involving Sysmon Event ID 10.

The observed source process was Docker Desktop Backend (`com.docker.backend.exe`), and the target process was Windows Explorer.

The executable's digital signature was valid, and Docker Inc. was identified as its publisher.

However, the available evidence did not conclusively establish whether the process interaction was benign or malicious.

### Response Decision

**Classification:** Suspicious Activity – Pending Investigation.

The following actions were selected:

- Validate the executable's digital signature and SHA256 hash.
- Review source and target process information.
- Examine related Windows and Sysmon events.
- Review Docker process activity and application logs.
- Avoid terminating the process or isolating the endpoint without additional evidence.

**Result:** No immediate containment action was performed because malicious activity was not established.

## 7. Recovery Verification Checklist

The following checks were used to verify laboratory service availability after the simulated brute-force test.

| Verification Item | Result |
|---|---|
| Temporary firewall rule removed | Verified |
| Docker Desktop Backend running | Verified |
| Wazuh Manager running | Verified |
| Wazuh Dashboard running | Verified |
| Wazuh Indexer running | Verified |
| n8n running | Verified |

These checks confirm laboratory cleanup and service availability, not recovery from a confirmed compromised endpoint.

## 8. Human Approval and Safety Controls

The project uses human validation as an important control before consequential security actions.

The following principles apply:

- AI analysis supports investigation but does not independently confirm malicious activity.
- High-impact actions require analyst review and approval.
- Process termination and endpoint isolation must be based on sufficient evidence.
- Firewall blocking should use validated indicators and documented authorization.
- Evidence should be preserved before destructive remediation whenever possible.
- All response actions should be documented.

## 9. Limitations

- The project scenarios were separate laboratory simulations.
- Simulated IP blocking was tested and verified.
- Phishing and malware workflows were executed, but actual remediation was not demonstrated.
- Malware eradication and real endpoint recovery were not performed.
- The Docker process-access alert remained pending further investigation.
- The Wazuh-to-n8n custom integration was not fully confirmed end-to-end.
- Recovery checks verified project service availability only.

## 10. Conclusion

The capstone demonstrated simulated containment through Wazuh Active Response and Windows Firewall verification.

It also demonstrated phishing and malware workflow execution through n8n and AI-assisted investigation using Ollama.

The plan defines additional containment, eradication, and recovery procedures for real incidents while clearly distinguishing recommended actions from actions actually tested.

The project emphasizes safe response decisions, evidence preservation, and human approval for consequential security operations.