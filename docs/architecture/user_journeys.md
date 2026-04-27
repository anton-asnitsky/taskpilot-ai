# TaskPilot AI — User Journeys

## Overview

This document defines the primary user journeys for the initial version of **TaskPilot AI**.

The goal of these journeys is to clarify how users interact with the application in the first release, and to establish a practical baseline for product design, system behavior, and technical implementation.

These journeys focus on the day-to-day flows needed for a multi-tenant SaaS task management platform with future AI-assisted capabilities.

## Assumptions

The following assumptions apply to the journeys below:
- users authenticate through a supported social identity provider
- each user belongs to at least one tenant and one team or workspace context
- navigation and available actions depend on the user’s role
- task data is always scoped to the correct tenant and workspace or project context
- file access must remain secure and tenant-aware

---

## Journey 1 — Sign In

### Goal
Allow the user to authenticate using an external identity provider and enter the application in the correct working context.

### Flow
1. The user opens the application.
2. The user selects a supported identity provider, such as Google or Facebook.
3. The user authenticates using the chosen provider.
4. The system validates the user and resolves the correct tenant and workspace or team context.
5. The user is redirected to the most relevant landing page, most likely the personal tasks overview page.
6. The user sees navigation options appropriate to the assigned role.

### Expected System Behavior
- authentication should be simple and low-friction
- tenant and workspace context should be resolved automatically whenever possible
- role-based navigation should be applied immediately after sign-in
- unauthorized platform areas must not be shown or accessible

### Outcome
The user successfully enters the platform and starts in the correct tenant and workspace context with role-appropriate navigation.

---

## Journey 2 — View Dashboard

### Goal
Allow the user to view the team task board and quickly understand the current state of work.

### Flow
1. The user opens the dashboard or board view.
2. The system loads the board for the current team, workspace, or project context.
3. Each board column represents a predefined task status.
4. Each column displays the tasks that currently belong to that status.
5. For each task, the user can see key summary information.

### Visible Task Information
Each task card should show at minimum:
- task title
- assigned user
- due date
- overdue indication when the due date has passed

### Expected System Behavior
- the board should reflect only tasks available in the current context
- task status columns should be consistent and predefined
- overdue tasks should be visibly distinguishable
- users should be able to understand team status at a glance

### Outcome
The user sees the team board and can quickly assess work distribution, ownership, and overdue items.

---

## Journey 3 — Create Task

### Goal
Allow the user to create a new task in the correct workspace and project context.

### Flow
1. The user chooses to create a new task.
2. The system opens the task creation form.
3. The user enters the required task information:
   - title
   - description
   - priority
   - due date
4. The user assigns the task to a user.
5. The user saves the task.
6. The system stores the task in the correct workspace and project context.
7. The new task becomes visible in the appropriate board column or list view.

### Expected System Behavior
- the task must be saved within the correct tenant and workspace context
- assignment options should only include valid users from the relevant scope
- required fields should be validated before save
- the new task should appear immediately in the expected status area

### Outcome
A new task is created, assigned, and stored in the correct organizational context.

---

## Journey 4 — Update Task

### Goal
Allow the user to maintain task accuracy and collaboration as work progresses.

### Flow
1. The user opens an existing task.
2. The user changes task details as needed.
3. The user may:
   - change status
   - reassign the task
   - edit task fields
   - add comments
4. The system records task updates.
5. The user can view the task status history.
6. The status history shows when the task transitioned to a certain state and by whom.

### Expected System Behavior
- task changes should be saved reliably and reflected in the board or task view
- status transitions should be captured in an auditable history
- comments should be associated with the task and visible to authorized users
- reassignment must be restricted to allowed users in the correct scope

### Outcome
The task stays current, collaboration is preserved, and status transitions remain traceable.

---

## Journey 5 — Upload Attachment

### Goal
Allow the user to attach files to a task and access them later in a secure way.

### Flow
1. The user opens a task.
2. The user uploads a file as an attachment.
3. The system stores the file securely.
4. The system links the file to the task.
5. The attachment becomes visible in the task view.
6. Later, the user can open or download the file if authorized.

### Expected System Behavior
- attachment storage must respect tenant and workspace boundaries
- only authorized users should be able to access the file
- uploaded files should remain linked to the task record
- viewing and downloading should be secure and auditable if needed

### Outcome
The task contains secure attachments that can be viewed or downloaded by authorized users.

---

## Journey 6 — AI Summary

### Goal
Allow the user to receive an AI-generated summary of the task thread and a suggested next action.

### Flow
1. The user opens a task with comments and activity history.
2. The user requests an AI summary.
3. The system processes the task thread.
4. The system returns:
   - a summary of the task thread
   - a suggested next action
5. The user reviews the AI output in the task context.

### Expected System Behavior
- the AI summary should use only task data the user is allowed to access
- the response should remain tied to the task context
- the summary should help the user understand progress, blockers, and likely next steps
- the suggested next action should be presented as guidance, not as an irreversible change

### Outcome
The user receives a concise summary of the task thread and a practical suggested next step.

---

## Summary

These journeys form the initial behavioral baseline for TaskPilot AI.

They should be used to guide:
- frontend route and screen design
- backend and data modeling decisions
- access control and tenant isolation rules
- attachment handling
- AI-assisted task workflows

As the product evolves, these journeys can be expanded into more detailed flow specifications, acceptance criteria, and user story breakdowns.

