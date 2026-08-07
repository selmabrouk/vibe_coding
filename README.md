# SRF-SDLC
## Secure • Resilient • Frugal AI Software Development Lifecycle

> **A lightweight AI-native SDLC for building production-ready applications with Claude Code.**

Version: **0.1**

---

# Vision

SRF-SDLC is a lightweight Software Development Lifecycle designed for AI-assisted development.

It combines:

- AI-assisted coding
- Security by Design
- Resilience by Design
- Frugality by Design
- Observability by Design

The objective is simple:

> **Deliver production-ready software as fast as possible without sacrificing quality.**

---

# Principles

- **Specification First** — No code before a validated specification.
- **Secure by Design** — Security is implemented from day one.
- **Resilient by Design** — Every service must expect failure.
- **Frugal by Design** — Infrastructure, cloud costs and AI token usage are limited resources.
- **Human Validation** — AI generates, humans approve.

---

# Reference Architecture

```text
VS Code
   │
Claude Code
   │
Docker
   │
GitHub
   │
GitHub Actions or Cloud Build
   │
Artifact Registry
   │
Cloud Run
   │
OpenTelemetry
   │
Grafana Cloud Free
```

---

# Development Flow

```text
Idea
 ↓
Specification
 ↓
Architecture
 ↓
Development
 ↓
Review
 ↓
Tests
 ↓
Build
 ↓
Deploy
 ↓
Observe
```

---

# Project Artifacts

- spec.md
- architecture.md
- tasks.md
- review.md

---

# Quality Gates

| Gate | Validation |
|-------|------------|
| G1 | Specification approved |
| G2 | Build successful |
| G3 | Tests successful |
| G4 | Human review completed |
| G5 | Production deployment |

---

# Observability

- Cloud Logging
- Cloud Monitoring
- OpenTelemetry
- Grafana Cloud Free

---

# Motto

> **Simple. Secure. Observable. Production Ready.**
