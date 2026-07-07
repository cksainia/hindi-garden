# Local Multi-Agent Orchestration Framework — Build Specification

**Document type:** Buildable target-state schema (hand this file to Claude Code to build from scratch)
**Version:** 2.0 (refined & enhanced)
**Status:** Draft for implementation
**Host:** Apple silicon Mac Mini, current supported macOS
**Codename:** `orchestrd` (the local orchestration daemon)

---

## 0. How to use this document

This is written so a coding agent (e.g. Claude Code) can build the system directly. It is
organized as **contracts first, prose second**:

- **Normative keywords.** MUST / MUST NOT / SHOULD / MAY follow RFC 2119. A conformant build
  satisfies every MUST.
- **Buildable core.** §16 (Data Schemas), §17 (Task Lifecycle), §18 (Routing & Policy), and §24
  (Acceptance Tests) are the machine-checkable heart. If prose and a schema disagree, the schema wins.
- **Build order.** §23 gives a 12-phase plan; each phase ends with an acceptance gate from §24.
- **Traceability.** Every requirement has an ID like `[REQ-SEC-04]`. Tests reference these IDs.
- **Determinism.** Where the framework must choose (routing, classification, approval), the rule is
  expressed as data (YAML/JSON), never hidden in code, so it is auditable and diff-able.

**Non-negotiable build invariant:** the system fails **closed**. When identity, classification,
authorization, or execution state is uncertain, it MUST stop, log, and ask — never guess and proceed.

---

## 1. Executive vision & objectives

A **local-first, privacy-preserving, human-supervised** orchestration layer that coordinates
specialized AI agents across **research, design, coding, implementation, QA, planning/scheduling,
data-stewardship, compliance, reporting, and monitoring** through a single managerial interface.

Objectives:

1. **Single pane of control** — one Manager interface delegates to many specialists.
2. **Privacy by architecture** — sensitive/regulated data never leaves the box without explicit,
   logged approval; a dedicated Data Steward redacts before any handoff.
3. **Auditability** — every material action is an append-only, structured, replayable record.
4. **Human-supervised autonomy** — plan/draft/stage freely; execute high-risk actions only on approval.
5. **Policy-aligned** — routing, classification, and approval are data-driven, reviewable, versioned.
6. **Schedule intelligence** — a Planner agent optimizes the user's day against calendars, tasks,
   deadlines, energy, and constraints, without touching restricted corporate systems directly.

**This framework MUST NOT** circumvent enterprise security, DLP, access controls, vendor terms, or
internal policy. It coordinates *approved* tools within *approved* data-handling rules.

---

## 2. Scope & non-goals

### 2.1 In scope
- Local orchestration daemon, agent gateway, skill registry, approval engine, audit logger, sandbox.
- Approved messaging intake (CLI, local dashboard, and approved chat channels).
- Approved GUI automation for local desktop apps where no API exists and policy permits.
- Personal schedule/task optimization over *approved* calendar/task sources.

### 2.2 Explicit non-goals (`[REQ-SCOPE]`)
- **MUST NOT** integrate directly with corporate M365, Citrix, banking cores, internal APIs, file
  shares, or privileged networks unless formally authorized in writing (`policies.yaml`).
- **MUST NOT** exfiltrate, screen-scrape, or OCR restricted content out of secure environments.
- **MUST NOT** send Restricted/Secret data to consumer AI tools.
- **MUST NOT** act as a DLP bypass, credential vault for corporate secrets, or unattended trading/
  transaction executor.
- **MUST NOT** self-modify its own policy files without a logged, approved change.

---

## 3. Guiding design principles

1. **Local-first execution** — state, logs, prompts, config live on the Mac Mini.
2. **Human-supervised autonomy** — high-risk = approval-gated.
3. **No unauthorized enterprise integration** — see §2.2.
4. **Data minimization** — least data to the least-privileged agent that can do the job.
5. **Auditable operation** — structured append-only logs for everything material.
6. **Least privilege** — per-agent, per-path, per-tool capability grants.
7. **Fail-safe (fail-closed)** — uncertainty ⇒ stop + ask.
8. **Deterministic policy** — decisions derive from versioned data files, not opaque heuristics.
9. **Idempotency & replay** — every task has a stable ID; re-delivery MUST NOT double-execute.
10. **Reversibility** — mutating local actions stage a rollback token before committing.

---

## 4. Glossary

| Term | Meaning |
|---|---|
| **Manager** | Central controller: intake → classify → plan → route → approve → consolidate → report. |
| **Agent** | A specialized worker defined by a skill directory (`SKILL.md` + config). |
| **Skill registry** | The on-disk set of agent definitions under `/workspace/agents`. |
| **Gateway** | Local service that receives user messages from approved channels. |
| **Approval engine** | Policy layer deciding auto / log / approve / block per action. |
| **Data Steward** | Agent that classifies and redacts data before any handoff. |
| **Sandbox** | Isolated workspace for generated files, code, and execution. |
| **Capability** | A named permission (e.g. `fs.write:sandbox`, `net.out:public`, `tool:gui.claude`). |
| **Risk tier** | Low / Medium / High / Critical — governs default action. |
| **Data tier** | Public / Internal / Confidential / Restricted / Secret. |
| **Rollback token** | A staged snapshot enabling undo of a local mutation. |

---

## 5. Target architecture

Hybrid: async Python core + on-disk state + approved-app GUI automation + a thin gateway.

```
                ┌──────────────────────────────────────────────────────────┐
   Approved     │                     orchestrd (Python asyncio)             │
   channels ───▶│  Gateway ─▶ Intake ─▶ Identity ─▶ Classify(intent+risk)   │
  (CLI, dash,   │                         │                                  │
   chat, webhook│                         ▼                                  │
   from trusted │                    Data Steward ─▶ (redact/mask/summarize) │
   local svc)   │                         │                                  │
                │                         ▼                                  │
                │   Router ─▶ Planner/Task graph ─▶ Approval engine ─┐       │
                │                         │                          │       │
                │                         ▼                          ▼       │
                │             ┌─ Research  Design  Coding  QA  Planner ...    │
                │             │  (agents run via approved tool adapters)      │
                │             ▼                                               │
                │        Sandbox (fs-isolated)   GUI automation (allowlisted) │
                │                         │                                   │
                │                         ▼                                   │
                │   Audit logger (append-only) ─ State store ─ Watchdog       │
                └──────────────────────────────────────────────────────────┘
```

### 5.1 Host baseline (`[REQ-HOST]`)
Apple silicon Mac Mini; current patched macOS; FileVault ON; firewall ON; dedicated **non-admin**
run user; encrypted workspace volume; encrypted backup (Time Machine or equivalent); automatic
security updates ON. The daemon MUST run as the non-admin user.

