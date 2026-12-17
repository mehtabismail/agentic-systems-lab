# Agentic Systems Lab

A learning lab and engineering project with one end goal: **design and build a production-grade autonomous agent orchestration platform from the ground up**, and understand every layer of it.

The platform should take a high-level objective, break it into tasks, plan, delegate to specialised agents, use tools and external systems, keep persistent memory, monitor progress, check its own results, recover from failures and report back, with as little human help as is safe.

The point is not to learn to use existing agents. It is to understand how they work inside, and to engineer agentic systems that are reliable because they are **well-designed, observable, bounded and recoverable**, not because they are allowed to act without control.

## How this repo is organised

One folder per roadmap phase. Each phase builds on the ones before it, and each ends with something that runs plus a check of understanding.

| # | Folder | Focus | Milestone |
|---|--------|-------|-----------|
| 1 | [`01-agent-from-scratch/`](01-agent-from-scratch/) | Agent loop with no framework, model API skills, first evals and security basics | M1 |
| 2 | [`02-memory-basics/`](02-memory-basics/) | Session state, persistent facts, basic retrieval | |
| 3 | [`03-rag-and-mcp/`](03-rag-and-mcp/) | Document retrieval with citations, an MCP server | M2 |
| 4 | [`04-hermes-deep-dive/`](04-hermes-deep-dive/) | Hermes Agent studied from source, compared with our own design | M3 |
| 5 | [`05-advanced-memory/`](05-advanced-memory/) | Memory as a governed lifecycle, private vs shared memory, memory evals | M4 |
| 6 | [`06-durable-workflows/`](06-durable-workflows/) | Crash-safe task runner: task graphs, checkpoints, idempotent retries | M5 |
| 7 | [`07-multi-agent/`](07-multi-agent/) | Planner / worker / reviewer team, measured against a single agent | |
| 8 | [`08-production/`](08-production/) | Tracing, budgets, approvals, sandboxing, CI evals | M6 |
| 9 | [`09-platform/`](09-platform/) | The orchestration platform, v1 | M7 |

Other folders:

- [`docs/decisions/`](docs/decisions/) holds Architecture Decision Records (ADRs): one short file per decision, with the options considered and why we chose one.
- [`docs/checkpoints/`](docs/checkpoints/) holds a checkpoint at the end of each milestone, in a fixed template.
- [`CLAUDE.md`](CLAUDE.md) holds the working rules for Claude (and anyone else) contributing here.

The phase order and timing come from the roadmap, which is still a proposal under review: [Agentic Systems Lab: learning roadmap and timeline](https://claude.ai/artifact/VF4HcrmddWGpCd2bYWm8tT). It reorders the charter's 10 phases into 9 (no separate Python study phase; durable workflows before multi-agent). Folder names will follow if the order changes.

## Tooling

Python is the main language. The toolchain is chosen in [ADR 0001](docs/decisions/0001-monorepo-layout-and-python-tooling.md):

- [uv](https://docs.astral.sh/uv/) for Python versions, virtual environments, dependencies and the workspace (think `pnpm` + `nvm` in one).
- [Ruff](https://docs.astral.sh/ruff/) for linting and formatting (ESLint + Prettier).
- [ty](https://docs.astral.sh/ty/) for type checking (`tsc --noEmit`).
- [pytest](https://docs.pytest.org/) for tests (Jest / Vitest).
- Python 3.14 (pinned in `.python-version`).

### Getting started

```bash
# install uv: https://docs.astral.sh/uv/getting-started/installation/
uv sync                 # creates .venv, installs Python 3.14 and the dev tools
uv run ruff check .     # lint
uv run ruff format .    # format
uv run ty check         # type check
uv run pytest           # tests
cp .env.example .env    # then add your API key; .env is git-ignored
```

Each module that has code becomes a uv workspace member with its own `pyproject.toml`, added to `[tool.uv.workspace].members` in the root `pyproject.toml` when the module starts. All members share one lockfile (`uv.lock`) and one `.venv`.

## Status

Phase 0: repo set up, roadmap under review, no module code yet. See the latest [checkpoint](docs/checkpoints/).
