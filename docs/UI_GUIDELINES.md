# Repli - UI Guidelines

> This document defines the design language and user experience principles for Repli.
>
> Every screen, component, and interaction must follow these guidelines.

---

# Design Philosophy

Repli is a premium AI SaaS product.

The interface should feel:

- Calm
- Intelligent
- Minimal
- Professional
- Fast

Avoid unnecessary visual noise.

Users should understand every screen within **10 seconds**.

---

# Design Inspiration

Our visual inspiration comes from:

- Linear
- Vercel
- Stripe Dashboard
- Notion
- Raycast
- GitHub
- Resend

Not from traditional CRMs.

Avoid cluttered dashboards.

---

# Brand Personality

Repli should feel:

Professional

Modern

Trustworthy

Helpful

Confident

Elegant

Minimal

Fast

---

# Color Palette

## Primary

Blue

```text
#2563EB
```

Hover

```text
#1D4ED8
```

---

## Success

Green

```text
#22C55E
```

---

## Warning

Amber

```text
#F59E0B
```

---

## Danger

Red

```text
#EF4444
```

---

## Information

Sky

```text
#0EA5E9
```

---

## Light Theme

Background

```text
#F8FAFC
```

Card

```text
#FFFFFF
```

Border

```text
#E5E7EB
```

Primary Text

```text
#111827
```

Secondary Text

```text
#6B7280
```

---

## Dark Theme

Background

```text
#09090B
```

Card

```text
#18181B
```

Border

```text
#27272A
```

Primary Text

```text
#FAFAFA
```

Secondary Text

```text
#A1A1AA
```

---

# Typography

Primary Font

Inter

Fallback

System UI

---

## Font Sizes

Hero

48px

Page Title

32px

Section Title

24px

Card Title

18px

Body

16px

Small

14px

Caption

12px

Never go below 12px.

---

# Spacing System

Use an 8-point grid.

Allowed spacing:

8

16

24

32

40

48

64

96

Never use arbitrary spacing.

---

# Border Radius

Buttons

12px

Inputs

12px

Cards

16px

Dialogs

20px

Badges

9999px

---

# Shadows

Very subtle.

Use shadows to create depth, not decoration.

Cards should feel elevated without floating.

---

# Layout

Maximum Content Width

1440px

Centered

Generous whitespace

Never stretch content across the entire screen.

---

# Navigation

Left Sidebar

Top Header

Main Content

Sidebar

- Dashboard
- AI Inbox
- Reviews
- Businesses
- Analytics
- Reports
- Notifications
- Settings

The sidebar should be collapsible.

---

# Dashboard Philosophy

The dashboard should answer:

**"What should I focus on today?"**

Not:

"What data do we have?"

Prioritize actions over statistics.

---

# Dashboard Layout

Top Row

- AI Reputation Score
- Average Rating
- Reviews Requiring Attention
- Response Rate

Middle

- AI Summary
- AI Inbox
- Recent Reviews

Bottom

- Analytics
- Trends
- Complaints
- Customer Insights

---

# AI Inbox

The AI Inbox is Repli's signature feature.

This should be the first screen users check every morning.

Display only:

🚨 Critical Reviews

🎉 Exceptional Reviews

📈 Trending Complaints

⏳ Pending Replies

🤖 Auto-Replied Reviews

Every item should clearly answer:

Why is this here?

What should I do?

---

# Review Detail Screen

Display:

Customer

Rating

Date

Original Review

AI Summary

Priority Score

Confidence Score

Topics

Suggested Reply

Reply History

Actions:

Reply

Edit

Regenerate

Translate

Approve

Post

Everything should fit naturally without scrolling excessively.

---

# Cards

Cards should:

Have consistent padding

Have rounded corners

Use subtle borders

Use soft shadows

Never appear crowded

Every card should have:

Title

Content

Primary Action

Optional Secondary Action

---

# Buttons

Types

Primary

Secondary

Outline

Ghost

Danger

Loading state required.

Disabled state required.

Focus state required.

---

# Forms

Use:

React Hook Form

Zod validation

Clear labels

Helper text

Validation messages

Inputs should feel spacious.

---

# Tables

Use tables only when necessary.

Features:

Pagination

Sorting

Filtering

Search

Sticky Header

Avoid large dense tables.

---

# Search Experience

Global search should always be available.

Support natural language.

Examples:

Show parking complaints.

Show today's critical reviews.

Summarize reviews mentioning staff.

---

# Charts

Use:

Line

Bar

Area

Donut

Avoid pie charts unless necessary.

Keep charts clean.

Minimal grid lines.

Meaningful colors only.

---

# Empty States

Every empty state should educate the user.

Example

"No reviews yet.

Connect your Google Business Profile to start syncing reviews."

Always include a primary action.

---

# Loading States

Prefer skeleton loaders.

Avoid blocking spinners.

Use optimistic UI updates whenever appropriate.

---

# Notifications

Small

Non-blocking

Dismissible

Grouped when possible

Avoid interrupting user flow.

---

# Dialogs

Simple

Focused

One primary action

One secondary action

Avoid lengthy forms inside dialogs.

---

# Mobile Experience

Mobile First Design

# Mobile UX Principles

Design for thumb navigation.

Bottom navigation should be used instead of a sidebar.

Minimum touch target: 44px.

Cards should stack vertically.

Actions should be reachable with one hand.

Swipe gestures should be supported where appropriate.

Avoid hover-only interactions.

Avoid horizontal scrolling.

The mobile experience is the primary design target.

# Accessibility

Follow WCAG AA.

Support:

Keyboard navigation

Screen readers

Visible focus states

Semantic HTML

Proper labels

High contrast

Accessibility is mandatory.

---

# Motion

Use Framer Motion.

Animations should be subtle.

Duration

150–250ms

Use:

Fade

Slide

Scale

Avoid flashy effects.

---

# Icons

Use Lucide React.

Consistent sizes:

16

18

20

24

Avoid mixing icon libraries.

---

# AI Experience

AI should feel like a business advisor.

Never overwhelm users.

Always explain:

What happened

Why it matters

Recommended action

Confidence level

AI should be confident but not overconfident.

---

# Tone of Voice

Professional

Friendly

Helpful

Confident

Simple

Avoid technical jargon.

---

# Responsive Breakpoints

Mobile

Tablet

Laptop

Desktop

Ultra-wide

Every page should be fully responsive.

---

# Component Standards

Prefer:

shadcn/ui

Build reusable wrappers.

Never duplicate components.

Every component should:

Be composable

Be reusable

Be documented

---

# Design Tokens

All colors

Spacing

Typography

Radius

Animation

Shadows

Should be centralized.

Never hardcode values throughout the project.

---

# User Experience Rules

Every screen must answer:

What happened?

What requires my attention?

What should I do next?

Every click should feel intentional.

Reduce cognitive load.

Reduce clicks.

Prioritize clarity over density.

---

# Final Principle

The UI should make business owners feel calm and in control.

Repli should never feel like another complicated business dashboard.

It should feel like an intelligent assistant that quietly organizes everything and surfaces only what truly matters.

If a first-time user can understand the dashboard in under 10 seconds, the design is successful.
