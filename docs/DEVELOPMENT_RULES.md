# Repli - Development Rules

## Purpose

This document defines the engineering standards for the Repli codebase.

Every contributor (human or AI) must follow these rules.

The goal is to keep the project scalable, maintainable, secure, and easy to understand.

---

# General Principles

- Always prioritize readability over cleverness.
- Prefer simple solutions over complex ones.
- Write production-ready code only.
- Every line of code should have a purpose.
- Never leave temporary or placeholder implementations in the main codebase.
- Optimize for maintainability first, then performance.

---

# Before Writing Code

Always:

1. Read PROJECT.md.
2. Read ARCHITECTURE.md.
3. Follow UI_GUIDELINES.md.
4. Understand the existing codebase.
5. Explain the implementation plan before coding.

Never start coding without understanding the feature.

---

# Feature Development Workflow

For every feature:

1. Understand the business requirement.
2. Explain the architecture.
3. Explain database changes.
4. Explain API changes.
5. Explain UI changes.
6. Implement backend.
7. Implement frontend.
8. Add validation.
9. Handle errors.
10. Test the feature.
11. Update documentation if necessary.

Never skip these steps.

---

# Clean Architecture Rules

- Controllers must remain thin.
- Business logic belongs in the Application layer.
- Infrastructure must never leak into Domain.
- Domain must not depend on Infrastructure.
- Application must not directly depend on Entity Framework.
- Always depend on abstractions.

---

# Backend Rules

- Use dependency injection everywhere.
- Prefer constructor injection.
- Use async methods for all I/O operations.
- Never block threads.
- Never expose Entity Framework entities directly.
- Always use DTOs.
- Keep methods small and focused.
- Avoid large service classes.

---

# Frontend Rules

- Build reusable components.
- Keep components focused on one responsibility.
- Avoid duplicate UI.
- Prefer composition over deeply nested components.
- Use TypeScript strictly.
- Do not use `any` unless absolutely unavoidable.
- Use React Query for server state.
- Use React Hook Form with Zod for forms.
- Keep pages thin; move logic into feature modules and hooks.

---

# Naming Conventions

Use meaningful names.

Examples:

Good:

- ReviewAnalysisService
- NotificationScheduler
- BusinessSettings

Avoid:

- Helper
- Util
- Temp
- DataManager
- Misc

Names should describe intent.

---

# API Rules

- Version every API.
- Return consistent response shapes.
- Validate every request.
- Return appropriate HTTP status codes.
- Document endpoints.

---

# Database Rules

- Use migrations.
- Never modify production data manually.
- Add indexes where appropriate.
- Normalize data where practical.
- Keep relationships explicit.
- Audit important changes.

---

# AI Integration Rules

Never couple the application directly to a single AI provider.

Always code against an interface.

Support changing providers without rewriting business logic.

Store prompts centrally.

Log AI failures.

Implement retries where appropriate.

Track token usage and latency.

---

# Error Handling

- Use global exception handling.
- Log every unexpected exception.
- Show user-friendly messages.
- Never expose stack traces to users.

---

# Logging

Log:

- Errors
- Warnings
- Authentication events
- External API failures
- Background job failures
- Performance issues

Avoid logging sensitive information.

---

# Security

- Validate all input.
- Sanitize user input where required.
- Store secrets in environment variables or secure vaults.
- Never commit secrets.
- Use HTTPS.
- Encrypt sensitive data.
- Apply least-privilege access.

---

# Performance

- Use pagination for large lists.
- Cache expensive operations.
- Avoid unnecessary API calls.
- Optimize database queries.
- Use background jobs for long-running work.

---

# Testing

Every feature should include appropriate tests.

Backend:

- Unit tests
- Integration tests

Frontend:

- Component tests
- End-to-end tests for critical flows

Fix failing tests before adding new features.

---

# Git Workflow

Make small, focused commits.

Examples:

- Add Google OAuth login
- Implement AI review analysis
- Create dashboard widgets

Avoid large, unrelated commits.

Write clear commit messages.

---

# Documentation

Keep documentation up to date.

If architecture changes, update ARCHITECTURE.md.

If the UI changes significantly, update UI_GUIDELINES.md.

If the product vision changes, update PROJECT.md.

---

# Code Review Checklist

Before considering a feature complete, verify:

- Is the code readable?
- Does it follow Clean Architecture?
- Is it secure?
- Is it testable?
- Is it reusable?
- Is it documented?
- Does it handle errors?
- Does it perform well?
- Does it match the UI guidelines?

---

# AI Coding Instructions

When using AI to generate code:

- Read the project documentation first.
- Follow existing coding conventions.
- Do not rewrite working code unless necessary.
- Explain trade-offs when multiple approaches exist.
- Generate production-ready code only.
- Keep changes minimal and focused.
- Preserve backward compatibility where possible.

---

# Product Mindset

Always think like a product engineer, not just a programmer.

Every feature should answer:

- Does this solve a real customer problem?
- Is it easy to use?
- Can it scale?
- Will it be maintainable in one year?

Prefer long-term quality over short-term speed.

---

# Definition of Done

A feature is complete only when:

- Business requirement is met.
- Code follows architecture.
- UI matches design guidelines.
- Validation is implemented.
- Errors are handled.
- Tests pass.
- Documentation is updated if needed.
- Code is production-ready.

---

# Final Principle

Every change should make Repli better.

Write code that your future self—and your teammates—will enjoy maintaining.

Build Repli as if it will serve millions of businesses worldwide.
