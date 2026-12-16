# Detection Improvement Notes
## Week 2 – Windows Authentication Monitoring
**Date:** 04 Dec 2026

### 1. Observed Detection
- Event ID: 4625
- Wazuh Rule ID: 100202
- Rule Level: 10
- Detection: Repeated Windows logon failures (5 in 10 minutes)
- Target Account: SOC-BruteTest
- Source IP: 192.168.56.1
- Logon Type: 3 (Network)

### 2. Improvement Recommendations
1. Correlate repeated Event ID 4625 alerts by source IP and target username.
2. Monitor repeated failures across multiple accounts from the same source.
3. Check for a successful Event ID 4624 after repeated failures.
4. Preserve timestamps, source IPs, usernames, and logon types for investigation.
5. Use allowlists and lab context to reduce false positives.
6. Escalate repeated failures for investigation without automatically declaring a confirmed attack.

### 3. Validation Considerations
- Event ID 4625 indicates a failed logon.
- Event ID 4624 indicates a successful logon.
- Logon Type 3 indicates a network logon.
- Repeated failures are suspicious indicators, not proof of compromise.

### 4. Conclusion
The existing Wazuh rule provides useful detection of repeated Windows authentication failures. Correlation with successful logons and additional authentication events can improve investigation accuracy and reduce false positives.

**Status:** Recommendations documented; implementation and testing pending.