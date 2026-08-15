<div align="center">

# 🛡️ DOS Strip
### Autonomous AI Penetration Testing & Cybersecurity Platform by DOS

<br/>

[![GitHub Repository](https://img.shields.io/badge/GitHub-Dikshu143644%2FDOS--Strip-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Dikshu143644/DOS-Strip)
[![Author](https://img.shields.io/badge/Author-Dikshu-blue?style=for-the-badge&logo=github)](https://github.com/Dikshu143644)
[![Company](https://img.shields.io/badge/Company-DOS-black?style=for-the-badge)](https://github.com/Dikshu143644)
[![License](https://img.shields.io/badge/License-Apache%202.0-3b82f6?style=for-the-badge)](LICENSE)
[![Python Version](https://img.shields.io/badge/Python-3.12%20%7C%203.13%20%7C%203.14-blue?style=for-the-badge&logo=python&logoColor=white)](pyproject.toml)

</div>

---

## ⚡ Overview

**DOS Strip** is an enterprise-grade autonomous AI penetration testing agent framework engineered by **DOS** and **Dikshu**. It deploys collaborative, multi-agent AI red teams that dynamically interact with applications, map attack surfaces, discover deep vulnerabilities, execute proof-of-concept exploits, and generate remediation patches.

Built for cybersecurity professionals, security teams, and developers who need high-accuracy, zero-noise vulnerability assessment without the overhead of manual pentests or static tool false positives.

```mermaid
flowchart TD
    A[Target Input: Codebase / URL / API Spec] --> B[DOS Strip Orchestrator]
    B --> C[Reconnaissance & OSINT Agent]
    B --> D[Vulnerability Discovery Agent]
    B --> E[Exploit Validation Agent]
    C --> F[Proxy & Traffic Analyzer]
    D --> G[Browser Automation & Payload Injection]
    E --> H[Live PoC Verification]
    H --> I[DOS Security Assessment Report & Auto-Fix Patches]
    I --> J[Local Interactive Web Dashboard]
```

### 🌟 Key Highlights

- **Multi-Agent Red Team Orchestration** — Coordinated AI agents that divide reconnaissance, attack surface exploration, and exploitation tasks.
- **Autonomous Exploit Validation** — Validates vulnerabilities with working Proof-of-Concept (PoC) exploits, eliminating false positives.
- **Dynamic Offensive Security Tools** — Equipped with Caido HTTP proxy interception, sandboxed browsers, interactive shell execution, and custom Python exploit runtimes.
- **Instant Remediation & Automated Patching** — Automatically generates code fixes and ready-to-apply diffs for discovered vulnerabilities.
- **Built-in Local Web Dashboard** — Inspect live agent telemetry, attack graphs, and findings in real time through a fast local web app.
- **Flexible Deployment** — Run seamlessly in CLI mode, interactive TUI, headless CI/CD pipelines, or local Docker environments.

---

## 🚀 Quick Start

### Prerequisites

- **Docker** (installed and running)
- **Python 3.12+**
- LLM API key from any supported provider (OpenAI, Anthropic, Google Gemini, Ollama, OpenRouter, Bedrock, Vertex AI)

### Installation

```bash
# Clone the repository
git clone https://github.com/Dikshu143644/DOS-Strip.git
cd DOS-Strip

# Install dependencies using uv or pip
pip install -e .
```

### Configure Your AI Provider

```bash
# Configure AI Provider (OpenAI, Gemini, Anthropic, Ollama, etc.)
export DOS_LLM="openai/gpt-4o"
export STRIX_LLM="openai/gpt-4o"
export LLM_API_KEY="your-api-key"
```

### Run Your First Security Assessment

```bash
# Scan a local application directory
dos-strip --target ./app-directory

# Or use the short alias
dos --target ./app-directory
```

> **Note:** The first run will pull the sandboxed execution container. Results and artifacts are stored in `strix_runs/<run-name>`.

---

## 🖥️ Interactive Web Dashboard

View and interact with real-time penetration test results using the built-in local viewer:

```bash
# Launch the dashboard for the latest run
dos-strip view

# Or view a specific scan by name
dos-strip view my-scan-name
```

### Dashboard Capabilities:
- **Live Agent Graph** — Visual map showing real-time agent coordination, current tasks, and communications.
- **Vulnerability Explorer** — Detailed findings with severity tags, reproduction steps, CVSS scores, and code diffs.
- **Mid-Scan Steering** — Inject real-time prompts and instructions to redirect agents during an active assessment.
- **Compliance Reports** — Export structured JSON, SARIF, and executive PDF reports.

---

## 🛠️ Usage Examples

### 1. Web Application & API Security Testing
```bash
# Black-box web application assessment
dos-strip --target https://your-target-app.com

# OpenAPI / Swagger specification testing
dos-strip --target ./openapi.yaml --target https://api.your-target-app.com

# Postman collection assessment
dos-strip --target ./collection.postman_collection.json --target https://api.your-target-app.com
```

### 2. White-Box & Source Code Aware Audits
```bash
# Full local repository security audit
dos-strip --target ./src --scan-mode standard

# GitHub repository audit
dos-strip --target https://github.com/org/repo
```

### 3. Grey-Box & Authenticated Assessments
```bash
# Authenticated scan with credentials
dos-strip --target https://app.example.com --instruction "Perform authenticated testing with admin:password"

# Custom rules of engagement from file
dos-strip --target https://api.example.com --instruction-file ./scope-and-rules.md
```

### 4. Headless CI/CD Pipeline Scanning
```bash
# Non-interactive mode for CI/CD pipelines
dos-strip -n --target ./ --scan-mode quick --scope-mode diff --diff-base origin/main
```

---

## 🤖 Supported Vulnerability Classes

DOS Strip covers the complete OWASP Top 10, CWE Top 25, and advanced business logic vulnerabilities:

| Category | Typical Vulnerabilities Tested |
| :--- | :--- |
| **Access Control** | Broken Object Level Authorization (BOLA/IDOR), Privilege Escalation, Auth Bypass |
| **Injection Attacks** | SQLi, Command Injection, Server-Side Template Injection (SSTI), NoSQLi, LDAPi |
| **Server-Side Flaws** | Server-Side Request Forgery (SSRF), XML External Entity (XXE), Insecure Deserialization |
| **Client-Side Attacks** | Cross-Site Scripting (XSS), Cross-Site Request Forgery (CSRF), CORS Misconfiguration |
| **Business Logic** | Race Conditions, Payment/Cart Manipulation, Workflow Bypasses, Rate Limit Bypasses |
| **API & Auth** | JWT Vulnerabilities, Broken Authentication, Mass Assignment, Token Leakage |

---

## 📁 Project Architecture

```
DOS-Strip/
├── strix/                      # Core DOS Strip engine & agent orchestrator
│   ├── agents/                 # Multi-agent roles (Recon, Discovery, Exploiter)
│   ├── core/                   # Session management, graph execution, sandboxing
│   ├── interface/              # CLI, Interactive TUI & Local Web Viewer
│   │   └── viewer/             # React + Vite Web Dashboard
│   ├── report/                 # Report generators (Markdown, SARIF, HTML, PDF)
│   ├── skills/                 # Agent procedural skills & playbooks
│   └── tools/                  # Security tooling (Caido proxy, browser, shell, patch)
├── containers/                 # Docker sandboxing environments
├── docs/                       # Comprehensive documentation & setup guides
├── scripts/                    # Utility and deployment scripts
└── skills/                     # Extensible agent skills
```

---

## 👥 Authors & Brand Credits

- **Brand:** DOS
- **Developer & Maintainer:** [Dikshu](https://github.com/Dikshu143644) (`dikshu@dos.ai`)
- **Organization:** [DOS Security Lab](https://github.com/Dikshu143644)

---

## 📄 License

This project is licensed under the Apache License 2.0 - see the [LICENSE](LICENSE) file for details.
