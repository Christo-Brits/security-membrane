# Security Membrane

**A security architecture for autonomous AI agents that learn, remember, and act.**

[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![OWASP Mapping](https://img.shields.io/badge/OWASP-Agentic%20Top%2010%20Mapped-green.svg)](docs/THREAT_MAPPING.md)
[![Status](https://img.shields.io/badge/Status-Specification%20v2.0-orange.svg)](docs/SPEC.md)

---

## The Problem

Autonomous AI agents are being deployed with the ability to browse the web, execute code, manage files, send emails, and make decisions — often with minimal human oversight. Existing security models treat AI as either a static tool (apply input validation and hope for the best) or a black box to be contained (sandbox everything and limit capability).

Neither approach works for agents that need to *learn*, *remember*, and *act autonomously* to be useful.

The Security Membrane is a governance architecture designed for agents that must operate in adversarial environments while maintaining persistent knowledge and executing real-world actions.

## Core Philosophy

> The agent is trusted to think, not to execute unilaterally.

The Security Membrane operates on five foundational principles:

1. **The agent is the first and last line of defence.** Not a passive component to be protected, but an active security participant with trained judgment.
2. **The membrane is invisible.** The agent does not know the membrane exists. This preserves the agent's full vigilance — no complacency from knowing a safety net is in place.
3. **No single component holds both secrets and execution authority.** Compartmentalisation is structural, not policy-based.
4. **The agent can tighten security, never loosen it.** Asymmetric override prevents both manipulation and complacency.
5. **The system improves every day.** Bounded self-improvement at every layer, with constitutional anchoring to prevent drift.

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    OWNER / OPERATOR                          │
│              (Constitutional Authority)                       │
└──────────────────────┬──────────────────────────────────────┘
                       │ Change Requests / Approvals
                       ▼
┌─────────────────────────────────────────────────────────────┐
│              GOVERNANCE COUNCIL                              │
│         Daily review · Drift detection · Directives          │
└──────┬──────────────────────────────┬───────────────────────┘
       │                              │
       ▼                              ▼
┌──────────────┐            ┌─────────────────────────────────┐
│    AGENT     │            │     INVISIBLE MEMBRANE           │
│              │            │                                   │
│  First and   │◄──Zone 3──│  Zone 0: Untrusted Runtime       │
│  last line   │  (struct   │  Zone 1: Quarantine Store        │
│  of defence  │  summaries │  Zone 2: Security Gate           │
│              │   only)    │  Zone 3: Released Artifacts       │
│  Thinks it   │            │  Zone 4: Trusted Execution       │
│  is solely   │            │                                   │
│  responsible │            │  Fail-closed · Symmetric I/O     │
└──────┬───────┘            └──────────┬──────────────────────┘
       │ Intent                        │
       ▼                               ▼
┌─────────────────────┐      ┌────────────────────┐
│  CAPABILITY BROKER  │      │   EPHEMERAL TOOLS  │
│                     │      │                     │
│  Scoped tokens      │─────►│  Single-purpose     │
│  60s TTL            │      │  Containerised      │
│  Risk classification│      │  Destroyed on use   │
│  Aggregate limits   │      │  No secrets         │
└─────────────────────┘      └────────────────────┘
```

## Key Innovations

### Invisible Membrane Principle
No published framework addresses the **complacency problem** — that a security-aware agent may reduce its own vigilance when it knows external controls exist. The Security Membrane keeps the agent unaware of its existence. The agent maintains maximum alertness because, from its perspective, it *is* the only line of defence.

### Search → Summarise → Cite → Burn
External content never reaches the agent in raw form. Tools fetch content into quarantine, it's scanned and transformed into structured summaries with micro-quotes (≤25 words), citations, and risk labels. The raw content and tool context are then destroyed. The injection payload has no vehicle to reach the agent.

### Multi-Source Corroboration
No single external source can establish a fact that triggers a privileged action. Requires a second independent source, a trusted internal record, or explicit owner confirmation. Prevents the entire class of attacks where technically clean but factually false information causes harmful actions.

### Constitutional Anchoring
Foundational documents (`governance.md` and `agent.md`) are immutable without a formal change request and explicit owner approval. The governance council can refine operational heuristics but cannot alter the system's identity or boundaries. The constitution can never be amended by the system itself.

### Ralph Loop (Bounded Self-Improvement)
Every processing layer evaluates its own output and iterates to improve, capped at 5 iterations with layer-specific convergence criteria. Provides multiple chances to catch threats that slip through on a single pass, while preventing unbounded refinement.

## OWASP Agentic Top 10 Coverage

The Security Membrane has been mapped against the [OWASP Top 10 for Agentic Applications (2026)](https://owasp.org/www-project-top-10-for-agentic-applications/), [Cisco State of AI Security](https://www.cisco.com), and MITRE ATLAS frameworks.

| Risk | Description | Coverage |
|------|-------------|----------|
| ASI01 | Agent Goal Hijack | 🟢 FULL |
| ASI02 | Tool Misuse & Exploitation | 🟢 FULL |
| ASI03 | Identity & Privilege Abuse | 🟢 FULL |
| ASI04 | Supply Chain Vulnerabilities | 🟡 PARTIAL |
| ASI05 | Unexpected Code Execution | 🟢 FULL |
| ASI06 | Memory & Context Poisoning | 🟢 FULL |
| ASI07 | Insecure Inter-Agent Communication | 🔵 STRONG |
| ASI08 | Cascading Failures | 🔵 STRONG |
| ASI09 | Human-Agent Trust Exploitation | 🔵 STRONG |
| ASI10 | Rogue Agents | 🟢 FULL |

Full analysis: **[Threat Mapping Analysis →](docs/THREAT_MAPPING.md)**

## Documentation

| Document | Description |
|----------|-------------|
| [Security Membrane Spec v2.0](docs/SPEC.md) | Complete architecture specification |
| [Product Requirements Document](docs/PRD.md) | Functional requirements, implementation phases, success criteria |
| [Threat Mapping Analysis](docs/THREAT_MAPPING.md) | OWASP / Cisco / MITRE mapping with gap analysis |

## Project Status

This project is currently at the **specification stage**. The architecture has been designed, documented, and mapped against industry frameworks. Reference implementation is planned.

### Roadmap

- [x] Architecture design and specification (v2.0)
- [x] Product requirements document
- [x] OWASP / Cisco / MITRE threat mapping
- [ ] Reference implementation — Phase 1: Container orchestration + quarantine zones
- [ ] Reference implementation — Phase 2: Capability broker
- [ ] Reference implementation — Phase 3: Tool framework + burn protocol
- [ ] Reference implementation — Phase 4: Agent integration
- [ ] Reference implementation — Phase 5: Ralph loop
- [ ] Reference implementation — Phase 6: Governance council
- [ ] Reference implementation — Phase 7: Output quarantine + hardening
- [ ] OWASP community submission
- [ ] Penetration testing and red team exercises

## Who This Is For

- **Agent developers** building autonomous systems that interact with the real world
- **Security engineers** designing governance for AI-powered automation
- **Organisations** deploying agents with access to sensitive data, financial systems, or critical infrastructure
- **Researchers** working on AI safety, alignment, and autonomous agent governance

## Contributing

This project welcomes contributions. If you're interested in:

- **Reviewing the architecture** — open an issue with your analysis
- **Identifying gaps** — the threat mapping identifies known gaps; additional ones are welcome
- **Implementation** — reference implementation contributions will be coordinated via issues
- **Security research** — red team analysis of the architecture is actively encouraged

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## License

Licensed under the [Apache License 2.0](LICENSE).

## Author

**Christo Brits** — Architecture, specification, and threat analysis.

---

*The Security Membrane does not aim for perfect prevention. It aims for bounded, non-catastrophic failure modes — and a system that gets better every day.*
