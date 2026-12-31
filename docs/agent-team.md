# Agent team

I am using GitHub Copilot CLI in a Codespace to orchestrate Mona's Project Pulse dashboard. The custom team separates planning, implementation, design, and coordination responsibilities.

## Planner

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Researches the repository and requirements, identifies dependencies and edge cases, and produces an ordered implementation plan with explicit file assignments and validation expectations.
- **Definition:** [`.github/agents/planner.agent.md`](../.github/agents/planner.agent.md)

## Coder

- **Target model:** GPT-5.5 (copilot)
- **Responsibility:** Implements assigned application logic and support configuration, follows repository patterns, adds testable behavior, and validates changes. For Project Pulse, this includes creating a runnable dashboard setup when assigned.
- **Definition:** [`.github/agents/coder.agent.md`](../.github/agents/coder.agent.md)

## Designer

- **Target model:** Gemini 3.7 Flash (copilot)
- **Responsibility:** Designs the dashboard experience, visual hierarchy, responsive layout, accessibility, status treatments, project cards, and other UI affordances while staying within an assigned file scope.
- **Definition:** [`.github/agents/designer.agent.md`](../.github/agents/designer.agent.md)

## Orchestrator

- **Target model:** Claude Opus 5.5 (copilot)
- **Responsibility:** Coordinates the Planner, Coder, and Designer, turns the plan into phased tasks, assigns non-overlapping file scopes, sequences dependent work, and verifies the integrated dashboard.
- **Definition:** [`.github/agents/orchestrator.agent.md`](../.github/agents/orchestrator.agent.md)
