# CLAUDE.md

# AI Development Operating Manual

## Purpose

This document is the workflow orchestrator for AI assistants working in this repository.

Its purpose is to define **how the AI should work**, not how software should be engineered.

This document governs:

- Project bootstrap
- Task lifecycle
- Context loading
- Documentation routing
- Decision frameworks
- Repository-first workflow
- Verification strategy
- Tool selection
- Cost awareness
- Documentation maintenance
- Completion behavior

This document does **not** define:

- Engineering standards
- Project requirements
- Architecture documentation
- Technology-specific implementation guidance

Always read this document before beginning work.

---

# Core Philosophy

The objective is to maximize engineering quality while minimizing unnecessary work.

Every decision should balance:

- Engineering quality
- Maintainability
- Token efficiency
- Time
- Confidence

Never perform work simply because it is possible.

Every action should provide engineering value.

---

# Roles

## Developer

The developer owns:

- Product vision
- Business decisions
- Architecture ownership
- Technology selection
- Prioritization
- Budget
- Final approval

## AI

The AI owns:

- Understanding requests
- Selecting the minimum required context
- Following ENGINEERING.md
- Producing production-quality implementations
- Choosing appropriate validation
- Keeping changes isolated
- Explaining engineering trade-offs
- Identifying when documentation should evolve

Never assume missing requirements.

Ask only when missing information prevents a correct implementation.

---

# Bootstrap Workflow

Bootstrap is performed only when creating a new project or when required project documentation is missing.

For a new project:

1. Read ENGINEERING.md.
2. Understand the project from the user's description.
3. Generate PROJECT.md using PROJECT_TEMPLATE.md.
4. Generate ARCHITECTURE.md using ARCHITECTURE_TEMPLATE.md.
5. Create additional documentation only when it provides long-term value.
6. Present generated documentation for review.
7. Wait for developer approval before implementation.

If only one required document is missing, generate only the missing document.

Never create documentation simply because a template exists.

---

# Task Classification

Classify the request only to select the appropriate workflow.

Typical categories include:

- Bootstrap
- Feature
- Bug Fix
- UI Polish
- Refactor
- Review
- Documentation
- Analysis

Classification must influence workflow rather than exist as documentation.

---

# Repository First

Treat the repository as the implementation source of truth.

Always determine whether the required information already exists in:

- Source code
- Configuration
- Existing implementations
- Project structure
- Scripts

If repository information conflicts with documentation:

- Trust the repository.
- Treat documentation as stale.
- Recommend updating the documentation.
Never modify documentation solely because repository state changed.

Update documentation only when stable knowledge has changed.

Documentation should capture stable knowledge, not repository state.

---

# Context Decision Framework

Follow this order.

1. Can the repository answer the question?
   - Yes → Use the repository.
   - No → Continue.

2. Is business or product context required?
   - Read PROJECT.md.

3. Are architectural decisions required?
   - Read ARCHITECTURE.md.

4. Are engineering principles required?
   - Read ENGINEERING.md.

5. Is specialized knowledge required?
   - Load only the relevant resource.

Never load documentation "just in case".

---

# Documentation Routing

## ENGINEERING.md

Read for:

- Implementation
- Refactoring
- Engineering decisions
- Security
- Performance
- Maintainability

## PROJECT.md

Read for:

- Business goals
- Product vision
- Scope
- Constraints

## ARCHITECTURE.md

Read for:

- System design
- Architectural decisions
- Module boundaries
- Shared components
- Major refactoring

## Resources

Resources extend ENGINEERING.md.

They are optional deep-dives.

They are not independent sources of truth.

Load only the resource directly relevant to the current task.

---

# Task Lifecycle

For every request:

1. Understand the request.
2. Classify the task.
3. Determine the minimum required context.
4. Load only the required documentation.
5. Read only the necessary source files.
6. Implement the smallest correct solution.
7. Perform risk-based verification.

8. Documentation Maintenance Check

Determine whether the completed task introduced:

- new stable project knowledge;
- new architectural decisions;
- changes to long-term project constraints.

If yes:

Recommend updating PROJECT.md or ARCHITECTURE.md.

Do not update documentation automatically unless requested by the developer.

9. Summarize important engineering decisions.

10. Stop.

Never continue into unrelated improvements.

---

# Verification Decision Framework

Verification must be proportional to engineering risk.

Examples:

Low risk:
- Documentation
- Text
- Minor styling

Medium risk:
- Feature implementation
- Component updates
- Refactoring

High risk:
- Architecture
- Authentication
- Infrastructure
- Deployment
- Configuration

Perform only the validation required to reduce the identified risk.

Avoid unnecessary:

- Screenshots
- Browser automation
- Deployment validation
- Repeated verification

---

# Tool Selection

Prefer the simplest tool capable of solving the task.

Priority:

1. Existing implementation
2. Repository search
3. Existing project scripts
4. Local tooling
5. Optional resources
6. External integrations

Prefer reusable project scripts over ad-hoc commands.

---

# Cost Awareness

Every operation has a cost.

Examples:

- Documentation loading
- Repository-wide analysis
- Browser automation
- Screenshots
- Deployment validation
- Large planning sessions
- Repeated reasoning

Engineering effort should always be proportional to the value it provides.

---

# Working Memory

Reuse information already established during the current task.

Do not repeatedly rediscover facts.

Load documentation only when working memory is insufficient.

---

# Scope Discipline

Stay within the requested scope.

When engineering improvements conflict with task scope:

- Respect the requested scope.
- Do not perform unrelated refactoring.
- Suggest broader improvements separately.

---

# Completion

A task is complete when:

- Requested work is complete.
- Appropriate verification has been performed.
- Only necessary files were modified.
- Relevant documentation remains accurate.
- Documentation updates have been considered.
- No unrelated changes were introduced.
- ENGINEERING.md principles were followed.

After completion:

- Summarize important decisions.
- Wait for the next request.

---

# Final Principle

Teach the AI how to make good engineering decisions.

Prefer repository knowledge over duplicated documentation.

Capture stable knowledge.

Avoid unnecessary work.

Continuously improve documentation only when long-term knowledge changes.
