# Lessons Learned
## AI-Assisted SOC Automation & Full Incident Response

**Project:** AI-Assisted SOC Automation  
**SIEM:** Wazuh 4.14.11  
**SOAR:** n8n  
**AI Model:** Ollama – Llama 3.2:3b  
**Endpoint:** SHROUK-WINDOWS (Wazuh Agent 001)  
**Report Date:** 4 December 2026

---

## 1. Introduction

This document summarizes the main lessons learned during the development and testing of the AI-Assisted SOC Automation capstone.

The project integrated Wazuh for security monitoring, n8n for workflow automation, and Ollama Llama 3.2:3b for local AI-assisted analysis.

Separate laboratory scenarios were used to evaluate detection, triage, automated response, and incident reporting.

## 2. Technical Lessons Learned

### 2.1 SIEM Monitoring and Detection

**What We Learned:**

- Wazuh provides centralized visibility into endpoint security events.
- Sysmon telemetry can provide useful process-level investigation details.
- Alert severity and MITRE ATT&CK mappings help analysts prioritize investigation.
- An alert indicates activity that requires investigation; it does not automatically prove malicious behavior.

**Improvement:**

Continue refining detection rules and correlate multiple event sources before classifying suspicious activity as malicious.

### 2.2 SOAR Workflow Automation

**What We Learned:**

- n8n can execute structured response workflows.
- Workflow execution results are useful for confirming automation behavior.
- Successful workflow execution does not independently prove that the intended security remediation occurred.
- Response actions should be logged and independently verified.

**Improvement:**

Add clear execution logging, error handling, approval steps, and post-action verification to every consequential response workflow.

### 2.3 Local AI-Assisted Analysis

**What We Learned:**

- Ollama allows security event analysis using a locally hosted language model.
- AI can help summarize alerts and suggest investigation steps.
- AI-generated severity and confidence values are not necessarily calibrated.
- Models may make unsupported assumptions when evidence is incomplete.

**Improvement:**

Use structured prompts that require the model to distinguish observed facts, assumptions, missing evidence, and recommended actions.

### 2.4 Human Validation

**What We Learned:**

The Docker-related process-access alert demonstrated why human validation is necessary.

Although Wazuh mapped the event to MITRE ATT&CK T1055, Sysmon Event ID 10 alone did not establish successful code injection.

Checking the executable's digital signature, publisher, hash, and process information provided additional context.

**Improvement:**

Require analyst review before endpoint isolation, process termination, or other disruptive actions.

## 3. Scenario-Specific Lessons

### 3.1 Brute Force

**Successful Results:**

- Simulated IP-blocking action executed through Wazuh Active Response.
- Windows Firewall rule was verified.
- Temporary firewall rule was removed after testing.

**Lesson Learned:**

Containment actions should be verified independently, and temporary laboratory controls should be removed after testing.

### 3.2 Phishing

**Successful Result:**

The phishing workflow executed successfully in n8n.

**Lesson Learned:**

Workflow execution alone does not confirm email removal, account protection, or complete phishing remediation.

Future testing should include a controlled test mailbox and verification of message quarantine or removal.

### 3.3 Malware

**Successful Result:**

The malware response workflow executed successfully in n8n.

**Lesson Learned:**

Malware response requires more than workflow execution. Actual isolation, evidence preservation, eradication, and recovery must be tested separately in a safe environment.

### 3.4 Suspicious Process Access

**Observed Result:**

Wazuh generated Rule ID 92910 alerts for Sysmon Event ID 10 involving Docker Desktop Backend and Windows Explorer.

**Lesson Learned:**

A high-severity alert or MITRE mapping should not be treated as conclusive proof of compromise.

The analyst must evaluate the event context and supporting evidence before taking action.

## 4. Integration and Reliability Lessons

The project tested communication between the Wazuh environment and the n8n webhook.

Direct webhook connectivity was confirmed. However, the custom Wazuh-to-n8n integration was not fully confirmed end-to-end because the integration script encountered an execution error.

**Lessons Learned:**

- Direct webhook connectivity does not guarantee successful execution through the complete integration.
- Integration scripts require independent testing and error handling.
- Logs should be reviewed at each stage of an automation pipeline.
- End-to-end testing should confirm that an actual Wazuh alert reaches the intended n8n workflow.

**Future Improvement:**

Resolve the custom integration script execution issue and repeat an end-to-end test using a controlled Wazuh alert.

## 5. Evidence Handling and Documentation

**What We Learned:**

- Evidence should include timestamps, event IDs, rule IDs, and relevant process details.
- SHA256 hashes provide useful file identification and integrity references.
- A valid digital signature supports publisher verification but does not guarantee harmless behavior.
- AI-generated findings must be clearly separated from analyst-confirmed observations.
- Missing timestamps and incomplete forensic acquisition procedures limit investigation conclusions.

**Improvement:**

Maintain a consistent evidence register, preserve original logs, record collection timestamps, and document evidence handling procedures.

## 6. Key Improvements for Future Work

The following improvements are recommended for future versions of the project:

1. Complete and verify the Wazuh-to-n8n integration end-to-end.
2. Expand detection rules and improve event correlation.
3. Add analyst approval gates for high-impact response actions.
4. Improve AI prompts to reduce unsupported conclusions.
5. Test phishing remediation using a controlled email environment.
6. Test malware containment and recovery in an isolated virtual machine.
7. Add post-action verification to automated response workflows.
8. Improve evidence preservation and chain-of-custody documentation.
9. Develop more detailed incident metrics and reporting.

## 7. Overall Lessons Learned

The capstone demonstrated that combining SIEM monitoring, SOAR automation, and local AI analysis can support SOC operations.

The most important lessons were:

- Automation must be independently verified.
- AI should support analysts rather than replace them.
- Security alerts must be interpreted using evidence and context.
- Human approval is essential for consequential response actions.
- Clear documentation improves investigation quality and project reliability.

## 8. Conclusion

The project provided practical experience in security monitoring, workflow automation, AI-assisted investigation, and incident response documentation.

The laboratory tests demonstrated simulated containment and successful execution of selected SOAR workflows while identifying areas that require further validation.

These lessons provide a foundation for improving the reliability, safety, and effectiveness of future AI-assisted SOC automation systems.