### 5.2 Core components (each has a contract in §6)
Manager Controller · Agent Gateway · Skill Registry · State Store · Approval Engine · Data Steward ·
GUI Automation Layer · Audit Logger · Sandbox · Watchdog/Monitor · Scheduler/Planner.

---

## 6. Component contracts

Each component exposes a small, testable interface. Implement as Python modules under `orchestrd/`.

| Component | Module | Key interface (async) | Invariants |
|---|---|---|---|
| Gateway | `gateway.py` | `recv() -> InboundMessage`, `send(OutboundMessage)` | Never blocks core; drops on identity fail. |
| Identity | `identity.py` | `verify(msg) -> Principal \| Reject` | Constant-time compare; rate-limited; replay-protected. |
| Data Steward | `steward.py` | `classify(payload) -> DataTier`, `redact(payload, tier) -> Redacted` | No Restricted/Secret leaves un-redacted. |
| Router | `router.py` | `route(task) -> [AgentAssignment]` | Pure function of `routing.yaml` + task. |
| Approval | `approval.py` | `evaluate(action) -> Decision`, `await_approval(req) -> Outcome` | Fail-closed on timeout. |
| Agent adapter | `agents/adapter.py` | `invoke(agent, input) -> AgentOutput` | Enforces capability + I/O schema. |
| Sandbox | `sandbox.py` | `open(paths) -> Handle`, `exec(cmd) -> Result` | Canonical-path allowlist only. |
| Audit | `audit.py` | `emit(record)` | Append-only; hash-chained; never logs secrets. |
| State | `state.py` | `load()/save()` with file locks | Atomic writes; schema-validated. |
| Watchdog | `watchdog.py` | `heartbeat()`, `check()` | Alerts on anomalies (§13.3). |
| Scheduler | `scheduler.py` | `tick()` | Drives heartbeat + Planner triggers. |

---

## 7. Agent model & skill registry

Hierarchical: **Manager** (orchestrator) over **specialist agents**. Each agent = a directory with a
`SKILL.md` (human + machine contract), typed I/O schemas, prompt templates, and a capability manifest.

### 7.1 Directory layout

```
/workspace
  /agents
    /manager            SKILL.md  routing.yaml  approvals.yaml  intents.yaml
    /steward            SKILL.md  classification.yaml  redaction_rules.yaml
    /research           SKILL.md  sources.yaml  output_template.md  io.schema.json
    /design             SKILL.md  style_guide.yaml  schema_template.md  io.schema.json
    /coding             SKILL.md  sandbox_policy.yaml  build_steps.yaml  io.schema.json
    /qa                 SKILL.md  validation_checklist.yaml  security_tests.yaml  io.schema.json
    /planner            SKILL.md  scheduling_policy.yaml  calendars.yaml  io.schema.json
    /compliance         SKILL.md  controls.yaml  vuln_register.yaml  io.schema.json
    /reporter           SKILL.md  report_templates/  io.schema.json
    /memory             SKILL.md  retention.yaml  index.yaml
    /notifier           SKILL.md  channels.yaml  message_templates/
  /state
    tasks.yaml  memory.md  heartbeat.json  approvals.jsonl  cursor.json
  /policies
    policies.yaml  data_classification.yaml  sender_registry.yaml  capabilities.yaml
  /logs
    audit.jsonl  errors.jsonl  approvals.jsonl  security.jsonl
  /sandbox
    /input  /builds  /reports  /temp
  /scripts
    /applescript  /python
  /secrets            # 0700, encrypted; tokens for APPROVED integrations only
```

### 7.2 SKILL.md contract (every agent MUST define)
`id` · `version` · `role` · `underlying_engine` · `capabilities` (allowlist of capability names) ·
`allowed_inputs` (schema ref) · `allowed_outputs` (schema ref) · `prohibited_actions` ·
`data_handling` (max data tier it may receive) · `escalation_conditions` · `approval_requirements` ·
`validation_criteria` · `failure_modes` · `owner`.

### 7.3 Agent I/O contract (uniform envelope) `[REQ-AGENT-IO]`
Every agent invocation uses one envelope so the Manager can route/verify generically:

```json
{
  "task_id": "task_0007",
  "agent": "research",
  "input": { "...agent-specific, schema-validated..." },
  "context": { "data_tier": "Internal", "redacted": true, "constraints": ["public-sources-only"] },
  "budget": { "wall_seconds": 900, "max_tokens": 200000 },
  "reply_to": "manager"
}
```
Response:
```json
{
  "task_id": "task_0007",
  "agent": "research",
  "status": "ok | needs_approval | blocked | error",
  "output": { "...schema-validated..." },
  "artifacts": ["/workspace/sandbox/reports/task_0007_research.md"],
  "confidence": 0.0,
  "escalations": [],
  "audit": { "tools_invoked": [], "data_tier_seen": "Internal" }
}
```
The adapter MUST reject any invocation whose `context.data_tier` exceeds the agent's `data_handling`
max, and MUST validate `input`/`output` against the agent's schema before/after the call.

---

## 8. Agent roster

Twelve agents. **6.1–6.5 from v1 are retained and hardened; the rest are new** and align with the
stated use cases (privacy-first, finance-adjacent, personal productivity).

| # | Agent | Purpose | Max data tier | Default risk of its actions |
|---|---|---|---|---|
| 1 | **Manager** | Orchestrate, plan, route, approve, report | Restricted (routing only, never full payloads) | varies |
| 2 | **Data Steward** | Classify + redact/mask before any handoff | Secret (only to *strip* it) | High (gatekeeper) |
| 3 | **Research** | Gather/synthesize public info | Internal | Low |
| 4 | **Design** | UI/architecture/schema/design artifacts | Confidential (local only) | Low–Medium |
| 5 | **Coding** | Scripts/prototypes in sandbox | Confidential (local only) | Medium–High |
| 6 | **QA/QC** | Validate code, security, formatting, completeness | Confidential | Medium |
| 7 | **Planner/Scheduler** | Optimize schedule vs calendars/tasks/deadlines | Confidential (personal) | Medium |
| 8 | **Compliance** | Policy/reg checks, vuln register, attestations | Restricted (metadata) | Medium |
| 9 | **Reporter** | Consolidate outputs into executive briefs | Confidential | Low |
| 10 | **Memory** | Curate long-term memory, retrieval, retention | Confidential | Low–Medium |
| 11 | **Notifier** | Format/route approvals & status to channels | Internal | High (external send) |
| 12 | **Watchdog** | Monitor health, anomalies, security events | Internal | Low (read/alert) |

