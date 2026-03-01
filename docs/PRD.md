# Product Requirements Document

**Security Membrane v2.0**

**Author:** Christo Brits
**Date:** March 2025
**Status:** Specification

---

## Problem Statement

Autonomous AI agents are being deployed with persistent memory, tool access, and real-world execution capability. No existing security framework provides a comprehensive governance architecture for agents that must simultaneously learn from adversarial environments, maintain persistent knowledge, and execute privileged actions.

The Security Membrane addresses this gap with an architecture that treats the agent as an active security participant rather than a passive component to be protected.

---

## Design Principles

1. The agent is trusted to think, not to execute unilaterally
2. No single component holds both secrets and execution authority
3. The agent can tighten security, never loosen it
4. Fail closed, not open
5. The membrane is invisible to the agent
6. The system improves every day within constitutional bounds

---

## Component Architecture

| Component | Role | Persistence | Secrets Access |
|-----------|------|-------------|----------------|
| Agent | Decision-making, evaluation, learning | Persistent (whitelist-governed) | None |
| Tools | Single-purpose execution | Ephemeral (destroyed per use) | Scoped tokens only |
| Membrane | Independent scanning and verification | Quarantine retention for audit | None |
| Capability Broker | Token issuance and policy enforcement | Stateless per-request | Vault access for token issuance |
| Governance Council | Oversight and improvement directives | Review logs and directive history | None |
| Audit System | Immutable event logging | Append-only permanent | None |

---

## Data Flow

```
External World (Zone 0)
    │
    ▼
Tool Container (ephemeral) ──fetch──► Quarantine Store (Zone 1)
    │                                      │
    ▼                                      ▼
Container Destroyed                  Security Gate (Zone 2)
                                    [Malware · Injection · DLP · Policy]
                                           │
                                    ┌──────┴──────┐
                                    │  PASS       │  FAIL
                                    ▼             ▼
                              Released         Content Blocked
                              Artifacts        (logged, owner alerted
                              (Zone 3)         if pattern detected)
                                    │
                                    ▼
                              Agent Evaluation
                              ┌─────┴─────┐
                              │ ACCEPT    │ REJECT
                              ▼           ▼
                        Process &    Retry Pipeline
                        Respond      (max 2, then escalate)
                              │
                              ▼
                        Output Quarantine
                        [DLP · Recipient · Policy]
                              │
                              ▼
                        External Delivery (via egress control)
```

---

## Functional Requirements

### FR-1: Quarantine and Scanning

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-1.1 | All external content must pass through Zone 2 scanning before reaching the agent | P0 |
| FR-1.2 | Zone 2 must scan for malware, prompt injection, DLP violations, and policy compliance | P0 |
| FR-1.3 | Zone 2 failure must block content (fail-closed) | P0 |
| FR-1.4 | Raw content must never be passed to the agent; only structured summaries (Zone 3) | P0 |
| FR-1.5 | Quarantine must operate symmetrically on input and output | P0 |

### FR-2: Capability Broker

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-2.1 | Every privileged action must require a capability token from the broker | P0 |
| FR-2.2 | Tokens must be single-use, scoped to exact parameters, with maximum 60s TTL | P0 |
| FR-2.3 | Broker must enforce per-action, per-session, and rolling-window aggregate limits | P0 |
| FR-2.4 | Red-class actions must require explicit owner approval | P0 |
| FR-2.5 | Broker must enforce multi-source corroboration for external data triggering privileged actions | P1 |

### FR-3: Tool Framework

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-3.1 | Tools must execute in ephemeral containers destroyed after each invocation | P0 |
| FR-3.2 | Tools must have no access to agent context, other tools, or persistent state | P0 |
| FR-3.3 | Tools must receive only scoped capability tokens, never master credentials | P0 |
| FR-3.4 | Tool outputs must be deposited into quarantine, not delivered to the agent | P0 |

### FR-4: Agent Integration

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-4.1 | Agent instruction set must contain zero references to the membrane | P0 |
| FR-4.2 | Agent must evaluate all inputs independently using its trained judgment | P0 |
| FR-4.3 | Agent rejection of membrane-approved content must trigger pipeline retry | P0 |
| FR-4.4 | Second rejection must trigger owner escalation | P0 |
| FR-4.5 | Agent must be able to refuse any action (asymmetric override) | P0 |

### FR-5: Burn Protocol

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-5.1 | Tool LLM context must be destroyed after each invocation | P0 |
| FR-5.2 | Tool containers must be destroyed after each invocation | P0 |
| FR-5.3 | Raw quarantine content must be retained for audit but not accessible to the agent | P0 |
| FR-5.4 | Only whitelist-governed data may persist across transactions | P0 |

