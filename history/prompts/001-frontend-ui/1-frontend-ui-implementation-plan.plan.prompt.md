---
id: 1
title: "Frontend UI Implementation Plan"
stage: plan
date: 2026-02-07
surface: agent
model: Claude Sonnet 4.5
feature: 001-frontend-ui
branch: 001-frontend-ui
user: Home
command: sp.plan
labels: ["frontend", "ui", "plan", "spec-driven"]
links:
  spec: "../001-frontend-ui/spec.md"
  ticket: null
  adr: null
  pr: null
files:
  - "specs/001-frontend-ui/plan.md"
  - "specs/001-frontend-ui/research.md"
  - "specs/001-frontend-ui/data-model.md"
  - "specs/001-frontend-ui/quickstart.md"
  - "specs/001-frontend-ui/contracts/task-api-contract.md"
tests:
  - "N/A - Planning phase"
---

## Prompt

sp.plan

Generate a detailed implementation plan for the **frontend** based on:

`@specs/ui/frontend.md`

This project follows the Spec-Kit + Claude Code workflow and strict constitution rules.
The plan must break the frontend into structured implementation phases that Claude Code can later convert into tasks and code.

---

# Context

We are building the frontend for a multi-user Todo web application.

Stack:

* Next.js 16+ (App Router)
* React Server Components
* Tailwind CSS
* Better Auth (JWT mode)
* FastAPI backend
* REST API
* JWT Authorization header
* Monorepo structure

The specification already defines:

* pages
* components
* auth flow
* API integration
* folder structure
* UX requirements

Your job is to convert that specification into a **clear step-by-step implementation plan**.

---

# Planning Goals

Create a structured plan that:

* follows spec-first workflow
* respects `/sp.constitution`
* separates work into logical phases
* ensures auth + API integration is correct
* ensures UI + components are organized
* prepares for `sp.tasks`

The plan must be detailed enough that tasks can be generated automatically.

---

# Plan Structure

## Phase 1 – Project Setup

* Initialize Next.js app structure (inside `/frontend`)
* Configure Tailwind
* Configure environment variables
* Install Better Auth
* Create base folder structure
* Setup global layout

## Phase 2 – Authentication System

* Setup Better Auth config
* Signup page
* Login page
* Session handling
* JWT retrieval
* Logout flow
* Protected route handling

## Phase 3 – API Client Layer

* Create `/frontend/lib/api.ts`
* Add JWT header injection
* Handle errors
* Create typed API functions:

  * getTasks
  * createTask
  * updateTask
  * deleteTask
  * toggleTask

## Phase 4 – Dashboard Layout

* App layout
* Navbar
* Protected dashboard route
* Responsive container

## Phase 5 – Task Components

* TaskCard
* TaskList
* TaskForm
* FilterTabs
* LoadingSkeleton
* EmptyState

Define interaction flow between components.

## Phase 6 – Task CRUD Integration

* Fetch tasks
* Create task
* Update task
* Delete task
* Toggle completion
* Filter tasks

Ensure JWT is attached to all calls.

## Phase 7 – UX & State Handling

* Loading states
* Error states
* Toasts
* Disabled buttons
* Optimistic UI where safe

## Phase 8 – Security Enforcement

* Ensure JWT required
* Handle 401 responses
* Redirect to login if expired
* Enforce user-only data

## Phase 9 – Responsiveness & Polish

* Mobile layout
* Accessibility
* Spacing & styling
* Final UI cleanup

---

# Deliverables of Plan

The plan must include:

* ordered phases
* dependencies between phases
* files to create
* components to implement
* integration points with backend
* auth flow integration
* risk areas
* testing strategy

---

# Output Format

Generate a structured markdown plan with:

* phases
* tasks inside phases
* file paths
* implementation order
* notes for Claude Code

This plan will be used for:

sp.tasks → implementation

---

Use:
@specs/ui/frontend.md
@specs/features/ta

## Response snapshot

# Implementation Plan: Frontend UI Todo Web Application

