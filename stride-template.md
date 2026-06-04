# STRIDE Threat Model

**System:** _______________  
**Date:** _______________  
**Participants:** _______________  
**Facilitator:** _______________  
**Version:** _______________

---

## 1. System Description

Brief description of the system being modeled. What does it do? Who uses it? What data does it handle?

```
[Describe the system here]
```

---

## 2. Scope & Boundaries

What is in scope for this threat model? What is explicitly out of scope?

**In scope:**
- 
- 

**Out of scope:**
- 
- 

---

## 3. Assets to Protect

What are we trying to protect? List data assets, services, and capabilities.

| Asset | Classification | Owner | Notes |
|---|---|---|---|
| | Confidential / Internal / Public | | |

---

## 4. Data Flow Diagram

Attach or embed the DFD here. At minimum, identify:

- **Processes** — anything that transforms data
- **Data stores** — databases, caches, file systems, queues
- **External entities** — users, external services, IoT devices
- **Data flows** — how data moves between components
- **Trust boundaries** — where trust level changes (e.g., internet → internal network)

```
[Attach DFD or describe key data flows]
```

**Trust boundaries identified:**
1. 
2. 

---

## 5. Threat Analysis

For each trust boundary crossing and data flow, apply STRIDE.

---

### 5.1 Spoofing

*Can an attacker impersonate a user, service, or component?*

| # | Threat | Component/Flow | Likelihood | Impact | Severity | Mitigation | Status |
|---|---|---|---|---|---|---|---|
| S1 | | | H/M/L | H/M/L | H/M/L | | Open/Mitigated |
| S2 | | | | | | | |

**Common spoofing threats to consider:**
- Unauthenticated API endpoints
- Weak or missing service-to-service authentication
- JWT algorithm confusion (none/RS256/HS256 attacks)
- OAuth redirect URI manipulation
- DNS spoofing for internal services

---

### 5.2 Tampering

*Can an attacker modify data in transit or at rest?*

| # | Threat | Component/Flow | Likelihood | Impact | Severity | Mitigation | Status |
|---|---|---|---|---|---|---|---|
| T1 | | | H/M/L | H/M/L | H/M/L | | Open/Mitigated |
| T2 | | | | | | | |

**Common tampering threats to consider:**
- Missing request integrity validation (HMAC, signatures)
- Unencrypted data in transit (HTTP vs HTTPS)
- Mass assignment / parameter pollution
- SQL/NoSQL injection
- Path traversal
- IaC drift — runtime state diverges from declared state

---

### 5.3 Repudiation

*Can a user or service deny performing an action?*

| # | Threat | Component/Flow | Likelihood | Impact | Severity | Mitigation | Status |
|---|---|---|---|---|---|---|---|
| R1 | | | H/M/L | H/M/L | H/M/L | | Open/Mitigated |
| R2 | | | | | | | |

**Common repudiation threats to consider:**
- Missing or incomplete audit logging
- Logs that can be modified by the subject being logged
- No user attribution on shared service accounts
- Insufficient log retention

---

### 5.4 Information Disclosure

*Can sensitive data be exposed to unauthorized parties?*

| # | Threat | Component/Flow | Likelihood | Impact | Severity | Mitigation | Status |
|---|---|---|---|---|---|---|---|
| I1 | | | H/M/L | H/M/L | H/M/L | | Open/Mitigated |
| I2 | | | | | | | |

**Common information disclosure threats to consider:**
- Verbose error messages exposing stack traces or internal paths
- Sensitive data in logs (PII, credentials, tokens)
- Overly permissive API responses (returning more fields than needed)
- Insecure direct object references (IDOR)
- Secrets in environment variables, source code, or config files
- S3 bucket / storage misconfiguration

---

### 5.5 Denial of Service

*Can an attacker make the system unavailable?*

| # | Threat | Component/Flow | Likelihood | Impact | Severity | Mitigation | Status |
|---|---|---|---|---|---|---|---|
| D1 | | | H/M/L | H/M/L | H/M/L | | Open/Mitigated |
| D2 | | | | | | | |

**Common DoS threats to consider:**
- Unauthenticated endpoints without rate limiting
- Resource-intensive operations triggerable without authorization
- Large payload acceptance without size limits
- ReDoS (regex denial of service)
- Dependency on single points of failure (no retry, no circuit breaker)

---

### 5.6 Elevation of Privilege

*Can an attacker gain more access than they should have?*

| # | Threat | Component/Flow | Likelihood | Impact | Severity | Mitigation | Status |
|---|---|---|---|---|---|---|---|
| E1 | | | H/M/L | H/M/L | H/M/L | | Open/Mitigated |
| E2 | | | | | | | |

**Common EoP threats to consider:**
- Broken access control (BOLA/BFLA)
- Missing authorization checks on state-changing operations
- JWT claims not validated server-side
- SSRF leading to metadata service access (cloud credential theft)
- Container escape paths
- IAM role chaining / privilege escalation

---

## 6. Findings Summary

| Severity | Count | Examples |
|---|---|---|
| High | | |
| Medium | | |
| Low | | |
| **Total** | | |

---

## 7. Recommended Mitigations

Priority order based on severity and ease of implementation:

| Priority | Finding ID | Mitigation | Owner | Target Date |
|---|---|---|---|---|
| 1 | | | | |
| 2 | | | | |
| 3 | | | | |

---

## 8. Residual Risk

Threats that are accepted rather than mitigated, with justification:

| Threat ID | Reason Accepted | Accepted By | Review Date |
|---|---|---|---|
| | | | |

---

## 9. Review Schedule

This threat model should be reviewed when:
- [ ] Significant architecture changes are made
- [ ] New external integrations are added
- [ ] A security incident occurs affecting this system
- [ ] Annually (at minimum)

**Next review date:** _______________
