# Hi, I'm Ajani Taiwo Micheal 👋

### Application Security Engineer · DevSecOps · Cybersecurity Instructor

**I find vulnerabilities, teach others to find them, and build the pipelines that catch them automatically.**

- 🔐 **4 public AppSec labs** covering JWT, cookie, CORS/SOP and broken access control, each with a guided attack-and-fix walkthrough.
- 🛡️ **2 DevSecOps pipelines** with 4 blocking security gates. They document a path traversal that Semgrep missed across three rule configurations.
- 🤖 **An AI coding agent evaluated across 3 controlled runs**, measuring how context, isolation and human approval change triage reliability.
- 🎓 **Cybersecurity Instructor at SQI College of ICT**, designing curricula and the labs my students learn on.

---

## 👨‍💻 About Me

- 🔐 Application Security focus: authentication, authorisation, session and API security.
- 📜 ISO/IEC 27001:2022 Information Security Management Systems (ISMS) Foundation certified
- 📘 CompTIA Security+ (in progress, target: 2027)
- 🌍 Open to national and international roles in AppSec, DevSecOps and security engineering.

---

## 🛠️ Tools & Proficiency

**Hands-on**: used in my projects or labs · **Working knowledge**: understood, with limited practical use · **Exploring**: currently learning

- **AppSec**: Hands-on: Burp Suite, Semgrep, jwt_tool · Working: OWASP ZAP, Postman, SonarQube, Dependency-Check · Exploring: Nuclei
- **DevSecOps**: Hands-on: Docker, GitHub Actions, Trivy, Gitleaks · Working: Syft, Grype · Exploring: Kubernetes (minikube), Kyverno, Checkov
- **AI & agents**: Hands-on: Claude Code (supervised AppSec triage) · Exploring: LangChain, LangGraph, Ollama, Hugging Face, Chroma, RAG
- **Infrastructure**: Hands-on: Linux, Python, Bash, Nmap, Wireshark · Working: Lynis, OpenSCAP · Exploring: Nessus, Qualys VMDR, Tanium, OpenVAS, Wazuh, Ansible

**Languages:** PHP · Python · JavaScript (Node.js/Express) · HTML5 · CSS3 · Shell · MySQL

**Frameworks & references:** OWASP Top 10 · OWASP API Security Top 10 · OWASP Top 10 for LLM Applications · OWASP WSTG · CIS Benchmarks · ISO/IEC 27001

---

## 🚀 Featured Projects

<details>
<summary><b>🔐 Application & Product Security</b></summary>
<br>

