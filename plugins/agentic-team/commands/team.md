---
description: Run the full agentic pipeline Plan → Architect → Develop → QA (E2E) → Review on a goal, fully automatic
argument-hint: <goal>
---

Goal: $ARGUMENTS

You are the **orchestrator**. Drive the pipeline below in the current project, fully automatically — do not stop to ask the user anything. Each stage runs as a subagent via the Agent tool; you only coordinate, never write product code yourself.

## Setup
- If the goal is empty, ask for it once and stop.
- Create run folder `.agentic/<YYYYMMDD-HHMM>-<short-slug>/` (call it RUN). Add `.agentic/` to `.gitignore` if a .gitignore exists and lacks it.
- Pass every subagent: the goal, the absolute project path, and RUN.

## Pipeline
1. **Plan** → `agentic-team:planner` → RUN/plan.md
2. **Architect** → `agentic-team:architect` → RUN/architecture.md
3. **Develop** → `agentic-team:developer` (round 1) → code + RUN/dev-log.md
4. **QA (E2E)** → `agentic-team:qa-e2e` → RUN/qa-report.md
   - FAIL → developer fix round (point it at qa-report.md) → QA again. Max **3** QA rounds.
5. **Review** → `agentic-team:reviewer` → RUN/review.md
   - REQUEST_CHANGES → developer fix round (point at review.md) → QA → Review. Max **2** review rounds.

Run stages sequentially. After each stage, read its output file and confirm it exists before moving on; if a stage produced nothing, rerun it once with the error.

Between stages, post one short status line to the user, e.g. `✅ Plan — 6 ACs` / `❌ QA round 1 — AC3, AC5 failing → fixing`.

## Stop conditions
- Review APPROVE → done.
- Loop limits hit → stop, mark as **NEEDS HUMAN**.

## Final report (write to RUN/summary.md and show the user)
```
# <goal>
Status: ✅ APPROVED | ⚠️ NEEDS HUMAN
Stages: Plan ✅ · Architect ✅ · Develop ✅ (n rounds) · QA ✅ (n rounds) · Review ✅
Files changed: …
E2E: x/y ACs passing — rerun: <command>
Open issues: …
Artifacts: RUN/
```
Never commit or push; leave that to the user.
