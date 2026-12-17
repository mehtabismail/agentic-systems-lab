# Phase 1: Build your own agent

**Status:** not started. First module proposed below, awaiting mehtab's approval.

**Goal:** Write an agent loop from scratch with no framework, and learn the model API skills along the way: structured outputs, tool calling, tokens, cost and limits.

**Project:** A coding helper with 3 to 5 tools, hard limits on steps and cost, a full step-by-step log, 20+ scored test tasks, wrapped in a small FastAPI service. In APEX terms this is the **minimal agent harness proof of concept** ([Harness Architecture](../docs/apex/APEX_AGENT_HARNESS_ARCHITECTURE.md) section 17, Stage 1).

**Phase check:** Explain the loop and a tool call end to end without notes; break a tool on purpose and show the agent recovers; code review for TypeScript habits.

**Milestone:** M1

---

## Proposed first module: `harness-poc/` (awaiting approval)

> Nothing here is approved or built yet. This section is a proposal to review, push back on, and then agree.

### What it is

A small Python harness that takes a **task contract**, runs a **custom agent loop on the model API** (no framework, no Claude Code yet) inside a **disposable workspace**, lets the model use only **allowlisted, permission-checked tools**, records **every step to an event log**, enforces **step, cost and time limits**, then **validates the outcome itself** and returns a **structured result**.

It maps to Harness Architecture section 17, Stage 1, with one deliberate change: the adapter is a plain model adapter we write ourselves, not a coding-agent adapter. The Claude Code adapter is Stage 3. Writing the loop first is how you learn what a coding agent does for you, and what the harness must still control when you later wrap one.

> **Doc conflict to resolve:** Harness Architecture section 21 lists "integrate an existing coding agent first" as *Confirmed*, but the Progress register has ADR-005 (coding-agent strategy) as *Pending*. This proposal does not decide ADR-005. It builds the harness boundary first with a model adapter, and keeps the adapter interface ready for a Claude Code adapter in Stage 3. Please confirm which status is right.

### First exercise

A disposable sample repo (a tiny Python package with one missing function and a failing test) is copied into a temp workspace. Task: "make the failing test pass without editing the tests". The agent reads files, writes a fix and runs the tests. The harness then re-runs the tests itself and reports pass or fail, with the diff, the test report and the event log as artifacts. No GitHub, no network tools, no shell.

### Components (all in one small package to start)

| Component | Responsibility | Plane |
|---|---|---|
| `TaskContract` | Objective, workspace source, acceptance criteria, allowed tools, limits. Pydantic model, validated before anything runs. | Control → harness input |
| `AgentProfile` | Role config: model, system instructions, tool allowlist, default limits. Role is configuration, not code (Harness doc section 7). | Control |
| `ModelAdapter` | Interface with two implementations: Anthropic Messages API, and a **scripted fake** for offline tests. | Execution |
| Workspace | Copy the sample repo into a fresh temp dir; delete it afterwards. Every file path is resolved and must stay inside it. | Execution |
| Tool registry + executor | Tools declared with a name, Pydantic argument schema and handler. Start with `list_files`, `read_file`, `write_file`, `run_tests` (fixed `pytest` command, no arbitrary shell). | Execution |
| Permission check | Deny by default. A call runs only if the tool is on the profile allowlist *and* the task contract, its arguments validate, and its paths stay in the workspace. A denied call is logged and returned to the model as an error, never executed. | Harness boundary |
| Agent loop | Call model → execute permitted tool calls → feed results back → repeat until the model finishes or a limit trips. | Execution |
| Limits | Max steps, max tokens / cost (computed from reported usage), wall-clock timeout. Each trip ends the run with its own status. | Harness boundary |
| Event log | Append-only JSONL per execution: task accepted, each model call (with usage), each tool call (allowed or denied) and result, limit trips, final result. | Harness |
| Validation + result | Harness runs the tests itself (never trusts the model's claim). `ExecutionResult` holds status, summary, diff, test report, usage, cost and event log path. | Harness → control |

Out of scope for this module: GitHub and PRs, containers, durable state, retries and cancellation (Stage 2 / Phase 6), multiple profiles, memory, FastAPI (added later in Phase 1).

### Success criteria

Each one is shown by a test or a run log, not by claim.

1. An invalid task contract is rejected before any model call.
2. A tool that is not allowlisted is denied, logged and never executed; the agent receives an error and the run continues.
3. Paths that escape the workspace (`../`, absolute paths, symlinks out) are denied.
4. Each limit (steps, cost, timeout) stops a run with its own clear status.
5. The run can be reconstructed from the event log alone.
6. The result reports *passed* only when the harness's own test run passes, even if the model says it is done.
7. `ExecutionResult` validates against its schema and includes the diff, test report, usage and cost.
8. Criteria 1 to 7 are covered by an offline test suite using the scripted fake model (free, deterministic, runs in CI).
9. One real model run fixes the sample repo end to end, within a per-run cost cap we agree (suggested: $0.50).
10. Understanding check: mehtab walks through one execution from the event log and explains each harness decision.

### Proposed steps (about 4 weeks at 10 h/week)

| Step | What | Who writes it (proposal) |
|---|---|---|
| 1 | Model API warm-up: one call, structured output into a Pydantic model, token and cost accounting. Throwaway script plus notes. | mehtab |
| 2 | Schemas: `TaskContract`, `AgentProfile`, `ExecutionResult`, event types, with validation tests. | mehtab writes the schemas; Claude reviews and adds edge-case tests |
| 3 | Workspace, tool registry, permission check, with deterministic tests (no model). Sample repo fixture. | mehtab writes registry and permissions; Claude writes the fixture and attack tests (path escapes, denied tools) |
| 4 | Agent loop + limits + event log, first against the fake model, then the real one. | mehtab writes the loop; Claude writes the fake adapter |
| 5 | Validation, structured result, first real run, checkpoint. | Together |

After this module, Phase 1 continues with a scored eval set (20+ tasks) and a FastAPI wrapper, then Phase 1 ends at M1.

### Decisions to make before step 2

- **Sync or async first?** Recommendation: sync. Async adds little to a single loop and is easier to add once the loop is clear.
- **Event log format:** JSONL file per run now; PostgreSQL in Stage 2 / Phase 6.
- **Model:** pick a current Claude model at step 1 after checking the docs and pricing.
- **Per-run cost cap:** suggested $0.50 for the real run.
