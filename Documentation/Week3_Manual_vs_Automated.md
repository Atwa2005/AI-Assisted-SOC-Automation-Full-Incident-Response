Week 3 – Manual vs Automated Responsibilities

AI-Assisted SOC Automation

SIEM: Wazuh 4.14.11
SOAR: n8n
AI Model: Ollama – Llama 3.2:3b

1. Phishing Incident Response

Automated Responsibilities:

Receive phishing-related alerts through the configured workflow trigger.

Extract available indicators and alert details, such as URLs, domains, and file hashes, when present.

Perform indicator enrichment when a trusted source is configured and available.

Generate an AI-assisted analysis summary.

Classify the alert and prepare response information.

Record or update the incident information.

Prepare an approved response command for dispatch when the workflow conditions are met.

Manual Responsibilities:

Verify whether the email and its indicators are genuinely malicious.

Review the AI-generated analysis before taking disruptive action.

Approve blocking the sender or domain.

Approve email quarantine or removal.

Confirm whether the intended response was successfully applied.

Escalate confirmed incidents when necessary.

Implementation Note: The documented phishing execution (#920) confirms workflow processing, authorization, and response-command dispatch. It does not establish actual email deletion or mailbox remediation.

2. Malware Incident Response

Automated Responsibilities:

Receive malware-related alerts through the configured workflow trigger.

Extract available file hashes, rule details, and endpoint information.

Perform indicator enrichment when a trusted source is configured and available.

Generate an AI-assisted analysis summary.

Classify and evaluate the alert based on available information.

Apply synthetic-test handling when the alert is explicitly marked as a test.

Create or update an incident record in the configured data table.

Route response actions through the configured approval process.

Manual Responsibilities:

Verify malware classification and affected assets.

Review AI-generated findings and supporting evidence.

Approve endpoint isolation.

Approve file quarantine or removal.

Confirm that containment and remediation actions succeeded.

Decide final incident severity and escalation.

Implementation Note: The documented malware workflow (#964) confirms workflow processing and approval stages. The synthetic malware test on 4 December confirms alert normalization, AI analysis, and database recording. Neither result establishes real malware removal or endpoint isolation.

3. Brute Force Incident Response

Automated Responsibilities:

Receive authentication-related alerts through the configured workflow.

Analyze repeated failed login attempts and available alert details.

Extract the source IP, target account, and affected endpoint when available.

Generate an AI-assisted triage summary.

Classify the alert and determine its preliminary severity.

Record investigation results in the SOC_Alerts data table.

Execute the configured containment workflow when its conditions are met.

Update the incident record with the workflow execution status.

Manual Responsibilities:

Verify whether the activity is legitimate or suspicious.

Review the source IP and affected endpoint before approving containment.

Approve IP blocking or account disabling when required.

Verify that the intended IP address was actually blocked.

Confirm that the containment action applies to the original alert source.

Decide whether further incident response or escalation is required.

Implementation Note: The Brute Force Containment workflow was corrected and successfully executed on 4 December 2026 (Execution #3292). It updated record #68 to Containment Verified. However, the recorded source IP and Agent information did not match the documented firewall test and project endpoint. Therefore, successful workflow execution is confirmed, while containment of the original alert source remains unverified.

4. Human Approval and Automation Boundaries

The automation is designed to support analysts rather than replace their judgment.

The following principles apply:

AI-generated classifications and recommendations are decision-support outputs, not independently verified facts.

Alert collection, normalization, analysis, and incident recording can be automated.

Disruptive response actions must follow the configured approval and authorization requirements.

Workflow completion does not automatically prove successful security remediation.

Analysts must verify the affected asset, target indicator, and response result before declaring containment successful.

Conclusion

The project demonstrates the use of Wazuh, n8n, and Ollama to support SOC alert processing, AI-assisted triage, workflow execution, and incident recording.

Automation reduces repetitive analyst tasks and provides structured response workflows. Human analysts retain responsibility for validating findings, authorizing disruptive actions where required, verifying containment, and making final incident-response decisions.

Documentation Note: This document describes the intended division of responsibilities and the implemented workflow behavior. Actual execution outcomes, limitations, and verification evidence are documented separately in SOAR_Test_Results.md.