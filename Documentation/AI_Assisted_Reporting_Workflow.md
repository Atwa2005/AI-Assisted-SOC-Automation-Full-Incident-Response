# AI-Assisted Reporting Workflow

**Project:** AI-Assisted SOC Automation  
**SIEM:** Wazuh 4.14.11  
**SOAR:** n8n  
**AI Model:** Ollama – Llama 3.2:3b  
**Endpoint:** SHROUK-WINDOWS (Wazuh Agent 001)  
**Date:** 4 December 2026

---

## 1. Purpose

This document describes the workflow used to support SOC reporting with a locally hosted AI model.

The objective is to reduce the time required to organize security evidence, summarize alerts, identify relevant indicators, and prepare incident report drafts.

The AI model acts as an analytical assistant. It does not replace the SOC analyst, independently confirm an incident, or make final incident response decisions.

## 2. Tools and Components

| Component | Purpose |
|---|---|
| Wazuh 4.14.11 | Collecting and monitoring security events and alerts |
| n8n | Executing and managing SOAR scenario workflows |
| Ollama | Running the AI model locally |
| Llama 3.2:3b | Assisting with alert analysis and report drafting |
| Markdown | Storing structured investigation and reporting documents |

## 3. Reporting Workflow

### Step 1: Collect Security Evidence

The analyst collects relevant information from available sources, including:

- Wazuh alerts and rule information.
- Windows Event Logs and Sysmon events.
- Process names, process IDs, and timestamps.
- Source and destination IP addresses when available.
- Relevant n8n workflow execution results.
- Verification results from containment or cleanup actions.

Only evidence relevant to the investigated scenario should be included.

### Step 2: Organize and Validate the Evidence

Before sending information to the AI model, the analyst organizes the available evidence.

The analyst checks:

- Whether timestamps and event details are available.
- Whether the evidence belongs to the correct endpoint or scenario.
- Whether an action was actually executed or only recommended.
- Whether the evidence supports the proposed conclusion.

Missing information must remain identified as unknown rather than being replaced with assumptions.

### Step 3: Submit Evidence to the Local AI Model

The analyst uses Ollama with Llama 3.2:3b to review the organized evidence.

The model is asked to produce a structured analysis containing:

- Alert summary.
- Potential security concern.
- Relevant indicators.
- Suggested severity.
- Confidence assessment.
- Recommended investigation steps.
- Information that still requires verification.

The model's output is treated as an initial analytical draft, not a confirmed security finding.

### Step 4: Review the AI-Generated Analysis

The analyst compares the AI output with the original evidence.

The review checks:

1. Are all statements supported by the supplied evidence?
2. Did the model introduce an unsupported IP, process, or behavior?
3. Is the severity appropriate for the available evidence?
4. Are facts clearly separated from assumptions?
5. Are recommended actions safe and relevant?
6. Does the model incorrectly describe a recommended action as completed?

Unsupported conclusions are removed or rewritten.

### Step 5: Prepare the Incident Report

After human validation, the analyst uses the reviewed information to prepare the report.

The report may include:

- Executive summary.
- Incident or alert description.
- Evidence collected.
- Investigation findings.
- AI-assisted analysis.
- Human validation results.
- Containment actions and their verification status.
- Recovery status.
- Limitations and recommendations.

The final document must reflect the actual investigation results, not simply reproduce the AI response.

### Step 6: Save and Review the Final Report

The analyst saves the report in the project Documentation folder.

Before submission, the analyst checks:

- Technical accuracy.
- Consistency between the report and collected evidence.
- Correct timestamps and identifiers.
- Clear distinction between completed and proposed actions.
- Document completeness and readability.

---

## 4. Example AI Analysis Prompt

The following prompt can be used with the local Llama model:

```text
You are assisting a SOC analyst with security alert triage.

Analyze only the evidence provided below.

Do not invent missing information.
Do not assume that suspicious activity confirms a successful attack.
Clearly distinguish observed facts from possible explanations.

Evidence:
- Endpoint: SHROUK-WINDOWS
- Agent ID: 001
- Rule ID: 92910
- Rule Level: 12
- Event ID: 10 (Sysmon Process Access)
- Source Process: com.docker.backend.exe
- Source PID: 18520
- Target Process: C:\WINDOWS\Explorer.EXE
- Target PID: 10060
- MITRE Mapping: T1055

Provide the following:

1. Alert Summary
2. Observed Evidence
3. Potential Security Concern
4. Suggested Severity
5. Confidence and its limitations
6. Recommended Investigation Steps
7. Actions that should NOT be taken without further evidence

Important:
A process-access event mapped to process injection
does not prove that injection succeeded.

Do not claim that the endpoint is compromised
unless the evidence supports that conclusion.
```

## 5. Example: Human Validation of AI Output

For the suspicious Docker process-access alert:

| Item | Result |
|---|---|
| Wazuh Rule ID | 92910 |
| Rule Level | 12 |
| Sysmon Event ID | 10 |
| AI Assessment | Possible process injection |
| AI Suggested Severity | Medium |
| AI Confidence | 60% (model-generated, not calibrated) |
| File Signature | Valid – Docker Inc. |
| Human Classification | Suspicious Activity – Pending Investigation |

The AI suggested a possible process-injection concern. However, the available event showed process-access activity and did not prove successful injection.

The analyst reviewed the process information and signature evidence and kept the activity classified as **Suspicious Activity – Pending Investigation**.

No endpoint isolation or process termination was performed because the available evidence was insufficient to justify those actions.

This example demonstrates why AI-generated conclusions require human validation.

## 6. Role of n8n in the Reporting Context

n8n was used to execute and test the project's phishing, malware, and brute-force scenario workflows.

Successful workflow executions were reviewed as supporting evidence for automation testing.

However, a successful n8n execution does not automatically prove that a real email was removed, malware was eradicated, or an endpoint was recovered.

The custom Wazuh-to-n8n integration was not fully confirmed end-to-end during testing. Therefore, this reporting workflow does not claim that Wazuh alerts were automatically transformed into completed AI-generated reports.

The AI-assisted reporting process described here relies on analyst-provided evidence and human review.

## 7. Limitations

The workflow has several limitations:

- Llama 3.2:3b may misunderstand technical evidence.
- AI-generated severity and confidence values are not calibrated security measurements.
- Missing evidence can lead to incomplete analysis.
- The model may produce unsupported explanations.
- Human validation remains necessary.
- Full automatic report generation from Wazuh alerts was not demonstrated.
- Successful automation execution does not prove successful incident remediation.

## 8. Future Improvements

Potential improvements include:

- Developing a validated integration between Wazuh, n8n, and the local AI model.
- Automating evidence collection and report templates.
- Adding structured JSON outputs for easier processing.
- Testing AI accuracy against labeled security scenarios.
- Recording analyst approval and changes to AI-generated drafts.
- Adding evidence traceability to every report conclusion.

## 9. Conclusion

The AI-assisted reporting workflow demonstrates how a locally hosted language model can support SOC analysts by organizing evidence, summarizing alerts, and preparing structured report drafts.

Combining Wazuh monitoring, n8n automation, local AI analysis, and human validation provides a practical approach to improving reporting consistency while maintaining analyst control over security decisions.

**Final principle:** AI assists with analysis and documentation; the analyst validates the evidence and approves the final report.