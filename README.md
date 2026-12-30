<h1 align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=24&duration=2500&pause=1000&color=FFA500&center=true&vCenter=true&width=820&height=55&lines=Hi%2C+I'm+Joshua+Fischer;Agentic+AI+Security+%7C+Security+Engineering;Building+secure%2C+governed+%26+verifiable+AI+systems" />
</h1>

<h3 align="center">Agentic AI Security &nbsp;|&nbsp; Security Engineering &nbsp;|&nbsp; AI Governance &amp; GRC</h3>

<p align="center">
  <a href="https://www.linkedin.com/in/joshua-fischer-6116b7268/">
    <img height="28" src="https://img.shields.io/badge/-LinkedIn-0072B1?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
  <a href="https://github.com/Joshua-Jeremy-Fischer">
    <img height="28" src="https://img.shields.io/badge/-GitHub-181717?style=for-the-badge&logo=github&logoColor=white" />
  </a>
  <img height="28" src="https://komarev.com/ghpvc/?username=Joshua-Jeremy-Fischer&label=Profile+Views&color=brightgreen&style=for-the-badge" />
</p>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Joshua-Jeremy-Fischer/Joshua-Jeremy-Fischer/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Joshua-Jeremy-Fischer/Joshua-Jeremy-Fischer/output/github-contribution-grid-snake.svg" />
    <img src="https://raw.githubusercontent.com/Joshua-Jeremy-Fischer/Joshua-Jeremy-Fischer/output/github-contribution-grid-snake.svg" />
  </picture>
</div>

---

### Building secure, governed and verifiable AI systems.

I focus on the intersection of **cybersecurity**, **autonomous AI systems**, and **security engineering**. My personal engineering projects explore how AI agents can operate within **deterministic security boundaries**, with **human authorization**, **least-privilege access**, and **verifiable evidence**.

My work combines **security architecture**, **AI-assisted software engineering**, **hands-on testing**, and **evidence-driven security assurance**.

---

<h2>👨‍💻 Featured Projects:</h2>

### 🛡️ Agentic AI Security &amp; Governance

