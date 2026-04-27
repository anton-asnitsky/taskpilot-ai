# TaskPilot AI — Personas and Roles

## Overview

TaskPilot AI uses a role-based access model to separate platform-level administration, tenant-level administration, team-level coordination, and day-to-day task execution.

These personas define the primary user types for the initial product scope.

## Roles

### 1. Admin
**Scope:** Platform-wide

The Admin manages the platform across all tenants.

#### Responsibilities
- Manage tenants across the platform
- Review tenant-level operational information
- Control top-level administrative settings
- Support platform governance and oversight

#### Typical Actions
- Create, update, suspend, or remove tenants
- Review global platform health and administration data
- Resolve tenant-level administrative issues

#### Notes
This is a platform-level role and should be used sparingly. It is not intended for normal day-to-day team work.

---

### 2. Tenant Admin
**Scope:** Single tenant

The Tenant Admin manages their own tenant.

#### Responsibilities
- Manage the tenant’s administrative settings
- Manage users, teams, and access within the tenant
- Oversee workspaces, projects, and team structure inside the tenant

#### Typical Actions
- Invite or manage tenant users
- Create or manage teams inside the tenant
- Review tenant-wide task and project visibility
- Configure tenant-level rules and structure

#### Notes
A Tenant Admin should not have access to other tenants.

---

### 3. Team Admin
**Scope:** Team within a tenant

The Team Admin manages a team within a tenant.

#### Responsibilities
- Coordinate team work inside assigned workspace or team boundaries
- Manage team tasks and assignments
- Support execution, prioritization, and progress tracking

#### Typical Actions
- Create and assign tasks for team members
- Update task priorities and statuses
- Review team workload and delivery progress
- Help unblock work within the team

#### Notes
This role is narrower than Tenant Admin and should be limited to team-specific administration.

---

### 4. User
**Scope:** Team member

The User manages and works on the team’s tasks.

#### Responsibilities
- Create or update tasks as allowed by the team model
- Work on assigned tasks
- Add comments, updates, and collaboration input
- Use approved task-related AI assistance when available

#### Typical Actions
- View assigned and accessible tasks
- Update task status and task details
- Add comments and collaborate with teammates
- Upload task-related attachments

#### Notes
This is the primary day-to-day operational role in the application.

## Role Hierarchy

The initial access hierarchy is:

1. **Admin** — platform scope
2. **Tenant Admin** — tenant scope
3. **Team Admin** — team scope within tenant
4. **User** — task execution scope

## Access Model Guidance

The platform should enforce the following principles:
- platform roles must not be confused with tenant roles
- tenant boundaries must always be enforced
- team-level permissions must stay within the tenant
- regular users should only access the tasks and areas they are allowed to manage or participate in

## Future Considerations

As the product evolves, the role model may later expand to include:
- read-only or auditor roles
- billing or tenant operations roles
- project-specific manager roles
- AI operations or review roles

For the initial scope, the four roles above are sufficient and should remain the primary model.

