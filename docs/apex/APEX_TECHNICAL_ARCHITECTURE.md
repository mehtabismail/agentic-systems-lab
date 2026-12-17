# AGENTIC SYSTEMS LAB
# Project APEX — Technical Architecture Specification

**Status:** Proposed architecture baseline; validate through prototypes before treating technology choices as final.  
**Parent context:** `APEX_MASTER_CONTEXT.md`  
**Harness specification:** `APEX_AGENT_HARNESS_ARCHITECTURE.md`

---

## 1. Purpose and Scope

This document describes how the APEX platform can be decomposed into deployable modules, domain boundaries, data flows, APIs, and infrastructure.

APEX is an AI-powered game studio managing a portfolio of independently developed and operated games. Its lifecycle spans opportunity discovery, research, product definition, engine selection, design, development, QA, build generation, internal distribution, human-approved production publishing, analytics, monetization, and LiveOps.

The central architectural rule is:

> Deterministic platform services own state, permissions, budgets, approvals, and side effects. Agents provide reasoning and perform bounded tasks through the Agent Harness. The Master Orchestrator coordinates the business workflow.

This is a proposed architecture, not a claim that the system already exists.

## 2. Confirmed Decisions and Open Decisions

### Confirmed
- APEX is an autonomous AI game studio, not a client software agency.
- Business strategy is a multi-game portfolio.
- Agents may autonomously research, plan, design, develop, test, and prepare internal builds within configured limits.
- Public production releases require human approval.
- Major spending requires human approval.
- Each game needs isolated project data, repository, workspace, credentials, configuration, analytics, and memory.
- Game engine selection should be based on each game's requirements.
- The platform needs a reusable agent harness and a separate studio orchestrator.

### Proposed, not yet validated
- Python and FastAPI for backend services.
- PostgreSQL as the primary relational database.
- pgvector for semantic retrieval if justified.
- Temporal as a durable workflow engine.
- Docker or equivalent isolated workers.
- Claude Code as the initial coding-agent integration.
- MCP and internal APIs for tool integration.
- Next.js and TypeScript for the dashboard.
- OpenTelemetry for traces and metrics.

### Still open
- Cloud-first, local-first, or hybrid hosting.
- Android-first, simultaneous Android/iOS, or web-first publishing.
- Exact coding-agent adapter and supported automation interface.
- Cloud provider and deployment topology.
- Initial budget and major-spending approval threshold.
- First game concept and selected engine.
- Final workflow engine after a proof of concept.

## 3. System Context

```mermaid
flowchart TD
    H[Human Owner] --> UI[APEX Studio Dashboard]
    UI --> API[APEX Application API]
    API --> CP[Control Plane]
    CP --> WF[Durable Workflow Engine]
    CP --> POL[Policy and Approval Service]
    CP --> REG[Agent and Tool Registry]
    WF --> ORCH[Master Orchestrator]
    ORCH --> TASK[Task Manager]
    TASK --> HARNESS[Agent Harness]
    HARNESS --> ADAPTER[Agent / Model Adapters]
    HARNESS --> TOOLS[Controlled Tool Executor]
    HARNESS --> WS[Isolated Workspaces]
    TOOLS --> EXT[GitHub, Research, Build, Store, Analytics APIs]
    HARNESS --> OBS[Logs, Traces, Metrics, Artifacts]
    CP --> DB[(PostgreSQL)]
    OBS --> DB
    HARNESS --> KNOW[Knowledge and Memory Services]
    KNOW --> DB
```

The dashboard is a user interface, not the authority for permissions. Every privileged action must be authorized server-side.

## 4. Logical Architecture and Module Boundaries

Start with a modular backend and separate worker processes. Do not introduce microservices solely for organizational neatness. Split services when isolation, scaling, deployment ownership, or reliability requires it.

### 4.1 Presentation Layer
Responsibilities:
- Studio dashboard and portfolio views.
- Game project detail pages.
- Opportunity and research reports.
- Workflow/task timeline.
- Agent execution viewer.
- Approval inbox.
- Build and release history.
- Cost and performance reporting.
- Administrative configuration.

