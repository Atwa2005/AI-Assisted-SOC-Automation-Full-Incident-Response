
# AI Accuracy Review

## Model Information
- Model: Llama 3.2:3b
- Runtime: Ollama
- Test Type: SOC Alert Analysis
- Hardware RAM: 16 GB

## Test Scenario
- Failed Login Attempts: 25
- Source IP: 185.220.101.45
- Destination IP: 192.168.1.10
- Time: 02:15 AM

## Evaluation

| Criterion | Result |
|---|---|
| Correct event count | Pass |
| Severity classification | Pass |
| Facts vs assumptions | Partial |
| Attack identification | Needs improvement |
| Investigation steps | Pass |
| Avoiding invented evidence | Partial |

## Observations
- The model correctly identified 25 failed login attempts.
- It classified the event as Medium severity.
- It made an unsupported assumption that the source IP was unfamiliar.
- It did not explicitly identify brute-force or password-spraying patterns.
- It needs stricter evidence-based reasoning.

## Conclusion
The model is suitable for initial SOC analysis experiments,
but its output requires human validation before operational use.


## Windows Wazuh Alert Analysis – 04 Dec 2026

- Model: Llama 3.2:3b
- Event ID: 4625
- Wazuh Rule: 100202
- Source IP: 192.168.56.1
- Target User: SOC-BruteTest
- Result: Partial Pass

### Correct Findings
- Identified repeated failed network logon attempts.
- Recognized potential brute-force activity.
- Did not claim successful compromise.
- Extracted the main alert indicators.

### Inaccuracies
- Incorrectly stated that Event ID 4625 records successful or failed logons.
- Overstated severity as High (10/10).
- Did not explain Status 0xC000006D and SubStatus 0xC000006A accurately.

### Validation
The evidence confirms repeated failed network logon attempts.
It does not independently confirm a successful compromise or a malicious attack.

### Screenshot
Week2_Windows_AI_Analysis.png

## Windows IOC Context Analysis – 04 Dec 2026

- Model: Llama 3.2:3b
- Source IP: 192.168.56.1
- Target Username: SOC-BruteTest
- Event ID: 4625
- Wazuh Rule ID: 100202
- Result: Partial Pass

### Correct Findings
- Identified the source IP and other relevant indicators.
- Correctly stated that the IP cannot be classified as malicious based only on the provided evidence.
- Recommended reviewing related Windows Security events.
- Distinguished several confirmed facts from assumptions.

### Inaccuracies
- Incorrectly described Event ID 4625 as potentially indicating successful logons.
- Contradicted its own conclusion by labeling the IP as a malicious IP address.
- Did not precisely explain SubStatus 0xC000006A.
- Overstated the severity interpretation of Wazuh Rule Level 10.

### Validation
192.168.56.1 is a private IPv4 address. The available evidence confirms repeated failed network logon attempts, but does not establish malicious IP reputation, attacker identity, or successful compromise.

### Screenshot
Week2_Windows_IOC_Context.png