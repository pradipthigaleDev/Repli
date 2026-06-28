# Repli - Development Rules

> These rules define how Repli should be developed.
>
> Every contributor, including AI assistants, must follow these guidelines.

---

# Core Principle

Write code for the next five years, not just today's feature.

Every decision should improve:

- Maintainability
- Scalability
- Readability
- Developer Experience
- User Experience

Never sacrifice long-term quality for short-term speed.

---

# Before Writing Code

Always perform these steps.

1. Read `CLAUDE.md`.
2. Read `PROJECT.md`.
3. Read `ARCHITECTURE.md`.
4. Read `UI_GUIDELINES.md`.
5. Understand the existing implementation.
6. Explain your implementation plan.
7. Identify risks or trade-offs.

Only then begin coding.

---

# Development Workflow

For every feature:

1. Understand the business requirement.
2. Explain the technical approach.
3. Identify affected files.
4. Explain database changes.
5. Explain API changes.
6. Explain UI changes.
7. Implement the backend logic.
8. Implement the frontend.
9. Validate inputs.
10. Handle errors.
11. Test the feature.
12. Update documentation if required.

Never skip these steps.

---

# Product Mindset

Always ask:

Does this feature help business owners save time?

Does it reduce manual work?

Does it improve customer experience?

Does it align with Repli's mission?

If not, reconsider the implementation.

---

# Architecture Rules

Business logic must never exist inside:

- React Components
- Pages
- Route Handlers

Business logic belongs inside:

```text
server/services/
```

Components display data.

Services perform work.

Keep responsibilities separate.

---

# Next.js Rules

Use:

- App Router
- Server Components by default
- Client Components only when necessary
- Server Actions where appropriate
- Route Handlers only when needed

Prefer server-side rendering whenever possible.

Minimize JavaScript sent to the browser.

---

# React Rules

Components should be:

Small

Reusable

Composable

Easy to understand

Avoid components larger than approximately 200 lines whenever practical.

Split large components into smaller ones.

---

# TypeScript Rules

Strict Mode enabled.

Never disable strict typing.

Avoid:

```ts
any;
```

Prefer:

- interfaces
- types
- generics
- utility types

Type safety is mandatory.

---

# Component Rules

Never duplicate UI.

If a component is reusable:

Move it to:

```text
components/
```

If it belongs to one feature only:

Keep it inside:

```text
features/
```

---

# Feature Organization

Every feature owns its own code.

Example

```text
features/reviews/

components/

hooks/

services/

types/

actions/

validation/

```

Avoid giant shared folders.

---

# API Rules

Every API must:

Validate input.

Return consistent responses.

Handle errors gracefully.

Use appropriate HTTP status codes.

Never expose internal implementation details.

---

# Validation

Use Zod.

Validate:

Forms

Server Actions

API Routes

Environment Variables

Never trust client input.

---

# Authentication

Authentication must be handled centrally.

Never duplicate authentication logic.

Protect every private route.

Protect every Server Action.

Protect every Route Handler.

---

# Database Rules

Use Prisma.

Never write raw SQL unless absolutely necessary.

Use migrations.

Never manually edit production data.

Index frequently queried columns.

Keep relationships explicit.

---

# AI Rules

Never call OpenAI directly from components.

All AI operations should go through:

```text
server/ai/
```

Create a provider abstraction.

Future providers should be replaceable.

Supported providers:

OpenAI

Anthropic

Gemini

Azure OpenAI

---

# Prompt Rules

Store prompts centrally.

Never hardcode prompts across the project.

Version important prompts.

Prompts are part of the application.

Treat them as code.

---

# Google API Rules

Keep Google Business Profile logic isolated.

Example

```text
server/google/
```

Services

GoogleAuthService

GoogleReviewService

GoogleReplyService

GoogleBusinessService

Never mix Google logic into unrelated modules.

---

# Error Handling

Never swallow errors.

Log unexpected failures.

Return meaningful error messages.

Protect sensitive information.

Users should never see stack traces.

---

# Logging

Log:

Authentication

AI requests

Google API requests

Background jobs

Errors

Warnings

Performance metrics

Avoid logging sensitive data.

---

# Performance

Optimize:

Database queries

API calls

Client bundles

Images

Caching

Rendering

Avoid premature optimization.

Measure before optimizing.

---

# State Management

Use:

TanStack Query

for server state.

React state

for local UI.

Avoid unnecessary global state.

---

# Styling Rules

Use:

Tailwind CSS

shadcn/ui

Never create multiple button styles.

Never duplicate spacing rules.

Use design tokens.

---

# Accessibility

Every feature must support:

Keyboard navigation

Visible focus states

Screen readers

Proper labels

Color contrast

Accessibility is not optional.

---

# Testing

Business-critical features require tests.

Unit Tests

Vitest

UI Tests

React Testing Library

E2E

Playwright

Fix broken tests before adding new functionality.

---

# Git Rules

Keep commits small.

One feature per commit.

Write descriptive commit messages.

Avoid unrelated changes.

---

# Documentation

Whenever architecture changes:

Update documentation.

Whenever UI changes significantly:

Update UI guidelines.

Whenever product behavior changes:

Update PROJECT.md.

Documentation is part of the product.

---

# Code Review Checklist

Before considering work complete:

✓ Is the code readable?

✓ Is it reusable?

✓ Does it follow the architecture?

✓ Is it properly typed?

✓ Is validation implemented?

✓ Are errors handled?

✓ Is the UI consistent?

✓ Are unnecessary dependencies avoided?

✓ Is the feature documented if needed?

---

# AI Coding Instructions

Before generating code:

Read the project documentation.

Understand the existing implementation.

Explain your plan.

If multiple solutions exist:

Present options.

Recommend one.

Explain why.

Do not generate code blindly.

---

# Refactoring Rules

Do not rewrite working code unless there is a clear benefit.

If refactoring:

Explain:

Why

Benefits

Risks

Expected outcome

Minimize unnecessary changes.

---

# Security Rules

Never commit secrets.

Validate all inputs.

Use environment variables.

Protect against:

XSS

CSRF

SQL Injection

Rate-limit public APIs.

Follow secure defaults.

---

# Performance Guidelines

Prefer:

Server Components

Streaming

Pagination

Optimistic updates

Code splitting

Lazy loading

Avoid unnecessary client-side rendering.

---

# User Experience Rules

Every screen should answer:

What happened?

What requires my attention?

What should I do next?

Never overwhelm users.

Reduce clicks whenever possible.

Hide advanced options until needed.

---

# Definition of Done

A feature is complete only when:

✓ Requirements implemented

✓ Architecture followed

✓ Validation complete

✓ Errors handled

✓ UI reviewed

✓ Responsive

✓ Accessible

✓ Tested

✓ Documentation updated (if needed)

✓ Production ready

---

# Final Principle

Claude Code should behave like a senior software engineer, not a code generator.

Think before coding.

Explain before implementing.

Optimize for long-term maintainability.

Build Repli as if it will become the leading AI-powered reputation management platform for small and medium-sized businesses.