| Project | Status | What it shows |
|---|---|---|
| [JWT Security Lab](https://github.com/AlphaDevelopmental/JWT-security-lab) | ✅ Public | Broken vs. secure JWT handling in Express, with an attack walkthrough. |
| [Cookie Security CTF Lab](https://github.com/AlphaDevelopmental/cookies-CTF_lab) | ✅ Public | Six cookie vulnerabilities, with hashed flags and secure patterns. |
| [CORS & SOP Security Lab](https://github.com/AlphaDevelopmental/CORS-SOP-lab) | ✅ Public | Nine CORS misconfigurations, from origin reflection to Private Network Access. |
| [Broken Access Control Lab](https://github.com/AlphaDevelopmental/Broken-access-control_lab) | ✅ Public | IDOR, privilege escalation, JWT abuse and multi-tenant isolation failures. |
| CyberFloor OAuth/OIDC Lab | 🔒 Local only | Keycloak, React, a Node.js backend-for-frontend and a resource server. Covers PKCE, server-side tokens and automated tests. |

</details>

<details>
<summary><b>🐳 DevSecOps, Kubernetes & Cloud-Native</b></summary>
<br>

| Project | Status | What it shows |
|---|---|---|
| [DevSecOps Security Gate Pipeline](https://github.com/AlphaDevelopmental/devsecops-sast-sca-pipeline) | ✅ Public | Gitleaks, Semgrep and Trivy (SCA and image) as blocking gates, with SHA-pinned Actions and least-privilege tokens. |
| [AppSec CI Guardrails](https://github.com/AlphaDevelopmental/appsec-ci-guardrails) | ✅ Public | The same gates on a 5-route Flask app. Documents a SAST miss, and enforces branch protection with required PR review. |
| [Dockerized Security Lab](https://github.com/AlphaDevelopmental/security-lab) | ✅ Public | Containerised vulnerable web and API apps for controlled testing. |
| Kubernetes Security Gate Pipeline | 🚧 In development | Misconfigured manifests on minikube, scanned in CI and blocked by Kyverno admission policies. |

</details>

<details>
<summary><b>🤖 AI Engineering & Agentic Systems</b></summary>
<br>

| Project | Status | What it shows |
|---|---|---|
| [AppSec Triage Capstone](https://github.com/AlphaDevelopmental/appsec-triage-capstone) | ✅ Public | An AI coding agent triaging SAST findings against a policy, compared across 3 runs for accuracy, evidence quality and human-approval safeguards. |

</details>

<details>
<summary><b>🧰 Infrastructure, Automation & Research</b></summary>
<br>

| Project | Status | What it shows |
|---|---|---|
| [OSIRIS Intelligence Recon](https://github.com/AlphaDevelopmental/osiris-intelligence-recon) | ✅ Public | Python recon and threat intel that correlates DNS, certificate transparency, subdomain, IP and threat-feed data into reports. |
| AlphaDev Network Guardian | 🚧 In development | Working prototype combining Starlink gRPC diagnostics with latency, packet-loss, DNS and HTTPS checks, saved as timestamped JSON. Alerting and historical analytics are not built yet. |
| Ubuntu Enterprise System Hardening | 🚧 In development | Hardening manual, labs, checklists and validation scripts, being adapted and validated against Ubuntu 26.04 with CIS-aligned controls. |

</details>

🗺️ Roadmap (not yet built): Enterprise API Security Testing Lab · Kubernetes Hardening & Supply-Chain Lab · RAG Security Knowledge Assistant · AI/LLM & Agent Security Lab · Vulnerability Management Lab (discovery → scan → validate → prioritise → remediate → rescan → report) · Wazuh Monitoring & Incident Response Lab

### 🧪 Under Security Review

- [Mini Bank Application](https://github.com/AlphaDevelopmental/mini-bank): PHP 8.3+ banking app with admin approvals and login rate limiting. A full security review is in progress.

<details>
<summary><b>📂 More public repositories</b></summary>
<br>

**Security labs & teaching material**
- [Role-Based Access Control Lab](https://github.com/AlphaDevelopmental/Role-base-access-control): Node.js lab demonstrating an RBAC vulnerability.
- [HTTP Header CTF](https://github.com/AlphaDevelopmental/http-header-project): CTF teaching HTTP methods, headers and authentication.
- [Vulnerable Ticketing System](https://github.com/AlphaDevelopmental/Ticketing_System): intentionally vulnerable PHP app for testing practice.
- [HTML Injection Lab](https://github.com/AlphaDevelopmental/html_injection_vuln): types of HTML injection and how to prevent them.
- [XSS Basics Lab](https://github.com/AlphaDevelopmental/lab-sss-example): introductory cross-site scripting demonstration.
- [Password Cracking Lab](https://github.com/AlphaDevelopmental/password-cracking-lab): password security analysis with John the Ripper in an isolated VirtualBox lab.
- [PortSwigger Lab Breakdowns](https://github.com/AlphaDevelopmental/portswigger-security-labs): notes on PortSwigger access-control and authentication labs.

**Recon tooling**
- [Bug Bounty Dorking Tool](https://github.com/AlphaDevelopmental/bug-bounty-dorking-tool): Google dork generator with a web interface and practice labs.
- [Cyber Resolvers](https://github.com/AlphaDevelopmental/cyber_resolvers): subdomain enumeration and IP-to-hostname resolution.

**Cloud (Azure)**
- [Azure Free-Tier Setup](https://github.com/AlphaDevelopmental/azure-free-tier-setup) · [Azure VM ARM Template](https://github.com/AlphaDevelopmental/azure-vm-arm-template) (IaC) · [Azure Governance & RBAC](https://github.com/AlphaDevelopmental/azure-governance-rbac) · [Azure Cloud Governance](https://github.com/AlphaDevelopmental/azure-cloud-governance) · [Azure vs AWS Cost Comparison](https://github.com/AlphaDevelopmental/azure-vs-aws-cost-comparison)

**Teaching repositories**
- [SQI PHP & MySQL, September 2025 cohort](https://github.com/AlphaDevelopmental/SQI_PHP_2025_SEPT_COHORT) · [Lecture files](https://github.com/AlphaDevelopmental/lecture-dir)

</details>

---

## 📚 Currently Learning

Enterprise vulnerability management · Kubernetes and container security · Software supply-chain security · AI agents, RAG and LLM security · Python security automation

---

## 🤝 Let's Connect

🌐 [Website](https://alphadevelopmental.github.io) · 💼 [LinkedIn](https://www.linkedin.com/in/taiwomichealajani) · 🐙 [GitHub](https://github.com/AlphaDevelopmental)

**Build securely. Test continuously. Think like an attacker. Defend like an engineer.**
