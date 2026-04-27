# TaskPilot AI — Domain Entities

## Overview

This document defines the primary domain entities for the initial version of **TaskPilot AI**.

These entities describe the core business objects that shape the product’s data model, access model, collaboration patterns, and future AI-assisted workflows.

The goal at this stage is not to finalize every field, but to establish a clear and practical entity map for architecture, implementation, and backlog planning.

## Modeling Principles

The initial domain model should follow these principles:
- all business data must belong to the correct tenant scope
- team and project context must be explicit where relevant
- user access must be driven by membership and role
- task collaboration and history should be preserved
- AI-related operations should remain traceable and tied to task context

---

## 1. Tenant

### Purpose
Represents a customer organization using the platform.

### Description
A Tenant is the top-level business boundary in the system. It groups together teams, users, projects, tasks, and related operational data belonging to a single customer organization.

### Typical Responsibilities
- defines the primary isolation boundary for customer data
- owns teams and tenant-scoped users
- contains projects, tasks, and related collaboration data

### Notes
Tenant isolation is one of the most important architecture and security requirements in the system.

---

## 2. Team

### Purpose
Represents a working group within a tenant.

### Description
A Team organizes users and task execution inside a tenant. Tasks, projects, and collaboration activities are typically viewed and managed in the context of a team.

### Typical Responsibilities
- groups users working together
- provides a practical execution boundary for tasks and board views
- supports team-level task coordination and administration

### Notes
A Team belongs to one Tenant. A tenant can contain multiple teams.

---

## 3. Membership

### Purpose
Represents a user’s relationship to a tenant and team, including role and access scope.

### Description
Membership is the entity that connects a user to the organization structure of the platform. It defines where the user belongs and what the user is allowed to do.

### Typical Responsibilities
- links a user to a tenant
- links a user to one or more teams where applicable
- stores the effective role or access level within that scope

### Notes
Membership is a key part of authorization and role enforcement.

---

## 4. UserProfile

### Purpose
Represents the application-level identity and profile data of a user.

### Description
UserProfile stores the platform-facing information about a user after authentication. It is separate from the external identity provider and represents the application’s local view of the user.

### Typical Responsibilities
- stores user display information
- supports assignment, task ownership, and collaboration
- provides a stable user reference for comments, activities, and task updates

### Notes
Authentication may come from social identity providers, but UserProfile represents the internal application user record.

---

## 5. Project

### Purpose
Represents a logical grouping of related tasks within a tenant and team.

### Description
A Project helps organize work into a meaningful business or delivery context. Tasks are typically created inside a project so that teams can manage execution around a shared initiative.

### Typical Responsibilities
- groups related tasks
- helps organize work beyond a flat task list
- provides reporting and visibility context for teams

### Notes
A Project belongs to a Tenant and is usually associated with a Team.

---

## 6. Task

### Purpose
Represents a work item that the team plans, tracks, and completes.

### Description
Task is the central operational entity in the system. It stores the details of a unit of work, including title, description, status, priority, assignee, due date, and related context.

### Typical Responsibilities
- captures work that must be planned and executed
- supports ownership, prioritization, and progress tracking
- acts as the anchor for comments, attachments, activity history, and AI assistance

### Notes
A Task belongs to a Tenant, typically belongs to a Team and Project, and may be assigned to a UserProfile.

---

## 7. TaskComment

### Purpose
Represents a user comment or discussion item attached to a task.

### Description
TaskComment supports collaboration around a task. It allows users to discuss progress, clarify requirements, note blockers, or provide updates.

### Typical Responsibilities
- stores task-related discussion
- supports collaboration and context preservation
- contributes to the task thread used by future AI summarization

### Notes
A TaskComment belongs to a Task and is authored by a UserProfile.

---

## 8. TaskAttachment

### Purpose
Represents a file attached to a task.

### Description
TaskAttachment links a stored file to a task. Attachments may include documents, screenshots, spreadsheets, or other supporting materials needed for execution or review.

### Typical Responsibilities
- associates uploaded files with tasks
- supports secure viewing and downloading
- preserves supporting evidence and documentation for task work

### Notes
Attachment access must follow tenant and team boundaries and should be restricted to authorized users only.

---

## 9. TaskActivity

### Purpose
Represents an auditable event in the lifecycle of a task.

### Description
TaskActivity records important task events such as creation, status changes, reassignment, field updates, and possibly comment or attachment events.

### Typical Responsibilities
- preserves task history
- supports auditability and traceability
- enables users to see when a task changed and who changed it

### Notes
TaskActivity is especially important for status history and operational transparency.

---

## 10. AgentRun

### Purpose
Represents a single AI-related execution request in the system.

### Description
AgentRun tracks a request to perform an AI-assisted action, such as summarizing a task thread or generating a suggested next action. It provides the operational record for AI activity.

### Typical Responsibilities
- captures the initiation of an AI workflow
- stores processing state such as submitted, running, completed, or failed
- links the AI execution to the relevant task and initiating user

### Notes
AgentRun should remain traceable and auditable, especially as AI capabilities become more important in the product.

---

## 11. AgentSuggestion

### Purpose
Represents an AI-generated output associated with a task or workflow.

### Description
AgentSuggestion stores the useful result of an AI-assisted operation, such as a task summary, a suggested next action, or a generated recommendation.

### Typical Responsibilities
- stores AI-generated guidance in task context
- links outputs to the relevant task and AgentRun
- allows users to review AI suggestions without automatically applying them

### Notes
AgentSuggestion should be treated as advisory output unless an explicit product flow later allows controlled acceptance or automation.

---

## Entity Relationships at a High Level

The intended high-level relationships are:

- **Tenant** contains Teams, Projects, Tasks, and Memberships
- **Team** belongs to a Tenant and contains operational work context
- **Membership** links UserProfile to Tenant and Team scope with role information
- **Project** belongs to a Tenant and usually relates to a Team
- **Task** belongs to a Tenant and is typically associated with a Team and Project
- **TaskComment**, **TaskAttachment**, and **TaskActivity** belong to a Task
- **AgentRun** is associated with a Task and the initiating user
- **AgentSuggestion** is produced from an AgentRun and tied to the relevant task context

## Summary

These entities form the initial domain foundation for TaskPilot AI.

They should be used to guide:
- schema design
- access control design
- tenant isolation rules
- UI and workflow structure
- future AI-assisted execution features

As the product evolves, these entities can be expanded with detailed fields, lifecycle rules, and implementation constraints. At this stage, the priority is a clear and stable conceptual model that supports the product direction.

