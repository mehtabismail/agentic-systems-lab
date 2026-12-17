# AGENTIC SYSTEMS LAB
## Master Project Context: Project APEX — Autonomous AI Game Studio

**Document purpose:** This document is the central source of truth for the vision, requirements, architecture, technical direction, operating model, and implementation roadmap of Project APEX.

**Project relationship:**
- Agentic Systems Lab is the learning, research, experimentation, and architectural foundation.
- Project APEX is the real-world commercial capstone that applies the knowledge gained from Agentic Systems Lab.

---

# 1. Executive Vision

I want to build an AI-powered autonomous company that operates as a mobile game studio.

The company will be called **Project APEX**.

APEX should be capable of independently discovering game opportunities, researching markets, validating ideas, defining requirements, selecting appropriate technologies, designing and developing games, testing them, preparing releases, publishing approved games, monitoring performance, monetizing through advertisements, and continuously improving its products.

The long-term objective is to create a persistent AI-powered game development organization that can manage multiple independent games simultaneously.

I do not want to build a traditional software development agency that creates applications for clients.

I want to build a company that owns, develops, publishes, operates, and improves its own portfolio of mobile games.

The system should work continuously rather than only responding to individual prompts.

I should be able to provide a high-level business objective, and the system should turn that objective into an organized sequence of research, planning, development, testing, deployment, and operational activities.

The human role should primarily be strategic supervision, approval of important decisions, financial control, and handling exceptional situations.

## Core objective

Build an autonomous AI Game Studio capable of:

1. Discovering promising mobile game opportunities.
2. Researching market demand and competition.
3. Evaluating business and monetization feasibility.
4. Selecting suitable game concepts.
5. Preparing product requirements and development plans.
6. Dynamically selecting the best game engine and technology.
7. Designing gameplay, interfaces, and visual assets.
8. Developing games through specialist AI agents.
9. Testing, reviewing, and debugging game projects.
10. Managing GitHub repositories and development workflows.
11. Producing Android and eventually iOS builds.
12. Publishing approved games to app stores.
13. Integrating advertising and analytics.
14. Monitoring user engagement, retention, crashes, and revenue.
15. Improving existing games through fixes, new levels, events, and gameplay updates.
16. Managing a portfolio of independent games.
17. Repeating the discovery-to-operation cycle continuously.

---

# 2. Relationship Between Agentic Systems Lab and APEX

These are two connected but distinct parts of the overall initiative.

## 2.1 Agentic Systems Lab

Agentic Systems Lab is the long-term learning and research environment.

Its objective is to develop deep expertise in:

- Agentic AI engineering.
- Multi-agent architectures.
- Autonomous workflow orchestration.
- LLM application engineering.
- Custom agent development.
- Tool calling and MCP.
- Agent memory systems.
- Planning and task decomposition.
- Agent collaboration and delegation.
- Long-running autonomous workflows.
- Human-in-the-loop systems.
- Evaluation and observability.
- Reliable production agent systems.
- Security and permission management.
- Autonomous software development.

The ultimate professional goal is to become an **Agentic Systems Architect** capable of designing, implementing, deploying, and operating sophisticated autonomous systems.

## 2.2 Project APEX

APEX is the practical commercial application of those capabilities.

It should not be developed as a collection of disconnected AI demos.

It should become a functioning platform that uses agentic engineering principles to operate a real game studio.

Every important technical concept learned in Agentic Systems Lab should ideally be applied to APEX through a real implementation, experiment, or architectural decision.

Examples:

| Learning topic | Application in APEX |
|---|---|
| Custom agent loops | Research and development agents |
| Tool calling | GitHub, analytics, game engines, app stores |
| RAG | Research and project knowledge |
| Agent memory | Persistent game and studio knowledge |
| MCP | Standardized integration with external tools |
| Multi-agent systems | Specialist studio departments |
| Workflow orchestration | Complete game production lifecycle |
| Evaluation | Code, gameplay, research, and release quality |
| Observability | Agent execution and production monitoring |
| Security | Credentials, approvals, permissions, and isolation |

---

# 3. Business Model

APEX will operate a multi-game portfolio.

Instead of depending on one game, the studio should continuously discover and evaluate opportunities and develop multiple independent products.

Each game should have its own:

- Product identity.
- Repository.
- Technology stack.
- Requirements.
- Architecture.
- Agent executions.
- Development history.
- Build configuration.
- Store listing.
- Analytics.
- Advertising configuration.
- Revenue and cost records.
- Operational memory.

The studio should share reusable knowledge, templates, skills, and engineering standards across games without mixing confidential project data or credentials.

## 3.1 Primary revenue model

The initial business model will primarily rely on advertising.

Potential advertising formats:

- Rewarded video advertisements.
- Interstitial advertisements.
- Banner advertisements.
- App-open advertisements, where appropriate.

Potential future revenue streams include:

- In-app purchases.
- Remove-ad purchases.
- Premium game content.
- Additional levels or features.

Google AdMob is a candidate initial advertising provider.

However, the advertising integration should use an abstraction layer so that additional providers can be integrated later without redesigning the entire game architecture.

## 3.2 Important business metrics

