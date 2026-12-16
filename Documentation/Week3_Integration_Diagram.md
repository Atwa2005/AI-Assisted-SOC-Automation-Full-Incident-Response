```mermaid
%%{init: {
  'theme': 'dark',
  'flowchart': {
    'nodeSpacing': 70,
    'rankSpacing': 85,
    'padding': 25,
    'curve': 'stepAfter'
  }
}}%%

flowchart TB
    subgraph L1["Data Collection & Sources"]
        direction LR
        A["🪟 Windows Event Logs"] --> B["🛡️ Wazuh Windows Agent"]
        C["🌐 Network Events"] --> D["📡 Network Monitoring"]
    end

    subgraph L2["SIEM - Security Information & Event Management"]
        direction LR
        E["🔎 Wazuh SIEM"]
    end

    subgraph L3["Automation & AI Triage"]
        direction LR
        F["⚙️ n8n SOAR"] --> G["🧠 Ollama - Llama 3.2"] --> H["📄 AI Analysis Result"]
    end

    subgraph L4["Decision & Approvals"]
        direction LR
        I{"👤 Analyst Approval"}
    end

    subgraph L5["Automated & Manual Action"]
        direction LR
        J["⚡ Windows Active Response"] --> K["🧱 Firewall Verification"]
        L["🕵️ Manual Investigation"]
    end

    subgraph L6["Auditing & Logging"]
        direction LR
        M[("🗄️ SOC_Alerts Tracking")]
    end

    B --> E
    D --> E
    E -->|Security Alerts| F
    H --> I
    I -->|Approved| J
    I -->|Rejected| L
    K --> M
    L --> M
    F -.-> M

    classDef logs fill:#164e63,stroke:#22d3ee,color:#fff,stroke-width:2px
    classDef siem fill:#1e3a5f,stroke:#60a5fa,color:#fff,stroke-width:2px
    classDef ai fill:#312e81,stroke:#a78bfa,color:#fff,stroke-width:2px
    classDef decision fill:#78350f,stroke:#fbbf24,color:#fff,stroke-width:2px
    classDef response fill:#14532d,stroke:#4ade80,color:#fff,stroke-width:2px
    classDef manual fill:#1f2937,stroke:#9ca3af,color:#fff,stroke-width:2px
    classDef tracking fill:#334155,stroke:#67e8f9,color:#fff,stroke-width:2px

    class A,B,C,D logs
    class E siem
    class F,G,H ai
    class I decision
    class J,K response
    class L manual
    class M tracking

    style L1 fill:#083344,stroke:#22d3ee,color:#fff,stroke-width:1.5px
    style L2 fill:#172554,stroke:#60a5fa,color:#fff,stroke-width:1.5px
    style L3 fill:#1e1b4b,stroke:#a78bfa,color:#fff,stroke-width:1.5px
    style L4 fill:#451a03,stroke:#fbbf24,color:#fff,stroke-width:1.5px
    style L5 fill:#052e16,stroke:#4ade80,color:#fff,stroke-width:1.5px
    style L6 fill:#1e293b,stroke:#67e8f9,color:#fff,stroke-width:1.5px
```