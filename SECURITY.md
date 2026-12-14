# Security Policy

## 🛡️ Our Commitment to Security
**Aegis Protocol** is designed to protect CCTV networks, surveillance infrastructure, and public safety. Because security is our core mission, we take all potential vulnerabilities in our codebase seriously and welcome responsible disclosures from independent security researchers and the open-source community.

---

## 📦 Supported Versions
Only the latest version on the `main` branch and actively maintained releases receive security patches:

| Version | Supported          |
| ------- | ------------------ |
| v0.1.x (Current Development) | :white_check_mark: |
| Older commits / forks | :x:                |

---

## 🚨 Reporting a Vulnerability (Private Disclosure)
**Please DO NOT report security vulnerabilities through public GitHub Issues, Pull Requests, or public social media channels.** Publicly posting an unpatched flaw puts active CCTV deployments at risk.

Instead, please report vulnerabilities privately using one of the following methods:

1. **GitHub Private Vulnerability Reporting (Preferred):**
   * Go to the **[Security](../../security/advisories)** tab of this repository.
   * Click **"Report a vulnerability"** to open a private, encrypted advisory directly with the maintainers.
2. **Direct Email:**
   * Send an email to **`[makenigeriawork222@gmail.com]`** with the subject line: `[SECURITY] Aegis Protocol Vulnerability Report`.

### What to Include in Your Report
To help us reproduce and fix the issue quickly, please include:
* A clear description of the vulnerability and its potential impact (e.g., stream interception, authentication bypass, buffer overflow).
* Step-by-step instructions or a proof-of-concept (PoC) script to reproduce the issue locally.
* The specific file(s), commit hash, or module affected.
* Any suggested remediation or patch if you have one.

---

## ⏱️ Response & Disclosure Timeline
* **Acknowledgment:** We will acknowledge receipt of your report within **48 hours**.
* **Assessment & Fix:** We aim to validate the issue and develop a patch within **7 to 14 days**, depending on complexity.
* **Public Credit:** Once a fix is released, we will publish a security advisory and—with your permission—credit you in our release notes and `CONTRIBUTORS.md` Hall of Fame.

---

## ⚖️ Safe Harbor & Ethical Testing Rules
We support good-faith security research conducted on **your own local test environment** (suc
h as our Docker RTSP simulator). 

* **Authorized Testing Only:** Never test vulnerabilities against live third-party cameras, public infrastructure, or networks you do not own or have explicit written authorization to audit.
* Researchers who follow this policy in good faith will be recognized as valued contributors to Aegis Protoco
