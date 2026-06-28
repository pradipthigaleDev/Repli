# Repli - Software Architecture

> This document defines the technical architecture for Repli.
>
> Every implementation must follow these guidelines unless there is a strong technical reason to change them.

---

# Architecture Philosophy

Repli is built as a **modern full-stack Next.js application**.

We intentionally avoid premature microservices or unnecessary enterprise complexity.

Our philosophy is:

- Keep the architecture simple.
- Build for scalability.
- Favor developer productivity.
- Optimize for maintainability.
- Use TypeScript everywhere.

The application should remain easy to understand for a single developer while being capable of growing into a multi-developer SaaS.

---

# Mobile Strategy

The application will initially be built as a Progressive Web App (PWA).

Benefits:

- Installable
- Push Notifications
- Offline Support (future)
- Native App Feel

Once the product is validated, native iOS and Android apps will be built using React Native.

Business logic should remain reusable to support future mobile applications.

# Technology Stack

## Framework

- Next.js 15+
- App Router
- React 19
- TypeScript

---

## UI

- Tailwind CSS
- shadcn/ui
- Framer Motion
- Lucide Icons

---

## Database

- PostgreSQL
- Prisma ORM

---

## Authentication

- Better Auth (preferred)
- Auth.js (acceptable alternative)

---

## Validation

- Zod

---

## Forms

- React Hook Form

---

## Server State

- TanStack Query

---

## AI

Provider abstraction.

Supported providers:

- OpenAI
- Anthropic
- Google Gemini
- Azure OpenAI

The application must never depend directly on a single provider.

---

## Background Jobs

Trigger.dev

Responsible for:

- Review synchronization
- AI analysis
- Notifications
- Weekly reports
- Monthly reports
- Retry mechanisms

---

## Deployment

Frontend + Backend

Vercel

Database

Neon PostgreSQL or Supabase PostgreSQL

Storage

Vercel Blob or Cloudflare R2

Monitoring

Sentry

Analytics

PostHog

---

# Architecture Overview

Everything lives inside one Next.js application.

```text
Browser

↓

Next.js App Router

↓

Server Components

↓

Server Actions / Route Handlers

↓

Prisma ORM

↓

PostgreSQL
```

No separate backend application.

No duplicated business logic.

One language.

One deployment.

---

# Project Structure

```text
repli/

app/
components/
features/
lib/
server/
prisma/
public/
styles/
types/
hooks/
providers/
config/
emails/
docs/
```

---

# Folder Responsibilities

## app/

Contains:

- Routes
- Layouts
- Server Components
- Route Handlers
- Server Actions

Business logic should NOT live here.

---

## components/

Reusable UI components.

Examples:

- Button
- Card
- Modal
- Input
- Table
- Badge

Never place feature-specific business logic here.

---

## features/

Each feature owns its own code.

Example:

```text
features/

auth/

dashboard/

reviews/

businesses/

notifications/

ai/

settings/
```

Each feature contains:

- Components
- Hooks
- Types
- Actions
- Validation
- Helpers

---

## server/

Contains backend business logic.

Example:

```text
server/

auth/

google/

ai/

database/

notifications/

analytics/

services/
```

Everything server-related belongs here.

---

## lib/

Shared utilities.

Examples:

- logger
- date helpers
- constants
- fetch helpers
- formatting

Avoid placing business logic here.

---

## prisma/

Contains:

- schema.prisma
- migrations
- seed.ts

---

## hooks/

Reusable React hooks.

---

## types/

Shared TypeScript types.

---

## config/

Application configuration.

Environment validation.

Feature flags.

Constants.

---

# Data Flow

Google Business Profile

↓

Background Job

↓

Database

↓

AI Analysis

↓

AI Inbox

↓

Dashboard

↓

Notifications

---

# Core Modules

Authentication

Business Management

Google Integration

Review Synchronization

AI Analysis

Notifications

Dashboard

Reports

Settings

Analytics

---

