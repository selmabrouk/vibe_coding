# security-tests-v2.md
# SRF-SDLC Security Verification Standard (Enterprise)

> Baseline: **OWASP ASVS Level 2** + NIST SSDF + SLSA + SBOM.
>
> **No release if any mandatory control fails.**

---

# Security Gates

| Gate | Blocking |
|------|----------|
| SG1 | Threat Model approved |
| SG2 | Architecture review completed |
| SG3 | Secrets scan = 0 findings |
| SG4 | SAST = no Critical / High |
| SG5 | Dependency scan = no Critical |
| SG6 | SBOM generated |
| SG7 | Container scan passed |
| SG8 | DAST passed |
| SG9 | Human security review approved |

---

# ASVS Level 2

## V1 Architecture

- [ ] Architecture documented
- [ ] Trust boundaries identified
- [ ] Threat model (STRIDE) completed
- [ ] Data classification completed

## V2 Authentication

- [ ] MFA where applicable
- [ ] Strong password policy
- [ ] Password hashing (Argon2id/bcrypt)
- [ ] Secure recovery flow

## V3 Session Management

- [ ] Secure cookies
- [ ] CSRF protection
- [ ] Session timeout
- [ ] Session invalidation

## V4 Access Control

- [ ] Least privilege
- [ ] Server-side authorization
- [ ] IDOR tests
- [ ] Privilege escalation tests

## V5 Validation

- [ ] SQL Injection
- [ ] NoSQL Injection
- [ ] Command Injection
- [ ] XSS
- [ ] SSRF
- [ ] Path Traversal

## V6 Cryptography

- [ ] TLS 1.2+
- [ ] Approved algorithms
- [ ] Keys rotated
- [ ] Secrets in Secret Manager

## V7 Logging

- [ ] Security events logged
- [ ] Audit trail
- [ ] No sensitive data in logs

## V8 Data Protection

- [ ] Encryption at rest
- [ ] Encryption in transit
- [ ] PII protected

## V9 Communications

- [ ] HTTPS only
- [ ] HSTS
- [ ] Certificate validation

## V10 Malicious Code

- [ ] Malware scan
- [ ] Dependency scan
- [ ] License review

## V11 Business Logic

- [ ] Abuse cases tested
- [ ] Rate limiting verified

## V12 Files

- [ ] Upload validation
- [ ] MIME validation
- [ ] Virus scan

## V13 APIs

- [ ] OpenAPI validated
- [ ] Auth required
- [ ] Input validation

## V14 Configuration

- [ ] Secure defaults
- [ ] Debug disabled
- [ ] CSP configured

## V15 Supply Chain

- [ ] SBOM (CycloneDX/SPDX)
- [ ] Provenance (SLSA)
- [ ] Signed artifacts
- [ ] Immutable build

---

# Required Toolchain

| Control | Recommended Tool |
|---------|------------------|
| Secrets | Gitleaks |
| SAST | Semgrep + CodeQL |
| Dependencies | OSV-Scanner / Trivy |
| Containers | Trivy |
| SBOM | Syft |
| Provenance | SLSA Generator |
| DAST | OWASP ZAP |
| IaC | Checkov |

---

# Release Policy

A release is blocked if:

- Any Critical vulnerability exists.
- Any High vulnerability is unmitigated.
- Secrets are detected.
- SBOM is missing.
- Container scan fails.
- Security review is not approved.

Status:

- [ ] APPROVED
- [ ] REJECTED