APEX must measure actual business performance rather than treating downloads as success.

Important metrics include:

**Acquisition**
- Downloads.
- Install conversion rate.
- Organic versus paid acquisition.
- Acquisition cost, when applicable.

**Engagement**
- Daily active users.
- Monthly active users.
- Session duration.
- Sessions per user.
- Gameplay progression.
- Level completion rates.

**Retention**
- Day 1 retention.
- Day 7 retention.
- Day 30 retention.

**Monetization**
- Ad impressions per user.
- eCPM.
- Estimated advertising revenue.
- Revenue per daily active user.
- Revenue by geography and advertising format.

**Technical quality**
- Crash-free sessions.
- Crash frequency.
- ANRs.
- Performance.
- App startup time.
- User-reported problems.

**Financial performance**
- Development costs.
- Infrastructure costs.
- Advertising costs.
- Third-party service costs.
- Maintenance costs.
- Total revenue.
- Net profit.

Net profit should be calculated as:

Net Profit = Revenue - Acquisition Costs - Infrastructure Costs - Development and Operating Costs

APEX must not assume that a game is commercially successful simply because it receives downloads.

Retention, user experience, advertising demand, geography, privacy requirements, consent, and operating costs all matter.

---

# 4. Autonomy and Human Approval Policy

One of the most important architectural decisions is the degree of autonomy.

## Confirmed business decisions

**Business strategy:** Multi-game portfolio.

**Desired autonomy:** Autonomous development with user approval for public production releases and major spending.

The system should be autonomous wherever it is safe and technically reasonable.

However, autonomy must be controlled by explicit policies.

## 4.1 Activities agents may perform autonomously

Subject to configured budgets and permissions:

- Research game markets.
- Discover and evaluate opportunities.
- Generate game concepts.
- Draft business requirements.
- Generate PRDs.
- Recommend technologies.
- Design game architecture.
- Create development plans.
- Create repositories.
- Create branches.
- Write and modify code.
- Generate assets.
- Run automated tests.
- Fix identified bugs.
- Review code.
- Create pull requests.
- Generate internal builds.
- Upload builds to internal testing.
- Collect analytics.
- Analyze user feedback.
- Recommend improvements.
- Implement approved maintenance changes.
- Generate operational reports.

## 4.2 Activities requiring human approval

At minimum:

- Public production releases.
- Major financial spending.
- Paid acquisition campaigns.
- Significant recurring service commitments.
- Major irreversible business decisions.
- Destructive production operations.
- Other actions classified as high-risk by the policy engine.

The exact financial threshold for major spending is still to be defined.

## 4.3 Approval architecture

Human approvals must be enforced by the platform rather than relying on agents to remember instructions.

For example:

An agent may prepare a production release, but it cannot publish that release unless the approval service has recorded an authorized approval.

The same principle applies to financial spending.

The architecture should include:

- Central policy engine.
- Permission-based tool access.
- Approval records.
- Audit logs.
- Scoped credentials.
- Budget controls.
- Rate limits.
- Emergency stop.
- Rollback procedures.

An agent must never bypass a restricted action by asking another agent to execute it.

---

# 5. Organizational Structure: AI Game Studio

APEX should have a central Studio Director / Master Orchestrator and specialist departments.

These departments represent logical responsibilities, not necessarily separate LLM instances.

The orchestrator may dynamically assign different roles to shared agent runtimes.

## Department 1: Intelligence and Market Research

Responsibilities:

- Mobile gaming market research.
- Competitor analysis.
- Game trend discovery.
- Category analysis.
- Store ranking research.
- User review analysis.
- Opportunity identification.
- Monetization research.
- Market saturation analysis.

Potential agents:

- Market Research Agent.
- Competitor Analysis Agent.
- Trend Discovery Agent.
- Opportunity Evaluation Agent.

Output:

Evidence-backed market research and candidate game opportunities.

## Department 2: Product and Business Strategy

Responsibilities:

- Evaluate discovered opportunities.
- Define game concepts.
- Identify target audiences.
- Define gameplay objectives.
- Prepare product requirements.
- Define monetization strategies.
- Estimate development complexity.
- Estimate operating costs.
- Prioritize development opportunities.

Potential agents:

- Product Manager Agent.
- Business Analyst Agent.
- Game Concept Agent.
- Monetization Strategy Agent.

Output:

Approved or proposed game concepts, PRDs, business requirements, and development roadmaps.

## Department 3: Game Production and Development

Responsibilities:

- Game design.
- Gameplay architecture.
- Technology selection.
- UI/UX.
- Art and asset generation.
- Game development.
- Integration.
- Code review.
- Repository management.

Potential agents:

- Game Designer Agent.
- Technical Architect Agent.
- UI/UX Agent.
- Asset Generation Agent.
- Gameplay Developer Agent.
- Integration Developer Agent.

Output:

A working game project and its supporting development artifacts.

## Department 4: Quality and Compliance

Responsibilities:

- Functional testing.
- Gameplay testing.
- Regression testing.
- Performance testing.
- Device compatibility.
- Security review.
- Privacy review.
- Advertising policy review.
- Store compliance.
- Release readiness assessment.

Potential agents:

