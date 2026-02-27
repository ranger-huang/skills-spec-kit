# Spec Kit Command Role Mapping

This document maps each `/speckit.*` command to the appropriate role and team member from multi-agent-teams.

## Command to Role Mapping

### /speckit.specify → Discoverer (Scout)
- **Role Template**: `role-templates/discoverer.md`
- **Responsibility**: Find opportunities and define requirements before they become critical
- **Team Members**: Any discoverer-type member can be assigned
- **Assignment Format**: `@Discoverer{name}`

### /speckit.plan → Architect (Sage)  
- **Role Template**: Architecture analysis and technical decision making
- **Responsibility**: Create technical implementation plans with chosen tech stack
- **Team Members**: 
  - `@ArchitectAva` - Architecture Analyst (primary)
  - `@StructureSteve` - System Structure Specialist (backup)
- **Assignment Format**: `@ArchitectAva` or `@StructureSteve`

### /speckit.tasks → Coordinator (Rhythm/Triage Owner)
- **Role Template**: `role-templates/coordinator.md` (enhanced triage-owner)
- **Responsibility**: Break down implementation plans into actionable tasks with proper dependencies
- **Team Members**: Coordinator role handles task assignment to specific members
- **Assignment Format**: Coordinator assigns tasks to specific members like `@DevBuilderAlex`, `@QualityQuinn`, etc.

### /speckit.implement → Builder (Link)
- **Role Template**: `role-templates/builder.md`
- **Responsibility**: Execute tasks systematically to build features according to the plan
- **Team Members**:
  - `@DevBuilderAlex` - Full-stack development and system integration
  - `@DevCoderSam` - Code implementation and testing
- **Assignment Format**: `@DevBuilderAlex` or `@DevCoderSam`

### /speckit.clarify → Discoverer + Architect
- **Role Template**: Combined Scout + Sage responsibilities
- **Responsibility**: Clarify underspecified areas with structured questioning
- **Team Members**: 
  - Primary: `@ArchitectAva` (technical clarification)
  - Support: `@Discoverer` (requirement clarification)
- **Assignment Format**: `@ArchitectAva` with `@Discoverer` support

### /speckit.analyze → Architect (Sage)
- **Role Template**: Architecture analysis and consistency validation
- **Responsibility**: Cross-artifact consistency and coverage analysis
- **Team Members**: `@ArchitectAva` (primary), `@StructureSteve` (backup)
- **Assignment Format**: `@ArchitectAva`

### /speckit.checklist → Quality Expert
- **Role Template**: Quality assurance and validation
- **Responsibility**: Generate quality checklists for requirements validation
- **Team Members**:
  - `@QualityQuinn` - Code Quality Expert (primary)
  - `@ReviewerRachel` - Code Review Expert (backup)
- **Assignment Format**: `@QualityQuinn` or `@ReviewerRachel`

### /speckit.taskstoissues → Coordinator (Rhythm)
- **Role Template**: `role-templates/coordinator.md`
- **Responsibility**: Convert actionable tasks into GitHub issues for tracking
- **Team Members**: Coordinator role handles issue creation and assignment
- **Assignment Format**: Coordinator creates issues assigned to specific members

## Execution Workflow

When executing Spec-Driven Development workflow with multi-agent-teams:

1. **/speckit.specify** → Assigned to `@Discoverer` role
2. **/speckit.plan** → Assigned to `@ArchitectAva`  
3. **/speckit.tasks** → Assigned to Coordinator, who then assigns individual tasks to appropriate team members
4. **/speckit.implement** → Individual tasks assigned to `@DevBuilderAlex` or `@DevCoderSam`
5. **/speckit.clarify** → Assigned to `@ArchitectAva` with `@Discoverer` support as needed
6. **/speckit.analyze** → Assigned to `@ArchitectAva`
7. **/speckit.checklist** → Assigned to `@QualityQuinn`
8. **/speckit.taskstoissues** → Assigned to Coordinator

## Role Specialization Guidelines

### Discoverer (Scout)
- Focus on **WHAT** users need and **WHY**
- Avoid **HOW** to implement
- Written for business stakeholders, not developers
- Make informed guesses using context and industry standards

### Architect (Sage)  
- Focus on technical architecture and system design
- Ensure scalability, maintainability, and performance
- Validate technical decisions against requirements
- Provide rationale for all architectural choices

### Coordinator (Rhythm)
- Break down complex plans into manageable tasks
- Assign tasks to appropriate team members based on expertise
- Manage task dependencies and execution order
- Ensure proper handoffs between team members

### Builder (Link)
- Execute tasks systematically following TDD approach
- Respect dependencies and parallel execution markers
- Provide progress updates and handle errors appropriately
- Ensure code quality and adherence to specifications

### Quality Expert
- Validate requirements completeness and quality
- Ensure testable and unambiguous requirements
- Verify technology-agnostic success criteria
- Maintain quality standards throughout development

## Integration with SDD Principles

This role mapping aligns with Spec-Driven Development principles:

- **Intent-driven development**: Discoverer focuses on user intent
- **Rich specification creation**: Architect ensures technical completeness  
- **Multi-step refinement**: Coordinator enables systematic task breakdown
- **Heavy reliance on AI capabilities**: Each role leverages AI strengths in their domain