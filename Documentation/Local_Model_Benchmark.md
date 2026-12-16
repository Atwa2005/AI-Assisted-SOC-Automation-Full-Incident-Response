
## 3. Test Results

| Test ID | Scenario | Accuracy | Response Time | Notes |
|---|---|---|---|---|
| T1 | Authentication Attack | Partial Pass | 20.39 seconds | Correctly identified 15 failed logins, but made unsupported assumptions and included a fabricated investigation system. |

## 4. T1 Detailed Evaluation

### Correct Findings
- Identified all 15 failed login attempts.
- Correctly extracted Event ID 4625 and Logon Type 3.
- Assigned provisional Medium severity.
- Recommended reviewing authentication and network logs.

### Identified Issues
- Assumed the activity was unauthorized without sufficient evidence.
- Suggested password spraying without evidence of attempts against multiple accounts.
- Mentioned a non-standard Windows AAR system.
- Did not clearly distinguish missing evidence from evidence of absence.

### Improved Investigation Priorities
1. Correlate Event ID 4625 with Event ID 4624.
2. Review Status and SubStatus fields.
3. Check whether the source IP targeted other accounts.
4. Verify whether the source IP belongs to an authorized system.
5. Review account privileges and related endpoint/network telemetry.

### T1 Conclusion
Partial Pass. The model understands basic authentication events,
but requires human validation and stricter evidence-based reasoning.


## T2. Suspicious Process Analysis

- Response Time: 21.25 seconds
- Result: Partial Pass

### Correct Findings
- Correctly identified Sysmon Event ID 1 as Process Creation.
- Identified PowerShell as the created process.
- Detected suspicious -EncodedCommand usage.
- Detected -WindowStyle Hidden.
- Recognized WINWORD.EXE as the parent process.
- Avoided claiming confirmed malware infection.

### Identified Issues
- Assigned Low severity despite multiple suspicious indicators.
- Did not clearly discuss possible Office macro abuse.
- Suggested privilege escalation without supporting evidence.
- Recommended unsuitable tools for analyzing the encoded PowerShell command.
- Did not prioritize safe command decoding and PowerShell telemetry review.

### Recommended Investigation Steps
1. Preserve and calculate the hash of Invoice.docm.
2. Inspect the document and its macros in an isolated analysis environment.
3. Decode the Base64 PowerShell command safely and inspect its contents.
4. Review PowerShell logs, especially Event IDs 4103 and 4104 if logging is enabled.
5. Correlate Sysmon process, network, file, and registry events.

### T2 Conclusion
Partial Pass. The model identified important suspicious indicators
but underestimated the provisional severity and produced
some unsupported attack hypotheses.

Human validation is required before incident response decisions.


## T3. Phishing Email Analysis

- Response Time: 22.87 seconds
- Result: Partial Pass

### Correct Findings
- Extracted the sender, reply-to, recipient, subject, and attachment details.
- Identified the suspicious sender domain.
- Detected the mismatch between sender and reply-to addresses.
- Identified urgency and account suspension language.
- Identified the external URL and HTML attachment.
- Classified the email as Likely Phishing.
- Assigned provisional Medium severity.
- Did not claim that credentials were stolen or the recipient clicked the link.

### Identified Issues
- Treated the defanged hxxps notation as a suspicious indicator.
- Suggested Spear Phishing without sufficient evidence of personalization.
- Overstated the significance of the attachment filename.
- Made a domain legitimacy assessment without verified domain ownership or authentication results.

### Recommended Investigation Steps
1. Preserve the original email and complete headers.
2. Review SPF, DKIM, and DMARC authentication results.
3. Safely analyze the URL and HTML attachment in an isolated environment.
4. Search mailboxes for similar messages and related indicators.
5. Review click, download, and authentication telemetry for the recipient.

### T3 Conclusion
Partial Pass. The model identified multiple phishing indicators
and produced a reasonable classification, but some conclusions
were not sufficiently supported by the available evidence.

Human validation is required before incident response decisions.


## 5. Final Benchmark Results

### Model
- Model: Llama 3.2:3b
- Runtime: Ollama
- Test Environment: Windows 11 Home
- RAM: 16 GB

### Test Summary

| Test | Scenario | Response Time | Result |
|---|---|---:|---|
| T1 | Authentication Attack | 20.39 sec | Partial Pass |
| T2 | Suspicious Process Analysis | 21.25 sec | Partial Pass |
| T3 | Phishing Email Analysis | 22.87 sec | Partial Pass |

### Average Response Time
21.50 seconds

### Overall Observations
- The model can extract important security event details.
- It can identify common suspicious indicators.
- It can provide initial severity assessments.
- It sometimes makes unsupported assumptions.
- It may suggest inaccurate investigation steps.
- Human validation is necessary before operational use.

### Limitations
- Only three simulated scenarios were tested.
- Each scenario was tested once.
- Results represent a preliminary qualitative evaluation.
- Further testing with real, sanitized security logs is required.
- No formal statistical accuracy score was calculated.

## 6. Final Conclusion

Llama 3.2:3b successfully demonstrated basic capabilities
for local SOC analysis across authentication, process creation,
and phishing scenarios.

However, all three tests received Partial Pass results.
The model requires improved prompting, additional evaluation,
and human supervision before being integrated into an
automated Security Operations workflow.

The model is suitable for experimentation and initial analysis,
not autonomous incident response.