# Database Design

Core Tables

Users

Businesses

BusinessLocations

GoogleAccounts

Reviews

ReviewReplies

AIAnalysis

Notifications

BusinessSettings

AuditLogs

RefreshTokens

UsageMetrics

---

# Relationships

One User

↓

Many Businesses

One Business

↓

Many Reviews

One Review

↓

One AI Analysis

One Review

↓

Many Replies

---

# API Design

Use Route Handlers.

Example:

```text
/api/auth

/api/businesses

/api/reviews

/api/dashboard

/api/notifications

/api/settings

/api/analytics
```

Version APIs when public.

Internal APIs remain within the application.

---

# Server Actions

Use Server Actions whenever possible.

Use Route Handlers when:

- Third-party webhooks
- External API endpoints
- File uploads
- Public APIs

---

# Business Logic

Never place business logic inside:

- React Components
- Pages
- Route Handlers

Business logic belongs inside:

```text
server/services/
```

Example:

ReviewAnalysisService

NotificationService

GoogleSyncService

ReplyGenerationService

DashboardService

---

# AI Architecture

Create provider abstraction.

Example

AIProvider

↓

OpenAIProvider

ClaudeProvider

GeminiProvider

Every AI feature should use the abstraction.

Never call OpenAI directly throughout the application.

---

# Google Integration

Separate services.

GoogleAuthService

GoogleBusinessService

GoogleReviewService

GoogleReplyService

GoogleWebhookService

Each service has a single responsibility.

---

# Background Processing

Trigger.dev handles:

Review Sync

AI Analysis

Notification Delivery

Weekly Reports

Monthly Reports

Cleanup

Retries

Never perform long-running work during user requests.

---

# Authentication Flow

User

↓

Google OAuth

↓

Better Auth

↓

Database

↓

Session

↓

Protected Routes

Role support:

Owner

Manager

Employee

Future Enterprise Roles

---

# Security

Validate every request.

Validate every environment variable.

Never trust client input.

Sanitize data.

Encrypt sensitive values.

Use HTTPS.

Implement rate limiting.

---

# Error Handling

Use centralized error helpers.

Never expose internal errors to users.

Log everything.

Return user-friendly messages.

---

# Logging

Use structured logging.

Log:

Authentication

Google API failures

AI failures

Background jobs

Performance

Unexpected exceptions

---

# Validation

Use Zod.

Client

Server

API

Environment

Everything should be validated.

---

# Caching

Use caching where beneficial.

Examples:

Dashboard

Business Settings

Google Business Metadata

Analytics

Avoid premature optimization.

---

# Performance

Use:

Server Components

Streaming

Pagination

Lazy Loading

Optimistic Updates

Image Optimization

Code Splitting

Partial Rendering

Avoid unnecessary client components.

---

# Testing

Unit Tests

Vitest

Component Tests

React Testing Library

End-to-End

Playwright

Every business-critical feature should have tests.

---

# CI/CD

GitHub Actions

Workflow

Install

Lint

Type Check

Tests

Build

Deploy Preview

Production Deploy

---

# Code Standards

Strict TypeScript.

No "any".

Small reusable functions.

Feature-first organization.

Meaningful names.

Avoid deep nesting.

Keep components under ~200 lines when practical.

Prefer composition over inheritance.

---

# Scalability

Design for:

10 businesses

100 businesses

1,000 businesses

100,000 reviews

Millions of AI analyses

The architecture should scale without requiring a complete rewrite.

---

# Engineering Principles

Optimize for:

Developer Experience

Maintainability

Readability

Performance

Scalability

Security

Not for unnecessary complexity.

---

# Final Principle

Every architectural decision should answer:

- Does this make the project easier to maintain?
- Does this improve developer productivity?
- Does this help us ship features faster?
- Can another developer understand this in six months?

If the answer is "no," reconsider the design.

Build Repli as if it will become the leading AI-powered reputation management platform for small and medium-sized businesses.