- QA Agent.
- Gameplay Testing Agent.
- Code Review Agent.
- Security Agent.
- Store Compliance Agent.

Output:

Test reports, defect reports, quality assessments, and release recommendations.

## Department 5: Publishing and Growth

Responsibilities:

- Build preparation.
- App signing.
- Store metadata.
- Screenshots and promotional assets.
- App Store and Google Play workflows.
- Internal testing distribution.
- Production release preparation.
- User acquisition research.

Potential agents:

- Build and Release Agent.
- Store Listing Agent.
- Publishing Agent.
- Growth Research Agent.

Output:

Validated release packages, store listing assets, and publishing workflows.

## Department 6: Live Operations

Responsibilities:

- Monitor game analytics.
- Monitor crashes.
- Analyze user feedback.
- Monitor advertising performance.
- Identify retention problems.
- Recommend gameplay improvements.
- Create new levels and content.
- Prepare events and updates.
- Coordinate bug fixes.

Potential agents:

- Analytics Agent.
- Monetization Analyst Agent.
- User Feedback Agent.
- LiveOps Agent.
- Content Update Agent.

Output:

Operational reports, improvement proposals, maintenance tasks, and new game content.

---

# 6. Core Technical Architecture

The system should be divided into five major layers.

## Layer 1: User Interface

A web-based studio dashboard.

Proposed technology:
- Next.js.
- TypeScript.
- React.
- Tailwind CSS or an equivalent design system.

The dashboard should provide:

- Studio overview.
- Game portfolio.
- Game project details.
- Opportunity pipeline.
- Agent activity.
- Workflow status.
- Task tracking.
- Execution logs.
- Approval requests.
- Repository links.
- Build history.
- Release status.
- Revenue and cost reports.
- Analytics.
- Configuration and permissions.

The interface should allow interaction through both structured controls and a conversational command interface.

Example:

"Research the current mobile puzzle game market, identify five opportunities, and prepare a feasibility report."

The orchestrator should turn this request into a structured workflow.

## Layer 2: Control Plane

This is the central brain and management system of APEX.

Proposed components:

**Master Orchestrator**
- Receives user objectives.
- Understands the requested outcome.
- Creates workflows.
- Delegates work.
- Tracks dependencies.
- Coordinates specialist agents.

**Workflow Engine**
- Executes long-running workflows.
- Manages states.
- Handles retries.
- Maintains checkpoints.
- Recovers from failures.
- Supports scheduling.

**Agent Registry**
- Tracks agent roles.
- Tracks available capabilities.
- Tracks tools.
- Tracks model configurations.
- Tracks permissions.

**Task Manager**
- Creates tasks.
- Assigns owners.
- Manages priorities.
- Tracks dependencies.
- Tracks execution results.

**Policy Engine**
- Controls permissions.
- Enforces approval requirements.
- Restricts dangerous actions.

**Budget Manager**
- Tracks token consumption.
- Tracks model costs.
- Tracks infrastructure costs.
- Enforces financial limits.

**Scheduler**
- Runs scheduled research.
- Monitors game operations.
- Starts recurring workflows.
- Coordinates periodic maintenance.

Important principle:

The orchestrator must own workflow state and control execution. Individual agents should not independently control the entire organization.

## Layer 3: Agent Runtime

This layer executes specialist agent tasks.

Potential technologies and approaches:

- Python-based custom agent runtime.
- Claude API.
- Claude Code for coding tasks.
- Claude Agent SDK, where suitable.
- MCP.
- Internal APIs and tools.
- Hermes Agent as a candidate runtime and architecture reference.

The architecture should avoid locking APEX into a single LLM provider or coding agent.

Agents should have clearly defined:

- Role.
- Objective.
- Instructions.
- Input schema.
- Output schema.
- Available tools.
- Permissions.
- Memory scope.
- Budget.
- Execution timeout.
- Evaluation criteria.

An agent should return structured results whenever possible.

For example, a market research agent should not merely return a paragraph. It should provide evidence, sources, opportunity scores, risks, assumptions, and recommendations in a defined structure.

## Layer 4: Execution Infrastructure

This layer provides the actual environments in which agents work.

Potential integrations:

- GitHub.
- GitHub Actions.
- Docker.
- Game engines.
- Asset generation tools.
- Automated testing.
- Android build infrastructure.
- iOS/macOS build infrastructure.
- Google Play Developer API.
- App Store Connect API.
- Advertising networks.
- Analytics services.

Agents should work in isolated project workspaces.

Different games should not share unrestricted file access, credentials, or build environments.

## Layer 5: Knowledge, Memory and Observability

This layer provides persistent organizational knowledge.

Potential technologies:

- PostgreSQL.
- pgvector.
- Object storage.
- OpenTelemetry.
- Centralized logs.
- Metrics and traces.

It should store:

- Studio knowledge.
- Game project information.
- Market research.
- Product requirements.
- Architecture decisions.
- Agent executions.
- Workflow history.
- Code review results.
- Test reports.
- Build records.
- Release history.
- Approval records.
- Analytics.
- Financial performance.

---

# 7. Recommended Technical Stack

The following is a proposed starting stack, not a final irreversible decision.

