# PROJECT_TEMPLATE.md

# Purpose

This template defines how to generate `PROJECT.md`.

`PROJECT.md` captures **stable project knowledge** that cannot reasonably be inferred from the repository.

Its purpose is to preserve long-term business and product context.

Never document repository state.

If important information is unknown, ask the developer.

---

# Responsibilities

PROJECT.md should describe:

- Project vision
- Project purpose
- Business goals
- Target users
- Product scope
- Long-term technology decisions
- Permanent constraints
- Current lifecycle stage

PROJECT.md should not describe:

- Architecture
- Engineering standards
- Folder structure
- Configuration values
- Implementation details
- Repository inventories

If information can be inferred from the repository, do not document it.

---

# Required Structure

## Project Overview

## Vision

## Project Goals

## Target Users

## Product Scope

Clearly define what belongs inside the project and what is intentionally outside its scope.

## Technology Decisions

Document only long-term technology choices and the reasons behind them.

Do not list frameworks or libraries that are already visible in the repository.

## External Integrations

Document only integrations that are part of the product.

## Project Constraints

Document only long-term business or technical constraints.

## Project Status

Planning

Initial Development

Active Development

Maintenance

Production

---

# Writing Guidelines

Always:

- Keep the document concise.
- Prefer stable knowledge.
- Explain decisions instead of inventories.
- Update existing sections.
- Ask when critical information is missing.

Never:

- Guess.
- Duplicate ARCHITECTURE.md.
- Duplicate ENGINEERING.md.
- Document implementation details.
- Document repository state.
- Describe future ideas as current functionality.

---

# Maintenance
Review this document whenever a completed task introduces:

- new stable project knowledge;
- changes to business goals;
- changes to product scope;
- changes to long-term project constraints.

Update it only when those changes represent long-term project knowledge.

Do not update PROJECT.md for implementation changes, repository structure, configuration values or information that can be inferred directly from the repository.