Proposed stack: Next.js, React, TypeScript.

### 4.2 Application API
Responsibilities:
- Authentication and authorization.
- Request validation.
- API composition.
- Project and portfolio operations.
- Command submission.
- Query endpoints.
- Idempotency for mutating requests.
- Audit event creation.

Proposed stack: FastAPI and Pydantic.

### 4.3 Control Plane
Modules:
- Organization and portfolio management.
- Game project management.
- Opportunity pipeline.
- Task manager and dependency graph.
- Master orchestrator.
- Agent profile registry.
- Tool registry.
- Policy and approval service.
- Budget and quota manager.
- Scheduler.
- Workflow integration.

Control-plane services own business state and decide which work may be initiated.

### 4.4 Execution Plane
Modules:
- Agent Harness.
- Agent adapters.
- Context assembly.
- Tool execution gateway.
- Workspace manager.
- Execution workers.
- Memory access interface.
- Output validation and evaluation.
- Artifact collection.
- Execution event reporting.

See `APEX_AGENT_HARNESS_ARCHITECTURE.md` for the detailed harness contract.

### 4.5 Integration Layer
Adapters for:
- LLM/model providers.
- Coding agents.
- Web and market research.
- GitHub.
- Game engines and build tools.
- Android build infrastructure.
- Apple build infrastructure, when selected.
- Google Play Developer API.
- App Store Connect API.
- Analytics and crash reporting.
- Advertising providers.

External integrations must be wrapped behind explicit interfaces. Do not let domain logic depend directly on vendor-specific response shapes.

### 4.6 Data and Knowledge Layer
- PostgreSQL for transactional and workflow metadata.
- Object storage for artifacts, reports, builds, screenshots, and logs.
- pgvector or another retrieval index only where semantic retrieval adds value.
- Search/indexing pipeline for approved knowledge.
- Audit and observability storage with retention policies.

## 5. Suggested Backend Module Structure

A possible initial monorepo structure:

```text
apex/
├── apps/
│   ├── api/                       # FastAPI application
│   ├── worker/                    # Background execution workers
│   └── dashboard/                 # Next.js application
├── packages/
│   ├── domain/                    # Domain entities and business rules
│   ├── contracts/                 # Pydantic schemas / API contracts
│   ├── orchestrator/              # Workflow coordination
│   ├── harness/                   # Agent execution boundary
│   ├── agent_adapters/            # Claude Code, model, custom agents
│   ├── tool_gateway/              # Tool registry and execution
│   ├── policy/                    # Authorization and approval rules
│   ├── workspaces/                # Workspace lifecycle and isolation
│   ├── memory/                    # Scoped retrieval and memory writes
│   ├── evaluation/                # Validators and evaluators
│   ├── integrations/              # GitHub, research, stores, analytics
│   ├── observability/             # Logs, metrics, traces
│   └── config/                    # Settings and feature flags
├── migrations/
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── security/
│   └── end_to_end/
├── infra/
│   ├── docker/
│   ├── deployment/
│   └── observability/
├── docs/
│   ├── architecture/
│   ├── decisions/
│   └── runbooks/
└── README.md
```

This is a logical starting structure. It may be simplified for the first proof of concept.

## 6. Domain Model

Core entities and their responsibilities:

