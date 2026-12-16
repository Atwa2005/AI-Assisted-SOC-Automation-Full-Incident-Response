# Final Capstone Incident Response Report
## AI-Assisted SOC Automation & Incident Response Validation

**Project:** AI-Assisted SOC Automation  
**SIEM:** Wazuh 4.14.11  
**SOAR:** n8n  
**AI Model:** Ollama – Llama 3.2:3b  
**Endpoint:** SHROUK-WINDOWS (Wazuh Agent 001)  
**Report Date:** 5 December 2026

---

## 1. Executive Summary

This capstone project demonstrates an AI-assisted Security Operations Center (SOC) automation environment integrating Wazuh, n8n, and a locally hosted Ollama language model.

The project evaluates security alert handling, AI-assisted analysis, analyst approval, response automation, and incident response documentation across separate laboratory scenarios.

The tested scenarios included:

- Brute-force alert handling and simulated IP-blocking.
- Phishing response workflow execution and approval handling.
- Malware workflow validation using a synthetic test alert.
- Investigation of suspicious Windows process access activity.

The results demonstrate selected working components of a SOC automation pipeline. However, the scenarios do not represent one continuous response to a single confirmed security incident.

The project also identified an integration limitation: direct connectivity between the Wazuh Manager and the n8n webhook was verified, but the complete Wazuh custom integration script execution path was not successfully confirmed.

## 2. Project Architecture

The project environment consists of:

- **Windows Endpoint:** Generates endpoint telemetry and security events.
- **Wazuh Agent:** Collects and forwards endpoint security events.
- **Wazuh SIEM:** Monitors events and generates security alerts.
- **n8n SOAR:** Executes alert-processing and response workflows.
- **Ollama – Llama 3.2:3b:** Provides local AI-assisted alert analysis.
- **Analyst Approval:** Provides human validation before consequential response actions.
- **Windows Firewall:** Used to verify the simulated IP-blocking scenario.

### 2.1 Integration Status

The following integration checks were performed:

- Direct connectivity from the Wazuh Manager environment to the n8n webhook was verified, returning HTTP 200.
- The n8n webhook successfully started a workflow during the direct connectivity test.
- The Ollama generation endpoint was successfully reached from the n8n container through `host.docker.internal`.
- The Wazuh custom integration script was not fully operational. Wazuh logged an integration execution error for `custom-n8n`.

**Integration Conclusion:** Individual service connectivity was demonstrated, but complete automatic delivery through the Wazuh custom integration script into n8n remains unverified.

## 3. Detection and Investigation Scenarios

### 3.1 Brute Force Scenario

A laboratory brute-force scenario was used to evaluate alert processing and response automation.

The workflow received security alert information and performed AI-assisted analysis. The available test evidence included a source IP of `192.168.1.100` in the AI analysis context.

A separate Active Response test was performed using the documentation IP `203.0.113.50`.

These two IP addresses must be treated as separate test values. The available evidence does not establish that the IP analyzed in the brute-force alert was the same IP used in the firewall-blocking test.

The workflow and response evidence are therefore documented separately in Section 5.

### 3.2 Phishing Scenario

The phishing response workflow was executed in n8n.

The recorded workflow result included:

- **Classification:** Suspicious.
- **Severity:** Low.
- **Workflow Status:** Approved - Response Authorized.
- **Priority:** Normal.
- **Response Status:** Approved.
- **Execution Result:** Ready for analyst-approved response.
- **Active Response:** A response command was dispatched through the workflow.

This demonstrates workflow execution, analyst authorization handling, and response-command dispatch.

**Scope Limitation:** The available evidence does not independently prove that a real phishing email was deleted, quarantined, or neutralized. The result must not be interpreted as verified email remediation.

### 3.3 Malware Scenario

The malware workflow was validated using a synthetic Wazuh-like test alert.

The test included:

- **Rule ID:** `100501`
- **Rule Description:** `Malware detection test`
- **Rule Level:** 12
- **Agent ID:** `001`
- **Agent Name:** `SHROUK-WINDOWS`
- **Test Indicator:** `data.test = true`
- **Source:** `SOC-Capstone`

The alert was normalized, passed to Ollama for analysis, and classified as a synthetic test alert.

