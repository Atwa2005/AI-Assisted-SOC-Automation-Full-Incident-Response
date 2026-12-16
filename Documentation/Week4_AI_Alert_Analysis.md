# Week 4 – AI-Assisted Alert Analysis

## Alert Details
- SIEM: Wazuh
- Endpoint: SHROUK-WINDOWS (Agent 001)
- Rule ID: 92910
- Rule Level: 12
- Event ID: 10 – Sysmon Process Access
- MITRE ATT&CK: T1055 – Process Injection
- Source: Docker Desktop Backend (`com.docker.backend.exe`)
- Target: `C:\WINDOWS\Explorer.EXE`
- Source PID: 18520
- Target PID: 10060
- Observed alert frequency: 67 occurrences

## File Verification
- Digital Signature: Valid
- Publisher: Docker Inc.
- SHA256: `FBA81BC6F7095E007F4862169B0E6115F349D2F414918C64DFF3C8F52EAB7290`
- Process PID 18520 was running during verification.
- Parent PID 12424 was also identified as `com.docker.backend.exe`.

## AI-Assisted Analysis
Ollama (Llama 3.2:3b) identified potential process injection activity and suggested that legitimate Docker behavior could be an alternative explanation.

The AI assigned Medium severity and 60% confidence. These are model-generated assessments, not calibrated measurements.

## Human Validation
Sysmon Event ID 10 confirms process access between Docker Desktop Backend and Windows Explorer. It does not independently prove successful code injection or malicious intent.

The executable has a valid digital signature from Docker Inc. and its SHA256 hash was recorded.

The activity remains classified as **Suspicious Activity – Pending Investigation**.

## Response Decision
- No immediate endpoint isolation.
- No process termination or Docker blocking.
- Preserve the alert and collected evidence.
- Continue monitoring and correlate related endpoint events.
- Escalate if additional evidence indicates malicious behavior.

## Conclusion
AI-assisted triage helped explain the alert and identify additional investigation steps. Human validation prevented an unconfirmed process-access event from being treated as a confirmed attack. Final response decisions remain under analyst control.