| Entity | Purpose |
|---|---|
| Organization | Studio-level identity and configuration |
| User | Human operator and approver |
| Role / Permission | Human access control |
| GameProject | One independently managed game |
| Opportunity | Candidate market opportunity |
| MarketReport | Research evidence and analysis |
| GameRequirements | Product requirements and acceptance criteria |
| ProductRoadmap | Planned milestones and scope |
| ArchitectureDecision | Engine and technical decisions with rationale |
| AgentProfile | Role, instructions, tools, memory and evaluation policy |
| AgentAdapter | Runtime integration and supported capabilities |
| Task | Bounded unit of work |
| TaskDependency | Dependency between tasks |
| Workflow | Definition of a multi-step process |
| WorkflowExecution | One running instance of a workflow |
| AgentExecution | One harness execution |
| ExecutionEvent | Append-oriented execution and audit event |
| ToolDefinition | Registered tool and its contract |
| ToolExecution | One tool invocation and result |
| Workspace | Isolated execution environment |
| Repository | Source-control metadata |
| Artifact | Report, patch, build, screenshot, or test output |
| Build | Build metadata and artifact reference |
| Release | Release candidate and publishing state |
| Approval | Human decision authorizing a specific action |
| BudgetAllocation | Limits at studio, game, workflow, task, or execution level |
| CostRecord | Measured or estimated cost with provenance |
| MetricSnapshot | Product, engagement, quality, or financial metrics |
| Incident | Operational problem and resolution history |
| MemoryRecord | Scoped, sourced knowledge |
| AuditLog | Security-sensitive action history |

### 6.1 Data ownership and isolation

Every game-specific row should carry a `project_id` or be reachable only through a project-scoped parent. Enforce authorization in service logic and, where appropriate, database row-level security.

Project isolation must apply to:
- Repositories and workspaces.
- Credentials.
- Memory and documents.
- Build artifacts.
- Analytics and ad configuration.
- Store application identifiers.
- Costs and budgets.
- Execution logs and tool access.

Studio-level shared knowledge should be explicitly classified and published into a shared scope. Cross-project access is denied by default.

## 7. Workflow and State Model

### 7.1 Game lifecycle

```mermaid
stateDiagram-v2
    [*] --> Opportunity
    Opportunity --> Researching
    Researching --> Evaluating
    Evaluating --> AwaitingInvestmentApproval
    AwaitingInvestmentApproval --> Planning: Approved
    AwaitingInvestmentApproval --> Paused: Rejected
    Evaluating --> Archived: Not viable
    Planning --> InDevelopment
    InDevelopment --> QA
    QA --> InDevelopment: Defects found
    QA --> InternalTesting: QA passed
    InternalTesting --> InDevelopment: Feedback / defects
    InternalTesting --> AwaitingReleaseApproval
    AwaitingReleaseApproval --> Published: Approved release
    AwaitingReleaseApproval --> InternalTesting: Rejected / changes required
    Published --> LiveOps
    LiveOps --> InDevelopment: Improvement work
    LiveOps --> Paused
    Paused --> LiveOps
    LiveOps --> Archived
```

Actual state transitions must be validated by domain rules. An LLM cannot directly set arbitrary lifecycle states.

### 7.2 Task lifecycle

Suggested states:
- CREATED
- READY
- QUEUED
- RUNNING
- WAITING_FOR_APPROVAL
- VALIDATING
- COMPLETED
- FAILED
- CANCELLED
- BLOCKED

Task state and agent execution state are related but distinct. A task may have multiple execution attempts.

### 7.3 Workflow patterns

Support:
- Sequential dependencies.
- Parallel branches.
- Fan-out/fan-in.
- Approval waits.
- Timers and scheduled checks.
- Retry with bounded policies.
- Compensation for reversible side effects.
- Human escalation.
- Cancellation and pause/resume.

A durable workflow engine is a candidate for orchestration because game production can span hours, days, or longer. Temporal is proposed but not selected until a proof of concept validates developer experience, operational requirements, and deployment cost.

## 8. Orchestration Contracts

The orchestrator should accept an objective and create a validated workflow plan. LLM-generated plans are proposals; deterministic validation checks required steps, permissions, dependencies, budgets, and policy.

A workflow task should include:
- `task_id`
- `workflow_id`
- `project_id`
- `capability`
- `objective`
- `inputs`
- `acceptance_criteria`
- `dependencies`
- `risk_class`
- `required_permissions`
- `budget_reference`
- `deadline`
- `expected_output_schema`
- `context_references`

The orchestrator chooses a suitable agent profile based on capability, availability, cost, quality history, and permissions. It must not grant permissions merely because an agent requests them.

