# Repli - UI & UX Guidelines

# Design Philosophy

Repli should feel like a premium SaaS product.

Every screen should be clean, modern, simple, and focused.

The UI should reduce cognitive load by showing only the information that matters.

Users should always know what action to take next.

Inspired by:

- Linear
- Stripe Dashboard
- Vercel
- Notion
- Raycast

---

# Core Principles

Simple over Complex

Minimal over Busy

Readable over Fancy

Fast over Heavy

Useful over Decorative

---

# Brand Personality

Professional

Modern

Trustworthy

Intelligent

Friendly

Minimal

Premium

---

# Color Palette

## Primary

Blue

#2563EB

Hover

#1D4ED8

---

## Success

Green

#22C55E

---

## Warning

Amber

#F59E0B

---

## Danger

Red

#EF4444

---

## Information

Sky

#0EA5E9

---

## Light Theme

Background

#F8FAFC

Card

#FFFFFF

Border

#E5E7EB

Primary Text

#111827

Secondary Text

#6B7280

---

## Dark Theme

Background

#09090B

Card

#18181B

Border

#27272A

Primary Text

#FAFAFA

Secondary Text

#A1A1AA

---

# Typography

Primary Font

Inter

Fallback

System UI

---

Headings

Bold

Large

Readable

---

Body

Medium weight

Comfortable spacing

Never smaller than 14px.

---

# Border Radius

Cards

16px

Buttons

12px

Inputs

12px

Dialogs

20px

---

# Shadows

Very subtle.

Avoid heavy shadows.

Cards should appear elevated without looking floating.

---

# Spacing

Use an 8px spacing system.

8

16

24

32

40

48

64

Never use random spacing.

---

# Icons

Use Lucide React.

Consistent icon sizes.

18px

20px

24px

No emoji inside the UI.

---

# Layout

Sidebar

Left navigation

Collapsible

Top Bar

Search

Notifications

Profile

Main Content

Maximum width

1440px

Centered

Plenty of whitespace.

---

# Sidebar

Items

Dashboard

AI Inbox

Reviews

Businesses

Analytics

Reports

Notifications

Settings

Help

---

# Dashboard

The dashboard should answer one question:

"What should I do today?"

Top cards:

Average Rating

AI Reputation Score

Reviews Needing Attention

Response Rate

Weekly Trend

---

Below

AI Summary

Customers Loved

Customers Complained About

Recent Reviews

Review Trends

---

# AI Inbox

This is the heart of Repli.

Show only reviews that matter.

Groups:

Critical Reviews

Exceptional Reviews

Trending Complaints

Pending Replies

Recently Auto-Replied

Each card should have:

Priority Badge

Business Name

Rating

AI Summary

Suggested Action

Buttons:

Reply

View

Dismiss

---

# Review Details Page

Layout

Customer

Rating

Date

Original Review

AI Summary

Priority Score

Confidence

Topics

Suggested Reply

Reply Editor

History

Actions

Approve

Edit

Regenerate

Translate

Post

---

# Cards

Cards should have:

Rounded corners

Subtle border

Soft shadow

Good spacing

Consistent padding

Cards should never feel crowded.

---

# Buttons

Primary

Solid Blue

Secondary

Gray Outline

Danger

Red

Ghost

Transparent

Loading state required.

Disabled state required.

---

# Inputs

Rounded

Clear labels

Helper text

Validation message

Focus state

Accessible

---

# Tables

Minimal borders

Hover effect

Pagination

Sorting

Filtering

Search

Sticky header

---

# Search

Global search always visible.

Support natural language.

Example:

Show parking complaints.

Show today's critical reviews.

---

# Charts

Minimal

Readable

No unnecessary colors.

Use:

Line

Bar

Area

Donut

---

# Empty States

Every empty page should educate the user.

Example

"No reviews yet.

Connect your Google Business Profile to start syncing reviews."

Provide a clear CTA.

---

# Loading States

Always use skeleton loaders.

Avoid spinners when possible.

---

# Notifications

Small

Non-intrusive

Dismissible

Never interrupt workflow.

---

# Dialogs

Clean

Simple

One primary action

One secondary action

Never overload dialogs.

---

# Mobile Experience

Responsive

Touch friendly

Bottom spacing

Large tap targets

Collapsible sidebar

---

# Accessibility

WCAG AA

Keyboard navigation

Visible focus states

Screen reader friendly

Proper color contrast

Semantic HTML

---

# Animations

Subtle only.

Use Framer Motion.

Fade

Slide

Scale

Duration

150–250ms

Avoid flashy animations.

---

# Component Library

Use shadcn/ui whenever possible.

Create reusable wrappers.

Never duplicate components.

---

# Design Tokens

All colors, spacing, typography, and radius should be centralized.

Never hardcode values inside components.

---

# AI Experience

AI should feel like a helpful assistant.

Never overwhelm users.

Always summarize before showing details.

Use clear language.

Avoid technical jargon.

Every AI suggestion should include:

Why it matters.

Suggested action.

Confidence level.

---

# Tone of Voice

Professional

Friendly

Helpful

Confident

Simple

Never robotic.

---

# UX Rules

Every page should have one primary action.

Never make users think.

Reduce clicks.

Surface important information first.

Hide advanced options until needed.

Design for business owners, not developers.

Every screen should answer:

"What happened?"

"What needs my attention?"

"What should I do next?"

If the user can understand a screen in under 10 seconds, the design is successful.
