# AGENTIC SYSTEMS LAB
# Project APEX — Implementation Progress & Decision Log

**Purpose:** Living project tracker. Update this document whenever a decision is made, a milestone changes, or implementation work is completed.

**Last initialized:** 2026-12-17  
**Status:** Architecture and planning stage. No APEX platform implementation is confirmed by this document.

---

## 1. Current Project State

### Vision
Build an autonomous AI-powered game studio that discovers, develops, publishes (with human approval), monetizes, and continuously improves a portfolio of mobile games.

### Confirmed business decisions
- [x] Multi-game portfolio strategy.
- [x] Autonomous development within configured boundaries.
- [x] Human approval required for public production releases.
- [x] Human approval required for major spending.
- [x] APEX needs a reusable Agent Harness.
- [x] The Master Orchestrator and Agent Harness have separate responsibilities.

### Proposed technical direction — not yet final
- [ ] Python + FastAPI backend.
- [ ] PostgreSQL.
- [ ] pgvector if retrieval needs justify it.
- [ ] Temporal or another durable workflow engine after proof of concept.
- [ ] Docker or equivalent isolated execution workers.
- [ ] Claude Code adapter after validating its current automation and permission interfaces.
- [ ] MCP and internal APIs for integrations.
- [ ] Next.js + TypeScript dashboard.
- [ ] OpenTelemetry.

---

## 2. Source-of-Truth Documents

| File | Purpose | Status |
|---|---|---|
| `APEX_MASTER_CONTEXT.md` | Business vision, requirements, organizational model, autonomy and roadmap | Created from supplied master context |
| `APEX_AGENT_HARNESS_ARCHITECTURE.md` | Harness responsibilities, execution lifecycle, controls, adapter strategy and MVP | Created |
| `APEX_TECHNICAL_ARCHITECTURE.md` | Platform components, boundaries, data model, APIs, workflows, security and deployment | Created as proposed architecture |
| `APEX_IMPLEMENTATION_PROGRESS.md` | Current status, decisions, milestones, blockers and next actions | Created; living tracker |

The Master Context defines **what and why**. The Technical Architecture defines **how the platform may be built**. The Harness document defines **how individual agents execute controlled work**. This Progress document records **what has actually been decided or implemented**.

---

## 3. Decisions Register

Use `CONFIRMED`, `PROPOSED`, `PENDING`, or `REJECTED`. Do not silently promote a proposal into a confirmed decision.

| ID | Decision | Current status | Notes |
|---|---|---|---|
| ADR-001 | Multi-game portfolio | CONFIRMED | Studio manages multiple independent games |
| ADR-002 | Autonomy and approval policy | CONFIRMED | Human approval for public releases and major spending |
| ADR-003 | Hosting model | PENDING | Cloud-first, local-first, or hybrid |
| ADR-004 | Initial publishing platform | PENDING | Android first, Android+iOS, or web first |
| ADR-005 | Coding-agent strategy | PENDING | Existing agent first, custom from start, or hybrid. Was also listed as confirmed; mehtab set it back to pending on 2026-12-18. The harness PoC (approved 2026-12-18) uses a custom model adapter and does not decide this |
| ADR-006 | Backend technology | PROPOSED | Python + FastAPI |
| ADR-007 | Primary database | PROPOSED | PostgreSQL |
| ADR-008 | Workflow engine | PROPOSED | Evaluate Temporal and alternatives |
| ADR-009 | Coding-agent integration | PROPOSED | Evaluate Claude Code adapter and supported controls |
| ADR-010 | Workspace isolation | PROPOSED | Isolated containers/workers, threat-model dependent |
| ADR-011 | First game concept/engine | PENDING | Select after opportunity and technical evaluation |
| ADR-012 | Cloud provider | PENDING | Depends on hosting decision and cost constraints |
| ADR-013 | Model provider/fallback | PENDING | Define quality, cost, latency and availability policy |
| ADR-014 | Major-spending threshold | PENDING | Define amount, currency, recurrence and approval scope |

For each new material decision, add an ADR file under `docs/decisions/` or record the decision here with rationale and date.

---

## 4. Milestone Tracker

### Milestone 0 — Architecture and decisions
- [ ] Confirm hosting model.
- [ ] Confirm initial publishing platform.
- [ ] Confirm coding-agent execution strategy.
- [ ] Define initial infrastructure and model budget.
- [ ] Define major-spending approval threshold.
- [ ] Define initial threat model.
- [ ] Define task contract schema.
- [ ] Define agent execution result schema.
- [ ] Write initial Architecture Decision Records.

