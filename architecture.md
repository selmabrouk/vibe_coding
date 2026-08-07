# architecture.md
## Architecture Definition

> One architecture document per application.

---

# System Overview

**Application**

<!-- Name -->

**Purpose**

<!-- One sentence -->

---

# Technology Stack

| Layer | Technology |
|--------|------------|
| IDE | VS Code |
| AI | Claude Code |
| Container | Docker |
| Source Control | GitHub |
| CI/CD | GitHub Actions or Cloud Build |
| Registry | Artifact Registry |
| Runtime | Cloud Run |
| Observability | OpenTelemetry + Grafana Cloud Free |

---

# Components

- Frontend
- Backend
- Database
- External APIs

---

# Architecture Rules

- Stateless services
- Configuration via environment variables
- HTTPS only
- Secrets never stored in code
- Least-privilege access
- Health endpoint required
- Structured logging required

---

# Resilience

- Timeouts
- Retries
- Circuit breaker (if applicable)
- Graceful degradation

---

# Security

- Authentication
- Authorization
- Secret Manager
- Dependency scanning

---

# Deployment

Developer
    ↓
GitHub
    ↓
CI/CD
    ↓
Artifact Registry
    ↓
Cloud Run

---

# Definition of Done

- [ ] Architecture reviewed
- [ ] Security constraints defined
- [ ] Observability defined
- [ ] Deployment path validated
