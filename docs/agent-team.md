# Agent team

I will use GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard team:

- **Orchestrator** — Target model: **Claude Opus 5.5 (copilot)**. Coordinates the specialist agents, turns the implementation plan into phases, delegates work with explicit file scopes, and verifies the integrated result. Its responsibility is coordination rather than direct implementation.
  - Definition: [.github/agents/orchestrator.agent.md](../.github/agents/orchestrator.agent.md)

- **Planner** — Target model: **Claude Opus 5.5 (copilot)**. Researches the repository and requirements, identifies risks and edge cases, and produces a practical implementation plan with ordered steps, dependencies, file assignments, and validation expectations.
  - Definition: [.github/agents/planner.agent.md](../.github/agents/planner.agent.md)

- **Designer** — Target model: **Gemini 3.7 Flash (copilot)**. Owns UI/UX, accessibility, information hierarchy, interaction flow, responsive behavior, and the polished visual styling of the Project Pulse dashboard.
  - Definition: [.github/agents/designer.agent.md](../.github/agents/designer.agent.md)

- **Coder** — Target model: **GPT-5.5 (copilot)**. Implements the dashboard code and support configuration, follows repository patterns, keeps behavior clear and testable, and validates completed changes.
  - Definition: [.github/agents/coder.agent.md](../.github/agents/coder.agent.md)