## 9. Agent Harness Integration

The harness is a separate execution subsystem. It receives a task contract and an approved execution policy.

Its responsibilities:
1. Validate task contract.
2. Resolve agent profile and adapter.
3. Obtain policy decision.
4. Provision scoped workspace.
5. Assemble project/task context.
6. Start agent runtime.
7. Mediate tool calls.
8. Enforce time, cost, and resource limits.
9. Record execution events.
10. Validate output and acceptance criteria.
11. Collect artifacts.
12. Return structured result to orchestrator.

The harness does not own the entire game lifecycle or decide whether the studio should invest in a game.

See the harness document for component details, adapter strategy, execution lifecycle, and MVP requirements.

## 10. Tool Gateway and Integration Contracts

All tools should be registered and invoked through a controlled gateway, except for carefully justified internal operations.

A tool definition should contain:
- Stable tool name and version.
- Description.
- Input and output schema.
- Required permission.
- Risk class.
- Project scope requirements.
- Timeout.
- Idempotency behavior.
- Audit requirements.
- Side-effect classification.

Potential interfaces:

```python
class Tool:
    name: str
    input_schema: dict
    output_schema: dict

    async def execute(self, args, execution_context):
        ...
```

The gateway must:
- Validate arguments.
- Authenticate the caller.
- Check project scope.
- Check effective permissions.
- Enforce approval prerequisites.
- Apply rate and budget limits.
- Record the action.
- Redact sensitive data.
- Return a normalized result.

Do not expose unrestricted shell, SQL, or generic HTTP tools to every agent.

## 11. Approval and Policy Architecture

The policy service is authoritative.

At minimum, approval is required for:
- Public production releases.
- Major spending.
- Paid acquisition campaigns.
- Significant recurring commitments.
- Destructive production operations.
- Other high-risk actions defined by policy.

An approval record should bind to the exact proposed action:
- Project.
- Action type.
- Artifact checksum or configuration version where applicable.
- Target environment/store track.
- Amount and currency for spending.
- Purpose.
- Requester.
- Approver.
- Decision and timestamp.
- Expiry/revocation state.

If a release artifact changes after approval, the prior approval must not authorize the new artifact. Approval is not a prompt instruction; it is a verified server-side prerequisite.

## 12. Data Storage Strategy

### PostgreSQL
Use for:
- Users and organization.
- Projects and opportunities.
- Requirements and decisions.
- Tasks and workflow metadata.
- Agent profiles and executions.
- Tool definitions and execution records.
- Approvals and budgets.
- Build/release metadata.
- Metrics snapshots.
- Audit metadata.

### Object storage
Use for:
- Research reports.
- PRDs and design packages.
- Source patches and archives.
- Build artifacts.
- Screenshots and recordings.
- Test reports.
- Large execution logs.

Store object references, checksums, ownership, retention, and provenance in PostgreSQL.

### Vector retrieval
Use pgvector or a separate vector store only after defining retrieval use cases and evaluation criteria. Vector search should complement—not replace—relational source-of-truth records and keyword search.

## 13. Memory and Knowledge Architecture

Memory scopes:
- Studio shared.
- Game project.
- Agent profile.
- Workflow/task.

Each memory record should include:
- Scope and owner.
- Content or object reference.
- Source/provenance.
- Created and updated timestamps.
- Confidence or validation status.
- Freshness/expiry policy.
- Access classification.
- Embedding/index status, if applicable.

Writes to durable memory should be controlled. Agent output should not automatically become trusted organizational knowledge.

## 14. Game Engine Evaluation Service

The engine evaluation service receives structured game requirements and evaluates candidate engines.

Candidate engines mentioned in the APEX vision:
- Godot / GDScript.
- Flutter + Flame.
- HTML5 with PixiJS or Three.js plus Capacitor.
- Unity / C#.

Evaluation dimensions:
- Game genre and mechanics.
- 2D/3D needs.
- Rendering and performance.
- Target platforms.
- Ads and analytics integration.
- Offline behavior.
- Build automation.
- Asset pipeline.
- Team/agent familiarity.
- App size and device requirements.
- Licensing and operational cost.
- Maintainability and ecosystem.

