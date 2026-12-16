# SOAR Test Results
## AI-Assisted SOC Automation

**Project:** AI-Assisted SOC Automation  
**SOAR Platform:** n8n  
**SIEM:** Wazuh 4.14.11  
**AI Model:** Ollama – Llama 3.2:3b  
**Reporting Period:** 2–4 December 2026

---

## 1. Phishing Response Workflow

**Execution ID:** #920  
**Execution Date:** 2 December 2026  
**Evidence:** `Week3_Phishing_Execution.png`

**Recorded Results:**
- Classification: Suspicious
- Severity: Low
- Workflow Status: Approved - Response Authorized
- Priority: Normal
- Response Status: Approved
- Execution Result: Ready for analyst-approved response
- Active Response command: Dispatched

**Result: PASS — Workflow Execution and Authorization**

The phishing workflow completed its recorded processing and authorization steps, and the response command was dispatched.

**Limitation:** The evidence confirms workflow execution, authorization, and command dispatch. It does not establish that an email was deleted, quarantined, or fully remediated from a mailbox.

---

## 2. Malware Response Workflow

**Execution ID:** #964  
**Execution Date:** 3 December 2026  
**Evidence:** `Week3_Malware_Execution.png`

**Recorded Results:**
- Alert normalization completed.
- AI analysis completed.
- Severity evaluation completed.
- Approval workflow executed.
- Approval logging completed.

**Result: PASS — Workflow Execution**

This execution validates the malware-response workflow processing and approval stages.

**Limitation:** This is a separate workflow execution from the synthetic malware test conducted on 4 December. It does not independently prove a real malware infection, malware removal, or endpoint containment.

---

## 3. Synthetic Malware Alert Validation

**Execution Date:** 4 December 2026  
**Webhook Path:** `pb03-malware-incident`

**Test Alert Details:**
- Rule ID: `100501`
- Description: Malware detection test
- Rule Level: 12
- Agent ID: `001`
- Agent Name: `SHROUK-WINDOWS`
- Synthetic Test Flag: `data.test = true`
- Payload Timestamp: `2026-12-04T22:09:24.7883353Z`

**Recorded AI and Workflow Results:**
- Classification: Synthetic Test Alert
- Severity: Undetermined
- Requires Approval: false
- Workflow Status: Synthetic Test - No Incident
- Automation Action: No security action required. Retained for workflow validation and audit.
- AI Model: `llama3.2:3b`

**Database Verification:**
- Data Table: `SOC_Alerts`
- Record timestamp: `2026-12-04T22:16:35Z`
- The synthetic alert record was successfully stored and verified in the table.

**Result: PASS — Synthetic Alert Processing and Database Recording**

The test confirms that the synthetic alert passed through webhook reception, normalization, AI analysis, parsing, and database recording.

**Limitation:** This was explicitly a synthetic test. It does not establish a real malware infection, containment, or eradication.

---

## 4. Brute Force Detection and Containment

### 4.1 Brute Force Analysis

The AI analysis recorded:
- Classification: Brute Force
- Severity: High
- Failed login attempts: 50 within approximately 5 minutes
- Source IP in AI analysis: `192.168.1.100`
- Username: `admin`
- AI Model: `llama3.2:3b`

The analysis recommended blocking the source IP and conducting further investigation.

### 4.2 Active Response and Firewall Test

The laboratory Active Response test recorded:

`Soc_ip_block: SUCCESS command=add ip=203.0.113.50 output='Ok.'`

The corresponding Windows Firewall rule was verified:
- Rule Name: `SOC-CAPSTONE-Block-203.0.113.50`
- Direction: Inbound
- Action: Block
- Enabled: True

The temporary firewall rule was subsequently removed, and its removal was verified.

**Result: PASS — Simulated IP Blocking Mechanism**

This confirms that the laboratory IP-blocking mechanism successfully added a firewall block rule for the test IP `203.0.113.50`.

**Important Limitation:** The IP in the AI analysis (`192.168.1.100`) differs from the IP used in the firewall test (`203.0.113.50`). Therefore, the firewall test does not prove that the source IP in the analyzed alert was blocked.

