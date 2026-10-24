```markdown
# HabitFlow (Working Name)
## Company Spec 0.1

## TL;DR

HabitFlow is a cross-platform habit co-pilot designed around:

- Multiple habits at once, without overwhelm
- Adaptive coaching instead of rigid reminders
- Offline-first operation
- Weekly reflection and feedback loops
- Social accountability (later)
- Feedback-first product culture
- Android + iPhone + Web from day one

The goal is not "another habit tracker".

The goal is:

> Help people gradually become the kind of person they want to be, while continuously adapting the system to their real life.

---

# Core Product Philosophy

Most habit apps assume:

- More habits = better
- More reminders = better
- More streaks = better

HabitFlow assumes:

- Too many habits causes failure
- Habits become ingrained over time
- Users need periodic reflection
- Feedback is product gold
- Accountability helps
- Simplicity wins

---

# User Journey

## Step 1

User creates habits.

Examples:

- Meditate
- Exercise
- Read
- Journal
- Call parents

---

## Step 2

System determines:

### New Habits

Need active attention.

### Ingrained Habits

Need occasional check-ins only.

Example:

- Brushing teeth → ingrained
- Meditation → active

---

## Step 3

User receives reminders.

New habits start at an initial reminder frequency.

As the habit becomes established, that frequency is lowered as needed.

Frequency adapts based on:

- Completion
- Weekly survey
- Engagement

Not fixed forever.

---

## Step 4

Weekly Review

Every week:

- How did things go?
- Which habits feel easy?
- Which habits feel difficult?
- Any feedback?

---

## Step 5

System adapts

Possible actions:

- Reduce reminders
- Increase reminders
- Suggest pausing a habit
- Suggest promoting habit to ingrained
- Suggest resurfacing old habit

---

# Habit States

## Active

Currently learning.

Frequent reminders.

---

## Ingrained

Mostly automatic.

Occasional verification.

---

## Paused

Not currently working on it.

Can be resumed later.

---

## Archived

No longer relevant.

---

# Social Layer

Not required for MVP.

Strong candidate for V2.

## Possible features

### Friends

Add friends.

### Accountability

See whether friends completed habits.

### Reactions

- 👍
- ❤️
- 🔥

### Encouragement

Short messages.

### Groups

Small accountability circles.

---

# Feedback Philosophy

Feedback is a first-class feature.

Not hidden in settings.

---

## Always Visible Feedback Button

Every screen contains:

> "Got feedback?"

One tap.

---

## Weekly Survey

Includes:

- Habit questions
- Product feedback

---

## Early Users

First users become design partners.

Manual conversations.

Founder involvement.

---

# Definition Of Active User

User is active if:

### Option A

Completed weekly survey.

OR

### Option B

Performed several meaningful actions recently.

Examples:

- Habit check-in
- Habit edit
- Feedback submission

---

# Core Metrics

## Growth

- WAU
- MAU
- Retention

---

## Product

- Habit completion rate
- Average habits per user
- Time until habit becomes ingrained
- Weekly survey completion

---

## Community

- Invitations sent
- Referrals
- Friend connections

---

## Feedback

- Feedback submitted
- Feedback response rate

---

# MVP Scope

## Must Have

### Habit Creation

Create habit.

---

### Habit Check-ins

Mark completed.

---

### Habit History

Track progress.

---

### Weekly Survey

Core loop.

---

### Feedback Button

Always visible.

---

### Offline Support

Core requirement.

---

### Android

Mandatory.

---

### iPhone

Mandatory.

---

### Web

Mandatory.

---

# Nice To Have

### Friend Accountability

Simple version.

### Reactions

Simple version.

### Challenges

Later.

---

# Not MVP

### Wearables

Later.

### Oura

Later.

### Strava

Later.

### Calendar Sync

Later.

---

# Recommended Tech Stack

## Frontend

Expo + React Native

Benefits:

- Android
- iPhone
- Web

Single codebase.

---

## Backend

Supabase

Provides:

- Auth
- Database
- Functions

---

## Analytics

PostHog

Provides:

- Analytics
- Feature Flags
- Surveys

---

# Offline First Strategy

Offline is not a bonus feature.

Offline is core.

---

## Mobile

SQLite

---

## Web

IndexedDB

---

## Sync Engine

Every action stored locally first.

Then synced later.

Examples:

- Habit completion
- Survey submission
- Feedback

---

# Sync Rules

## Check-ins

Last write wins.

---

## Comments

Append only.

---

## Feedback

Never lose drafts.

---

# Authentication

## Preferred

Guest first.

Account optional.

---

## Upgrade Later

Create account for:

- Sync
- Social features

---

# Privacy Principles

## Default Private

Nothing shared automatically.

---

## Explicit Sharing

User chooses:

- What
- With whom
- How much

---

# Security

## Required

- Row-level security
- MFA for admins
- Secure token storage
- Audit logs

---

# Suggested Communities (Israel)

## Mindfulness

- Community of Mindfulness in Israel

---

## Meditation

- Open Mindfulness Meditation Tel Aviv

---

## Biohacking

- Biohacking TLV

---

## Yoga

- Yoga Israel

---

## Productivity

- Shut Up & Write Tel Aviv

---

# Suggested Communities (Global)

## Accountability

- Focusmate

---

## Wellness

- Whole Life Challenge

---

## Meditation

- Insight Timer

---

## Self Improvement

- Healthy Gamer

---

## Productivity

- r/getdisciplined

---

# Competitors

## Habit Trackers

- Loop Habit Tracker
- Streaks
- Productive
- HabitNow
- Habitify
- Everyday

---

## Accountability

- HabitShare
- Coach.me
- Focusmate
- Beeminder

---

## Gamified

- Habitica

---

## Wellness

- Fabulous
- Finch

---

## Social Benchmark

- Strava

---

# Potential Differentiators

## Feedback First

Most apps collect feedback.

Few prioritize it.

---

## Offline First

Especially web + mobile together.

---

## Private Social

Accountability without social pressure.

---

## Reflection Loop

Weekly adaptation.

Not just streaks.

---

# Monetization

## MVP

Free.

---

## Future

Freemium.

Possible premium:

- Advanced analytics
- Advanced coaching
- Social features
- Group accountability

---

# Open Questions

## Habit Promotion

When does a habit become ingrained?

---

## Adaptive Logic

How exactly should reminders adapt?

---

## Social Layer

What level of accountability creates value without annoyance?

---

## Feedback Routing

Where does feedback go?

- Email
- Notion
- Linear
- Dashboard

---

# To Do

## Research

- Loop
- Streaks
- Habitify
- HabitNow
- Productive
- Everyday
- HabitShare
- Coach.me
- Habitica
- Beeminder
- Focusmate
- Fabulous
- Finch
- Strava

---

## Validate Name

Check:

- Domain
- App Store
- Trademark

---

## Community Outreach

Contact:

- Israeli communities
- Global communities

---

## Define Survey

Create first weekly survey.

---

## Build Technical Spike

Validate:

- Expo
- Offline sync
- Auth

---

## Privacy Review

Before beta.

---

# Strongest Current Thesis

HabitFlow wins if it becomes:

> The calm, adaptive, feedback-driven habit co-pilot that helps users gradually build the person they want to become, without overwhelming them.
```
