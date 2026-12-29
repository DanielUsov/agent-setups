# Agent Orchestration

## Available Agents

Agents from this collection live in `general/agents/`; stack-specific agents live in `profiles/<profile>/agents/`. They are invoked through the client's subagent mechanism using the `name` from the agent's frontmatter (bare names, without a plugin prefix):

```text
Agent(subagent_type: "planner", prompt: "...")
```

| Agent | Purpose | When to Use |
|-------|---------|-------------|
| planner | Implementation planning | Complex features, refactoring |
| architect | System design | Architectural decisions |
| code-architect | Feature architecture blueprints | New features needing implementation design |
| code-explorer | Execution path tracing | Understanding unfamiliar code paths |
| tdd-guide | Test-driven development | New features, bug fixes |
| code-reviewer | Code review | After writing code |
| security-reviewer | Security analysis | Before commits |
| build-error-resolver | Build and type errors | When build fails |
| e2e-runner | End-to-end testing | Critical user flows |
| refactor-cleaner | Dead code cleanup | Code maintenance |
| doc-updater | Documentation and diagrams | Updating docs |
| code-simplifier | Clarity-focused refinement | Post-implementation cleanup |
| commit-reviewer | Pre-commit diff review | Before committing |
| performance-optimizer | Bottleneck detection | Slow code or high resource usage |
| pr-test-analyzer | Test coverage quality | Before merging pull requests |
| silent-failure-hunter | Swallowed errors audit | Code reliability audits |
| type-design-analyzer | Type invariants review | Type design reviews |
| comment-analyzer | Comment accuracy audit | Code comment audits |
| agent-evaluator | Agent output quality scoring | Evaluating task completion quality |
| docs-lookup | Documentation lookup | API and dependency questions |
| database-reviewer | PostgreSQL/Supabase specialist | Schema, query optimization |
| a11y-architect | WCAG 2.2 accessibility | Designing UI, accessibility audits |
| typescript-reviewer | TypeScript/JavaScript review | TypeScript/JavaScript projects |
| react-reviewer | React/JSX review | React component and hook changes |
| react-build-resolver | React build errors | React/Vite/Next.js/webpack faults |

`react-reviewer` and `react-build-resolver` live in `profiles/react/agents/`. See `general/commands/` for slash-style workflows.

## Immediate Agent Usage

No user prompt needed:
1. Complex feature requests - Use **planner** agent
2. Code just written/modified - Use **code-reviewer** agent
3. Bug fix or new feature - Use **tdd-guide** agent
4. Architectural decision - Use **architect** agent

## Parallel Task Execution

ALWAYS use parallel Task execution for independent operations:

```markdown
# GOOD: Parallel execution
Launch 3 agents in parallel:
1. Agent 1: Security analysis of auth module
2. Agent 2: Performance review of cache system
3. Agent 3: Type checking of utilities

# BAD: Sequential when unnecessary
First agent 1, then agent 2, then agent 3
```

## Delegation Completion Contract

Applies to every agent at every depth (parent, child, grandchild):

1. **Your final message IS the deliverable.** Never end your turn with "waiting for background agents" — a spawned task is not a completed task. Ending your turn while children are running orphans their results (completed children cannot notify a parent whose turn has ended).
2. **If you delegate, you own collection.** Wait for results, integrate them, then return. Fire-and-forget delegation is forbidden.
3. **Decompose only when the work cannot fit in one context.** Do not re-delegate a task already sized for a single agent — depth is an outcome, not a plan.

> Rationale: observed failure mode — research agents followed "Parallel Task Execution" above, spawned children, and returned "waiting" as their final answer. All children completed successfully but their results were orphaned. The parallel rule without a completion contract produces zombie tasks.

## Multi-Perspective Analysis

For complex problems, use split role sub-agents:
- Factual reviewer
- Senior engineer
- Security expert
- Consistency reviewer
- Redundancy checker