### Milestone 1 — Platform foundation
- [x] Create repository and project skeleton. (2026-12-17, [PR #1](https://github.com/mehtabismail/agentic-systems-lab/pull/1): phase folders, uv workspace, docs, ADR/checkpoint templates; lint and type checks pass)
- [ ] Create FastAPI application (if selected).
- [ ] Configure database and migrations.
- [ ] Implement organization and project entities.
- [ ] Implement project CRUD.
- [ ] Implement agent profile registry.
- [ ] Implement execution record and event models.
- [ ] Create minimal dashboard.

### Milestone 2 — Minimal Agent Harness
- [ ] Validate task contracts.
- [ ] Implement one agent adapter.
- [ ] Provision isolated disposable workspace.
- [ ] Implement tool registry.
- [ ] Implement permission checks.
- [ ] Implement execution events and logs.
- [ ] Implement timeout and cancellation.
- [ ] Implement structured result and artifact collection.
- [ ] Implement deterministic output validation.
- [ ] Test denied and cross-project tool access.

### Milestone 3 — Coding workflow
- [ ] Integrate selected coding agent.
- [ ] Checkout assigned repository and commit.
- [ ] Create task branch.
- [ ] Execute bounded coding task.
- [ ] Run tests and collect reports.
- [ ] Create pull request.
- [ ] Collect CI/check results.
- [ ] Record usage and cost where available.

### Milestone 4 — Durable orchestration
- [ ] Select and integrate workflow engine.
- [ ] Implement task dependencies.
- [ ] Implement parallel branches.
- [ ] Implement retries and recovery.
- [ ] Implement approval waits.
- [ ] Implement escalation and cancellation.
- [ ] Test recovery after worker restart.

### Milestone 5 — First game production workflow
- [ ] Opportunity research workflow.
- [ ] Feasibility assessment.
- [ ] PRD generation and validation.
- [ ] Game engine evaluation.
- [ ] Repository/project initialization.
- [ ] Development and QA workflow.
- [ ] Android internal build, if Android-first is selected.

### Milestone 6 — Publishing and LiveOps
- [ ] Store metadata preparation.
- [ ] Internal testing integration.
- [ ] Approval-bound production release.
- [ ] Analytics integration.
- [ ] Crash reporting.
- [ ] Advertising integration.
- [ ] LiveOps analysis and task generation.

### Milestone 7 — Multi-game portfolio
- [ ] Concurrent project workflows.
- [ ] Enforced project isolation.
- [ ] Studio-level shared knowledge.
- [ ] Project-level budgets and cost attribution.
- [ ] Portfolio analytics.
- [ ] Scheduling and opportunity discovery.

---

## 5. Current Implementation Inventory

Only list components here after they have actually been implemented and verified.

| Component | Status | Evidence / location | Notes |
|---|---|---|---|
| Master context document | DOCUMENT CREATED | `APEX_MASTER_CONTEXT.md` | Source copied from user-provided context |
| Harness architecture document | DOCUMENT CREATED | `APEX_AGENT_HARNESS_ARCHITECTURE.md` | Architecture specification, not implementation |
| Technical architecture document | DOCUMENT CREATED | `APEX_TECHNICAL_ARCHITECTURE.md` | Proposed design |
| Progress tracker | DOCUMENT CREATED | `APEX_IMPLEMENTATION_PROGRESS.md` | Initialized |
| Repository skeleton | IMPLEMENTED | [PR #1](https://github.com/mehtabismail/agentic-systems-lab/pull/1), repo root | Structure and tooling only; no APEX platform code. Layout ADR 0015 still Proposed |
| Backend | NOT STARTED | — | — |
| Database | NOT STARTED | — | — |
| Agent harness code | NOT STARTED | — | Documented, not implemented |
| Orchestrator | NOT STARTED | — | — |
| Dashboard | NOT STARTED | — | — |
| Game project | NOT STARTED | — | First game not selected |

---

## 6. Current Blockers and Open Questions

1. Hosting model has not been confirmed.
2. Initial publishing platform has not been confirmed.
3. Coding-agent execution strategy has not been confirmed.
4. Cloud provider and initial operating budget have not been defined.
5. Major-spending approval threshold has not been defined.
6. First game opportunity and engine have not been selected.
7. Coding-agent integration capabilities and permission boundaries must be verified against current official documentation and a working proof of concept.
8. Workflow engine selection requires a prototype and operational comparison.

---

## 7. Immediate Next Actions

1. Decide the hosting model.
2. Decide the initial publishing platform.
3. Decide the coding-agent execution strategy.
4. Define an initial monthly infrastructure/model budget and major-spending threshold.
5. Write ADRs for those choices.
6. Define the minimal task contract and `AgentExecutionResult` schema.
7. Build a small harness proof of concept using a disposable repository.
8. Verify workspace isolation, tool authorization, cancellation, event logging, validation, and artifact collection.
9. Only after the proof of concept works, connect it to a durable studio workflow.

---

## 8. Session Handoff Template

At the end of each substantial work session, update this section:

### Session date
`YYYY-MM-DD`

### Objective
What were we trying to accomplish?

### Work completed
- 

### Decisions made
- 

### Files/code changed
- 

### Tests and evidence
- 

### Problems/blockers
- 

### Next exact action
- 

### Context to preserve
What must the next session know to continue without repeating work?

---

## 9. Update Rules

- Record only work that has actually been completed.
- Link decisions to evidence, prototypes, or official documentation where applicable.
- Keep pending questions visible.
- Do not claim a feature is complete because an agent generated code; require tests or other verification.
- Record failed experiments because they prevent repeated work.
- Update the status and next action after every significant milestone.
- Keep this file concise enough to scan, but specific enough to resume work.