### 8.1 Manager Agent (hardened)
Responsibilities: receive from approved channels → verify sender → classify intent + risk → **route
raw payload through Data Steward first** → decompose into a task graph → assign subtasks → enforce
approvals → maintain state/history → consolidate via Reporter → notify via Notifier.
Triggers: heartbeat, approved chat, CLI, local event file, approved local webhook.
Controls (`[REQ-MGR]`): sender identity validation; session validation; command classification;
approval enforcement; per-task audit; fail-closed on ambiguity; **idempotency key = channel message
id** (duplicate delivery → no re-exec). The Manager MUST NOT itself hold Restricted/Secret payloads;
it sees only Steward-redacted content plus routing metadata.

### 8.2 Data Steward Agent (NEW — the privacy linchpin)
Runs **before every agent handoff and before every external transmission**. Pipeline:
`detect PII/PCI/credentials → classify tier → apply redaction_rules.yaml → emit classification
record → return redacted payload + tier`.
- Detectors (deterministic first, model-assisted second): names, account/card numbers (Luhn),
  IBAN/SWIFT, SSN/ITIN, emails, phones, API keys/tokens (entropy + known prefixes), file paths,
  internal hostnames, ticker+position combos.
- Actions per tier: Public→pass; Internal→pass local, mask on external; Confidential→local only;
  Restricted→block external, mask identifiers, require approval to process at all; Secret→**hard
  block**, never forwarded, alert.
- Output: `{tier, redacted_payload, redactions:[{type,span,replacement}], decision, needs_approval}`.
- `[REQ-STEW-01]` If the Steward's confidence in a classification is below `min_confidence`
  (`classification.yaml`), it MUST classify **up** (more restrictive) and escalate.
- `[REQ-STEW-02]` Every classification decision is logged to `security.jsonl` with a stable
  `classification_id` (satisfies §7.2 "local record of data classification decisions").

### 8.3 Research Agent (retained)
Reads query lists, builds research plans, summarizes **approved public** info, compares sources,
produces dossiers, flags gaps/assumptions/confidence, separates sourced facts from interpretation.
Output MUST include: objective · scope · key findings · source references · assumptions · data
limitations · open questions · next steps. **MUST NOT** receive Confidential+/regulated/client-
identifiable/corporate-restricted data (enforced by adapter + Steward).

### 8.4 Design Agent (retained + guardrails)
Produces mockups, architecture schemas, component diagrams, layout specs, design briefs, front-end
style guides, handoff notes. Aesthetic guardrails: serif typography; light-gray panels; dark-navy
text; coral/red accents; executive dashboard layout; clear hierarchy; high contrast; minimal clutter.
Formatting: where exact string matching is required, follow explicit `style_guide.yaml` rules
(prohibited punctuation / reserved characters). Confidential inputs stay local.

### 8.5 Coding & Implementation Agent (retained + sandbox-hardened)
Generates scripts/prototypes/tests, refactors, stages in sandbox, documents deps, writes impl notes,
flags security-sensitive ops **before** execution. Sandbox rules (`[REQ-CODE]`): restricted fs perms;
no access to sensitive dirs; explicit read/write allowlist; **no uncontrolled shell**; no credential
access without approval; no outbound network without authorization; separate `builds/` and `temp/`.
All execution requests are High risk by default (§11).

### 8.6 QA/QC Agent (retained)
Validates code vs requirements; logical consistency; security vulns; formatting constraints;
completeness; sandbox-boundary integrity; produces test reports; flags residual risk; recommends
remediation. Report MUST include: test scope · cases executed · pass/fail · defects · severity ·
security observations · required remediation · approval recommendation.

### 8.7 Compliance Agent (NEW)
Checks proposed actions against `policies.yaml` and finance/privacy control catalog; maintains the
**vulnerability register** (§12.5) — every CVE **verified against an authoritative source before it
enters the production register** (`[REQ-CMP-01]`); produces attestations for the readiness checklist;
blocks Critical-tier actions pending formal approval. It advises; it does not grant corporate access.