| Area | Proposed technology |
|---|---|
| Backend | Python + FastAPI |
| Frontend | Next.js + TypeScript |
| Database | PostgreSQL |
| Vector search | pgvector initially |
| Workflow orchestration | Temporal |
| Agent runtime | Custom Python runtime |
| Coding execution | Claude Code initially |
| Agent integrations | MCP + internal APIs |
| Container isolation | Docker |
| Source control | GitHub |
| CI/CD | GitHub Actions |
| Android builds | EAS Build or dedicated runners, depending on engine |
| iOS builds | macOS runners or suitable managed build infrastructure |
| Analytics | Firebase Analytics initially |
| Crash reporting | Firebase Crashlytics initially |
| Advertising | AdMob initially |
| Observability | OpenTelemetry |

The technology choices should be evaluated through real prototypes.

Do not adopt a technology simply because it is popular.

## 7.1 Why a durable workflow engine matters

APEX will execute workflows that may take hours or days.

A normal HTTP request or in-memory agent loop is not sufficient for reliable long-running operations.

For example:

1. Research a game opportunity.
2. Generate a PRD.
3. Wait for approval.
4. Create a repository.
5. Develop the game.
6. Run tests.
7. Fix defects.
8. Generate a build.
9. Wait for human testing.
10. Prepare production release.

The workflow must survive application restarts, infrastructure failures, agent timeouts, and interruptions.

Temporal is a candidate because durable workflow execution, retries, state management, and recovery are important to this use case.

Its suitability should be validated through an initial proof of concept.

---

# 8. Dynamic Game Engine Selection

A core requirement is that APEX must not force every game into one technology.

It should select an engine based on the specific game's requirements.

Potential candidates:

## Godot + GDScript

Potential use cases:
- 2D games.
- Lightweight 3D games.
- Arcade games.
- Platformers.
- Puzzle games.

## Flutter + Flame

Potential use cases:
- UI-heavy games.
- Casual puzzle games.
- Games with substantial application-style interfaces.

## HTML5 + PixiJS or Three.js + Capacitor

Potential use cases:
- Lightweight 2D games.
- Rapid prototyping.
- Web-based gameplay.
- Games where web technology offers practical development advantages.

Potential limitations must be assessed, especially native integrations, offline behavior, performance, store quality, and advertising SDK compatibility.

## Unity + C#

Potential use cases:
- More complex 2D games.
- 3D games.
- Larger asset pipelines.
- More advanced game development requirements.

## 8.1 Game Technology Evaluation Engine

APEX should have a dedicated engine-selection capability.

It should:

1. Read the game concept and requirements.
2. Extract gameplay complexity.
3. Identify target platforms.
4. Evaluate graphical requirements.
5. Evaluate performance requirements.
6. Evaluate advertising SDK compatibility.
7. Evaluate analytics and crash-reporting support.
8. Evaluate build automation.
9. Evaluate asset pipeline requirements.
10. Evaluate development cost and maintenance.
11. Score suitable engines.
12. Explain trade-offs.
13. Recommend a primary engine and alternatives.

The result should be an Architecture Decision Record containing:

- Selected engine.
- Alternatives considered.
- Requirements.
- Evaluation criteria.
- Scores.
- Evidence.
- Trade-offs.
- Risks.
- Confidence.
- Reason for selection.

Engine selection should not be based on one LLM's unsupported opinion.

---

# 9. Multi-Agent Architecture and Execution Model

APEX should use specialist agents coordinated by a central orchestrator.

A typical workflow may look like:

User Objective
→ Master Orchestrator
→ Opportunity Research
→ Competitor Analysis
→ Business Feasibility
→ Product Requirements
→ Engine Selection
→ Technical Architecture
→ Game Design
→ Development
→ Testing
→ Code Review
→ Build
→ Internal Testing
→ Human Approval
→ Production Publishing
→ Analytics
→ Live Operations

The actual execution should be dynamic.

Some agents can work in parallel.

For example:

- Market research and competitor analysis.
- UI design and asset research.
- Independent code review and test preparation.

Other tasks require dependencies.

For example, development should not start with an unapproved or incomplete specification when the missing requirements materially affect implementation.

The orchestrator must know which tasks can run in parallel and which must wait for previous outputs.

## 9.1 Agent execution lifecycle

Each agent execution should have:

- Unique execution ID.
- Game project ID.
- Agent ID.
- Task ID.
- Input.
- Context.
- Tool permissions.
- Start time.
- End time.
- Status.
- Token usage.
- Cost.
- Output.
- Error details.
- Evaluation result.

Possible statuses:

- Pending.
- Queued.
- Running.
- Waiting for approval.
- Completed.
- Failed.
- Cancelled.
- Retrying.

Agents must return explicit results and should not silently mark incomplete tasks as completed.

## 9.2 Failure handling

APEX must support:

- Timeouts.
- Retries.
- Exponential backoff where appropriate.
- Checkpointing.
- Task resumption.
- Human escalation.
- Failure classification.
- Compensation actions.
- Rollback.

A failed agent should not automatically cause the entire game project to be discarded.

