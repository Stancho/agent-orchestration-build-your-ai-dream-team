# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate the work of building Mona's Project Pulse dashboard. The Orchestrator coordinates three specialist agents, each defined under `.github/agents/`.

| Agent | Target model | Responsibility | Definition |
| --- | --- | --- | --- |
| Orchestrator | Claude Opus 5.5 | Breaks the request into tasks, delegates to the other agents with explicit file scopes, runs work in parallel only when scopes don't overlap, verifies the integrated result, and reports the outcome. It does not implement anything itself. | `.github/agents/orchestrator.agent.md` |
| Planner | Claude Opus 5.5 | Researches the repository and docs, then returns a plan with ordered steps, file assignments, dependencies, parallel vs. sequential work, edge cases, validation expectations, and open questions. It writes no code. | `.github/agents/planner.agent.md` |
| Coder | GPT-5.5 | Implements code, fixes bugs, and creates assigned support files such as `.vscode/launch.json` (cwd `${workspaceFolder}/app`, opens `index.html`). It validates changes before reporting completion. | `.github/agents/coder.agent.md` |
| Designer | Gemini 3.7 Flash | Handles UI/UX, accessibility, information hierarchy, and responsive visual design, including the `.dashboard` and `.project-card` styling, status badges, and priority treatment. | `.github/agents/designer.agent.md` |

## Workflow

1. The Orchestrator asks the Planner for a plan.
2. It splits the plan into phases, giving each specialist an explicit file scope.
3. The Coder and Designer run in parallel only when their files don't overlap.
4. The Orchestrator verifies the combined result and reports back.

All agents are told not to stage, commit, or push. I control git through Copilot CLI prompts.
