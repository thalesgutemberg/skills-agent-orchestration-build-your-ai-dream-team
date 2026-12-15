# Project Pulse agent team

Mona's team needs a small **Project Pulse** dashboard. This file documents the custom agent team defined in `.github/agents/` and how it will be used from GitHub Copilot CLI.

## The team

| Agent | Model | Responsibility | Definition file |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks the request into phases, delegates to specialists with explicit file scopes, runs work in parallel only when scopes don't overlap, verifies the integrated result and reports the outcome. Does not implement code itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repository and creates the implementation plan: ordered steps, file assignments, dependencies, parallel vs. sequential work, edge cases and validation expectations. Does not write code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements the static app files within the assigned scope and creates runnable support configuration such as `.vscode/launch.json`. Validates changes before reporting. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Owns UI/UX: layout, information hierarchy, accessibility, status badges, priority treatment and responsive, polished styling (`.dashboard`, `.project-card`). | `.github/agents/designer.agent.md` |

## How the team will build Project Pulse

1. **Orchestrator** receives the request from Copilot CLI (`/agent` → Orchestrator) and asks the **Planner** for a plan.
2. **Planner** produces `docs/project-pulse-plan.md` with phases, file ownership for `app/index.html`, `app/styles.css`, `app/project-data.json` and `.vscode/launch.json`, dependencies and validation expectations.
3. **Orchestrator** turns the plan into phases and delegates: visual and accessibility decisions to the **Designer**, implementation to the **Coder**. Work runs in parallel only where file scopes don't overlap.
4. **Coder** builds the dashboard and the **Run Project Pulse Dashboard** launch configuration.
5. **Orchestrator** validates the integrated result and writes the final handoff.

The learner keeps control of all git operations (stage, commit, push) through Copilot CLI prompts.