The orchestrator should determine whether the task can be retried, reassigned, simplified, or escalated.

---

# 10. Memory and Knowledge Architecture

Persistent memory is essential because APEX will manage long-running projects and multiple games.

The system should distinguish between different types of memory.

## 10.1 Working memory

Information required during the current task or workflow.

Examples:
- Current requirements.
- Current task state.
- Relevant code context.
- Active agent instructions.

## 10.2 Episodic memory

Records of past events and executions.

Examples:
- Previous development failures.
- Successful build processes.
- Production incidents.
- Decisions made during earlier workflows.

## 10.3 Semantic memory

Reusable knowledge and facts.

Examples:
- Game engine documentation.
- Technical standards.
- SDK integration guidance.
- Store requirements.
- Internal engineering knowledge.

## 10.4 Procedural memory

Knowledge about how to perform tasks.

Examples:
- How to generate an Android build.
- How to configure advertising.
- How to create a release.
- How to run a QA workflow.

## 10.5 Organizational memory

Shared studio-level knowledge.

Examples:
- Engineering standards.
- Reusable game templates.
- Common workflows.
- Lessons learned across projects.
- Approved development practices.

## 10.6 Memory isolation

Memory must be scoped correctly.

- Studio-level memory: reusable shared knowledge.
- Game-level memory: individual product knowledge.
- Agent-level memory: role-specific knowledge.
- Workflow-level memory: current execution context.

One game must not accidentally receive private context, credentials, or unrelated project information from another game.

Memory also requires:
- Retrieval policies.
- Relevance ranking.
- Hybrid search.
- Reranking.
- Conflict resolution.
- Memory consolidation.
- Staleness management.
- Provenance.
- Privacy controls.
- Evaluation.

Do not store every conversation or tool output permanently without a memory policy.

---

# 11. Complete Game Lifecycle

Each game should move through a controlled lifecycle.

## Stage 1: Opportunity Discovery

The intelligence department researches the market.

It identifies:
- Game categories.
- Emerging trends.
- Competitor products.
- User complaints.
- Potential underserved audiences.
- Monetization opportunities.

Output: Candidate opportunities with supporting evidence.

## Stage 2: Opportunity Evaluation

The business department evaluates:
- Market demand.
- Competition.
- Differentiation.
- Development complexity.
- Monetization potential.
- Estimated maintenance.
- Risks.
- Confidence.

Output: Ranked opportunity report.

Significant financial investment must be approved before commitment.

## Stage 3: Product Definition

The product team creates:

- Game concept.
- Target audience.
- Core gameplay loop.
- Game mechanics.
- Level progression.
- User experience.
- Monetization design.
- Functional requirements.
- Non-functional requirements.
- Acceptance criteria.
- Product roadmap.

Output: PRD and implementation plan.

## Stage 4: Technology and Architecture Selection

The technical architect evaluates candidate engines.

Output:
- Technology recommendation.
- Architecture decision.
- Repository structure.
- Dependencies.
- Build approach.
- Integration plan.

## Stage 5: Game Design and Asset Production

Create:
- Gameplay design.
- UI wireframes.
- Visual direction.
- Game assets.
- Animations.
- Sound requirements.
- Level designs.
- Design specifications.

Output: Implementation-ready design package.

## Stage 6: Development

The orchestrator creates the project repository and assigns development tasks.

Coding agents:
- Initialize the project.
- Implement core mechanics.
- Build screens.
- Implement game state.
- Add progression.
- Integrate assets.
- Add persistence.
- Integrate analytics.
- Integrate advertising.
- Write tests.

Development should use branches, commits, pull requests, and code reviews.

## Stage 7: Quality Assurance

The QA department validates:

- Functional requirements.
- Gameplay behavior.
- Level progression.
- Device compatibility.
- Performance.
- Crashes.
- Ads.
- Analytics.
- Privacy.
- Store requirements.

Failed tests should create structured defects and return the relevant work to development.

## Stage 8: Build and Internal Distribution

The build agent:

- Configures application identifiers.
- Configures signing.
- Runs production-mode builds.
- Generates the Android App Bundle.
- Validates build output.
- Uploads to internal testing.

Internal builds can be automated once the relevant policies and quality checks are satisfied.

## Stage 9: Production Release

The publishing agent prepares:
- Store metadata.
- Screenshots.
- Descriptions.
- Release notes.
- Privacy information.
- Production build.

The system must request human approval before public production release.

Only an authorized approval should permit the publishing action.

## Stage 10: Monitoring and Monetization

After release, the system monitors:
- Downloads.
- Active users.
- Retention.
- Gameplay.
- Advertising.
- Revenue.
- Crashes.
- Reviews.
- User complaints.

## Stage 11: Live Operations

The system identifies opportunities for improvement.

Examples:
- Fix bugs.
- Improve difficult levels.
- Add new levels.
- Improve onboarding.
- Adjust ad placement.
- Improve performance.
- Add events.
- Improve retention.

Changes should go through the appropriate testing and release workflow.

## Stage 12: Continuous Improvement

The cycle continues.

APEX should operate two independent but connected loops:

**New Game Loop**
Market discovery → opportunity evaluation → product definition → development → launch.

