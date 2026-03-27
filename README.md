# OWASP Juice Shop — Hardened

This is a specialized fork of the OWASP Juice Shop. Unlike the original, which serves as a hacking playground, this repository serves as a **showcase for vulnerability remediation and secure coding.**

## 🎯 Portfolio Objectives
- **Manual Remediation:** Implementing code-level fixes for the OWASP Top 10.
- **Defense in Depth:** Deploying architecture-level protections (CSP, Security Headers, JWT Hardening).
- **Automation (Shift Left):** Writing custom static analysis (Semgrep) rules to prevent bug regression.

## 📊 Security Posture Dashboard
| Category | Status | Vulnerabilities Fixed | Automated Rules |
| :--- | :--- | :--- | :--- |
| **A01: Broken Access Control** | 🔴 Vulnerable | 0 / 5 | 1 Semgrep Rule |
| **A03: Injection (SQL/XSS)** | 🔴 Vulnerable | 0 / 4 | 3 Semgrep Rules |
| **A05: Security Misconfig** | 🔴 Vulnerable | 0 / 3 | CSP Implemented |
| **API / BOLA Security** | 🔴 Vulnerable | 0 / 3 | 1 Custom Logic Check |

Statuses: 🔴 Vulnerable, 🟠 In Progress, 🟡 Testing, 🟢 Hardened

## 📂 Project Structure
- `/docs/remediations`: Detailed security audit reports for every fix.
- `/.github/workflows`: CI/CD pipeline integrating security linting.
- `/security/rules`: Custom Semgrep YAML rules developed for this project.

## 🚀 How to Navigate
1. **The Issues Tab:** Check the [Issues Tab](https://github.com/gkennedy87/juice-shop/issues) to see how I triage and document vulnerabilities.
2. **The Remediation Directory:** Visit the [Remediation Directory](./docs/remediations) for deep-dives into the "How" and "Why" of each fix.
3. **The Security Rules:** Explore `security/rules/` to see the static analysis checks I've built for CI/CD integration.