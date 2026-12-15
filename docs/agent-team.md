# Agent team

I will use this custom agent team from GitHub Copilot CLI in a Codespace to build Mona's Project Pulse dashboard:

- **Orchestrator** (`Claude Opus 5.5 (copilot)`) - coordinates the specialist agents, converts the plan into phases, assigns non-overlapping file scopes, and verifies the integrated result. Definition: `.github/agents/orchestrator.agent.md`.
- **Planner** (`Claude Opus 5.5 (copilot)`) - researches the repository and requirements, identifies dependencies and edge cases, and produces a practical implementation plan. Definition: `.github/agents/planner.agent.md`.
- **Coder** (`GPT-5.5 (copilot)`) - implements the dashboard and application logic, creates assigned support configuration, and validates the runnable result. Definition: `.github/agents/coder.agent.md`.
- **Designer** (`Gemini 3.7 Flash (copilot)`) - owns UI/UX, accessibility, information hierarchy, responsive behavior, and the polished Project Pulse visual design. Definition: `.github/agents/designer.agent.md`.

## How the team will work together

The Orchestrator starts by asking the Planner to inspect the codebase and produce an implementation plan with file ownership, dependencies, parallel work, edge cases, and validation expectations. The Orchestrator then turns that plan into phases and delegates design and implementation tasks separately so file changes do not overlap.

The Designer defines the dashboard's visual structure and responsive interaction patterns, while the Coder implements the application behavior and assigned support files such as the VS Code launch configuration. The Orchestrator verifies that both work integrates into a polished, runnable Project Pulse dashboard, resolves blockers, and reports the final outcome.