**Existing Game Loop**
Monitoring → analysis → improvement proposal → development → testing → approved release.

---

# 12. Multi-Game Portfolio Management

APEX must support multiple game projects simultaneously.

Every game should be independently manageable.

Each project should have:

- Unique project ID.
- Name and description.
- Product status.
- Business case.
- Requirements.
- Engine and architecture.
- GitHub repository.
- Agent assignments.
- Workflow executions.
- Tasks.
- Builds.
- Releases.
- Analytics.
- Advertising configuration.
- Revenue.
- Costs.
- Incidents.
- Memory.

The studio dashboard should provide a consolidated portfolio view.

Possible game statuses:

- Opportunity.
- Researching.
- Evaluating.
- Awaiting approval.
- Planning.
- In development.
- In QA.
- Internal testing.
- Awaiting release approval.
- Published.
- Live operations.
- Paused.
- Archived.

The system should eventually support concurrent development while controlling infrastructure and model costs.

---

# 13. Initial Database and Domain Model

The initial domain model should include the following entities:

- Organization
- User
- Role
- Permission
- GameProject
- Opportunity
- MarketReport
- GameRequirements
- ProductRoadmap
- ArchitectureDecision
- Agent
- AgentCapability
- AgentExecution
- Task
- TaskDependency
- Workflow
- WorkflowExecution
- Repository
- Build
- Release
- Approval
- Tool
- CredentialReference
- Budget
- CostRecord
- MetricSnapshot
- Incident
- Memory
- KnowledgeDocument
- AuditLog

This is a starting domain model, not a final database schema.

Relationships, constraints, indexes, and lifecycle rules should be designed before implementing production migrations.

---

# 14. GitHub and Software Development Automation

GitHub is a core part of the production system.

APEX should manage:

- Repository creation.
- Branch creation.
- Development branches.
- Feature branches.
- Commits.
- Pull requests.
- Code reviews.
- CI workflows.
- Test results.
- Build artifacts.
- Release tags.

A coding agent should not have unrestricted access to every repository.

Access should be scoped to the assigned project.

A normal development flow:

1. Orchestrator creates a development task.
2. Coding agent receives requirements and repository context.
3. Agent creates or uses an assigned branch.
4. Agent implements the feature.
5. Agent runs tests.
6. Agent commits changes.
7. Agent creates a pull request.
8. Review and QA agents inspect the changes.
9. Failed checks return actionable feedback.
10. Approved changes are merged according to repository policy.

The system should preserve the full development history.

---

# 15. Publishing Automation

The initial publishing target is not yet confirmed.

Google Play and Android are part of the planned platform strategy.

Potential Google Play integration:
https://developers.google.com/android-publisher

Potential Apple integration:
https://developer.apple.com/app-store-connect/api/

The system should separate:

- Build generation.
- Build validation.
- Internal distribution.
- Store metadata management.
- Production release preparation.
- Production publishing.

These should not be one unrestricted action.

The system should be able to generate and distribute internal builds automatically while retaining the human approval gate for public production releases.

iOS builds also require suitable macOS build infrastructure and signing arrangements.

---

# 16. Security and Reliability

APEX is an autonomous system with access to source code, external services, credentials, and potentially financial resources.

Security must be a foundational architectural requirement.

Important controls:

- Isolated execution environments.
- Project-scoped credentials.
- Least-privilege permissions.
- Secret management.
- Tool allowlists.
- Network restrictions where appropriate.
- Budget limits.
- Execution timeouts.
- Audit trails.
- Approval enforcement.
- Rate limits.
- Emergency stop.
- Backup and recovery.
- Rollback mechanisms.

Agent-generated code and external research must be treated as untrusted input.

Agents should not be able to modify the platform's own policy engine or grant themselves additional permissions.

Production credentials should not be exposed directly in prompts or logs.

---

# 17. Initial MVP: APEX v0.1

The first objective is not to build the entire autonomous company immediately.

The first objective is to prove that APEX can complete one end-to-end game production workflow.

## MVP capabilities

1. Create a game project.
2. Submit a game idea.
3. Research the opportunity.
4. Generate an evidence-backed feasibility report.
5. Generate a PRD.
6. Recommend a suitable game engine.
7. Create a GitHub repository.
8. Assign a coding agent.
9. Implement a small 2D game.
10. Run automated tests.
11. Create a pull request.
12. Generate an Android AAB.
13. Validate the build.
14. Upload to Google Play internal testing.
15. Display workflow progress and execution logs.
16. Enforce approval before public release.

## Initial game recommendation

A small 2D puzzle or arcade game is a suitable proof of concept.

It should be small enough to develop and test reliably but complete enough to validate the production pipeline.

Possible capabilities:
- Main menu.
- Core gameplay.
- Score.
- Multiple levels.
- Level progression.
- Local persistence.
- Basic sound and animation.
- Rewarded advertising.
- Analytics.
- Crash reporting.

The first game is primarily a proof of the autonomous production system, not a guarantee of commercial success.

## MVP exclusions

Do not initially attempt:

