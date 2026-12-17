# Phase 6: Durable workflows

**Status:** not started

**Goal:** Run many dependent tasks reliably, so a crash or retry never loses work or does something twice.

**Project:** A task runner on PostgreSQL that executes a task graph (some in parallel), survives being killed mid-run, resumes, and proves retries don't repeat side effects. Then compare with Temporal or LangGraph.

**Phase check:** Kill the process at random points in a test run; it must finish correctly every time. Explain build vs adopt.

**Milestone:** M5

Details, dates and prerequisites: see the roadmap linked from the [top-level README](../README.md). The phase brief, step plan and any module code are added here when the phase starts, after we agree the plan.
