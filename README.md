# ME-AgenticTeam

Claude Code plugin: **Plan → Architect → Develop → QA (E2E) → Review**, fully automatic, usable in every project on every device.

## Use
```
/agentic-team:team <goal>
```
Artifacts per run: `.agentic/<run>/` (plan, architecture, dev-log, qa-report, review, summary).
Loops: QA fail → fix (max 3) · Review changes → fix → QA → review (max 2).

Single roles can also be called directly: `agentic-team:planner`, `architect`, `developer`, `qa-e2e`, `reviewer`.

## Install on a device
```
/plugin marketplace add <github-user>/ME-AgenticTeam
/plugin install agentic-team@me-agentic-team
```
Update: `/plugin marketplace update me-agentic-team`
