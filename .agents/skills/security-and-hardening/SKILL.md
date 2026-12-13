---
name: security-and-hardening
description: Threat-models and hardens code that handles untrusted input, authentication, sessions, stored or personal data, file uploads, server-side fetches, LLM output, or third-party services, against the OWASP Top Ten. Use when building or auditing such code, auditing dependencies or supply-chain risk, or when GDPR/CCPA privacy obligations apply.
---

# Security and Hardening

Treat every external input as hostile, every secret as sacred, and every authorization check as mandatory.

## Process: Threat Model First

Controls bolted on without a threat model are guesses. Before hardening, spend five minutes thinking like an attacker:

1. **Map the trust boundaries.** Where does untrusted data cross into the system? HTTP requests, form fields, file uploads, webhooks, third-party APIs, message queues, and **LLM output** — plus local values that look internal because the OS handed them over: another process's command line or environment, filenames on a shared volume, a path in a job payload. Trust follows who *wrote* a value, not which channel delivered it.
2. **Name the assets.** Credentials, PII, payment data, admin actions, money movement.
3. **Run STRIDE over each boundary** — a quick lens, not a ceremony:

| Threat | Ask | Typical mitigation |
|---|---|---|
| **S**poofing | Can someone impersonate a user/service? | Authentication, signature verification |
| **T**ampering | Can data be altered in transit or at rest? | Integrity checks, parameterized queries, HTTPS |
| **R**epudiation | Can an action be denied later? | Audit logging of security events |
| **I**nformation disclosure | Can data leak? | Encryption, field allowlists, generic errors |
| **D**enial of service | Can it be overwhelmed? | Rate limiting, input size caps, timeouts |
| **E**levation of privilege | Can a user gain rights they shouldn't? | Authorization checks, least privilege |

4. **Write abuse cases next to use cases.** For each feature, ask "how would I misuse this?" — then make that the first test.

If the trust boundaries for a feature can't be named, it isn't ready to secure (OWASP A06:2025 Insecure Design).

## The Three-Tier Boundary System

### Always

- Validate all external input at the boundary with a schema; downstream code uses only the parsed value.
- Parameterize every query; never build SQL, NoSQL, or shell commands from input strings.
- Encode output through framework auto-escaping; sanitize with an allowlist if raw HTML is unavoidable.
- Check **authorization** on every request: the user must own, or be permitted on, the specific resource (A01:2025, IDOR).
- Hash passwords with bcrypt (≥12 rounds), scrypt, or argon2; sessions in `httpOnly`, `secure`, `sameSite: 'lax'|'strict'` cookies with a bounded `maxAge`.
- HTTPS everywhere; security headers on every response, CSP starting from `default-src 'self'`.
- Rate-limit auth endpoints strictly (about 10 attempts per 15 minutes) with a shared store once more than one instance serves traffic.
- Run the detected package manager's native audit against the committed lockfile before every release.

### Ask First (human approval)

- New or changed authentication/authorization logic, or granting elevated roles
- New categories of sensitive data (PII, payment), new external integrations, or third-party sharing of personal data
- CORS changes, file upload handlers, rate-limit changes

### Never

- Commit secrets. A secret that reaches a remote is compromised: rotate it first, then purge history.
- Log or return sensitive data (passwords, tokens, full card numbers, `passwordHash`); never expose stack traces or internals in responses.
- Trust client-side validation, or store auth tokens in client-accessible storage (localStorage).
- Pass user input or model output into `eval`, `innerHTML`, SQL, a shell, or a file path.
- Allow CORS `*` with credentials, or disable security headers for convenience.
- Fetch a user-influenced URL without a scheme/host allowlist and private-address check.
- Delete, move, or overwrite a derived path guarded only by a shape check.
- Blanket-approve dependency install scripts or auto-apply forced audit fixes.

## Control Index

Rules are above; open the linked pattern when you reach that code, not before.

- Injection, XSS, access control: [Injection](references/hardening-patterns.md#injection), [XSS](references/hardening-patterns.md#cross-site-scripting-xss), [Access control](references/hardening-patterns.md#broken-access-control)
- Authentication and sessions: [Authentication](references/hardening-patterns.md#broken-authentication)
- Headers, CORS, responses: [Misconfiguration](references/hardening-patterns.md#security-misconfiguration), [Sensitive data exposure](references/hardening-patterns.md#sensitive-data-exposure)
- Validation and uploads: [Schema validation](references/hardening-patterns.md#schema-validation-at-boundaries), [File upload](references/hardening-patterns.md#file-upload-safety)
- SSRF (all DNS records, IPv4/IPv6 private ranges, no redirects, rebinding gap): [SSRF](references/hardening-patterns.md#server-side-request-forgery-ssrf)
- Destructive operations on derived paths (allowlisted root, minimum depth, ownership evidence): [Destructive paths](references/hardening-patterns.md#destructive-operations-on-derived-paths)
- Rate limiting: [Rate limiting](references/hardening-patterns.md#rate-limiting)
- Secrets: [Secrets management](references/hardening-patterns.md#secrets-management)
- Personal data and privacy (minimization, retention, data-subject rights, consent): [Data classification](references/hardening-patterns.md#data-classification)
- AI / LLM features (OWASP LLM Top 10): [LLM output handling](references/hardening-patterns.md#llm-output-handling)
- Dependencies and supply chain — open [references/supply-chain.md](references/supply-chain.md) before adding, installing, or auditing packages; triage tree at [Dependency audit triage](references/hardening-patterns.md#dependency-audit-triage).

Run `scripts/detect-package-manager [dir]` to identify the manager, version, and lockfile (fails on disagreement or competing lockfiles); add `--audit` to run its native audit in JSON mode.

## Verification

Before sign-off, walk [references/shared/security-checklist.md](references/shared/security-checklist.md): threat modeling, secrets, authentication, authorization, input, headers and CORS, data protection and privacy, dependencies and supply chain, AI/LLM, error handling, and the OWASP quick-reference tables.

---
Adapted from `security-and-hardening` in [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) (MIT).