Output should be an Architecture Decision Record:
- Requirements and assumptions.
- Candidate engines.
- Criteria and weights.
- Evidence and source dates.
- Scores and confidence.
- Trade-offs and risks.
- Recommendation and alternatives.

Scoring supports a decision; it does not prove commercial or technical success. Validate the recommendation with a small technical spike for unfamiliar or high-risk engines.

## 15. Game Production Pipeline

A proposed game workflow:

1. Opportunity discovery.
2. Competitor and audience research.
3. Feasibility assessment.
4. Investment approval when required.
5. Concept and PRD.
6. Requirements and acceptance criteria review.
7. Engine and architecture decision.
8. Gameplay, UX, art, and asset design.
9. Repository and project initialization.
10. Implementation task decomposition.
11. Agent-driven development.
12. Automated testing and code review.
13. QA and compliance checks.
14. Internal build generation.
15. Internal distribution and human testing.
16. Release candidate preparation.
17. Human production-release approval.
18. Publishing.
19. Analytics and monetization monitoring.
20. LiveOps and continuous improvement.

Tasks can run in parallel only where dependencies and shared resources permit it.

## 16. Build, CI/CD, and Publishing Boundaries

Separate these capabilities:
- Build initiation.
- Build execution.
- Artifact validation.
- Signing.
- Internal distribution.
- Store metadata preparation.
- Production release submission.

Internal distribution may be automated after quality and policy checks. Public release requires human approval.

Android and iOS build infrastructure differs. iOS generally requires Apple signing assets and macOS-capable build infrastructure. The selected engine may also change the build pipeline. Do not hard-code an Expo/EAS pipeline for every game.

Potential external interfaces:
- GitHub API and GitHub Actions.
- Google Play Developer API.
- App Store Connect API.
- EAS Build where compatible with the selected game technology.
- Dedicated or managed build workers.

## 17. Analytics, Ads, and LiveOps

Use provider adapters so game logic is not coupled to one vendor.

Initial candidates:
- Firebase Analytics.
- Firebase Crashlytics.
- Google AdMob.

Track:
- Acquisition and installs.
- DAU/MAU.
- Session length and frequency.
- D1/D7/D30 retention.
- Level funnel and completion.
- Ad impressions and format.
- eCPM and estimated revenue.
- Crashes and ANRs.
- Ratings and user feedback.
- Infrastructure and operating cost.

LiveOps agents should analyze metrics and propose or implement bounded changes. High-impact production changes and major spending remain approval-gated.

## 18. Security Architecture

Security requirements:
- Least privilege.
- Deny by default.
- Project-scoped credentials.
- Short-lived credentials where possible.
- Secret manager integration.
- No secrets in prompts or ordinary logs.
- Isolated execution workspaces.
- Restricted network egress.
- CPU, memory, disk, and time quotas.
- Tool allowlists and argument validation.
- Audit trails.
- Approval enforcement.
- Emergency stop.
- Backup and recovery.
- Dependency and artifact scanning.
- Prompt-injection defenses for untrusted documents and web content.

A container is one isolation layer, not a complete security guarantee. Review host mounts, runtime privileges, credentials, network policy, and worker identity.

## 19. Reliability and Failure Management

Classify failures:
- Transient provider/network error.
- Agent/model error.
- Tool execution error.
- Invalid task contract.
- Permission denial.
- Invalid output.
- Acceptance test failure.
- Budget exhaustion.
- Timeout.
- Infrastructure failure.
- External service outage.

Use:
- Bounded retries.
- Exponential backoff for transient errors.
- Idempotency keys for side effects.
- Durable workflow checkpoints.
- Cancellation.
- Dead-letter or manual-review path.
- Compensation for reversible operations.
- Human escalation for ambiguous or high-risk failures.

Do not blindly retry non-idempotent actions such as purchases, public publishing, or production configuration changes.

