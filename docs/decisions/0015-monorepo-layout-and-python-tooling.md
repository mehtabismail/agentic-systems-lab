# ADR 0015: Monorepo layout and Python tooling

- **Status:** Accepted (mehtab, 2026-12-18, after the tooling walkthrough)
- **Date:** 2026-12-17
- **Deciders:** mehtab, Claude

## Context

The lab produces many small modules over about 14 months (one or more per roadmap phase), and later phases reuse earlier ones (the Phase 1 agent runs inside the Phase 6 task runner, the Phase 5 memory service feeds Phase 7 agents). We need a layout that keeps modules separate enough to learn from one at a time, but lets later code import earlier code without publishing packages. Python is the main language, and mehtab is coming from the Node / pnpm world.

Tool versions checked on PyPI and with `uv python list` on 2026-12-17: uv 0.13.17, Ruff 0.17.8, ty 1.5.0 (Production/Stable), pytest 9.2.0, mypy 2.5.0, pyright 1.1.414. Python 3.14.6 is the latest stable release; 3.15 is in beta.

## Options considered

**Layout**

1. **One repo per module.** Clean isolation, but sharing code across phases means publishing or git dependencies. Too much ceremony for a learning lab.
2. **Monorepo, one folder per phase, uv workspace (chosen).** Each module with code has its own `pyproject.toml` and joins the workspace. One lockfile, one `.venv`, and members can depend on each other by name. Closest analogue to a pnpm workspace.
3. **Monorepo, one flat Python package.** Simplest, but phases blur together and dependencies for one experiment leak into all of them.

**Package manager**

1. **uv (chosen).** Manages Python versions, virtual envs, dependencies, lockfile and workspaces in one fast tool. Now the de facto default for new Python projects.
2. **Poetry.** Mature, but slower, no Python version management, weaker workspace story.
3. **pip + venv.** No lockfile or workspace; fine for scripts, not for a multi-module project.

**Type checker**

1. **ty (chosen).** From Astral, the same team as uv and Ruff; fast, stable since its 1.x line. Keeps the toolchain consistent.
2. **pyright.** Very mature and what VS Code / Pylance uses. A good fallback if ty misses something we need.
3. **mypy.** The reference checker, slower, more configuration.

## Decision

A monorepo with numbered phase folders (`01-agent-from-scratch/` … `09-platform/`) as a uv workspace, Python 3.14, uv for packaging, Ruff for lint and format, ty for type checking, pytest for tests. Modules join the workspace only when they get code.

## Why

- Mirrors the roadmap, so the repo reads as a build log.
- The workspace gives cross-phase imports without publishing, and one lockfile keeps versions consistent.
- Astral's tools (uv, Ruff, ty) are fast and configured in one `pyproject.toml`, which keeps setup time low for someone new to Python.
- 3.14 is a year past release, so library support is broad.

## Consequences

- If the roadmap order changes, folders get renamed (cheap now, more annoying later).
- A shared lockfile means all modules must agree on dependency versions. If two experiments genuinely conflict, that module leaves the workspace and gets its own lock.
- The phase folders hold learning modules. Where the APEX platform code itself lives (for example `09-platform/` laid out as in [APEX Technical Architecture section 5](../apex/APEX_TECHNICAL_ARCHITECTURE.md), with `apps/` and `packages/`) is left open until the harness proof of concept works.
- If ty turns out to have gaps for a library we rely on (for example Pydantic plugins), we switch to pyright; this ADR would then be superseded.
- The empty workspace makes `uv run pytest` exit with code 5 ("no tests collected") until the first module adds tests; CI is deferred until then.

## Sources

- uv workspaces: https://docs.astral.sh/uv/concepts/projects/workspaces/
- Ruff: https://docs.astral.sh/ruff/
- ty: https://docs.astral.sh/ty/
- Python release status: https://devguide.python.org/versions/
