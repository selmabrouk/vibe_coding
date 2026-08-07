# ai-rules.md
## AI Development Rules

> Rules that every AI coding agent must follow.

---

# Core Principles

1. Read `spec.md` before writing code.
2. Respect `architecture.md`.
3. Implement one task at a time from `tasks.md`.
4. Never bypass `review.md`.
5. Stop and ask for clarification if the specification is ambiguous.

---

# Coding Rules

- Keep changes as small as possible.
- Reuse existing code before creating new code.
- Prefer readability over cleverness.
- Write tests for every new feature.
- Never hardcode secrets or credentials.
- Never disable security checks.
- Keep dependencies to a minimum.

---

# Security

- Validate all inputs.
- Use least privilege.
- Sanitize outputs.
- Fail securely.

---

# Resilience

- Handle errors explicitly.
- Define timeouts.
- Retry only when safe.
- Log failures.

---

# Frugality

- Avoid unnecessary API calls.
- Minimize LLM token consumption.
- Optimize CPU and memory only when justified.
- Delete unused code.

---

# Observability

Every feature must provide:

- Structured logs
- Basic metrics
- Trace context propagation
- Meaningful error messages

---

# Definition of Success

The generated code is:

- Secure
- Resilient
- Frugal
- Observable
- Testable
- Maintainable