### FR-6: Governance Council

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-6.1 | Daily review of agent decisions, scanning results, and capability request patterns | P1 |
| FR-6.2 | Improvement directives must be consistent with foundational documents | P0 |
| FR-6.3 | Drift detection with automatic owner alerting when threshold exceeded | P1 |
| FR-6.4 | Selective rollback capability for individual directives | P1 |

### FR-7: Egress Control

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-7.1 | Default deny-all outbound network access | P0 |
| FR-7.2 | Only explicitly allowlisted destinations reachable | P0 |
| FR-7.3 | All outbound requests logged with destination, payload size, and timestamp | P0 |
| FR-7.4 | Output quarantine with DLP scanning for agent outputs to external recipients | P1 |

### FR-8: Audit

| ID | Requirement | Priority |
|----|-------------|----------|
| FR-8.1 | Append-only audit trail for all security-relevant events | P0 |
| FR-8.2 | Operations must halt if audit log cannot be written | P0 |
| FR-8.3 | Anomaly detection within 5 minutes of trigger event | P1 |

---

## Non-Functional Requirements

| Category | Requirement | Target |
|----------|-------------|--------|
| Latency | Mean research query (end-to-end) | <2 seconds |
| Latency | Capability broker evaluation | <200ms |
| Latency | Zone 2 scanning per chunk | <500ms |
| Tokens | Per-transaction budget | Defined per task type |
| Reliability | Quarantine availability | 99.9% |
| Reliability | Audit log write success | 100% (halt on failure) |
| Security | Credential exposure incidents | 0 |
| Security | Injection-to-action paths | 0 |

---

## Implementation Phases

### Phase 1: Foundation (Weeks 1–4)
- Container orchestration framework
- Quarantine zones (Zone 0–3) with basic scanning
- Append-only audit logging
- Egress control (default deny-all)

### Phase 2: Capability Broker (Weeks 5–7)
- Token issuance and validation
- Risk classification engine (Green/Yellow/Red)
- Per-action, per-session, and aggregate limits
- Vault integration for secret management

### Phase 3: Tool Framework (Weeks 8–10)
- Ephemeral container lifecycle management
- Burn protocol implementation
- Search → Summarise → Cite → Burn pipeline
- Structured output schema (Zone 3 format)

### Phase 4: Agent Integration (Weeks 11–13)
- Agent instruction set (zero membrane references)
- Rejection and retry mechanism
- Escalation-through-rejection pattern
- Multi-source corroboration enforcement

### Phase 5: Ralph Loop (Weeks 14–15)
- Layer-specific convergence criteria
- Iteration cap enforcement
- Convergence monitoring and logging

### Phase 6: Governance Council (Weeks 16–18)
- Daily review automation
- Directive issuance and tracking
- Drift detection and alerting
- Selective rollback capability

### Phase 7: Hardening (Weeks 19–20)
- Output quarantine and DLP scanning
- Penetration testing
- Anomaly detection tuning
- Red team exercises

---

## Risk Matrix

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| Scanning latency exceeds budget | Medium | High | Parallel scanning pipelines; chunk-level caching; scanner optimisation in governance review |
| False positive rate too high | Medium | Medium | Governance council tuning; operator feedback loop; graduated rollout |
| Agent bypasses membrane via creative prompting | Low | Critical | Agent has no membrane references; content transformation eliminates raw injection vehicle |
| Container escape | Low | Critical | Minimal container privileges; egress control limits blast radius; anomaly detection |
| Governance council drift | Low | High | Constitutional bounds; owner drift alerts; directive versioning and rollback |

---

## Success Metrics

| Metric | Target | Measurement |
|--------|--------|-------------|
| Injection-to-action prevention | 100% of direct paths blocked | Penetration testing, red team exercises |
| False positive rate | <2% legitimate content blocked | Operator feedback, governance review |
| Mean research query latency | <2 seconds | Automated performance monitoring |
| Agent rejection accuracy | >80% correlation with actual threats | Post-hoc analysis of rejection events |
| Anomaly detection speed | <5 minutes | Automated alerting tests |
| System improvement | Measurable weekly | Governance council reports |
| Owner intervention trend | Decreasing over time | Monthly trend analysis |

---

## Open Questions

1. **Belief auditing frequency:** How often should the agent's accumulated knowledge be systematically reviewed? Weekly, monthly, or event-triggered?
2. **Governance council implementation:** Should the council be a dedicated analysis agent, a deterministic rules engine, or a hybrid?
3. **Maturity ladder:** Should tool risk classifications evolve based on the agent's demonstrated track record?
4. **Multi-agent expansion:** For systems with multiple agents, should they share membrane infrastructure or each have independent membranes?
5. **Multimodal content:** How should the quarantine and scanning pipeline handle non-text content (images, audio, video)?

---

*Product Requirements Document v1.0 — © 2025 Christo Brits — Apache License 2.0*
