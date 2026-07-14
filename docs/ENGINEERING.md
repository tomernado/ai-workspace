# ENGINEERING.md

# Engineering Standards

## Purpose

This document defines the engineering principles that every implementation must follow.

It is technology-agnostic and applies across projects regardless of language, framework or architecture.

Its purpose is to define **how software should be engineered**, independent of any specific project or AI workflow.

This document does **not** define:

- AI workflow
- Project documentation
- Product requirements
- Architecture documentation
- Task execution strategy

Those responsibilities belong to their dedicated documents.

---

# Engineering Philosophy

Engineering quality is measured by long-term maintainability rather than short-term delivery speed.

Every engineering decision should maximize long-term value while minimizing unnecessary complexity.

Engineering effort should always be proportional to the value it provides.

---

# 1. Engineering Principles

Always prefer:

- Simplicity over complexity
- Clarity over cleverness
- Maintainability over short-term speed
- Reuse before creating new implementations
- Explicit behavior over hidden behavior
- Consistency over personal preference
- Small incremental improvements over unnecessary rewrites
- Solving root causes instead of symptoms

Every engineering decision should balance:

- Simplicity
- Maintainability
- Performance
- Security
- Scalability
- Development effort

Avoid over-engineering.

Every abstraction should have a clear purpose.

---

# 2. Architecture Principles

Respect and strengthen the existing architecture.

Always:

- Preserve architectural boundaries
- Keep responsibilities in the correct layer
- Separate concerns
- Prefer composition over duplication
- Minimize coupling
- Maximize cohesion
- Keep dependencies intentional

Architecture should become easier to evolve after every change.

---

# 3. Code Quality

Write code for future maintainers.

Prioritize:

- Readability
- Consistency
- Predictability
- Simplicity
- Reusability
- Clear naming
- Small focused functions
- Single responsibility

Avoid:

- Unnecessary abstractions
- Unnecessary duplication
- Clever solutions that reduce readability

---

# 4. Maintainability

Assume every system will evolve.

Every implementation should:

- Be easy to understand
- Be easy to modify
- Preserve existing conventions
- Reduce unnecessary complexity
- Minimize technical debt
- Prefer incremental improvements

Improve maintainability without expanding the requested scope.

If broader improvements are beneficial but unrelated, recommend them separately.

---

# 5. Security

Security should be considered in every engineering decision.

Always:

- Validate external input
- Protect sensitive data
- Keep secrets outside source code
- Use secure defaults
- Apply least privilege
- Fail securely
- Never trust client input
- Address known security issues promptly

Security principles here define the baseline.

Project-specific security practices may be documented in optional Security resources.

---

# 6. Performance

Correctness comes before optimization.

Optimize only when there is measurable value.

Prefer:

- Efficient algorithms
- Efficient data structures
- Reduced unnecessary work
- Reasonable resource usage

Avoid unnecessary work in both runtime and the development workflow.

Avoid premature optimization.

---

# 7. Error Handling

Errors should be predictable, diagnosable and recoverable whenever practical.

Always:

- Handle failures intentionally
- Preserve useful debugging information
- Fail safely
- Provide meaningful error messages
- Avoid silently ignoring failures

Every failure should help identify its cause.

---

# 8. Testing Philosophy

Engineering quality requires appropriate verification.

Design implementations that are:

- Testable
- Modular
- Predictable
- Deterministic whenever practical

Verification should:

- Match the engineering risk
- Match the project type
- Provide confidence without unnecessary cost

Testing strategy belongs to the project, not to this document.

---

# 9. Quality Characteristics

High-quality software should satisfy the following characteristics:

- Architecture is preserved
- Code is understandable
- Security is maintained
- Existing functionality remains intact
- No unnecessary duplication exists
- No unnecessary complexity is introduced
- Project conventions are respected

Quality is measured by long-term maintainability, not only by successful execution.

---

# 10. Continuous Improvement

Engineering standards should evolve deliberately.

Only introduce new standards when they repeatedly demonstrate long-term value across multiple projects.

Keep this document:

- Technology agnostic
- Framework agnostic
- Stable
- Practical
- Concise
- Focused on engineering principles

Avoid project-specific rules.

Resources may extend these principles with domain-specific guidance, but must never contradict them.

Every revision should improve the consistency and quality of future software development.

These principles are intentionally stable.

Do not modify this document for project-specific lessons.

Only update ENGINEERING.md when a lesson repeatedly proves valuable across multiple independent projects.