**Original Active Response / Firewall Test Date:** Not recorded precisely.

### 4.3 Brute Force Containment Workflow — Successful Execution After Fix

**Execution Date:** 4 December 2026  
**Execution ID:** #3292  
**Execution Status:** Succeeded  
**Execution Duration:** 2 minutes 25.639 seconds  
**Data Table:** `SOC_Alerts`  
**Updated Record ID:** `68`

After troubleshooting and correcting the Brute Force Containment workflow, the workflow completed successfully.

The `Log Brute Force Containment` node retrieved record #68, which initially had the status:

`Containment Command Sent - Verification Pending`

The Data Table Update node then successfully updated the same record.

**Final Recorded Values:**
- Classification: Brute Force
- Severity: High
- Workflow Status: `Containment Verified`
- Priority: High
- Automation Action: `IP 203.0.113.50 successfully blocked by Windows Firewall on Agent 002. Verified through active-response log and firewall rule.`

**Result: PASS — Workflow Fixed, Executed Successfully, and Record Updated**

This execution confirms that the workflow issue was resolved and that the corrected workflow successfully completed its execution and database update on 4 December 2026.

**Evidence Limitation:** The recorded AI analysis identifies `192.168.1.100` as the alert source, while the containment message references `203.0.113.50` and Agent `002`. These details differ from the original documented firewall test and the documented project endpoint, Agent `001`. Therefore, successful workflow execution is confirmed, but the relationship between this specific alert and the original firewall-blocking test is not independently established.

The original IP-blocking test and the later n8n workflow execution are documented as separate events.

---

## 5. Wazuh-to-n8n Integration Validation

### 5.1 Direct Webhook Connectivity

A direct request from the Wazuh Manager environment to:

`http://n8n:5678/webhook/soc-alert`

returned HTTP 200 and the response:

`Workflow was started`

**Result: PASS — Direct Webhook Connectivity**

### 5.2 Custom Wazuh Integration Script

The Wazuh `custom-n8n` integration was configured and enabled. The configuration test completed successfully, and the manager log confirmed that the integration was enabled.

However, the actual integration script execution produced an error:

`Unable to run integration for custom-n8n`

The script received `rule_id=92910` and `suricata_sid=None`, then exited with status 1.

**Result: PARTIAL — Configuration Enabled, Script Execution Failed**

Direct webhook connectivity was confirmed, but successful end-to-end alert forwarding through the custom Wazuh integration script was not established.

---

## 6. Results Summary

| Test / Workflow | Date | Result |
|---|---|---|
| Phishing Workflow #920 | 2 Dec 2026 | PASS |
| Malware Workflow #964 | 3 Dec 2026 | PASS |
| Synthetic Malware Alert | 4 Dec 2026 | PASS |
| Brute Force Active Response / Firewall Test | Date not recorded | PASS — simulated IP blocking |
| Brute Force Containment Workflow #3292 | 4 Dec 2026 | PASS — fixed workflow, successful execution and record update |
| Direct Wazuh-to-n8n Webhook | 4 Dec 2026 | PASS |
| Custom Wazuh Integration Script | 4 Dec 2026 | FAIL |
| Overall Wazuh-to-n8n Integration | 4 Dec 2026 | PARTIAL |

---

## 7. Final Assessment

The SOAR testing demonstrated successful execution of the phishing and malware workflows, synthetic alert processing, database recording, and the laboratory IP-blocking mechanism.

The Brute Force containment workflow was successfully corrected and executed on 4 December 2026. Execution #3292 completed successfully and updated Data Table record #68 to `Containment Verified`.

The original Active Response / Firewall test remains a separate test with no precisely recorded date. The recorded source IP and Agent information do not match the documented firewall test and project endpoint. Therefore, containment of the original alert source remains unverified.

Direct Wazuh-to-n8n webhook connectivity was successful, but the custom integration script failed during execution. Full end-to-end integration through that script remains incomplete.

The results distinguish successful workflow execution from verified security remediation. No claim is made that a real phishing email was removed, a real malware infection was eradicated, or the original Brute Force alert source was conclusively blocked.