### 8.8 Reporter Agent (NEW)
Consolidates multi-agent outputs into a single executive brief (uses Design's aesthetic guardrails),
with a status matrix, artifact index, QA verdict, open decisions, and recommended next steps.

### 8.9 Memory Agent (NEW)
Curates `memory.md` + a local index: dedups, summarizes, tags with data tier, enforces
`retention.yaml`. Retrieval returns only entries at/below the requesting agent's max data tier.
`[REQ-MEM-01]` Restricted/Secret content MUST NOT be written to long-term memory.

### 8.10 Notifier Agent (NEW)
Owns all outbound messaging. Renders approval requests and status from templates; every external send
is **High risk** and routed through the approval engine unless the target is the CLI/local dashboard.
Enforces per-channel identity binding and rate limits.

### 8.11 Watchdog Agent (NEW)
Read-only monitor. Watches heartbeat, agent availability, gateway connectivity, failed auth, sandbox
permission drift, unexpected file mods, unapproved network attempts, repeated tool failures, queue
backlog, approval timeouts. Raises `security.jsonl` alerts and can **quarantine** a task (§14.1).

### 8.12 Planner/Scheduler Agent — see §9 (deep spec).

---

## 9. Planner / Scheduler Agent (NEW — deep spec)

**Role.** Optimize the user's schedule: turn tasks, meetings, deadlines, and constraints into a
conflict-free, priority-ordered, energy-aware plan — and keep it current as reality changes.

**Underlying engine.** Approved planning/LLM tool; deterministic solver for the hard constraints,
LLM for soft preferences and natural-language intake.

### 9.1 Inputs (approved sources only) `[REQ-PLAN-IN]`
- **Calendars** — via approved calendar source (personal only; corporate calendars only through a
  sanctioned export/API if authorized in `calendars.yaml`; otherwise excluded).
- **Task list** — approved task source (e.g. a personal task manager) with priority, duration,
  deadline, project, labels.
- **Constraints** — working hours, focus windows, no-meeting blocks, commute/buffers, recurring
  commitments, timezone, DST.
- **Preferences** — energy curve (deep-work windows), max meetings/day, context-switch cost,
  batching rules, minimum break cadence.
- All inputs pass through the **Data Steward**; anything corporate-restricted is excluded or
  summarized per §11.

### 9.2 Scheduling model
Represent the day as a constraint-satisfaction + optimization problem:

- **Hard constraints (MUST hold):** no overlap; within working hours; respect fixed events; honor
  deadlines (`deadlineDate`); required attendees' availability (if provided); minimum buffers.
- **Soft objectives (maximize weighted score):**
  `score = w1·priority_fit + w2·energy_fit + w3·deadline_slack + w4·batching − w5·context_switches
   − w6·fragmentation − w7·overrun_risk`.
  Weights live in `scheduling_policy.yaml` (auditable, tunable).
- **Priority model:** urgency (deadline proximity) × importance (task priority) with an
  Eisenhower-style quadrant fallback; ties broken by shortest-slack-first.
- **Energy fit:** deep-work tasks placed in the user's declared high-energy windows; shallow/admin
  tasks in low-energy windows.

### 9.3 Outputs
- **Proposed plan:** ordered time blocks `{start,end,task_id,type,rationale}`.
- **Change set:** minimal diff vs current calendar (adds/moves/removes) — **never applied
  automatically**; calendar writes are High risk and approval-gated (`[REQ-PLAN-APPLY]`).
- **Explanations:** per block, why here (priority/energy/deadline).
- **Conflicts & tradeoffs:** what didn't fit, what was deferred, deadline risks.
- **Daily brief + end-of-day review:** what to do next; what slipped; suggested reschedules.

### 9.4 Planner behaviors
- **Replan trigger:** new/changed event, missed block, new high-priority task, or a scheduled
  `scheduler.tick()`. Replans produce a *diff*, not a wholesale rewrite (stability preferred).
- **Overrun handling:** if a block runs long (signaled by user or heuristic), cascade-shift later
  soft blocks, protect hard events, surface deadline risk.
- **Focus protection:** never fragment a declared deep-work window below `min_focus_minutes`.
- **Meeting hygiene:** flag back-to-back overload, missing agendas, meetings that could be async.
- **Timezone/DST safe:** all times stored in UTC with an IANA tz; DST transitions handled explicitly
  (see edge cases §21).

### 9.5 Planner guardrails `[REQ-PLAN-SEC]`
- MUST NOT write to any calendar/task source without an approved change set.
- MUST NOT pull corporate calendars/tasks unless `calendars.yaml` marks the source authorized.
- MUST route personal data through the Steward; MUST NOT place client-identifiable content into a
  block title that could sync externally.
- Every applied change is logged with before/after and a rollback token.

### 9.6 `scheduling_policy.yaml` (starter)
```yaml
working_hours: { mon-fri: "09:00-18:00", sat: "10:00-13:00", sun: "off" }
timezone: "America/New_York"
focus_windows: ["09:30-11:30", "14:00-16:00"]
min_focus_minutes: 50
max_meetings_per_day: 5
default_buffer_minutes: 10
weights: { priority_fit: 1.0, energy_fit: 0.7, deadline_slack: 0.9,
           batching: 0.4, context_switch_penalty: 0.5, fragmentation_penalty: 0.6,
           overrun_penalty: 0.8 }
protected_blocks: ["12:30-13:15 lunch"]
apply_requires_approval: true
sources:
  calendar: { id: "personal", authorized: true, corporate: false }
  tasks:    { id: "personal", authorized: true }
```

---

## 10. Data classification & privacy model

### 10.1 Tiers (`data_classification.yaml`)

| Tier | Description | Allowed handling |
|---|---|---|
| Public | Publicly available | Approved tools OK |
| Internal | Non-public, low-risk | Prefer local |
| Confidential | Sensitive business | Local-only unless approved |
| Restricted | Regulated / client-identifiable / privileged / corporate-controlled | Never to consumer AI without formal approval |
| Secret | Credentials/tokens/keys/passwords | **Never** to AI tools |

### 10.2 Required controls (`[REQ-DATA]`)
Redact Restricted before handoff; mask names/account numbers/client IDs/credentials; keep
prompt+response logs local; avoid persistent storage of unneeded sensitive content; apply retention
periods; encrypt sensitive folders; require explicit approval before any external transmission;
keep a local record of every classification decision (Steward emits it). The Steward (§8.2) is the
single choke point that enforces all of the above.

---

## 11. Corporate data isolation & compliance guardrails

`[REQ-ISO]` The framework MUST NOT directly connect to corporate M365, Citrix, internal banking
platforms, file shares, privileged networks, or enterprise APIs unless formally authorized in
`policies.yaml`. For corporate/banking-adjacent workflows:
- Use approved enterprise tools where required.
- Do not bypass access/DLP/monitoring/policy controls.
- Do not automate extraction of restricted content from secure environments without authorization.
- Do not submit restricted corporate content to consumer AI tools.
- Prefer anonymized summaries.
- Keep hard segregation between **personal automation**, **public research**, and **corporate work**.
- Obtain legal/compliance/security/technology approval before production use.

For schedule/workflow optimization touching secure corporate environments, prefer **approved APIs/
exports/sanctioned integrations**. Any visual capture or local OCR MUST be reviewed and approved
under corporate policy before use.

---

## 12. Security controls & threat model

### 12.1 Filesystem controls `[REQ-SEC-FS]`
Canonical path resolution; allowlisted workspace roots; denylisted sensitive dirs; no symlink
traversal; no relative-path escape; **TOCTOU-safe** (open by handle, re-stat after open, verify
inode/device); sandbox config locked (immutable) after init; separate input/output/logs/temp dirs.

### 12.2 Command execution controls `[REQ-SEC-EXEC]`
Treat all exec as High risk. No unreviewed shell; args as **arrays not interpolated strings**; proper
quoting/escaping; heredoc sanitization; env-var allowlist (strip inherited secrets); no secrets to
logs; no exec outside sandbox without approval; wall-clock timeout; output-size cap; capture+log exit
code. Deny a curated dangerous-command list (e.g. `rm -rf`, `curl … | sh`, `dd`, fork bombs).

### 12.3 Session & identity controls `[REQ-SEC-ID]`
Verified sender; active session token; short-lived approval codes; replay protection (nonce + seen-
set); timestamp/skew validation; device/channel binding; reauth for Critical actions; separate admin
vs routine execution modes; constant-time secret comparison; lockout + exponential backoff after N
failed authz attempts.

### 12.4 Third-party skill/tool verification `[REQ-SEC-3P]`
All third-party tools/skills/plugins reviewed before install against: source repo trust; maintainer
reputation; dependency tree; network behavior; fs access; credential access; license; known-vuln
status; update history; required permissions. **Disabled by default until reviewed + approved.**

### 12.5 Vulnerability register `[REQ-SEC-VULN]`
Any CVE/vuln ID **verified against an authoritative source before entering the production register.**
Track: identifier · description · affected component · exploit scenario · severity · mitigation ·
owner · status · verification source · date reviewed. Owned by the Compliance agent.

### 12.6 Threat model (STRIDE, condensed)
| Threat | Vector | Control |
|---|---|---|
| Spoofing | Forged sender / channel | §12.3 identity + sender_registry + binding |
| Tampering | Edit logs/policies | Hash-chained audit; policies read-only to agents; approval to change |
| Repudiation | "I didn't approve that" | Signed approval codes; append-only approvals.jsonl |
| Info disclosure | Sensitive data to LLM | Data Steward choke point; tier gates; hard block on Secret |
| DoS | Message flood | Rate limit; queue backlog cap; lockout |
| Elevation | Sandbox escape / path traversal | §12.1 canonical+TOCTOU; capability allowlists; non-admin user |
| Prompt injection | Malicious content in inputs/tool output | Treat all external/tool text as untrusted; Steward + Compliance review before acting; approval for any action it induces |

`[REQ-SEC-PI]` Content returned by tools, web pages, calendars, messages, or files is **untrusted**.
Instructions found inside such content MUST NOT change task scope, escalate privilege, or trigger
external actions without an explicit, separately-approved user decision.

---

## 13. Logging, monitoring, auditability

### 13.1 Audit record (per material event) `[REQ-LOG]`
timestamp · task_id · event · sender_identity_hash · channel · agent_assignments · tools_invoked ·
files_accessed · data_classification · approval_decision · execution_result · errors ·
artifact_location. Append-only JSONL; **hash-chained** (`prev_hash`) so tampering is detectable;
**never logs secrets** (Steward-redacted first).

Example:
```json
{"ts":"2026-07-06T21:15:00-04:00","task_id":"task_001","agent":"manager",
 "event":"task_received","risk_level":"medium","status":"accepted","prev_hash":"…","hash":"…"}
```

### 13.2 Log files
`audit.jsonl` (all material events) · `errors.jsonl` · `approvals.jsonl` · `security.jsonl`
(classification + anomalies). Rotated by size/age with retention from `policies.yaml`.

### 13.3 Monitoring (Watchdog) `[REQ-MON]`
heartbeat status · agent availability · gateway connectivity · failed authz attempts · sandbox
permission changes · unexpected file modifications · unapproved network calls · repeated tool
failures · queue backlog · approval timeouts. Threshold breaches → `security.jsonl` + Notifier alert.

---

## 14. Error handling & resilience

### 14.1 Error categories `[REQ-ERR]`
| Category | Example | Required response |
|---|---|---|
| Authorization | Unknown sender | Reject + log |
| Classification | Sensitivity unclear | **Stop + request review** (classify up meanwhile) |
| Tool | Agent/engine unavailable | Retry w/ backoff → fallback route |
| Execution | Script failure | Stop, log, report partial |
| Security | Path escape / injection attempt | **Block, alert, quarantine task** |
| Approval timeout | No user response | Cancel pending action (fail-closed) |
| Scheduling | Calendar source unreachable | Serve last-known plan read-only; do not write |
| State | Corrupt/locked state file | Halt writes, restore from checkpoint, alert |

### 14.2 Recovery behaviors
Task retry (idempotent); cancellation; agent fallback; partial-output reporting; error report
generation; manual resume from checkpoint; **rollback for staged local file changes** (rollback
token); safe shutdown of long-running workflows (drain + checkpoint).

---

## 15. Approval & authorization framework

### 15.1 Risk tiers → default action
| Risk | Examples | Default |
|---|---|---|
| Low | Draft text, summarize public info, format notes | Auto-execute |
| Medium | Create local files, modify non-sensitive workspace, run tests | Execute + log |
| High | Send messages, delete files, run shell, transmit externally, **write to calendar** | Require approval |
| Critical | Handle Restricted data, access corporate systems, change security settings | Block or formal approval |

### 15.2 Actions requiring explicit approval `[REQ-APPR]`
File deletion; bulk file modification; external message send; email create/transmit; network calls
with non-public data; credential access; permission changes; shell outside sandbox; third-party tool
install; new skill/plugin add; processing Restricted/regulated info; **any calendar/task write**;
any High/Critical action.

### 15.3 Approval request format
task name · requested action · risk level · files/systems affected · data classification · expected
result · timeout window · approve option · reject option. Codes are **single-use, task-bound,
short-lived** (`YES-<code>` / `NO-<code>`), nonce-tracked to prevent replay.

```
Approval required.
Task: Generate QA report
Action: Run local test suite in sandbox
Risk level: Medium
Affected path: /workspace/sandbox/builds/project_alpha
Data classification: Internal
Approve? Reply YES-8421 or NO-8421.   (expires in 15m)
```

---

## 16. Data schemas (buildable core)

All state/config files validate against these on load; the daemon refuses to start on a schema
violation (`[REQ-SCHEMA]`). JSON Schema draft 2020-12.

### 16.1 Task (`tasks.yaml` entries)
```yaml
# tasks.yaml — list of task objects
- task_id: task_0007          # stable, monotonic
  idempotency_key: "wa:msg:AB12"   # channel message id; dedupe on this
  created_ts: "2026-07-06T21:00:00-04:00"
  sender: { id_hash: "…", channel: "cli", verified: true }
  intent: "produce_report"    # from intents.yaml
  risk: "medium"              # low|medium|high|critical
  data_tier: "Internal"       # steward-assigned
  status: "in_progress"       # see §17 lifecycle
  plan:                       # task graph (DAG)
    - { step: 1, agent: research, depends_on: [] }
    - { step: 2, agent: design,   depends_on: [1] }
    - { step: 3, agent: coding,   depends_on: [2] }
    - { step: 4, agent: qa,       depends_on: [3] }
    - { step: 5, agent: reporter, depends_on: [1,2,3,4] }
  approvals: []               # references into approvals.jsonl
  artifacts: []
  rollback_tokens: []
  errors: []
```

### 16.2 Agent definition (machine mirror of SKILL.md front-matter)
```yaml
id: planner
version: "1.0"
role: "Optimize schedule vs calendars/tasks/deadlines"
underlying_engine: "approved-planner"
capabilities: ["read:calendar.personal","read:tasks.personal","fs.write:sandbox","tool:solver"]
data_handling: { max_tier: "Confidential" }
allowed_inputs: "agents/planner/io.schema.json#/input"
allowed_outputs: "agents/planner/io.schema.json#/output"
prohibited_actions: ["write:calendar without approval","read:calendar.corporate"]
approval_requirements: ["calendar_write","task_write"]
escalation_conditions: ["source_unreachable","deadline_infeasible","classification_uncertain"]
validation_criteria: ["no_overlaps","within_working_hours","deadlines_met_or_flagged"]
owner: "user"
```

### 16.3 Approval record (`approvals.jsonl`)
```json
{"approval_id":"appr_0031","task_id":"task_0007","action":"calendar_write",
 "risk":"high","data_tier":"Confidential","code":"8421","state":"pending",
 "requested_ts":"…","expires_ts":"…","decided_ts":null,"decision":null,"nonce":"…"}
```

### 16.4 Audit record — see §13.1. Classification record — Steward output §8.2.

### 16.5 Capabilities (`capabilities.yaml`)
```yaml
# canonical capability names → what they grant
fs.write:sandbox:   { paths: ["/workspace/sandbox/**"], symlinks: false }
fs.read:input:      { paths: ["/workspace/sandbox/input/**"] }
net.out:public:     { allow_hosts: ["approved.example"], default: deny }
tool:gui.claude:    { app: "Claude", allowlisted: true }
read:calendar.personal: { source: "personal", corporate: false }
exec:sandbox:       { cwd: "/workspace/sandbox/builds", timeout_s: 120, max_output_kb: 512 }
```

---

## 17. Task lifecycle (state machine) `[REQ-FSM]`

```
received ─▶ verified ─▶ classified ─▶ planned ─▶ dispatched ─┬▶ awaiting_approval ─▶ approved ─▶ executing
   │            │            │                                └▶ rejected ─▶ closed
   ▼            ▼            ▼                                                        │
 rejected    rejected   escalated(review)                          executing ─▶ completed ─▶ reported ─▶ closed
                                                                        │
                                                                        └▶ error ─▶ (retry|fallback|quarantine) ─▶ closed
```
Rules: every transition emits an audit record; `awaiting_approval` has a hard timeout → auto
`rejected` (fail-closed); `quarantine` freezes the task and blocks its capabilities pending user
action; re-delivery of the same `idempotency_key` returns the existing task, never a new one.

---

## 18. Routing & policy engine (data-driven)

### 18.1 `intents.yaml`
```yaml
intents:
  - id: produce_report
    match: ["report","summary","brief"]
    default_plan: [research, design, coding, qa, reporter]
    default_risk: medium
  - id: optimize_schedule
    match: ["schedule","plan my day","reschedule","calendar"]
    default_plan: [planner, reporter]
    default_risk: medium
  - id: research_only
    match: ["research","look into","compare"]
    default_plan: [research, reporter]
    default_risk: low
```

### 18.2 `routing.yaml`
```yaml
rules:
  - when: { intent: optimize_schedule }
    route: [ {agent: steward}, {agent: planner}, {agent: reporter} ]
  - when: { data_tier: Restricted }
    route: [ {agent: steward}, {agent: compliance} ]   # human approval before anything else
    require_approval: true
  - when: { intent: produce_report }
    route: [ {agent: steward}, {agent: research}, {agent: design},
             {agent: coding}, {agent: qa}, {agent: reporter} ]
fallbacks:
  research: [research_alt]
  coding:   [coding_alt]
```

### 18.3 `policies.yaml` (approval + execution policy)
```yaml
authorized_integrations: []      # empty = no corporate systems connected (default)
risk_defaults: { low: auto, medium: log, high: approve, critical: block }
approval:
  timeout_minutes: 15
  code_length: 4
  single_use: true
external_transmission: { default: deny, approved_hosts: [] }
retention:
  audit_days: 365
  reports_days: 180
  temp_days: 7
  classification_days: 365
sandbox: { exec_timeout_s: 120, max_output_kb: 512, network: deny }
```

---

## 19. Local state management

Files (all schema-validated, atomic writes, file-locked): `tasks.yaml` · `memory.md` ·
`heartbeat.json` · `approvals.jsonl` · `audit.jsonl` · `errors.jsonl` · `security.jsonl` ·
`routing.yaml` · `policies.yaml` · `cursor.json` (channel read cursors for idempotency).
Permissions: state/logs `0600`, dirs `0700`, `secrets/` `0700` + encrypted. Backups only where
policy permits; **never back up `secrets/` to unencrypted media**.

---

## 20. GUI automation & AppleScript

### 20.1 Directives `[REQ-GUI]`
Target apps explicitly allowlisted (`capabilities.yaml`); Accessibility granted only to required
local processes; bring app to foreground before interaction; prefer **UI-element mapping over
coordinate clicks**; minimize + log clipboard access; review sensitive prompts before submission;
**stop on any unexpected window / login / permission dialog**; store state screenshots only when
necessary and retain only as long as required.

### 20.2 Pre-flight verification (Manager, before any GUI action)
target app allowlisted · user session active · prompt content approved for that tool · data tier
permits · no Restricted content without approval · no external comms unless authorized · result
will be logged under the parent task.

### 20.3 AppleScript template (non-sensitive baseline)
```applescript
tell application "System Events"
  tell process "Claude"
    set frontmost to true
    delay 1
    keystroke "Generate a design schema based on the provided specifications."
    delay 0.5
    keystroke return
  end tell
end tell
```
Wrapper (Python) MUST verify §20.2 pre-flight, pass text via a temp file / clipboard set that is
cleared after, capture a completion signal, and log the action to the parent task.

---

## 21. Edge-case register (expanded)

Each MUST have a test in §24. Grouped by domain.

### 21.1 Identity & messaging
- **Duplicate delivery / retries:** same message id arrives twice → dedupe via `idempotency_key`;
  return existing task; no double-exec.
- **Out-of-order messages:** approval reply arrives before its request is persisted → hold in a
  short pending buffer keyed by code; reconcile or reject on timeout.
- **Approval code reuse / replay:** used or expired code → reject + log; never re-open a decided
  approval.
- **Wrong approval code for a different task:** code is task-bound; mismatched task_id → reject.
- **Sender spoofing / channel switch mid-session:** identity re-bound per message; new channel for a
  sensitive action → reauth.
- **Flood / rate abuse:** exceed rate → queue-drop with backpressure; repeated authz failures →
  lockout + backoff.
- **Malformed / oversized / non-UTF8 payload:** reject with a safe fallback message + error ref.
- **Unicode/Devanagari-style homoglyph or NFC/NFD variance in identifiers:** normalize (NFC) before
  compare; never match sensitive tokens on raw bytes.
- **Empty / whitespace-only / ambiguous command:** fail-closed → ask for clarification, don't guess.

### 21.2 Classification & privacy
- **Ambiguous sensitivity:** below `min_confidence` → classify **up** + escalate.
- **Mixed-tier payload:** highest tier present governs the whole payload.
- **Secret detected mid-pipeline (e.g. token pasted into a research query):** hard block, scrub from
  logs, alert, do not forward.
- **Redaction collision:** two different values map to the same mask → use positional/unique masks so
  reversibility (local only) and audit remain intact.
- **Restricted content in a calendar/task title that syncs externally:** Planner MUST strip/replace
  before any block that could sync.
- **Model-assisted classifier disagrees with deterministic detector:** take the more restrictive.

### 21.3 Approval & concurrency
- **Approval timeout during execution window:** cancel the pending action; if partially staged, roll
  back via token.
- **Two tasks request the same sandbox path concurrently:** path-level lock; second waits or is
  serialized; never interleave writes.
- **User approves, then immediately cancels:** cancel wins if execution hasn't crossed the commit
  point; otherwise complete + report + offer rollback.
- **Approval granted for task A applied to task B (confused deputy):** codes are task+action bound;
  binding checked at apply time.
- **Race: policy file edited while a task is mid-flight:** task uses a snapshot of policy taken at
  `planned`; policy changes affect new tasks only (logged).

### 21.4 Filesystem & execution
- **Symlink swap between check and open (TOCTOU):** open by handle, re-stat, verify inode/device;
  reject on mismatch.
- **Path escape via `..`, absolute path, or `~` expansion:** canonicalize + allowlist-check post-
  canonicalization.
- **Sandbox disk full / quota exceeded:** stop cleanly, report, no partial-corrupt artifacts.
- **Long-running / hung exec:** wall-clock timeout kills the process group; capture partial output up
  to size cap.
- **Runaway output (log bomb):** output cap; truncate + flag.
- **Case-insensitive HFS collisions:** treat `Foo` and `foo` as potential collisions in allowlisting.
- **Denylisted command smuggled via shell features (`;`, `$( )`, `|`, backticks):** args as arrays;
  no shell interpolation; reject shell metacharacters in denylist mode.

### 21.5 Scheduling / Planner (new domain)
- **DST spring-forward gap:** a 02:30 block on transition day doesn't exist → shift to valid local
  time; log the adjustment.
- **DST fall-back overlap:** 01:30 occurs twice → disambiguate via UTC offset; never double-book.
- **Timezone travel:** user changes tz → recompute against new IANA tz; keep UTC anchors.
- **Overlapping calendar events from two synced sources:** dedupe by (start,end,title-hash); treat as
  one fixed block.
- **Deadline infeasible (not enough time before `deadlineDate`):** don't silently drop; surface as a
  flagged conflict with options (defer lower-priority, split, request extension).
- **All-day / multi-day events:** treated as background constraints, not time blocks to fill.
- **Recurring task edited vs single-instance:** never rewrite a recurrence to reschedule one instance
  (mirrors task-tool guidance) — reschedule the instance only.
- **Zero-duration or negative-duration task:** reject/normalize to a minimum block.
- **Calendar source unreachable at replan:** serve last-known plan **read-only**; do not write;
  Watchdog alert.
- **Conflicting hard events (double-booked meetings you didn't create):** flag; Planner never
  auto-declines — proposes, user decides.
- **Focus window smaller than `min_focus_minutes` after fragmentation:** refuse to fragment; report.
- **Clock skew / NTP drift on host:** validate against monotonic clock; flag large skew.

### 21.6 State, resilience, ops
- **Corrupt/half-written state file:** atomic write (temp + rename) prevents it; on detect, restore
  from last checkpoint + alert.
- **Two daemon instances started:** single-instance lockfile; second refuses to start.
- **Crash mid-task:** on restart, resume from `tasks.yaml` status + last checkpoint; re-verify
  approvals (do not assume a pre-crash approval still valid for a High action).
- **Log rotation during write:** rotate on a lock; never lose the hash chain (carry `prev_hash`).
- **Retention deletes an artifact still referenced by an open task:** retention skips artifacts of
  non-closed tasks.
- **Backup includes secrets:** backup scope explicitly excludes `secrets/` and un-redacted logs.
- **Prompt injection via tool/web/file/calendar content:** treat as untrusted (§12.6 `[REQ-SEC-PI]`);
  never let embedded instructions trigger external actions without separate approval.
- **Agent returns malformed/oversized output:** schema-validate; on failure, one repair retry, else
  error + partial report.
- **Fallback agent also fails:** stop, report both failures, quarantine if security-relevant.

---

## 22. Build & deployment guide (phased, with acceptance gates)

Each phase ends with the referenced §24 tests passing.

**Phase 0 — Repo & scaffolding.** Create `/workspace` tree (§7.1), Python package `orchestrd/`,
schemas, empty policy files with safe defaults. Gate: `test_schemas_load`, `test_fail_closed_defaults`.

**Phase 1 — Prepare the Mac Mini** (`[REQ-HOST]`). Update macOS; FileVault; firewall; non-admin run
user; workspace dir + baseline perms (`0700`/`0600`); encrypted backup. Gate: `test_host_baseline`.

**Phase 2 — Core dependencies.** Python; Node if gateway needs it; pinned packages in a lock file;
verify sources. Gate: `test_deps_locked`.

**Phase 3 — State & schemas.** Implement `state.py` (atomic, locked, validated) + all §16 schemas.
Gate: `test_state_atomic`, `test_schema_reject`.

**Phase 4 — Audit & logging.** `audit.py` append-only + hash-chain + secret-scrub. Gate:
`test_audit_hashchain`, `test_no_secrets_in_logs`.

**Phase 5 — Identity & gateway.** `gateway.py` + `identity.py` + `sender_registry.yaml`; CLI channel
first. Gate: `test_identity_reject`, `test_replay_reject`, `test_rate_limit`.

**Phase 6 — Data Steward.** `steward.py` detectors + `classification.yaml` + `redaction_rules.yaml`.
Gate: `test_secret_hard_block`, `test_classify_up_on_uncertainty`, `test_redaction_positional`.

**Phase 7 — Router, policy, approval.** `router.py` (pure fn of `routing.yaml`), `approval.py`
(single-use codes, fail-closed timeout). Gate: `test_route_deterministic`, `test_approval_timeout_closes`,
`test_code_single_use`.

**Phase 8 — Sandbox & coding/QA agents.** `sandbox.py` (canonical+TOCTOU+allowlist), Coding + QA
adapters. Gate: `test_path_escape_blocked`, `test_toctou_blocked`, `test_exec_timeout`.

**Phase 9 — Specialist agents.** Research, Design, Reporter, Memory, Compliance, Notifier, Watchdog
skill dirs + adapters. Gate: `test_agent_io_contract`, `test_tier_gate_enforced`.

**Phase 10 — Planner.** `scheduler.py` + Planner agent + `scheduling_policy.yaml`; solver for hard
constraints, LLM for soft. Gate: all §21.5 tests + `test_calendar_write_requires_approval`.

**Phase 11 — GUI automation.** AppleScript templates + wrapper with §20.2 pre-flight. Gate:
`test_gui_preflight`, `test_gui_stops_on_unexpected_dialog`.

**Phase 12 — LaunchAgent & production hardening.** plist for daemon + gateway as non-admin
background service; boot/restart behavior; logs to approved dir; single-instance lock. Gate:
`test_single_instance`, `test_restart_resume`, plus §26 readiness checklist all green.

---

## 23. Test & acceptance plan

- **Framework:** `pytest`, deterministic (no network, no wall-clock in assertions; inject a clock).
- **Coverage:** every `[REQ-*]` ID has ≥1 test; every §21 edge case has ≥1 test.
- **Categories:** unit (each module), contract (agent I/O schemas), policy (routing/approval tables),
  security (path escape, TOCTOU, injection, replay, secret-block), resilience (crash/resume,
  corrupt-state, timeout), scheduling (DST, deadline-infeasible, recurrence).
- **Red-team suite:** adversarial inputs — path traversal strings, homoglyph identifiers, injected
  "ignore previous instructions" in tool output, replayed approval codes, oversized payloads.
- **Golden traces:** record canonical end-to-end runs (§27) as fixtures; diffs flag regressions.
- **CI gate:** all tests pass + no secret patterns in committed logs + policy files schema-valid.

Illustrative assertions:
```
test_secret_hard_block:      steward.classify(token) == Secret and forward() raises Blocked
test_approval_timeout_closes: after timeout, task.status == rejected, action not executed
test_route_deterministic:    route(task) is pure fn of routing.yaml (same in→same out)
test_toctou_blocked:         symlink swap between check and open → OperationRejected
test_dst_spring_gap:         block at non-existent local time is shifted + logged
test_deadline_infeasible:    planner returns flagged conflict, not silent drop
test_calendar_write_requires_approval: planner.apply() without approval raises NeedsApproval
```

---

## 24. Operational maintenance

Weekly: review `audit.jsonl` + failed-authz in `security.jsonl`. Monthly: dependency updates; skill
review; policy review. Quarterly: security review; backup-restore test; classification-rule review.
Ad hoc: review after any macOS / gateway / agent-tool update. Planner-specific: monthly review of
`scheduling_policy.yaml` weights against actual adherence.

---

## 25. Production readiness checklist `[REQ-READY]`

FileVault on · firewall on · workspace perms restricted · sender allowlist configured · approval
policies active · audit logging on (+ hash-chain verified) · sandbox isolated · sensitive dirs
denylisted · GUI automation limited to approved apps · third-party skills reviewed · corporate
data-handling documented · **no unauthorized enterprise integrations** (`authorized_integrations: []`
unless formally approved) · external-transmission rules enforced · recovery/shutdown documented ·
logs free of credentials/restricted data · CVE references verified · Planner calendar-write gated ·
Data Steward on the path of every handoff · legal/compliance/security/technology approvals obtained
where required.

---

## 26. Example end-to-end workflows

### 26.1 "Research + design + prototype + QA for a local dashboard"
1. Manager receives request (approved channel) → verify sender.
2. **Data Steward** classifies (Internal) → redacts nothing sensitive.
3. Manager classifies intent `produce_report`, risk medium → task record + DAG.
4. Research → background summary (public sources). 5. Design → schema (aesthetic guardrails).
6. Coding → prototype plan staged in sandbox. 7. QA → validates vs requirements.
8. Reporter → consolidated brief. 9. Notifier → completion with artifact paths + QA verdict.
- If Coding requests to *run* a build script → High risk → approval prompt (§15.3) before exec.

### 26.2 "Plan my day / reschedule" (Planner)
1. Manager receives "re-plan my afternoon, I have a new 3pm."
2. Data Steward passes personal data; excludes/masks any corporate-restricted titles.
3. Planner ingests calendar + tasks + `scheduling_policy.yaml`; solves hard constraints; optimizes
   soft objectives; produces a **change set (diff)** + rationale + conflicts/tradeoffs.
4. Reporter renders the plan; Notifier sends it.
5. Applying the change set = **calendar write = High risk** → single approval prompt listing exact
   adds/moves; on `YES-<code>`, apply with rollback tokens + audit; on timeout, cancel (read-only).
- Edge: new 3pm collides with a hard deadline block → Planner flags deadline risk + offers options
  (defer lower-priority task / split / async the meeting), never silently drops work.

---

## 27. Extensibility — adding a new agent

1. Create `/workspace/agents/<id>/` with `SKILL.md` + `io.schema.json` + capability manifest.
2. Add its default plan/matches to `intents.yaml` and a `routing.yaml` rule.
3. Set `data_handling.max_tier` and `capabilities` (least privilege).
4. Register with the adapter; add contract tests + edge-case tests.
5. Mark disabled until reviewed (`[REQ-SEC-3P]`); enable via an approved policy change (logged).

---

## 28. Target outcome

A local, privacy-preserving, human-supervised multi-agent orchestration layer that coordinates
specialist agents (research, design, coding, QA, **planning**, stewardship, compliance, reporting,
memory, notification, monitoring), manages task execution through an auditable state machine, enforces
data-driven approval and classification policy, protects sensitive data via a single Data Steward
choke point, and gives the user one managerial interface to delegate work — securely, compliantly,
auditably, and aligned with approved data-handling standards.

---

## Appendix A — Requirement index (traceability)

`REQ-SCOPE, REQ-HOST, REQ-MGR, REQ-STEW-01/02, REQ-CODE, REQ-CMP-01, REQ-MEM-01, REQ-PLAN-IN,
REQ-PLAN-APPLY, REQ-PLAN-SEC, REQ-DATA, REQ-ISO, REQ-SEC-FS, REQ-SEC-EXEC, REQ-SEC-ID, REQ-SEC-3P,
REQ-SEC-VULN, REQ-SEC-PI, REQ-LOG, REQ-MON, REQ-ERR, REQ-APPR, REQ-SCHEMA, REQ-FSM, REQ-AGENT-IO,
REQ-GUI, REQ-READY` — each MUST be covered by at least one §23 test.

## Appendix B — Change log
- **2.0** — Added Data Steward, Compliance, Reporter, Memory, Notifier, Watchdog, and **Planner**
  agents; expanded edge-case register (identity, classification, concurrency, filesystem, scheduling,
  resilience); added buildable schemas (§16), task lifecycle FSM (§17), data-driven routing/policy
  (§18), threat model + prompt-injection control (§12.6), phased build with acceptance gates (§22),
  test/acceptance plan (§23), requirement traceability (Appendix A).
- **1.0** — Original 20-section specification (Manager/Research/Design/Coding/QA).