The resulting record was successfully stored in the `SOC_Alerts` Data Table with the following values:

| Field | Recorded Result |
|---|---|
| Classification | Synthetic Test Alert |
| Severity | Undetermined |
| Workflow Status | Synthetic Test - No Incident |
| Priority | Normal |
| Automation Action | No security action required. Retained for workflow validation and audit. |
| AI Model | llama3.2:3b |

**Result:** The test confirmed that the malware workflow could process a synthetic alert, obtain AI analysis, extract the relevant fields, and save the result.

**Scope Limitation:** This was a workflow-validation test, not evidence of an actual malware infection. No malware containment, eradication, or endpoint cleanup was demonstrated by this test.

### 3.4 Suspicious Windows Process Access Scenario

Wazuh generated repeated Rule ID `92910` alerts associated with Sysmon Event ID 10.

Recorded event details:

- **Endpoint:** SHROUK-WINDOWS (Agent 001)
- **Source Process:** `com.docker.backend.exe`
- **Source PID:** `18520`
- **Target Process:** `C:\WINDOWS\Explorer.EXE`
- **Target PID:** `10060`
- **Parent PID:** `12424`
- **Rule Level:** 12
- **MITRE ATT&CK Mapping:** T1055 – Process Injection

The AI-assisted analysis suggested possible process injection and assigned Medium severity with a model-generated confidence value of 60%.

These values represent the model's assessment and are not calibrated security measurements.

#### Human Validation

The analyst performed additional checks:

- **Digital Signature Status:** Valid.
- **Publisher:** Docker Inc.
- **SHA256:**  
  `FBA81BC6F7095E007F4862169B0E6115F349D2F414918C64DFF3C8F52EAB7290`
- **Source Process:** PID 18520 was running during verification.
- **Parent Process:** PID 12424 was also identified as `com.docker.backend.exe`.

The signature and publisher evidence support the legitimacy of the executable. However, they do not conclusively establish that the observed process interaction was harmless.

**Classification:** Suspicious Activity – Pending Investigation.

No endpoint isolation or process termination was performed because malicious activity was not established.

## 4. AI-Assisted Analysis and Human Validation

Ollama Llama 3.2:3b was integrated into the n8n workflows to provide local AI-assisted alert analysis.

The model was used to:

- Interpret supplied alert information.
- Suggest possible classifications and severity.
- Identify missing evidence.
- Recommend investigation steps.
- Support analyst decision-making.

### 4.1 Safety and Validation

The malware synthetic test used explicit prompt instructions to prevent the model from treating a test alert as a confirmed infection.

The workflow also included parsing logic to extract classification, severity, and approval information from the AI response.

The test result demonstrated that the workflow could retain the synthetic-test classification and avoid recommending unnecessary security actions.

AI-generated findings remain advisory. They must be validated against original telemetry and other available evidence before a security decision is made.

### 4.2 Human-in-the-Loop Principle

Analyst approval is important before actions that may affect endpoints or disrupt services.

The project uses human review to distinguish between:

- AI-generated recommendations.
- Analyst authorization.
- Response-command dispatch.
- Verified response execution.

These stages must not be treated as interchangeable.

## 5. Containment – Simulated Brute Force IP Blocking

A separate laboratory test was conducted to verify IP-blocking functionality through Wazuh Active Response and Windows Firewall.

### 5.1 Wazuh Active Response Result

The Wazuh Active Response log recorded:

`Soc_ip_block: SUCCESS command=add ip=203.0.113.50 output='Ok.'`

This confirms that the Active Response command reported successful execution for the test IP.

### 5.2 Windows Firewall Verification

The corresponding Windows Firewall rule was checked.

- **Test IP:** `203.0.113.50`
- **IP Type:** Documentation/test IP address.
- **Firewall Rule:** `SOC-CAPSTONE-Block-203.0.113.50`
- **Status:** Enabled.
- **Direction:** Inbound.
- **Action:** Block.

**Result:** The temporary firewall rule was verified as enabled with an inbound block action for the simulated test IP.

### 5.3 Evidence Correlation Limitation

The brute-force AI analysis contained the IP address `192.168.1.100`, while the separate Active Response and firewall test used `203.0.113.50`.

