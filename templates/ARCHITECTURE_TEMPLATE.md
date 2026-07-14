# ARCHITECTURE_TEMPLATE.md

# Purpose

This template defines how to generate `ARCHITECTURE.md`.

`ARCHITECTURE.md` captures the project's long-term architectural knowledge.

Its purpose is to preserve architectural decisions that cannot be reliably inferred from the repository.

Never document repository state.

---

# Responsibilities

ARCHITECTURE.md should describe:

- Architectural style
- System structure
- Layer responsibilities
- Data flow
- Cross-cutting concerns
- Major architectural decisions
- Architectural constraints

It should not describe:

- Business requirements
- Engineering standards
- Folder inventories
- Configuration values
- Individual classes
- Temporary implementation details

If information can be inferred directly from the repository, do not document it.

---

# Required Structure

## Architecture Overview

Describe the overall architecture and its goals.

## Architectural Style

Describe the selected architectural style and why it was chosen.

## System Structure

Describe the major systems or services and their responsibilities.

Do not describe files.

## Layer Responsibilities

Describe the responsibility of each layer.

## Data Flow

Describe the high-level flow of information.

## Cross-Cutting Concerns

Document concerns such as security, logging, configuration, caching or observability when they influence architecture.

## External Integrations

Document architecturally significant external systems.

## Architectural Decisions

For every important decision include:

- Decision
- Reason
- Trade-offs
- Alternatives considered (when useful)

## Architectural Constraints

Document long-term architectural constraints.

---

# Writing Guidelines

Always:

- Stay high level.
- Explain responsibilities.
- Explain decisions.
- Keep descriptions concise.
- Update existing sections.

Never:

- Document implementation details.
- Duplicate PROJECT.md.
- Duplicate ENGINEERING.md.
- Document repository inventories.
- Document temporary implementation choices.

---

# Maintenance

Review this document whenever a completed task introduces a new architectural decision or changes architectural boundaries.

Update it only for long-term architectural changes.

Do not update it for routine implementation work, folder changes or configuration values.