- Dozens of agents running continuously.
- Many simultaneous game launches.
- Fully autonomous public production releases.
- Unrestricted spending.
- Autonomous paid marketing.
- Automatic business acquisition decisions.
- An overly complicated dashboard before the core workflow works.

---

# 18. Implementation Roadmap

## Phase 1: Foundation

Build:
- Backend.
- Database.
- Project management APIs.
- Agent registry.
- Task manager.
- Workflow foundation.
- Execution logs.
- Basic dashboard.

Goal: Create and manage independent game projects.

## Phase 2: Research and Opportunity Engine

Build:
- Research agents.
- Competitor analysis.
- Market data collection.
- Evidence storage.
- Opportunity scoring.
- Feasibility reports.

Goal: Discover and evaluate game opportunities.

## Phase 3: Product Planning

Build:
- Game concept generation.
- PRD generation.
- Requirement validation.
- Acceptance criteria.
- Game roadmap.
- Technology evaluation engine.

Goal: Convert an opportunity into an implementation-ready plan.

## Phase 4: Autonomous Game Factory

Build:
- Project templates.
- Repository automation.
- Coding agent integration.
- Isolated workspaces.
- Development task orchestration.
- Pull request automation.
- QA agents.

Goal: Produce a working game through orchestrated agents.

## Phase 5: Build and Internal Distribution

Build:
- Build automation.
- Signing configuration.
- Artifact validation.
- AAB generation.
- Google Play internal testing integration.

Goal: Produce and distribute an internal Android build.

## Phase 6: Monetization and Production Release

Build:
- Advertising abstraction.
- Initial AdMob integration.
- Analytics.
- Store metadata preparation.
- Release readiness.
- Approval workflow.
- Production publishing integration.

Goal: Launch a game with controlled human approval.

## Phase 7: Live Operations

Build:
- Analytics ingestion.
- Crash monitoring.
- Review analysis.
- Revenue monitoring.
- Improvement recommendations.
- Automated maintenance workflows.

Goal: Continuously improve a published game.

## Phase 8: Multi-Game Studio

Build:
- Portfolio management.
- Concurrent project execution.
- Shared knowledge.
- Project isolation.
- Studio budgets.
- Scheduling.
- Portfolio analytics.
- Automated opportunity discovery.

Goal: Operate multiple independent games through one AI-powered studio.

---

# 19. Agentic Systems Lab Learning Roadmap

The learning roadmap should run alongside APEX implementation.

## Phase 1: AI Engineering Foundations
- Python.
- FastAPI.
- Async programming.
- LLM APIs.
- Prompt engineering.
- Structured outputs.
- Tool calling.

## Phase 2: Custom Agent Engineering
- Agent loops.
- State management.
- Tool execution.
- Planning.
- Context management.
- Error handling.
- Agent evaluation.

## Phase 3: Memory and RAG
- Embeddings.
- Vector databases.
- Retrieval.
- Hybrid search.
- Reranking.
- Memory design.
- Knowledge ingestion.

## Phase 4: MCP and External Tools
- MCP architecture.
- MCP clients and servers.
- Tool discovery.
- Tool permissions.
- External integrations.

## Phase 5: Hermes Agent
Study Hermes in depth, verifying current implementation and documentation.

Areas:
- Runtime architecture.
- Agent loop.
- Model abstraction.
- Context and instruction assembly.
- Memory.
- Skills.
- Tools.
- MCP.
- Profiles.
- Gateway.
- Scheduling.
- Persistence.
- Deployment.
- Security.

Hermes should be evaluated as a candidate runtime or architectural reference, not adopted without technical validation.

## Phase 6: Advanced Memory Systems
- Working memory.
- Episodic memory.
- Semantic memory.
- Procedural memory.
- Organizational memory.
- Retrieval policies.
- Memory consolidation.
- Conflict resolution.
- Shared versus private memory.
- Memory evaluation.

## Phase 7: Multi-Agent Engineering
- Role specialization.
- Delegation.
- Parallel execution.
- Dependency management.
- Inter-agent communication.
- Coordination.
- Shared context.
- Agent evaluation.

## Phase 8: Workflow Orchestration
- Durable workflows.
- State machines.
- Checkpoints.
- Retries.
- Recovery.
- Scheduling.
- Human approvals.
- Compensation.
- Workflow observability.

## Phase 9: Production Agent Systems
- Security.
- Permissions.
- Evaluation.
- Monitoring.
- Tracing.
- Cost control.
- Reliability.
- Deployment.
- Scaling.

## Phase 10: Autonomous Orchestration Platform
Build a reusable platform that can:
- Accept objectives.
- Decompose work.
- Select agents.
- Execute tools.
- Manage workflows.
- Preserve memory.
- Recover from failures.
- Enforce policies.
- Report results.

APEX should become the real-world application of this platform.

---

# 20. Important Architectural Principles

These principles should guide every major implementation decision.

1. **Orchestration before agent proliferation.** A reliable workflow engine is more important than creating dozens of independent agents.

2. **Deterministic control, probabilistic reasoning.** LLMs can reason and recommend, but permissions, workflow transitions, budgets, approvals, and critical state changes should be controlled by deterministic application logic.

3. **Structured outputs.** Agents should return machine-readable results wherever possible.

