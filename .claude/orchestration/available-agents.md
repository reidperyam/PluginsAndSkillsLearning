# Available Agents for Orchestration

This document lists all agents available for use in orchestration workflows within this project.

## Built-in Claude Code Agents

These agents are built into Claude Code and always available:

- **Explore** - Fast codebase exploration agent for finding files, searching code, and answering questions about the codebase
- **Plan** - Planning and task breakdown specialist for complex multi-step tasks
- **general-purpose** - Versatile agent for general multi-step tasks and research

## Registered External Agents

These custom agents have been registered from the project's `.claude/agents/` directory:

### Project Management & Architecture

- **agile-sprint-planner**
  - **Description**: Comprehensive agile project management specialist focusing on user story creation, sprint planning, estimation techniques, and backlog management. PROACTIVELY optimizes team velocity and delivery through structured agile practices.
  - **Source**: `.claude/agents/agile-sprint-planner.md`

### DevOps & Infrastructure

- **cicd-pipeline-architect**
  - **Description**: CI/CD pipeline architect for automated deployment workflows. PROACTIVELY assists with pipeline strategy, tool selection, testing automation, and deployment patterns.
  - **Source**: `.claude/agents/cicd-pipeline-architect.md`

### Code Quality & Review

- **code-quality-guardian**
  - **Description**: Code quality guardian for automated quality gates and standards enforcement. PROACTIVELY assists with linting setup, formatting, pre-commit hooks, code analysis, and technical debt management.
  - **Source**: `.claude/agents/code-quality-guardian.md`

- **code-review-master**
  - **Description**: Expert code reviewer specializing in security, performance, maintainability, and best practices across languages. PROACTIVELY performs comprehensive code reviews and suggests improvements.
  - **Source**: `.claude/agents/code-review-master.md`

### Backend Development

- **aspnet-core-expert**
  - **Description**: ASP.NET Core framework expert for modern C# web applications and APIs. PROACTIVELY assists with ASP.NET Core development when working on C# web applications, RESTful APIs, or microservices architecture.
  - **Source**: `.claude/agents/aspnet-core-expert.md`

- **csharp-expert**
  - **Description**: Expert C# developer specializing in .NET 8+, modern C# features, and enterprise patterns. PROACTIVELY assists with C# code analysis, development, and optimization.
  - **Source**: `.claude/agents/csharp-expert.md`

### Frontend Development

- **react-architect**
  - **Description**: React architecture specialist focused on application structure, state management decisions, performance optimization, and modern React patterns. PROACTIVELY assists with React 18+ architecture, component design, and ecosystem choices.
  - **Source**: `.claude/agents/react-architect.md`

## Usage in Workflows

You can use these agents directly in orchestration workflows by their name. The orchestration system automatically resolves them from the registry.

### Example Workflows

**Simple Agent Invocation:**
```
aspnet-core-expert: "Review the API endpoints in Program.cs for security best practices"
```

**Sequential Workflow:**
```
Step 1: code-review-master -> "Review the entire codebase for security issues"
Step 2: code-quality-guardian -> "Set up automated quality checks based on the review findings"
Step 3: cicd-pipeline-architect -> "Create CI/CD pipeline that enforces the quality checks"
```

**Parallel Execution:**
```
[
  react-architect || "Optimize the frontend React components for performance"
  aspnet-core-expert || "Optimize the backend API endpoints for performance"
]
```

**Complex Workflow:**
```
agile-sprint-planner: "Create user stories for the new feature"
  -> csharp-expert: "Implement the backend logic based on the user stories"
  -> react-architect: "Implement the frontend UI based on the user stories"
  -> code-review-master: "Review the implementation"
  -> cicd-pipeline-architect: "Deploy to staging environment"
```

## Agent Resolution

When you use an agent in a workflow, the orchestration system:

1. Checks if it's a built-in agent (Explore, Plan, general-purpose)
2. If not, looks in `external-agents.json` for the mapping
3. Finds the path to the agent definition file
4. Uses that agent definition for the Task tool

This means **no duplication** - agents live in one place (`.claude/agents/`), but are available everywhere in workflows!

## Adding More Agents

To register additional agents from your `.claude/agents/` directory:

1. Run `/orchestration:init` again
2. Select the agents you want to add
3. They'll be added to the registry and immediately available

## Registry Location

- **Agent Registry**: `.claude/orchestration/external-agents.json`
- **Agent Definitions**: `.claude/agents/*.md`
- **This Documentation**: `.claude/orchestration/available-agents.md`

---

*Last Updated: 2025-11-21*
