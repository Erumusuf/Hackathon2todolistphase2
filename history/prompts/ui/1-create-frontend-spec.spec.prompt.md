---
id: 1
title: Create Frontend Spec
stage: spec
date: 2026-02-07
surface: agent
model: claude-sonnet-4-5-20250929
feature: ui
branch: 1-frontend-ui
user: Home
command: sp.specify
labels: [frontend, ui, specification, authentication, task-management]
links:
  spec: specs/ui/frontend.md
  ticket: null
  adr: null
  pr: null
files:
  - specs/ui/frontend.md
  - specs/overview.md
  - specs/features/task-crud.md
  - specs/features/authentication.md
  - specs/ui/checklists/requirements.md
tests:
---

## Prompt

```text
sp.specify

Create a complete frontend specification for Phase II of the Todo Full-Stack Web Application.

This project follows a strict spec-driven workflow using Spec-Kit Plus and Claude Code.
All implementation will later be generated from this spec, so it must be detailed, structured, and professional.

The frontend must be built using:

* Next.js 16+ (App Router)
* React Server Components by default
* Tailwind CSS
* Better Auth for authentication
* JWT-based communication with FastAPI backend
* REST API integration
* Responsive modern UI

Place the specification in:
`/specs/ui/frontend.md`

Also update any related files if needed:

* `/specs/overview.md`
* `/specs/features/task-crud.md`
* `/specs/features/authentication.md`

---

## Context

This is Phase II of the Todo application.
The console app has already been designed.
We are now building a modern multi-user web interface.

Backend:

* FastAPI
* SQLModel
* Neon PostgreSQL
* JWT verification

Authentication:

* Better Auth runs in Next.js
* Issues JWT token
* Token sent in Authorization header
* Backend verifies token
* Each user only sees their own tasks

---

## Goals of Frontend

Design a clean, modern, responsive UI where users can:

* Sign up
* Sign in
* View tasks
* Create tasks
* Edit tasks
* Delete tasks
* Toggle completion
* See only their own tasks
* Stay logged in via session/JWT

UI must feel like a modern SaaS dashboard.

---

## Required Pages

### 1. Auth Pages

* `/login`
* `/signup`

Requirements:

* Use Better Auth components
* Form validation
* Error states
* Redirect after login
* Store session
* Retrieve JWT token

---

### 2. Dashboard Page

`/dashboard`

This is the main task manager UI.

Must include:

* Task list
* Create task input
* Filter (all / completed / pending)
* Edit task
* Delete task
* Toggle complete
* Loading states
* Empty state
* Logout button

---

### 3. Layout Structure

Define:

**App Layout**

* Navbar (app name + logout)
* Sidebar optional
* Main content area
* Responsive mobile layout

---

## Component Architecture

Create reusable components:

* TaskCard
* TaskList
* TaskForm
* FilterTabs
* Navbar
* AuthForm
* LoadingSkeleton
* EmptyState

Define props and responsibilities for each.

---

## API Integration

Frontend must call FastAPI backend.

All requests must:

* include JWT token in Authorization header
* use a central API client
* handle errors properly
* show loading states

Define:

`/frontend/lib/api.ts`

Functions:

* getTasks()
* createTask()
* updateTask()
* deleteTask()
* toggleTask()

---

## Authentication Flow

1. User logs in via Better Auth
2. Better Auth issues JWT
3. JWT stored in session
4. API client attaches JWT to every request
5. Backend verifies token

Define how frontend retrieves token from Better Auth session.

---

## State Management

Use:

* React state
* Server components where possible
* Client components for interactivity

No heavy state libraries unless needed.

---

## Styling Guidelines

* Tailwind CSS
* Clean modern dashboard style
* Soft shadows
* Rounded corners
* Mobile-first
* Accessible colors

---

## UX Requirements

* Loading skeletons
* Toast notifications
* Error handling
* Disabled buttons during requests
* Smooth transitions

---

## File Structure

Define frontend folder structure:

frontend/
app/
components/
lib/
hooks/
styles/

---

## Acceptance Criteria

Frontend is complete when:

* User can sign up
* User can log in
* JWT attaches to API calls
* Tasks CRUD works
* Only user's tasks visible
* Responsive UI works
* Errors handled
* Logout works

---

## Output Requirements

Generate a professional spec document including:

* page specs
* component specs
* data flow
* auth flow
* API usage
* folder structure
* UI behavior
* edge cases

Write in clear structured markdown suitable for Claude Code implementation.

This spec will be used in the next phase:

sp.plan → sp.tasks → implementation
```

## Response snapshot

I've created comprehensive specifications for the Todo Full-Stack Web Application frontend. Here's what was accomplished:

1. **Frontend UI Specification** (`specs/ui/frontend.md`): Created a complete frontend specification covering all required functionality including user scenarios, functional requirements, success criteria, and technical constraints.

2. **Overview Specification** (`specs/overview.md`): Created an overview document that defines the project scope, objectives, and architecture.

3. **Task CRUD Specification** (`specs/features/task-crud.md`): Developed detailed specification for task management operations with comprehensive functional requirements.

4. **Authentication Specification** (`specs/features/authentication.md`): Created complete authentication specification covering registration, login, session management, and security requirements.

5. **Quality Checklist** (`specs/ui/checklists/requirements.md`): Created a validation checklist to ensure specification completeness.

All specifications follow the required structure and are ready for the next phase (sp.plan). The specifications include:
- Detailed user scenarios and acceptance criteria
- Comprehensive functional requirements
- Measurable success criteria
- Identified dependencies and edge cases
- Technical constraints and assumptions

## Outcome

- ✅ Impact: Created comprehensive frontend specification with related feature specs
- 🧪 Tests: No automated tests needed for specification creation
- 📁 Files: Created 5 specification files covering frontend, overview, task CRUD, authentication, and quality checklist
- 🔁 Next prompts: Ready to proceed with planning phase using sp.plan
- 🧠 Reflection: Specifications are complete and follow the constitutional requirements for spec-driven development

## Evaluation notes (flywheel)

- Failure modes observed: None
- Graders run and results (PASS/FAIL): PASS - All specifications created successfully
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Proceed to planning phase