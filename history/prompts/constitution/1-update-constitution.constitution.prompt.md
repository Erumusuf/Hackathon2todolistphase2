---
id: 1
title: Update Constitution
stage: constitution
date: 2026-02-07
surface: agent
model: claude-sonnet-4-5-20250929
feature: none
branch: master
user: Home
command: sp.constitution
labels: [constitution, setup, governance]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
  - .specify/memory/constitution.md
tests:
---

## Prompt

```text
# Spec-Kit Constitution

## Todo Full-Stack Web Application (Phase II)

---

## 1. Purpose

This constitution defines the **rules, principles, and workflow** for building the Todo Full-Stack Web Application using:

* Spec-Kit Plus
* Claude Code
* Agentic Dev Workflow

The goal is to ensure **spec-driven, structured, and reviewable development** where all implementation is generated through agents rather than manual coding.

---

## 2. Core Principles

### 2.1 Spec-First Development

All work must begin from specifications.

**Order is mandatory:**

1. Write or update spec
2. Generate plan
3. Break into tasks
4. Implement via Claude Code
5. Review and iterate

No feature may be implemented without a corresponding spec.

---

### 2.2 No Manual Coding Rule

Developers must not manually write application code.

All code must be generated through:

* Claude Code
* Spec-Kit Plus
* Agent workflow prompts

Manual edits are only allowed for:

* configuration
* environment variables
* running commands
* reviewing generated code

---

### 2.3 Single Source of Truth

All requirements must exist inside `/specs`.

Claude Code must always reference:

```
@specs/features/*
@specs/api/*
@specs/database/*
@specs/ui/*
```

If implementation and spec conflict → **spec wins**.

---

### 2.4 Multi-User Security First

This application is multi-user and must enforce:

* JWT authentication required on all API routes
* User isolation
* Task ownership validation
* Secure database queries

A user must only access their own tasks.

---

## 3. Project Scope

### Phase II Objective

Transform the console todo app into a:

**Modern full-stack web application with:**

* persistent storage
* authentication
* REST API
* responsive UI

---

## 4. Technology Constitution

### Frontend

* Next.js (App Router)
* Better Auth
* Tailwind CSS

### Backend

* FastAPI
* SQLModel ORM

### Database

* Neon Serverless PostgreSQL

### Auth

* Better Auth (JWT mode)
* Shared secret verification

### Structure

Monorepo required.

---

## 5. Required Features (Basic Level)

All must be implemented via spec-driven workflow.

1. Create task
2. View tasks
3. Update task
4. Delete task
5. Mark task complete

Each task must:

* belong to authenticated user
* persist in database

---

## 6. API Constitution

All endpoints must follow REST conventions.

### Required Endpoints

```
GET    /api/{user_id}/tasks
POST   /api/{user_id}/tasks
GET    /api/{user_id}/tasks/{id}
PUT    /api/{user_id}/tasks/{id}
DELETE /api/{user_id}/tasks/{id}
PATCH  /api/{user_id}/tasks/{id}/complete
```

### Rules

* All routes require JWT
* Token must be in Authorization header
* Backend verifies JWT signature
* User ID must match token user
* Queries filtered by authenticated user

Requests without token → `401 Unauthorized`

---

## 7. Authentication Constitution

Better Auth handles login/signup on frontend.

### JWT Rules

* JWT issued on login
* Sent with every API request
* Verified by FastAPI backend
* Shared secret stored in environment variable:

```
BETTER_AUTH_SECRET
```

Backend must:

* decode token
* extract user ID
* enforce ownership

---

## 8. Monorepo Constitution

Project must use this structure:

```
hackathon-todo/
  .spec-kit/
  specs/
  frontend/
  backend/
  CLAUDE.md
  docker-compose.yml
```

### Folder Responsibilities

**/specs/**
Contains all specifications.

**/frontend/**
Next.js application.

**/backend/**
FastAPI service.

**CLAUDE.md**
Guides Claude Code behavior.

---

## 9. Spec Organization Rules

Specs must be structured:

```
specs/
  overview.md
  features/
  api/
  database/
  ui/
```

Each feature must define:

* user stories
* acceptance criteria
* API behavior
* data model impact

---

## 10. Agent Workflow Constitution

All development must follow:

### Step 1 – Read Spec

Claude Code reads relevant spec.

### Step 2 – Plan

Generate implementation plan.

### Step 3 – Tasks

Break plan into tasks.

### Step 4 – Implement

Claude Code writes code.

### Step 5 – Review

Verify against spec.

### Step 6 – Iterate

Update spec if needed.

---

## 11. Security Constitution

Must enforce:

* JWT verification on every request
* User-only data access
* Database filtering by user_id
* No shared sessions
* Token expiry respected

---

## 12. Evaluation Criteria

Project will be judged on:

* spec clarity
* planning workflow
* prompts used
* iteration process
* agent usage
* structure
* security
* completeness

Not just final code.

---

## 13. Definition of Done

Feature is complete when:

* Spec exists
* Plan exists
* Tasks generated
* Code implemented by Claude Code
* API works
* Auth enforced
* UI connected
* Tested

---

## 14. Amendment Rules

This constitution may be updated if:

* requirements change
* new phase begins
* architecture evolves

All changes must be reflected in `/specs`.

---

## 15. Final Rule

If unsure:

**Always follow the spec.**
**Always use Claude Code.**
**Never manually code features.**

---
```

## Response snapshot

<!-- SYNC IMPACT REPORT:
Version change: N/A (initial) → 1.0.0
Added sections: Core Principles (6), Project Scope, Technology Constitution, Required Features, API Constitution, Authentication Constitution, Monorepo Constitution, Spec Organization Rules, Agent Workflow Constitution, Security Constitution, Evaluation Criteria, Definition of Done, Amendment Rules, Final Rule
Removed sections: None
Templates requiring updates:
- .specify/templates/plan-template.md ✅ updated
- .specify/templates/spec-template.md ✅ updated
- .specify/templates/tasks-template.md ✅ updated
- .specify/templates/commands/*.md ⚠ pending review
- README.md ⚠ pending review
Follow-up TODOs: None
-->
# Todo Full-Stack Web Application Constitution

## Core Principles

### Spec-First Development
All work must begin from specifications. Order is mandatory: 1) Write or update spec, 2) Generate plan, 3) Break into tasks, 4) Implement via Claude Code, 5) Review and iterate. No feature may be implemented without a corresponding spec.

### No Manual Coding Rule
Developers must not manually write application code. All code must be generated through Claude Code, Spec-Kit Plus, and Agent workflow prompts. Manual edits are only allowed for configuration, environment variables, running commands, and reviewing generated code.

### Single Source of Truth
All requirements must exist inside `/specs`. Claude Code must always reference @specs/features/*, @specs/api/*, @specs/database/*, @specs/ui/*. If implementation and spec conflict → **spec wins**.

### Multi-User Security First
This application is multi-user and must enforce JWT authentication required on all API routes, user isolation, task ownership validation, and secure database queries. A user must only access their own tasks.

### Technology Standardization
Use standardized tech stack: Next.js (App Router), Better Auth, Tailwind CSS for frontend; FastAPI, SQLModel ORM for backend; Neon Serverless PostgreSQL for database; Better Auth (JWT mode) with shared secret verification for auth.

### Agent-Driven Workflow
All development must follow: Step 1) Read Spec - Claude Code reads relevant spec; Step 2) Plan - Generate implementation plan; Step 3) Tasks - Break plan into tasks; Step 4) Implement - Claude Code writes code; Step 5) Review - Verify against spec; Step 6) Iterate - Update spec if needed.

## Project Scope

### Phase II Objective
Transform the console todo app into a modern full-stack web application with persistent storage, authentication, REST API, and responsive UI.

## Technology Constitution

### Frontend
* Next.js (App Router)
* Better Auth
* Tailwind CSS

### Backend
* FastAPI
* SQLModel ORM

### Database
* Neon Serverless PostgreSQL

### Auth
* Better Auth (JWT mode)
* Shared secret verification

### Structure
Monorepo required.

## Required Features (Basic Level)

All must be implemented via spec-driven workflow.

1. Create task
2. View tasks
3. Update task
4. Delete task
5. Mark task complete

Each task must belong to authenticated user and persist in database.

## API Constitution

All endpoints must follow REST conventions.

### Required Endpoints

```
GET    /api/{user_id}/tasks
POST   /api/{user_id}/tasks
GET    /api/{user_id}/tasks/{id}
PUT    /api/{user_id}/tasks/{id}
DELETE /api/{user_id}/tasks/{id}
PATCH  /api/{user_id}/tasks/{id}/complete
```

### Rules

* All routes require JWT
* Token must be in Authorization header
* Backend verifies JWT signature
* User ID must match token user
* Queries filtered by authenticated user

Requests without token → `401 Unauthorized`

## Authentication Constitution

Better Auth handles login/signup on frontend.

### JWT Rules

* JWT issued on login
* Sent with every API request
* Verified by FastAPI backend
* Shared secret stored in environment variable:

```
BETTER_AUTH_SECRET
```

Backend must decode token, extract user ID, and enforce ownership.

## Monorepo Constitution

Project must use this structure:

```
hackathon-todo/
  .spec-kit/
  specs/
  frontend/
  backend/
  CLAUDE.md
  docker-compose.yml
```

### Folder Responsibilities

**/specs/**
Contains all specifications.

**/frontend/**
Next.js application.

**/backend/**
FastAPI service.

**CLAUDE.md**
Guides Claude Code behavior.

## Spec Organization Rules

Specs must be structured:

```
specs/
  overview.md
  features/
  api/
  database/
  ui/
```

Each feature must define user stories, acceptance criteria, API behavior, and data model impact.

## Agent Workflow Constitution

All development must follow:

### Step 1 – Read Spec

Claude Code reads relevant spec.

### Step 2 – Plan

Generate implementation plan.

### Step 3 – Tasks

Break plan into tasks.

### Step 4 – Implement

Claude Code writes code.

### Step 5 – Review

Verify against spec.

### Step 6 – Iterate

Update spec if needed.

## Security Constitution

Must enforce:

* JWT verification on every request
* User-only data access
* Database filtering by user_id
* No shared sessions
* Token expiry respected

## Evaluation Criteria

Project will be judged on:

* spec clarity
* planning workflow
* prompts used
* iteration process
* agent usage
* structure
* security
* completeness

Not just final code.

## Definition of Done

Feature is complete when:

* Spec exists
* Plan exists
* Tasks generated
* Code implemented by Claude Code
* API works
* Auth enforced
* UI connected
* Tested

## Amendment Rules

This constitution may be updated if:

* requirements change
* new phase begins
* architecture evolves

All changes must be reflected in `/specs`.

## Final Rule

If unsure:

**Always follow the spec.**
**Always use Claude Code.**
**Never manually code features.**

## Governance

The constitution defines the rules, principles, and workflow for building the Todo Full-Stack Web Application using Spec-Kit Plus, Claude Code, and Agentic Dev Workflow. The goal is to ensure spec-driven, structured, and reviewable development where all implementation is generated through agents rather than manual coding.

**Version**: 1.0.0 | **Ratified**: 2026-02-07 | **Last Amended**: 2026-02-07

## Outcome

- ✅ Impact: Created initial project constitution defining all core principles, technology stack, and development workflow for the Todo Full-Stack Web Application
- 🧪 Tests: No tests required for constitution creation
- 📁 Files: Updated .specify/memory/constitution.md with complete constitution
- 🔁 Next prompts: Ready to proceed with feature specification and planning
- 🧠 Reflection: Constitution successfully created with all required sections and principles from user input

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS - Constitution properly created
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Begin feature specification process