The available evidence does not establish that the firewall rule was applied to the same source IP identified in the AI analysis.

Therefore, this test demonstrates the IP-blocking mechanism in the laboratory environment, but it does not establish a fully correlated end-to-end containment response to the specific brute-force alert.

## 6. Eradication and Recovery – Laboratory Cleanup

After the simulated IP-blocking test, the temporary Windows Firewall rule was removed to restore the laboratory environment.

The removal was verified using PowerShell.

The following services and processes were subsequently checked:

- Docker Desktop Backend processes (PIDs 12424 and 18520).
- Wazuh Manager.
- Wazuh Dashboard.
- Wazuh Indexer.
- n8n.

The recorded checks confirmed that the listed processes and services remained running after the firewall-rule cleanup.

**Outcome:** The temporary laboratory firewall rule was removed, and the availability of the main project services was verified.

**Scope Limitation:** These actions demonstrate laboratory cleanup and service availability checks. They do not represent eradication of malware or recovery from a confirmed compromised endpoint.

## 7. Incident Response Lifecycle Assessment

| Phase | Project Activity | Evidence / Result |
|---|---|---|
| Detection | Wazuh monitoring and generation of laboratory security alerts | Demonstrated in separate scenarios |
| Triage | AI-assisted analysis and analyst validation | Demonstrated for documented scenarios |
| Containment | Simulated IP blocking through Wazuh Active Response and Windows Firewall | Successfully tested as a separate laboratory action |
| Eradication | Removal of the temporary firewall rule | Verified laboratory cleanup |
| Recovery | Verification of Docker Backend, Wazuh services, and n8n availability | Service availability verified |
| Post-Incident | Evidence review, documentation, limitations, and lessons learned | Documented in this report |

**Important Scope Note:**

The lifecycle assessment combines evidence from separate laboratory exercises. It does not demonstrate every phase as part of one continuous response to a single confirmed incident.

The firewall-rule removal is laboratory cleanup, not malware eradication. Service availability checks are not proof of recovery from a real compromise.

## 8. Limitations and Outstanding Work

The project has the following limitations:

1. The scenarios were conducted as separate laboratory exercises, not as one confirmed real-world incident.
2. AI-generated classifications and severity assessments require human validation.
3. Sysmon Event ID 10 indicates process-access activity but does not independently prove successful process injection.
4. The phishing workflow demonstrated authorization and response-command dispatch, but actual email remediation was not verified.
5. The malware workflow test used a synthetic alert and did not demonstrate malware detection or eradication.
6. The brute-force analysis IP and the IP used in the separate firewall-blocking test were different. A direct correlation between them was not established.
7. Direct Wazuh Manager-to-n8n webhook connectivity was verified, but the Wazuh custom integration script failed during execution. Full automatic Wazuh-to-n8n integration remains outstanding.
8. Eradication and recovery from a confirmed compromised endpoint were not demonstrated.
9. The project verified laboratory cleanup and the availability of selected services only.

## 9. Lessons Learned

The laboratory exercises highlighted several important SOC principles:

- AI analysis must be based on supplied evidence and should not invent missing indicators.
- Synthetic test alerts must be clearly distinguished from real security incidents.
- Analyst approval and response execution are separate stages.
- A successful response command should be supported by independent verification where possible.
- Evidence from separate tests must not be combined as though it belongs to one incident.
- Integration testing must validate the complete event-delivery path, not only individual service connectivity.
- Accurate documentation must distinguish between successful tests, partial integration, and outstanding work.

## 10. Conclusion

The AI-Assisted SOC Automation capstone demonstrates a laboratory SOC environment integrating Wazuh SIEM, n8n SOAR workflows, local Ollama analysis, and analyst-controlled response handling.

The project successfully demonstrated selected capabilities, including AI-assisted alert processing, synthetic malware workflow validation, phishing workflow authorization handling, and simulated IP-blocking verification.

It also demonstrated the importance of human validation when interpreting suspicious process activity and AI-generated findings.

Some capabilities remain partially validated, particularly the complete Wazuh custom integration execution path and the correlation between the brute-force alert and the separate IP-blocking test.

Overall, the project provides a practical demonstration of AI-assisted SOC automation while maintaining a clear distinction between tested functionality, verified evidence, and work that remains outstanding.