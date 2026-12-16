# AI Lab Setup Guide
## AI-Assisted SOC Automation & Full Incident Response Capstone

### 1. Project Environment

- Operating System: Windows 11 Home (64-bit)
- Python Version: 3.11.9
- Code Editor: Visual Studio Code
- Installed RAM: 16 GB
- Project Location: `E:\SOC-Capstone`
- Project Storage: External Drive (E:)

### 2. Python Environment Setup

A dedicated Python virtual environment was created to isolate project dependencies.

**Environment Creation:**

```powershell
py -3.11 -m venv .venv
```

**Environment Activation:**

```powershell
.\.venv\Scripts\Activate.ps1
```

PowerShell execution policy was temporarily adjusted for the current process to allow activation.

### 3. Python Dependencies

The following libraries were installed successfully:

- Requests
- Python-dotenv
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter
- IPykernel

**Installation Command:**

```powershell
python -m pip install -r requirements.txt
```

**Validation:**
- Python 3.11.9 verified.
- Virtual environment activated successfully.
- Pip upgraded to version 26.3.
- Python dependency import test passed.

### 4. Local AI Runtime

- Selected Runtime: Ollama
- Ollama Version: 0.40.18
- Installation Status: Completed
- Local Model Execution: Successfully tested.

**Runtime Verification:**

```powershell
& "$env:LOCALAPPDATA\Programs\Ollama\ollama.exe" --version
```

### 5. Local AI Model

**Installed Model:**
- Model: Llama 3.2
- Model Tag: `llama3.2:3b`
- Download Status: Completed
- Downloaded Model Size: Approximately 2.0 GB
- Execution Status: Successful

**Model Execution Command:**

```powershell
& "$env:LOCALAPPDATA\Programs\Ollama\ollama.exe" run llama3.2:3b
```

**Model Storage Configuration:**

- Intended Storage Directory: `E:\SOC-Capstone\AI-Models`
- Environment Variable: `OLLAMA_MODELS`
- User Environment Variable: Configured

Note: The Ollama server must be restarted after changing the environment variable. The actual model storage location still needs verification.

**Other Planned Models:**
- Mistral: Pending
- Phi: Pending

### 6. SOC AI Capabilities

The local AI environment will support experiments in:

- Security Log Analysis
- Alert Triage
- Threat Summarization
- SOC Incident Report Writing
- Phishing Email Analysis
- Suspicious Process Analysis

### 7. Model Testing and Validation

Llama 3.2:3b was evaluated using three simulated SOC scenarios.

| Test | Scenario | Response Time | Result |
|---|---|---:|---|
| T1 | Authentication Attack | 20.39 seconds | Partial Pass |
| T2 | Suspicious Process Analysis | 21.25 seconds | Partial Pass |
| T3 | Phishing Email Analysis | 22.87 seconds | Partial Pass |

**Average Response Time:** 21.50 seconds

**Key Findings:**
- The model can extract important security event details.
- It can identify common suspicious indicators.
- It can suggest initial investigation steps.
- It sometimes produces unsupported assumptions.
- It may misclassify severity or suggest inaccurate investigation steps.
- Human validation is required before operational use.

The tests were conducted using simulated data. Each scenario was tested once, so these results represent a preliminary qualitative evaluation rather than a formal accuracy score.

### 8. Privacy and Ethics

- Local AI runtime selected to support private analysis.
- Synthetic security events used during initial testing.
- No real credentials or sensitive production logs used in the benchmark.
- Model outputs require human review.
- Automated response actions must include appropriate safety checks and authorization.

Offline execution and privacy controls still require additional verification.

### 9. Pending Environment Tasks

| Component | Status |
|---|---|
| Ollama | Completed |
| Llama 3.2:3b | Completed |
| Python Environment | Completed |
| WSL 2 | Pending |
| Docker Desktop | Pending |
| n8n | Pending |
| Wazuh | Pending |

These components are planned for subsequent project stages.

### 10. Overall Setup Conclusion

The initial local AI laboratory has been established successfully.

Python dependencies and Ollama were installed and tested. Llama 3.2:3b was downloaded and evaluated using three simulated SOC scenarios.

The preliminary evaluation demonstrated basic SOC analysis capabilities, while also identifying limitations in evidence-based reasoning and investigation recommendations.

Further benchmarking, offline execution verification, storage validation, and integration testing are required before operational deployment.