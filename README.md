# threat-modeling-templates

Practical threat modeling templates and secure design review frameworks built from real-world AppSec work. Used in STRIDE threat modeling sessions for APIs, cloud services, OT resources, and data transfer solutions.

These are working documents — not theoretical frameworks. They reflect how threat modeling actually gets done when you're embedded with engineering teams.

---

## Contents

| File | What It Is |
|---|---|
| [stride-template.md](stride-template.md) | Full STRIDE threat modeling template for APIs and cloud services |
| [api-security-review.md](api-security-review.md) | API security review checklist — authentication, authorization, input validation, rate limiting |
| [secure-design-review.md](secure-design-review.md) | Secure design review framework for new features and architecture changes |
| [ai-ml-threat-model.md](ai-ml-threat-model.md) | Threat modeling template specific to AI/ML systems — prompt injection, data poisoning, model extraction |
| [data-flow-template.md](data-flow-template.md) | Data flow diagram template and data classification guide |

---

## How I Use These

**Before the session:**
1. Get the architecture diagram or design doc from the engineering team
2. Fill in the system description and data flow sections
3. Identify trust boundaries from the diagram

**During the session:**
Walk through each STRIDE category with the team. The goal is to generate threats collaboratively — not to produce a perfect document alone. Engineers know their system better than anyone.

**After the session:**
Convert findings to tickets with severity ratings and assigned owners. Track to closure.

---

## STRIDE Quick Reference

| Threat | Property Violated | Example |
|---|---|---|
| **S**poofing | Authentication | Attacker impersonates a trusted service |
| **T**ampering | Integrity | Attacker modifies data in transit or at rest |
| **R**epudiation | Non-repudiation | User denies performing an action, no audit log |
| **I**nformation Disclosure | Confidentiality | Sensitive data exposed in error messages or logs |
| **D**enial of Service | Availability | Resource exhaustion via unauthenticated endpoint |
| **E**levation of Privilege | Authorization | Low-privilege user accesses admin functionality |