**Branch**: `001-frontend-ui` | **Date**: 2026-02-07 | **Spec**: [specs/001-frontend-ui/spec.md](../001-frontend-ui/spec.md)
**Input**: Feature specification from `/specs/001-frontend-ui/spec.md`

**Note**: This template is filled in by the `/sp.plan` command. See `.specify/templates/commands/plan.md` for the execution workflow.

## Summary

This plan outlines the implementation of a modern, responsive frontend for the Todo Full-Stack Web Application. The frontend will be built using Next.js 16+ with App Router, integrated with Better Auth for authentication (JWT mode), and will connect to a FastAPI backend through REST API calls. The primary requirement is to create a multi-user interface that allows authenticated users to securely manage their personal tasks with proper user isolation and responsive design across all device sizes.

## Technical Context

**Language/Version**: TypeScript/JavaScript for Next.js 16+ application
**Primary Dependencies**: Next.js (App Router), Better Auth, Tailwind CSS, React Server Components
**Storage**: [N/A - Frontend only, relies on backend API]
**Testing**: Jest/React Testing Library for frontend component/unit tests
**Target Platform**: Web browser (Chrome, Firefox, Safari, Edge) supporting ES6+ and CSS Grid/Flexbox
**Project Type**: web - multi-user frontend application
**Performance Goals**: Page load times <3 seconds for dashboard, <2 seconds for auth pages, API calls <3 seconds
**Constraints**: Responsive design across mobile/tablet/desktop, WCAG 2.1 AA accessibility compliance, JWT token management, proper loading/error states
**Scale/Scope**: Support for 100 concurrent users, proper task isolation per user, handling large task lists without performance degradation

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- ✅ **Spec-First Development**: Following from spec at `/specs/001-frontend-ui/spec.md`
- ✅ **No Manual Coding Rule**: Plan designed for Claude Code generation workflow
- ✅ **Single Source of Truth**: All requirements sourced from spec file
- ✅ **Multi-User Security First**: JWT authentication required, user isolation enforced
- ✅ **Technology Standardization**: Using Next.js, Better Auth, Tailwind CSS as mandated
- ✅ **Agent-Driven Workflow**: Following 6-step process: Read Spec → Plan → Tasks → Implement → Review → Iterate
- ✅ **Security Constitution**: JWT tokens in authorization headers, protected routes, secure logout
- ✅ **API Constitution**: All endpoints follow REST conventions with JWT authentication
- ✅ **Authentication Constitution**: Better Auth with JWT mode for token management
- ✅ **Monorepo Constitution**: Frontend will be placed in dedicated frontend directory
- ✅ **Spec Organization Rules**: All specs organized in `/specs` directory as required
- ✅ **Evaluation Criteria**: Plan addresses spec clarity, workflow, and completeness requirements

## Project Structure

### Documentation (this feature)

```text
specs/001-frontend-ui/
├── plan.md              # This file (/sp.plan command output)
├── research.md          # Phase 0 output (/sp.plan command)
├── data-model.md        # Phase 1 output (/sp.plan command)
├── quickstart.md        # Phase 1 output (/sp.plan command)
├── contracts/           # Phase 1 output (/sp.plan command)
└── tasks.md             # Phase 2 output (/sp.tasks command - NOT created by /sp.plan)
```

### Source Code (repository root)

```text
frontend/
├── app/
│   ├── layout.tsx
│   ├── page.tsx
│   ├── login/
│   │   └── page.tsx
│   ├── signup/
│   │   └── page.tsx
│   ├── dashboard/
│   │   └── page.tsx
│   └── globals.css
├── components/
│   ├── auth/
│   │   ├── LoginForm.tsx
│   │   ├── SignupForm.tsx
│   │   └── ProtectedRoute.tsx
│   ├── tasks/
│   │   ├── TaskCard.tsx
│   │   ├── TaskList.tsx
│   │   ├── TaskForm.tsx
│   │   ├── FilterTabs.tsx
│   │   └── EmptyState.tsx
│   ├── ui/
│   │   ├── Navbar.tsx
│   │   └── LoadingSpinner.tsx
│   └── providers/
│       └── AuthProvider.tsx
├── lib/
│   ├── api.ts
│   ├── auth.ts
│   └── utils.ts
├── hooks/
│   └── useAuth.ts
├── styles/
│   └── globals.css
├── types/
│   └── index.ts
├── public/
└── package.json
```

