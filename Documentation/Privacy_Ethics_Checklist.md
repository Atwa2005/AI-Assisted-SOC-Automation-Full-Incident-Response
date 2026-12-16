# Privacy & Ethics Checklist
## AI-Assisted SOC Automation Capstone

**Status:** Partially Completed – Further Verification Required

### 1. Data Privacy

- [x] Use a local AI model for initial SOC analysis.
- [x] Use simulated security events during initial model testing.
- [x] Avoid sending confidential production logs to external AI services during testing.
- [ ] Remove passwords, API keys, and sensitive credentials from logs before analysis.
- [ ] Apply anonymization to sensitive IP addresses and user information when required.
- [ ] Verify secure storage, access permissions, and protection of investigation data.

### 2. AI Security

- [x] Validate AI-generated findings against the original simulated evidence.
- [x] Treat AI-generated findings as preliminary results rather than confirmed facts.
- [x] Review model outputs for hallucinations and inaccurate recommendations.
- [ ] Test the model against prompt injection attempts embedded in log content.
- [x] Keep automated security response actions disabled during the initial testing phase.
- [ ] Implement authorization and human approval controls before enabling response automation.

### 3. Ethical Considerations

- [x] Maintain human oversight during model evaluation.
- [x] Identify and document unsupported accusations and assumptions.
- [x] Document AI evaluation results and observations.
- [x] Retain human responsibility for security decisions.
- [ ] Establish and verify access permissions for future investigation data.
- [ ] Define an approval and accountability process for automated incident response.

### 4. Offline Privacy Testing

- [x] Verify that the selected model runs locally using Ollama.
- [x] Test model responses without internet connectivity.
- [x] Document known external dependencies required for installation and model downloads.
- [x] Document current privacy limitations and the need for additional verification.
- [x] Record model testing results and observations.

### Offline Execution Test Results

- Model: Llama 3.2:3b
- Runtime: Ollama 0.40.18
- Internet Connection: Wi-Fi Disabled
- Result: PASS

The model successfully generated a response while the
internet connection was disabled.

This confirms that local inference works after the model
has been downloaded.

Note: Model installation and downloading initially require
internet access. This test does not independently verify
that all computer network traffic is disabled.

### 5. Privacy Limitations

- Local model execution does not automatically guarantee that the entire computer is offline.
- Internet access was required to download the Ollama model and install dependencies.
- Offline inference has not yet been independently tested.
- Real production logs have not been used in the initial benchmark.
- Model-generated recommendations require human validation.
- Future SOAR automation must include authorization and safety controls.

### 6. Final Review

**Current Status:** Partially Completed

**Completed Activities:**
- Local AI model installed and executed.
- Three simulated SOC scenarios evaluated.
- Human review of model findings performed.
- Initial privacy and ethical limitations documented.

**Pending Activities:**
- Offline execution test.
- Sensitive data handling verification.
- Prompt injection testing.
- Authorization controls for future automated response actions.

**Conclusion:**

The initial AI laboratory follows a privacy-conscious testing approach using a locally executed model and simulated security data.

Additional offline, security, and access-control verification is required before using sensitive production data or enabling automated incident response.