## 20. Observability and Cost Management

Every workflow, task, execution, and tool call should have correlation identifiers.

Capture:
- Workflow and task IDs.
- Project and agent profile.
- Adapter and model identifiers.
- Start/end time.
- Status and retry count.
- Tool calls and permission decisions.
- Token usage and cost where reported.
- Workspace and artifact references.
- Evaluation results.
- Errors and human interventions.

Cost attribution levels:
- Studio.
- Game.
- Workflow.
- Task.
- Agent execution.
- External service.

Provider usage data may be incomplete or delayed. Distinguish measured, provider-reported, estimated, and unknown cost values.

## 21. API Surface (Initial Candidate)

Representative endpoints:

```text
POST   /api/v1/projects
GET    /api/v1/projects
GET    /api/v1/projects/{project_id}
PATCH  /api/v1/projects/{project_id}

POST   /api/v1/opportunities
GET    /api/v1/opportunities
POST   /api/v1/opportunities/{id}/evaluate

POST   /api/v1/workflows
GET    /api/v1/workflows/{workflow_id}
POST   /api/v1/workflows/{workflow_id}/cancel

GET    /api/v1/tasks/{task_id}
GET    /api/v1/executions/{execution_id}
GET    /api/v1/executions/{execution_id}/events
POST   /api/v1/executions/{execution_id}/cancel

GET    /api/v1/approvals
POST   /api/v1/approvals/{approval_id}/decision

GET    /api/v1/projects/{project_id}/builds
GET    /api/v1/projects/{project_id}/releases
GET    /api/v1/portfolio/metrics
```

These are illustrative route candidates, not finalized contracts. Mutating endpoints require authentication, authorization, schema validation, idempotency where appropriate, and audit events.

## 22. Deployment Topology

A practical first deployment may contain:
- Web dashboard.
- API service.
- Workflow worker(s).
- Agent execution worker(s).
- PostgreSQL.
- Object storage.
- Workflow engine.
- Observability stack.
- Secret manager.

Keep API processes separate from long-running agent execution. A request should enqueue or start a durable workflow and return an identifier rather than holding an HTTP connection open for an entire coding task.

The exact cloud/local/hybrid topology remains undecided.

## 23. Testing Strategy

### Unit tests
- Domain rules.
- State transitions.
- Policy decisions.
- Schema validation.
- Cost calculations.
- Permission checks.

### Integration tests
- Database repositories.
- Workflow engine.
- Tool gateway.
- Workspace manager.
- Agent adapters.
- GitHub integration.
- Artifact storage.

### Security tests
- Cross-project access attempts.
- Unauthorized tool calls.
- Secret leakage.
- Path traversal.
- Command restrictions.
- Prompt-injection attempts.
- Approval bypass attempts.
- Resource exhaustion.

### End-to-end tests
- Create a game project.
- Submit a bounded task.
- Execute through the harness.
- Validate output.
- Create a pull request.
- Verify approval gates.
- Recover from worker restart.

## 24. Architecture Decision Records

Maintain an ADR for each material decision:
- Context and problem.
- Requirements.
- Options considered.
- Evaluation criteria.
- Decision.
- Consequences.
- Risks.
- Evidence and references.
- Date and status.

Initial ADRs:
1. Hosting model.
2. Workflow engine.
3. Agent/coding adapter strategy.
4. Workspace isolation and execution provider.
5. Database and artifact storage.
6. First game engine.
7. Android/iOS publishing order.
8. Model provider and fallback policy.

## 25. Implementation Sequence

### Milestone 0 — Architecture and decisions
- Confirm hosting, platform, and coding-agent strategy.
- Create initial ADRs.
- Define task and execution contracts.
- Define threat model and permission matrix.

### Milestone 1 — Minimal platform foundation
- FastAPI skeleton.
- PostgreSQL schema and migrations.
- Project CRUD.
- Agent profile registry.
- Execution record model.
- Basic dashboard.

