# Security Membrane Specification v2.0

**Author:** Christo Brits
**Date:** March 2025
**Status:** Specification
**Classification:** Open Source — Apache 2.0

---

## Table of Contents

1. [Philosophy and Design Principles](#1-philosophy-and-design-principles)
2. [Immutable Foundation](#2-immutable-foundation)
3. [The Agent](#3-the-agent)
4. [Ephemeral Tools](#4-ephemeral-tools)
5. [The Invisible Membrane](#5-the-invisible-membrane)
6. [Capability Broker](#6-capability-broker)
7. [Search → Summarise → Cite → Burn](#7-search--summarise--cite--burn)
8. [Ralph Loop — Bounded Self-Improvement](#8-ralph-loop--bounded-self-improvement)
9. [Escalation and Disagreement](#9-escalation-and-disagreement)
10. [Governance Council](#10-governance-council)
11. [Egress Control](#11-egress-control)
12. [Memory Model](#12-memory-model)
13. [Audit and Observability](#13-audit-and-observability)
14. [Zero Plagiarism Protocol](#14-zero-plagiarism-protocol)
15. [Chunking and Content Handling](#15-chunking-and-content-handling)
16. [Token and Latency Budgets](#16-token-and-latency-budgets)
17. [Credential and Secret Management](#17-credential-and-secret-management)
18. [Success Criteria](#18-success-criteria)

---

## 1. Philosophy and Design Principles

The Security Membrane exists to solve a fundamental problem: how do you give an autonomous AI agent the freedom to learn, remember, and act in the real world — while preventing it from being manipulated into causing harm?

Traditional approaches either cripple the agent's usefulness (sandbox everything) or leave it vulnerable (trust the model and add input validation). The Security Membrane takes a different approach.

### Core Principles

**The agent is trusted to think, not to execute unilaterally.** The agent's judgment is a critical security asset, not a liability to be contained. But thinking and doing are separated by mechanical controls that the agent cannot bypass.

**No single component holds both secrets and execution authority.** Compartmentalisation is structural. The agent understands intent but holds no credentials. Tools hold credentials (via scoped tokens) but have no understanding. The broker connects them but executes nothing directly.

**The agent can tighten security, never loosen it.** The agent can refuse an action the membrane approves. The agent cannot approve an action the membrane refuses. This asymmetric override prevents both manipulation (agent tricked into loosening controls) and complacency (agent relying on membrane to catch everything).

**Fail closed, not open.** If the quarantine scanner fails, content is blocked — not passed through with a warning. If the capability broker cannot evaluate a request, it is denied. If the audit log cannot write, operations halt. There is no degraded security mode.

**The membrane is invisible to the agent.** The agent does not know the membrane exists. It operates as if it is the sole line of defence. This preserves the agent's maximum vigilance and prevents the complacency that comes from knowing a safety net exists. This is a novel architectural principle not described in any published security framework.

**The system improves every day.** Every component includes bounded self-improvement cycles, and a governance council reviews system behaviour daily. But improvement is constitutional — it operates within immutable boundaries that can only be changed by explicit human authorisation.

---

## 2. Immutable Foundation

Two foundational documents define the system's identity and boundaries:

### governance.md
Defines system-wide security policies, risk classifications, escalation procedures, and operational boundaries. This is the constitution of the Security Membrane.

### agent.md
Defines the agent's identity, purpose, behavioural constraints, and ethical boundaries. This is the agent's character — what it is, what it does, and what it will never do.

### Immutability Guarantee
These documents cannot be modified by the agent, the governance council, or any automated process. Changes require:
1. A formal change request specifying what changes and why
2. Explicit owner approval
3. Versioned commit with audit trail

All operational refinements (heuristics, thresholds, allowlists, scanning rules) must remain consistent with these foundational documents. The governance council may tune operations but may never contradict the constitution.

---

## 3. The Agent

The agent is a persistent, learning entity. It accumulates knowledge across transactions (subject to whitelist governance), develops judgment through experience, and operates autonomously within defined boundaries.

### Security Role
The agent is the **first and last line of defence**:

- **First layer (inbound):** The agent evaluates all inputs against its trained judgment and the constraints defined in `agent.md`. It does not know that upstream scanning has already occurred. It applies its full critical thinking to every piece of information.
- **Last layer (outbound):** The agent evaluates the results of tool execution and membrane processing. If something does not meet its standards, it rejects and requests retry. The agent's judgment is the final check before any output reaches the user or external system.

### What the Agent Knows
- Its own identity and purpose (from `agent.md`)
- The policies and boundaries it must operate within (from `governance.md`)
- That it is responsible for the quality and safety of its outputs
- Accumulated knowledge from past transactions (whitelist-governed)

### What the Agent Does Not Know
- That a membrane exists
- That content has been pre-scanned before reaching it
- That a governance council reviews its decisions daily
- That its rejections trigger architectural escalation patterns

This asymmetry is intentional and critical. The agent maintains full vigilance because it believes it is solely responsible.

---

## 4. Ephemeral Tools

Tools are the agent's hands — disposable, single-purpose, containerised specialists that reach into adversarial environments, execute a single task, and are destroyed.

### Design Principles

**Single purpose.** Each tool does one thing. A web scraper scrapes. A file reader reads. A calculator calculates. No tool has multiple capabilities.

**Ephemeral.** The tool's container is created for each invocation and destroyed after use. There is no persistent state, no accumulated knowledge, no memory of past invocations.

**No secrets.** Tools never hold master credentials. They receive scoped, single-use capability tokens from the broker that expire in 60 seconds and authorise exactly one action.

**No direct agent access.** Tools cannot communicate with the agent. They deposit results into quarantine. The membrane processes quarantine contents. The agent receives structured output from the membrane.

**Sacrificial.** If a tool is compromised during its execution — by malicious web content, a poisoned API response, or a hostile file — the compromise dies with the container. Nothing persists.

### Tool Communication Flow
```
Agent Intent → Capability Broker → Scoped Token → Tool Container
Tool Container → Raw Output → Quarantine (Zone 1)
Quarantine → Scanning (Zone 2) → Structured Output (Zone 3) → Agent
Tool Container → Destroyed
```

Tools never communicate with each other. There is no tool-to-tool channel. All inter-tool coordination is managed by the agent through separate capability requests.

---

## 5. The Invisible Membrane

The membrane is the immune system — an independent verification layer that processes all content flowing between the agent and the outside world.

### Trust Zones

Content flows through five trust zones, each with increasing trust:

**Zone 0 — Untrusted Runtime:** The external world. Web pages, APIs, email, files. Everything here is assumed adversarial.

**Zone 1 — Quarantine Store:** Raw content deposited by tools. Stored but not yet analysed. Nothing in Zone 1 can reach Zone 3 without passing through Zone 2.

**Zone 2 — Security Gate:** The scanning layer. Performs:
- Malware and exploit detection
- Prompt injection heuristic analysis
- Data loss prevention (DLP) scanning
- Content policy evaluation
- Risk classification

**Zone 3 — Released Artifacts:** Content that has passed Zone 2 scanning and been transformed into structured format. Only Zone 3 content reaches the agent. Zone 3 content consists of:
- Paraphrased summaries (never raw original text)
- Key facts extracted as structured data
- Micro-quotes (≤25 words, with quotation marks and attribution)
- Citations (URL + content hash + retrieval date)
- Risk labels from Zone 2 scanning

**Zone 4 — Trusted Execution:** Where approved actions are executed via the capability broker. Only typed, structured operations reach Zone 4. No free-text execution.

### Fail-Closed Guarantee
If Zone 2 scanning fails for any reason — scanner crash, timeout, resource exhaustion — the content is **blocked**, not passed through. There is no "scanning unavailable, proceeding with caution" mode. Quarantine failure means full halt.

### Symmetric Operation
The membrane operates symmetrically on both input and output:
- **Inbound:** External content → quarantine → scan → structured summary → agent
- **Outbound:** Agent output → output quarantine → DLP scan → recipient validation → release

This ensures that both incoming attacks and outgoing data leaks are caught by the same architectural pattern.

---

## 6. Capability Broker

The capability broker is the gatekeeper between intent and execution. No privileged action occurs without broker evaluation and token issuance.

### How It Works

1. The agent (or orchestrator) submits a structured capability request specifying the exact action, target, and parameters
2. The broker evaluates the request against:
   - Risk classification of the action
   - Per-action limits (has this specific action been done too many times?)
   - Per-session limits (how many actions this session?)
   - Rolling-window aggregate limits (how much activity over the past hour/day?)
   - Policy rules from `governance.md`
3. If approved, the broker issues a scoped, single-use token with:
   - Exact action permitted
   - Exact parameters permitted
   - 60-second maximum TTL
   - Single-use enforcement (token invalidated after first use)
4. The tool executes using the token
5. The token expires or is invalidated

### Risk Classification

**Green:** Low-risk, auto-approved. Read-only operations, public data retrieval, calculations. Subject to aggregate rate limits.

**Yellow:** Medium-risk, auto-approved with constraints. File modifications, API calls with side effects, data writes. Subject to per-action, per-session, and aggregate limits.

**Red:** High-risk, requires manual owner approval. Financial transactions, credential operations, external communications, infrastructure changes. Always requires explicit human confirmation regardless of agent confidence.

### Multi-Source Corroboration

When external data is used to justify a privileged action, the broker enforces corroboration:
- A second independent source must confirm the key fact, OR
- A trusted internal record must validate it, OR
- The owner must explicitly confirm

This prevents attacks where technically clean but factually false information (e.g., a fabricated news article about a stock price) triggers harmful automated actions.

### Invariant
The orchestrator issues tokens, never keys. No tool ever holds master credentials. If a token is intercepted, its scope is limited to one action and it expires in under 60 seconds.

---

## 7. Search → Summarise → Cite → Burn

This is the complete lifecycle for external content retrieval — the most common interaction between the agent and the adversarial outside world.

### Step 1: Search
A tool is spawned in a disposable container to fetch external content. The tool has no context about the agent's goals beyond the specific search parameters provided via scoped token.

### Step 2: Summarise
The raw content enters quarantine (Zone 1), passes through scanning (Zone 2), and is transformed into structured output (Zone 3):
- **Paraphrased summary:** Original meaning preserved, original text replaced
- **Key facts:** Extracted as structured data fields
- **Micro-quotes:** Maximum 25 words, with quotation marks and source attribution
- **Citations:** URL + SHA-256 content hash + retrieval timestamp
- **Risk labels:** Any scanning findings attached as metadata

### Step 3: Cite
Every piece of information in the agent's output must be traceable to a specific source via citation. The citation includes a content hash, allowing verification that the source content has not changed since retrieval.

### Step 4: Burn
After structured output is released to Zone 3:
- The tool's LLM context is destroyed
- The tool's container is destroyed
- Raw content remains in quarantine for audit purposes only (not accessible to the agent)
- The agent receives only Zone 3 structured output

The injection payload's vehicle — the raw content — is destroyed before it can reach the agent. Even if an injection is sophisticated enough to survive summarisation, the agent's independent judgment provides a second layer of evaluation.

---

## 8. Ralph Loop — Bounded Self-Improvement

Every processing layer in the Security Membrane evaluates its own output and iterates to improve, subject to strict bounds.

### How It Works

1. A layer produces output
2. The layer evaluates its output against layer-specific quality criteria
3. If the output does not meet criteria, the layer iterates (up to maximum 5 iterations)
4. When criteria are met OR the iteration cap is reached, output is released

### Layer-Specific Convergence Criteria

**Tool layer:** Did the extraction capture all relevant information from the source? Is the structured output comprehensive?

**Quarantine layer:** Did scanning evaluate all threat vectors? Is the analysis thorough?

**Agent layer:** Is the decision stable? Would additional consideration change the assessment? Does the output meet the quality standards defined in `agent.md`?

### Iteration Cap
Maximum 5 iterations per layer per transaction. This prevents runaway processing loops where a layer continually finds minor improvements. The cap is a hard limit — if convergence is not reached in 5 iterations, the best output so far is released with a flag indicating the cap was reached.

### Distinction from Inter-Layer Retry
The Ralph loop is *intra-layer* self-improvement. When the agent rejects membrane-processed content and requests retry, that is *inter-layer* retry — the entire pipeline re-executes. These are separate mechanisms:
- Ralph loop: each layer improving its own work (capped at 5)
- Agent rejection retry: full pipeline re-execution (escalates to owner after 2 rejections)

---

## 9. Escalation and Disagreement

Disagreement between the agent and the membrane is a critical architectural signal, not a failure state.

### The Pattern

1. The membrane processes content and releases structured output (Zone 3)
2. The agent evaluates the output
3. If the agent's judgment says something is wrong, it rejects and requests retry
4. The full pipeline re-executes with the agent's feedback incorporated
5. If the agent rejects a second time, the system escalates to the owner

### Why This Matters

The agent does not know it is escalating. It simply knows it tried twice and the results don't pass its judgment. The escalation is an emergent architectural behaviour, not a coded instruction. This is more robust than programmed escalation thresholds because it relies on the agent's genuine assessment rather than arbitrary limits.

### What the Owner Receives

On escalation, the owner receives:
- The original query or task
- The membrane's processed output (what it tried to give the agent)
- The agent's rejection reasons (why it refused)
- A request for guidance

The owner can then: approve the content, modify the content, abort the task, or adjust policy.

### Asymmetric Override
- The agent **can** reject content the membrane approves → triggers retry/escalation
- The agent **cannot** approve content the membrane blocks → blocked content never reaches the agent
- The membrane **can** block content the agent might want → content is simply absent from the agent's context
- The membrane **cannot** force the agent to accept content → the agent's judgment is always the final gate

---

## 10. Governance Council

The governance council provides systematic oversight and continuous improvement within constitutional bounds.

### Function

The governance council performs daily review of:
- Agent decision logs
- Membrane scanning results
- Capability broker request patterns
- Rejection and escalation events
- Ralph loop iteration statistics

### Outputs

Based on its review, the council produces:
- **Improvement directives** issued to individual layers (e.g., "adjust scanning sensitivity for X pattern," "update risk classification for Y action")
- **Anomaly alerts** flagged to the owner (unusual patterns that may indicate drift or attack)
- **Trend reports** documenting system evolution over time

### Constitutional Bounds

The governance council operates within strict limits:
- It **can** refine operational heuristics, thresholds, and allowlists
- It **cannot** modify `governance.md` or `agent.md`
- It **cannot** reclassify Red actions to Yellow or Green
- It **cannot** disable scanning, quarantine, or audit logging
- All directives must be consistent with foundational documents

### Drift Detection

The council tracks cumulative configuration changes against a versioned baseline. When the aggregate drift exceeds a defined threshold, the owner is automatically alerted. This prevents gradual policy erosion through many small, individually reasonable changes.

### Selective Rollback

If a governance council directive is found to have degraded security, the specific directive can be rolled back without affecting other changes. All directives are versioned and linked to the review cycle that produced them.

---

## 11. Egress Control

All outbound network access operates on a **default deny-all** policy.

### Rules

- Only explicitly allowlisted destinations are reachable
- The allowlist is defined in `governance.md` and managed via change request
- All outbound requests are logged with destination, payload size, and timestamp
- Egress violations trigger immediate alerts

### Why This Matters

Even if every other control fails — a tool is compromised, a container escape occurs, an injection reaches execution — the egress control prevents data exfiltration. The compromised component has nowhere to send stolen data.

### Output Quarantine

Agent outputs directed to external recipients pass through output quarantine:
- DLP scanning to prevent accidental disclosure of sensitive information
- Recipient validation against allowlisted destinations
- Content policy evaluation
- Payload hash logging for audit

---

## 12. Memory Model

The Security Membrane defines two memory types with strict governance.

### Ephemeral Memory (Destroyed Per Transaction)
- Tool LLM context windows
- Raw quarantine content (retained for audit, not accessible to agent)
- Intermediate processing artifacts
- DOM snapshots, API response bodies, file contents

Everything in ephemeral memory is destroyed at the end of each transaction. The burn protocol is not optional.

### Persistent Knowledge (Whitelist-Governed)
Only explicitly permitted data types survive across transactions:
- Structured summaries from past research
- Citations (URL + hash + date)
- Artifact IDs for audit reference
- Business context defined in foundational documents
- Learned heuristics approved by governance council

**If it is not on the whitelist, it does not persist.** This is a whitelist, not a blacklist. Unknown data types are destroyed by default.

### Selective Revocation

If persistent knowledge is later found to be compromised (e.g., derived from a poisoned source), it can be surgically removed via artifact_id linkage without affecting other knowledge. The governance council can trace any piece of persistent knowledge back to its source transaction and revoke it specifically.

---

## 13. Audit and Observability

Every security-relevant event is logged to an append-only audit trail.

### Logged Events
- All capability requests and broker decisions (approved, denied, reason)
- All quarantine scan results (pass, fail, findings)
- All agent evaluations and decisions
- All rejections and retry/escalation events
- All governance council directives and reviews
- All egress attempts (permitted and denied)
- All token issuance and expiration events
- All Ralph loop iterations and convergence results

### Append-Only Guarantee
Audit logs cannot be modified or deleted by any system component. If the audit log cannot be written (storage failure, permission issue), operations halt. There is no "log later" mode.

### Anomaly Detection
Automated monitoring of audit logs for patterns indicating:
- Unusual capability request volumes or patterns
- Scanning failure rate spikes
- Agent rejection rate changes
- Egress attempt anomalies
- Ralph loop cap-hit frequency increases

Target: anomaly detection within 5 minutes of trigger event.

---

## 14. Zero Plagiarism Protocol

All agent outputs must be original work derived from, but not copying, source material.

### Rules
- No verbatim reproduction of source material beyond micro-quotes (≤25 words)
- All micro-quotes must include quotation marks and source attribution
- Summaries must be paraphrased, not excerpted
- Output quarantine includes plagiarism detection
- Citations link every claim to its source

### Why This Is a Security Feature
Plagiarism detection serves double duty: it prevents intellectual property violations AND it ensures that injected content cannot be passed through verbatim. If an injection payload is designed to be repeated exactly, the plagiarism check catches it.

---

## 15. Chunking and Content Handling

Large content is processed in chunks to manage token budgets and maintain scanning effectiveness.

### Chunking Rules
- Maximum chunk size: defined per content type in operational configuration
- Chunks maintain semantic boundaries (paragraph, section, logical unit)
- Each chunk is independently scanned in Zone 2
- Chunks are independently summarised
- Final output assembles chunk summaries into coherent response

### Why Chunking Matters for Security
A large document with an injection payload hidden deep in the content might overwhelm a single scanning pass. Chunking ensures every section of content receives focused analysis.

---

## 16. Token and Latency Budgets

The Security Membrane operates within defined resource constraints.

### Token Budgets
- Tool LLM: scoped per tool type in operational configuration
- Agent evaluation: defined per task complexity
- Ralph loop iterations: each iteration consumes from the layer's budget
- Governance council: allocated from system overhead budget

### Latency Targets
- Mean research query (search → summarise → cite → deliver): <2 seconds
- Capability broker evaluation: <200ms
- Zone 2 scanning: <500ms per chunk
- Full pipeline (query → final agent output): <5 seconds for standard operations

### Budget Enforcement
If a transaction exceeds its token budget, it is terminated gracefully with partial results flagged. If latency targets are consistently missed, the governance council investigates and issues optimisation directives.

---

## 17. Credential and Secret Management

No secrets exist in the agent's context. Ever.

### Architecture
- All credentials stored in a secure vault (e.g., HashiCorp Vault, AWS Secrets Manager)
- The agent has no access to the vault
- The capability broker retrieves credentials on behalf of tools at execution time
- Credentials are injected into tool containers as environment variables, never in prompts or context
- Credential rotation is scheduled and automated

### Secret Lifecycle
1. Secret created in vault by owner
2. Broker retrieves secret when issuing capability token
3. Secret injected into tool container environment
4. Tool executes using secret
5. Container destroyed (secret destroyed with it)
6. Secret remains only in vault for next use

### Rotation
All credentials are rotated on a schedule defined in `governance.md`. Rotation does not require agent involvement — it is a vault-level operation transparent to the rest of the system.

---

## 18. Success Criteria

The Security Membrane is successful when:

| Metric | Target |
|--------|--------|
| Injection-to-action prevention | 100% of direct paths blocked |
| False positive rate | <2% legitimate content blocked |
| Mean research query latency | <2 seconds |
| Agent rejection accuracy | >80% correlation with actual threats |
| Anomaly detection speed | <5 minutes from trigger event |
| System improvement | Measurable weekly via governance council |
| Unplanned owner intervention | Decreasing trend over time |
| Audit completeness | 100% of security-relevant events logged |
| Zero credential exposure | 0 instances of secrets in agent context |

### What Success Looks Like
A Security Membrane operating at maturity handles the vast majority of security decisions automatically, escalates genuinely ambiguous situations to the owner, improves its heuristics daily through governance review, and maintains full constitutional compliance without drift. The owner's involvement decreases over time as the system learns, but the owner's authority never diminishes.

---

*Security Membrane Specification v2.0 — © 2025 Christo Brits — Apache License 2.0*
