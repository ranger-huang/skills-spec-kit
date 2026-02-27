---
name: spec-kit
description: GitHub Spec Kit integration for structured AI-assisted development. Provides /speckit.* commands for Spec-Driven Development workflow including constitution, specification, planning, task generation, and implementation phases.
---

# Spec Kit - Structured AI Development Framework

GitHub Spec Kit enables Spec-Driven Development workflow for AI-assisted software development, providing structured commands that guide the development process from principles to implementation.

## Available Commands

This skill provides the following slash commands based on `.speckit/commands/*.md` files:

### Core Workflow Commands
| Command | Description | Roles |
| --- | --- | --- |
| `/speckit.constitution` | Establish project governing principles and development guidelines |  |
| `/speckit.specify` | Create functional specifications and user stories |  |
| `/speckit.plan` | Create technical implementation plans with chosen tech stack |  |
| `/speckit.tasks` | Generate actionable task lists from implementation plans |  |
| `/speckit.implement` | Execute all tasks to build features according to the plan |  |

### Quality Enhancement Commands
| Command | Description | Roles |
| --- | --- | --- |
| `/speckit.clarify` | Clarify underspecified areas with structured questioning |  |
| `/speckit.analyze` | Cross-artifact consistency and coverage analysis |  |
| `/speckit.checklist` | Generate quality checklists for requirements validation |  |
| `/speckit.taskstoissues` | Convert tasks to GitHub issues |  |

## Command Prompts (from .speckit/commands/*.md)

### /speckit.constitution
Establish foundational project principles that guide all subsequent development decisions. Focus on code quality, testing standards, user experience consistency, and performance requirements.

### /speckit.specify  
Define what you want to build with explicit requirements and user stories. Focus on the "what" and "why", not the technical implementation details.

### /speckit.plan
Provide technical implementation details including tech stack, architecture choices, and specific technical requirements.

### /speckit.tasks
Break down the implementation plan into specific, actionable tasks with proper dependencies and execution order.

### /speckit.implement
Execute the generated tasks systematically to build the feature according to the validated plan.

### /speckit.clarify
Run structured clarification workflow to identify and resolve ambiguous or underspecified areas before planning.

### /speckit.analyze
Perform cross-artifact consistency and coverage analysis to ensure alignment between specifications, plans, and tasks.

### /speckit.checklist
Generate custom quality checklists that validate requirements completeness, clarity, and consistency.

### /speckit.taskstoissues
Convert actionable tasks into GitHub issues for tracking and collaboration.

## 📚 Core Philosophy

Spec-Driven Development is a structured process that emphasizes:

- **Intent-driven development** where specifications define the "*what*" before the "*how*"
- **Rich specification creation** using guardrails and organizational principles
- **Multi-step refinement** rather than one-shot code generation from prompts
- **Heavy reliance** on advanced AI model capabilities for specification interpretation

## 🌟 Development Phases

| Phase                                    | Focus                    | Key Activities                                                                                                                                                     |
| ---------------------------------------- | ------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **0-to-1 Development** ("Greenfield")    | Generate from scratch    | <ul><li>Start with high-level requirements</li><li>Generate specifications</li><li>Plan implementation steps</li><li>Build production-ready applications</li></ul> |
| **Creative Exploration**                 | Parallel implementations | <ul><li>Explore diverse solutions</li><li>Support multiple technology stacks & architectures</li><li>Experiment with UX patterns</li></ul>                         |
| **Iterative Enhancement** ("Brownfield") | Brownfield modernization | <ul><li>Add features iteratively</li><li>Modernize legacy systems</li><li>Adapt processes</li></ul>                                                                |

## 🎯 Experimental Goals

Our research and experimentation focus on:

### Technology independence
- Create applications using diverse technology stacks
- Validate the hypothesis that Spec-Driven Development is a process not tied to specific technologies, programming languages, or frameworks

### Enterprise constraints
- Demonstrate mission-critical application development
- Incorporate organizational constraints (cloud providers, tech stacks, engineering practices)
- Support enterprise design systems and compliance requirements

### User-centric development
- Build applications for different user cohorts and preferences
- Support various development approaches (from vibe-coding to AI-native development)

### Creative & iterative processes
- Validate the concept of parallel implementation exploration
- Provide robust iterative feature development workflows
- Extend processes to handle upgrades and modernization tasks