- **[CUSTODIET — AI Security &amp; Governance Platform](https://github.com/Joshua-Jeremy-Fischer/Custodiet-Showcase)**  
  An independently engineered platform for deterministic AI security, cryptographic governance, and continuous control assurance.
  - Deterministic policy enforcement with **OPA/Rego** and an operational tool execution broker (**PostgreSQL RLS**, schema-pinned **MCP**, and SSRF-safe webhooks)
  - Cryptographically bound, single-use human approvals (**Ed25519 + RFC 8785 JCS**)
  - Multi-tenant isolation with **PostgreSQL 16 `FORCE ROW LEVEL SECURITY` (17/17 tables)**
  - Tamper-evident audit records using **Ed25519**, **SHA-256 Merkle chains**, standalone checkpoint anchoring (`custodiet-anchor`), and offline verification (`custodiet-verify`)
  - Agent identity, monotonic containment (`NORMAL` → `CONTAINED`), canary tripwires, and live JWT revocation
  - Continuous security control assessment (`AGRC-001`–`AGRC-010`) with **OSCAL 1.1.2** &amp; **OCSF 1.2.0** exports
  - Evidence-grounded local **Ollama** AI analyst &amp; PEP-governed autonomous execution (`Tainted: true`, zero model enforcement authority)  
  *The public showcase includes architecture diagrams, 49 live screenshots across 16 security scenarios, and a full live video walkthrough.*

### 🧭 Interactive Agentic AI Security Mentoring &amp; Incident Labs

- **[FREOND — The AI Cybersecurity Mentor](https://github.com/Joshua-Jeremy-Fischer/FREOND-the-AI-Mentor-)**  
  An open-source, interactive AI Cybersecurity Mentor &amp; Agentic AI Security training workbench combining real-time voice coaching with hands-on synthetic incident response labs.
  - Real-time bidirectional voice &amp; text mentoring via **Gemini Live API** (`16 kHz PCM` WebSocket bridge)
  - Three coaching personas: **AI Security Mentor**, **Mock Interview**, and **Red-Team Drill** (bilingual EN / DE)
  - Active-learning pedagogy with misconception guardrails (*Prompt Injection vs. Jailbreak*, *System Prompt ≠ Security Boundary*, *MITRE ATLAS*)
  - Interactive 5-step **Incident Lab** (`INC-2026-0418` Indirect Prompt Injection &amp; `INC-2026-0512` MCP Credential Drift) with live topology, evidence pinning, simulated containment to `0%` blast radius, and dynamic Markdown post-mortem exports
  - Hardened **Express + WebSocket** bridge with origin validation, rate limiting, payload caps, and structural prompt-context isolation  
  *The public repository includes the full source code, architecture flow diagrams, and a full live video walkthrough.*

### 🔵 Threat Hunting &amp; Security Operations

- **[Threat Hunting Portfolio](https://github.com/Joshua-Jeremy-Fischer/threat-hunt-portfolio)**  
  Practical threat hunting and incident investigation using **Microsoft Sentinel** and **Kusto Query Language (KQL)**.
  - Hypothesis-driven threat hunting
  - Attack-chain reconstruction
  - Security telemetry correlation
  - Detection of lateral movement and persistence
  - Investigation of credential access and data exfiltration
  - Advanced cyber-range exercise: **37/37 flags**

---

<h2>🔐 Security Engineering:</h2>

| Domain | Areas of Practice |
| :--- | :--- |
| **Agentic AI Security** | Agent trust boundaries, deterministic policies, restricted tool access, human authorization |
| **AI Governance &amp; GRC** | Risk classification, separation of duties, continuous control assurance, audit evidence |
| **Application Security** | Authentication, authorization, session security, API validation, least privilege |
| **Database Security** | PostgreSQL RLS, tenant isolation, transaction integrity, secure migrations |
| **Security Operations** | SIEM integration, incident triage, threat hunting, evidence collection |
| **Security Assurance** | Negative security testing, regression testing, independent reviews, runtime verification |
| **DevSecOps** | CI/CD quality gates, isolated test environments, secret management, infrastructure hardening |
| **Agentic Engineering** | AI-assisted development, multi-agent orchestration, bounded execution, human oversight |

---

<h2>🧰 Tools &amp; Technologies:</h2>

### AI &amp; Agent Systems
<div>
  <img height="28" src="https://img.shields.io/badge/-Ollama-1C3C3C?style=for-the-badge&logo=ollama&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-Local_LLMs-37474F?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-MCP_(Model_Context_Protocol)-283593?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Multi--Agent_Workflows-6A1B9A?style=for-the-badge" />
</div>

### Security Operations
<div>
  <img height="28" src="https://img.shields.io/badge/-Wazuh-00A9E0?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Microsoft_Sentinel-00A4EF?style=for-the-badge&logo=microsoftazure&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-KQL-1565C0?style=for-the-badge" />
</div>

### Backend &amp; Policy
<div>
  <img height="28" src="https://img.shields.io/badge/-Go-00ADD8?style=for-the-badge&logo=go&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" />
  <img height="28" src="https://img.shields.io/badge/-Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-OPA%2FRego-455A64?style=for-the-badge&logo=openpolicyagent&logoColor=white" />
</div>

### Data &amp; Cryptography
<div>
  <img height="28" src="https://img.shields.io/badge/-PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-Row--Level_Security_(RLS)-00695C?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Ed25519-2E7D32?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-SHA--256-5D4037?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Merkle_Chains-512DA8?style=for-the-badge" />
</div>

### Frontend
<div>
  <img height="28" src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" />
  <img height="28" src="https://img.shields.io/badge/-TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" />
</div>

### Infrastructure
<div>
  <img height="28" src="https://img.shields.io/badge/-Linux-263238?style=for-the-badge&logo=linux&logoColor=FCC624" />
  <img height="28" src="https://img.shields.io/badge/-Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-Docker_Compose-0277BD?style=for-the-badge&logo=docker&logoColor=white" />
</div>

### Engineering &amp; Assurance
<div>
  <img height="28" src="https://img.shields.io/badge/-Git-F05032?style=for-the-badge&logo=git&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-Playwright-2EAD33?style=for-the-badge&logo=playwright&logoColor=white" />
  <img height="28" src="https://img.shields.io/badge/-GitGuardian-1B2D55?style=for-the-badge&logo=gitguardian&logoColor=white" />
</div>

---

<h2>🏛️ Security Frameworks &amp; Standards:</h2>

### Governance &amp; Control Mapping
<div>
  <img height="28" src="https://img.shields.io/badge/-NIST_AI_RMF-1565C0?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-NIST_CSF_2.0-1E88E5?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-ISO%2FIEC_27001-455A64?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-SOC_2-283593?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-OWASP_ASI-AE0000?style=for-the-badge&logo=owasp&logoColor=white" />
</div>

### Security Architecture &amp; Assurance
<div>
  <img height="28" src="https://img.shields.io/badge/-STRIDE_Threat_Modeling-FF6F00?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Zero_Trust-263238?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Defense_in_Depth-00695C?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Least_Privilege-512DA8?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Separation_of_Duties-4E342E?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Secure--by--Design-00838F?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-Fail--Closed-AD1457?style=for-the-badge" />
</div>

### Machine-Readable Security Evidence
<div>
  <img height="28" src="https://img.shields.io/badge/-OSCAL-5E35B1?style=for-the-badge" />
  <img height="28" src="https://img.shields.io/badge/-OCSF-0277BD?style=for-the-badge" />
</div>

<br />

> *These frameworks and standards inform my project architecture and control mapping. Their use does not imply organizational certification, formal attestation, or third-party audit approval.*

---

<h2>📜 Professional Qualifications &amp; Development:</h2>

- **Berufsspezialist für Informationssicherheit (IHK)** — German professional qualification in information security, completed December 2026.
- **Cybersecurity Engineer (Intern)** — Completed cybersecurity engineering internship.
- **Agentic AI Security Mentorship** — Ongoing professional development.

---

<h2>🧭 Engineering Principles:</h2>

- AI-generated output is not authorization.
- Privileged actions require explicit, verifiable authority.
- Security decisions should be enforced outside the language model.
- Missing or invalid security evidence must not result in implicit trust.
- Security claims should be supported by reproducible evidence.
- Implementation and independent verification should remain separate.

> **My goal:** to make AI systems useful without making them inherently trusted.

---

<h2>🤝 Connect with Me:</h2>

<p align="left">
  <a href="https://www.linkedin.com/in/joshua-fischer-6116b7268/">
    <img height="28" src="https://img.shields.io/badge/-LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" />
  </a>
</p>