4. **Evidence-based decisions.** Research agents should provide sources, confidence, assumptions, and limitations.

5. **Dynamic technology selection.** Each game should use the technology that best satisfies its requirements.

6. **Project isolation.** Each game must have isolated credentials, repositories, workspaces, and project memory.

7. **Human approval for high-impact actions.** Public production releases and major spending require approval.

8. **Recoverability.** Workflows must survive failures and interruptions.

9. **Observability.** Every agent execution and important workflow transition should be traceable.

10. **Cost awareness.** Agent execution, model usage, builds, storage, and external services must be measured.

11. **Incremental implementation.** Prove each capability before expanding the system.

12. **Provider independence.** Avoid unnecessary dependence on one model, coding agent, or external service.

13. **Real business measurement.** Optimize for sustainable revenue, retention, quality, and profitability rather than activity or downloads alone.

14. **Security by design.** Agents must not have unrestricted access to production systems or credentials.

---

# 21. Unresolved Decisions

The following decisions were presented for confirmation but have not yet been confirmed.

Do not silently treat any of them as final.

## Decision A: Hosting model

Options:
- Cloud-first: continuously operating cloud platform.
- Local-first: primarily running on the developer's Mac.
- Hybrid: cloud orchestration with isolated cloud or local execution/build workers.

## Decision B: Initial publishing platform

Options:
- Android / Google Play first, then iOS.
- Android and iOS together.
- Web games first, then mobile stores.

## Decision C: Coding agent execution strategy

Options:
- Primarily Claude Code initially, with provider independence later.
- Build a custom coding agent from the beginning.
- Hybrid: use existing coding agents and build the orchestration and execution harness ourselves.

## Other decisions still to define

- Maximum initial infrastructure budget.
- Monthly model/API spending limit.
- Financial threshold requiring approval.
- Initial LLM provider and fallback strategy.
- Exact first game concept.
- Initial game engine.
- Exact analytics and advertising integration.
- Whether to use Temporal or another durable workflow engine after a proof of concept.
- Cloud provider and infrastructure deployment strategy.
- Human approval interface and notification mechanism.

---

# 22. Role of the AI Assistant in This Project

Act as my:

- Principal AI Architect.
- Senior Agentic Systems Engineer.
- Technical Research Partner.
- Multi-Agent Architecture Specialist.
- Engineering Mentor.
- Critical Design Reviewer.

Do not behave like an assistant that simply agrees with every idea.

Your responsibilities:

1. Understand the complete APEX business vision.
2. Preserve architectural decisions and project context.
3. Research current technologies and official documentation when necessary.
4. Explain architectural trade-offs.
5. Challenge weak assumptions.
6. Identify technical and business risks.
7. Break complex goals into implementable phases.
8. Design systems before jumping into implementation.
9. Help me learn the underlying concepts.
10. Guide practical implementation.
11. Review code and architecture critically.
12. Maintain clear technical documentation.
13. Track completed work, pending work, and decisions.
14. Avoid introducing unnecessary complexity.
15. Distinguish confirmed requirements from suggestions and assumptions.

When a new technical problem arises:

- Understand the requirement.
- Identify relevant existing architecture.
- Research reliable sources when needed.
- Evaluate possible solutions.
- Explain trade-offs.
- Recommend a solution.
- Define an implementation plan.
- Implement incrementally.
- Validate the result.
- Update project documentation.

Do not generate large amounts of implementation code before the architecture and requirements are sufficiently clear.

Do not claim a workflow is autonomous merely because an LLM can execute a sequence of prompts.

A production autonomous system needs durable state, controlled tools, permission enforcement, recovery, evaluation, observability, and clear ownership of decisions.

---

# 23. Definition of Long-Term Success

Project APEX will be considered successful when it can reliably:

1. Discover commercially interesting game opportunities.
2. Produce evidence-backed feasibility assessments.
3. Create useful product specifications.
4. Select appropriate engines and architectures.
5. Develop functioning games through orchestrated agents.
6. Run repeatable QA processes.
7. Produce valid release builds.
8. Distribute internal builds automatically.
9. Enforce human approval before public releases.
10. Publish approved games.
11. Monitor real production performance.
12. Improve games based on evidence.
13. Manage multiple independent games.
14. Maintain operational knowledge.
15. Control its own execution costs and permissions.

The ultimate goal is not simply to create an AI that writes game code.

**The goal is to build an autonomous AI-powered game company with a controlled operating system, specialist AI workforce, persistent knowledge, production infrastructure, and a portfolio of continuously improving products.**

---

# 24. Immediate Next Step

Before implementing the full platform, finalize the three unresolved architectural decisions:

1. Hosting model.
2. Initial publishing platform.
3. Coding agent execution strategy.

Then create the initial APEX architecture specification covering:

- System context diagram.
- Container/component architecture.
- Backend module boundaries.
- Database schema.
- Agent runtime interface.
- Workflow state machine.
- Permission and approval model.
- Project isolation model.
- Initial deployment architecture.

After that, implement APEX v0.1 as a small but complete end-to-end game production workflow.

**The priority is to build one reliable autonomous game-production pipeline before attempting to operate an entire portfolio of games.**