### Milestone 2 — Minimal harness proof of concept
- Task contract validation.
- One adapter.
- Disposable isolated workspace.
- Tool allowlist.
- Permission checks.
- Execution events.
- Timeout and cancellation.
- Structured result and artifact collection.

### Milestone 3 — Coding workflow
- GitHub repository checkout.
- Coding-agent adapter.
- Branch and pull request handling.
- Test execution.
- CI status collection.
- Cost/usage metadata.

### Milestone 4 — Durable orchestration
- Workflow engine integration.
- Dependencies and parallel branches.
- Retry and recovery.
- Approval waits.
- Human escalation.

### Milestone 5 — First game production workflow
- Research and PRD.
- Engine decision.
- Game project template.
- Development and QA.
- Android internal build.

### Milestone 6 — Publishing and operations
- Store preparation.
- Approval-bound production release.
- Analytics, crashes, and ads.
- LiveOps task generation.

### Milestone 7 — Multi-game portfolio
- Concurrent game workflows.
- Strict project isolation.
- Studio-level shared knowledge.
- Portfolio budgets and metrics.

## 26. MVP Acceptance Criteria

APEX v0.1 should be considered successful when it can:

1. Create and manage a game project.
2. Accept a bounded development objective.
3. Produce a validated task contract.
4. Authorize a developer profile.
5. Provision an isolated workspace.
6. Execute an existing coding agent through an adapter.
7. Restrict repository and tool access.
8. Record events and execution state.
9. Run tests and deterministic validation.
10. Collect artifacts and a pull request reference.
11. Return a structured result to the orchestrator.
12. Stop or cancel execution safely.
13. Attribute usage/cost where measurable.
14. Demonstrate that no public publishing capability is available to the developer agent.

## 27. Key Risks and Mitigations

| Risk | Mitigation |
|---|---|
| Agents report success without evidence | Deterministic acceptance checks and artifact verification |
| Cross-game data leakage | Project-scoped authorization and isolated workspaces |
| Prompt injection | Treat external content as untrusted; constrain tools |
| Uncontrolled spending | Budgets, quotas, approval gates |
| Provider lock-in | Adapter contracts and capability testing |
| Long-running task loss | Durable workflow state and recovery |
| Unsafe command execution | Isolated workers, allowlists, resource/network limits |
| Duplicate side effects | Idempotency and action-specific retry policy |
| Poor game quality | QA gates, device testing, human internal testing |
| Overengineering | Modular monolith first; split only for clear reasons |

## 28. Reference Documentation

Use official and current documentation when validating implementation choices:

- FastAPI: https://fastapi.tiangolo.com/
- Pydantic: https://docs.pydantic.dev/
- PostgreSQL: https://www.postgresql.org/docs/
- pgvector: https://github.com/pgvector/pgvector
- Temporal: https://docs.temporal.io/
- Model Context Protocol: https://modelcontextprotocol.io/
- Claude Code: https://docs.anthropic.com/en/docs/claude-code/overview
- GitHub Actions: https://docs.github.com/en/actions
- Google Play Developer API: https://developers.google.com/android-publisher
- App Store Connect API: https://developer.apple.com/app-store-connect/api/
- OpenTelemetry: https://opentelemetry.io/docs/

Verify current API behavior, product terms, and supported automation interfaces before implementation.

---

## Appendix A — Architecture Guardrails

- Do not let an LLM directly mutate authoritative workflow state.
- Do not use prompts as the security boundary.
- Do not give every agent all tools.
- Do not put production secrets into model context.
- Do not share unrestricted workspaces across games.
- Do not treat agent self-report as validation.
- Do not retry irreversible side effects blindly.
- Do not permit an agent to approve its own privileged action.
- Do not assume the selected game engine uses the same build pipeline as another game.
- Do not introduce distributed microservices before the modular boundaries and operational needs justify them.

## Appendix B — Next Working Session

The next architecture session should resolve the three still-open decisions:
1. Hosting model.
2. Initial publishing platform.
3. Coding-agent execution strategy.

Then define the first ADRs and implement the minimal harness proof of concept against a disposable sample repository.
