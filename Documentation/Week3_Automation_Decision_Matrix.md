# Week 3 – SOAR Automation Decision Matrix
## AI-Assisted SOC Automation

| Attack Scenario | Automated Actions | Human Approval / Verification Required |
|---|---|---|
| **Phishing** | Receive alerts, extract available IOCs, perform enrichment when available, generate AI-assisted analysis, classify the alert, and create or update an incident record. | Verify malicious indicators, approve sender/domain blocking, authorize email quarantine, and verify the response outcome. |
| **Malware** | Receive alerts, extract available hashes and endpoint details, perform enrichment when available, generate AI-assisted analysis, evaluate severity, and create or update an incident record. | Verify malware classification, approve endpoint isolation and file quarantine/removal, and confirm successful remediation. |
| **Brute Force** | Receive authentication alerts, correlate failed login attempts, extract available source IP and account details, generate AI-assisted triage, classify severity, and update the incident record. Execute the configured containment workflow when its conditions are met. | Verify suspicious activity, authorize IP blocking or account disabling when required, and confirm that the correct source IP and endpoint were successfully contained. |

---

## Decision and Safety Rules

1. AI-generated classifications and recommendations support analyst decisions; they are not independently verified facts.
2. Automated analysis and incident recording do not require disruptive response actions.
3. Actions affecting endpoints, accounts, email, or network access must follow the configured approval requirements.
4. A successful workflow execution or database update does not independently prove successful containment.
5. The analyst must verify the response against the original alert indicators before marking an incident as contained.

---

## Implementation Notes

- **Phishing:** Execution #920 confirmed workflow processing, authorization, and response-command dispatch on 2 December 2026. Actual email removal was not established.
- **Malware:** Execution #964 confirmed workflow processing and approval stages on 3 December 2026. The synthetic test on 4 December confirmed alert processing and database recording, not real malware remediation.
- **Brute Force:** The containment workflow was corrected and successfully executed on 4 December 2026 (Execution #3292). Record #68 was updated to `Containment Verified`. However, the source IP and Agent details did not match the original documented firewall test and project endpoint, so containment of the original alert source remains unverified.

**Conclusion:** The decision matrix defines which activities can be automated and which require human authorization or verification. It supports controlled SOC automation while keeping final security decisions and containment validation under analyst responsibility.