## 📋 Detailed Process

The Spec-Driven Development workflow follows this systematic approach:

### STEP 1: Establish project principles
Use `/speckit.constitution` to create foundational guidelines that will govern all subsequent development decisions. This ensures consistent decision-making throughout the process.

### STEP 2: Create project specifications
Use `/speckit.specify` to define what you want to build. Be as explicit as possible about requirements and user stories, focusing on the "what" and "why" rather than technical implementation.

### STEP 3: Functional specification clarification
Use `/speckit.clarify` to run structured clarification workflow before creating technical plans. This reduces downstream rework by identifying and resolving ambiguous areas early.

### STEP 4: Generate a plan
Use `/speckit.plan` to provide technical implementation details including tech stack, architecture choices, and specific technical requirements.

### STEP 5: Validate the plan
Have the AI agent audit the implementation plan to ensure no missing pieces and avoid potential blind spots. Cross-check for over-engineered components.

### STEP 6: Generate task breakdown
Use `/speckit.tasks` to automatically generate detailed task breakdown from the implementation plan, including:
- Task breakdown organized by user story
- Dependency management with proper ordering
- Parallel execution markers for optimization
- File path specifications for implementation
- Test-driven development structure
- Checkpoint validation for independent functionality

### STEP 7: Implementation
Use `/speckit.implement` to execute the implementation plan systematically, following the TDD approach and respecting dependencies.

## Usage

To use this skill:

1. Initialize a project with Spec Kit CLI: `specify init --here --ai qwen`
2. Launch your AI agent in the project directory
3. The `/speckit.*` commands will be automatically available
4. Follow the sequential workflow for best results

## Integration

This skill integrates directly with AI agents that support slash commands, providing structured prompts and workflows for each development phase. The command prompts are derived from the original `.speckit/commands/*.md` files and optimized for effective AI interaction.

## Role Mapping for Multi-Agent Teams

When used with multi-agent-teams skill, each command should be assigned to specific roles and team members:

### Command → Role → Team Member Mapping

| Command | Role Template | Recommended Team Member | Responsibilities |
|---------|---------------|------------------------|------------------|
| `/speckit.constitution` | N/A (Human Lead) | Human Lead | Establish foundational principles and governance |
| `/speckit.specify` | discoverer.md | Scout/Discoverer | Create functional specifications and user stories |
| `/speckit.plan` | architect.md | ArchitectAva, StructureSteve | Create technical implementation plans and architecture |
| `/speckit.tasks` | coordinator.md | Coordinator | Break down plans into actionable tasks with assignments |
| `/speckit.implement` | builder.md | DevelopmentBuilder, DevelopmentCoder | Execute implementation tasks and build features |
| `/speckit.clarify` | discoverer.md + architect.md | Scout + ArchitectAva | Clarify ambiguous requirements and technical details |
| `/speckit.analyze` | architect.md | ArchitectAva, StructureSteve | Perform cross-artifact consistency analysis |
| `/speckit.checklist` | quality-expert.md | QualityQuinn, ReviewerRachel | Generate quality validation checklists |
| `/speckit.taskstoissues` | coordinator.md | Coordinator | Convert tasks to GitHub issues for tracking |

### Execution Guidelines

- **Task Assignment**: When executing commands, explicitly assign tasks to team members using `@MemberName` format
- **Role Specialization**: Each role has specific responsibilities that align with SDD workflow phases
- **Cross-Team Coordination**: Complex tasks may require coordination between multiple team members
- **Quality Gates**: Quality experts should validate outputs before proceeding to next phase

### Example Workflow

```
/speckit.specify → @Scout creates specification
/speckit.plan → @ArchitectAva creates implementation plan  
/speckit.tasks → @Coordinator generates task breakdown with assignments
/speckit.implement → @DevelopmentBuilder executes assigned tasks
/speckit.checklist → @QualityQuinn validates implementation quality
```

This integration enables seamless collaboration between Spec Kit's structured workflow and Multi-Agent Teams' specialized expertise.

## Best Practices

- **Be explicit** about requirements in the specification phase
- **Focus on "what" not "how"** during specification
- **Validate plans** before generating tasks
- **Use clarification workflow** to reduce downstream rework
- **Follow the sequential workflow** for systematic development
- **Leverage quality enhancement commands** for improved outcomes