**Structure Decision**: Selected web application structure with dedicated frontend directory containing Next.js App Router pages, reusable components for authentication and task management, API client layer, utility functions, and proper type definitions.

## Implementation Phases

### Phase 1 – Project Setup
- Initialize Next.js app in `/frontend` directory
- Configure Tailwind CSS for styling
- Configure environment variables for API endpoints
- Install and setup Better Auth client-side integration
- Create base folder structure as outlined above
- Setup global layout and navigation

### Phase 2 – Authentication System
- Setup Better Auth client-side configuration
- Create Signup page with form validation
- Create Login page with form validation
- Implement session handling with JWT
- Create logout functionality with proper session clearing
- Implement protected route handling with redirects

### Phase 3 – API Client Layer
- Create `/frontend/lib/api.ts` with typed API functions
- Implement JWT header injection for authenticated requests
- Add proper error handling for API responses
- Create specific functions: getTasks, createTask, updateTask, deleteTask, toggleTask
- Add loading and error states management

### Phase 4 – Dashboard Layout
- Create main app layout with consistent navigation
- Build responsive Navbar component with auth-aware links
- Implement protected dashboard route
- Design responsive container with appropriate spacing

### Phase 5 – Task Components
- Create TaskCard component for displaying individual tasks
- Build TaskList component to render multiple tasks
- Develop TaskForm for creating/updating tasks
- Implement FilterTabs for status filtering (all/completed/pending)
- Add LoadingSkeleton for loading states
- Create EmptyState component for when no tasks exist

### Phase 6 – Task CRUD Integration
- Integrate API functions to fetch user tasks
- Implement task creation with proper user association
- Enable task updates with optimistic UI updates
- Create task deletion with confirmation
- Implement toggle completion functionality
- Add status filtering with local state management

### Phase 7 – UX & State Handling
- Implement comprehensive loading states
- Create error state handling with user feedback
- Add toast notifications for user actions
- Disable buttons during API operations
- Implement optimistic UI where safe for better UX

### Phase 8 – Security Enforcement
- Ensure JWT required for all task operations
- Implement proper 401 response handling
- Add automatic redirect to login when session expires
- Enforce user-only data access through API validation

### Phase 9 – Responsiveness & Polish
- Optimize mobile layout and touch interactions
- Implement WCAG 2.1 AA accessibility features
- Refine spacing, typography, and visual design
- Conduct final UI cleanup and polish

## Dependencies and Integrations

- **Backend API**: Integration with FastAPI backend following `/api/{user_id}/tasks` contract
- **Better Auth**: For JWT token management and user session handling
- **Neon PostgreSQL**: Through backend API, ensuring proper user data isolation
- **Tailwind CSS**: For responsive, accessible UI components

## Risk Areas

- **JWT Token Handling**: Ensuring secure storage and proper expiration handling
- **User Data Isolation**: Critical to ensure users can only access their own tasks
- **Performance**: Managing large task lists without UI degradation
- **Network Resilience**: Handling poor connectivity gracefully with appropriate feedback

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [None at this time] | [N/A] | [N/A] |

## Outcome

- ✅ Impact: Complete implementation plan created with research, data models, quickstart guide, and API contracts for frontend UI development
- 🧪 Tests: N/A - Planning phase
- 📁 Files: Created plan.md, research.md, data-model.md, quickstart.md, and contracts/task-api-contract.md
- 🔁 Next prompts: Use `/sp.tasks` to generate implementation tasks from this plan
- 🧠 Reflection: Plan addresses all constitutional requirements and provides clear implementation phases for frontend development

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS - All constitutional checks passed
- Prompt variant (if applicable): Standard /sp.plan command
- Next experiment (smallest change to try): Generate tasks from this plan using /sp.tasks