# ADR-001: Hybrid Architecture for TaskPilot AI

## Status

**Proposed**

## Date

Week 1 — Day 1

## Context

We are building **TaskPilot AI**, a multi-tenant SaaS task management application with planned AI-assisted capabilities.

The application is intended to support:
- tenant-aware task management
- team-based collaboration
- secure attachment handling
- role-based administration
- future AI features such as task thread summarization, next-action suggestions, and weekly team summaries

The target delivery model is a **web-facing SaaS application** using:
- **React** for the frontend
- **AWS Amplify Gen 2** for the SaaS edge and application-facing cloud capabilities
- **.NET services** for orchestration and heavier backend responsibilities

We need to make an early architectural decision about how responsibilities are split between Amplify and .NET.

Without a clear split, there is a strong risk of:
- pushing too much enterprise logic into Amplify functions
- creating an unclear boundary between app-edge logic and backend orchestration
- increasing long-term maintenance and integration complexity
- weakening the system’s path to enterprise-grade scalability and governance

## Decision

We will adopt a **hybrid architecture**.

### AWS Amplify will own the SaaS edge
Amplify will be used for:
- frontend hosting
- authentication and identity integration
- app-facing data access patterns
- storage for task-related attachments
- lightweight backend functions and validation logic
- branch preview environments and delivery acceleration
- frontend-to-cloud integration for the React application

### .NET services will own enterprise backend responsibilities
.NET services will be used for:
- orchestration of complex workflows
- long-running or stateful backend processes
- enterprise integrations
- advanced business logic that should not live at the application edge
- future AI runtime and agent orchestration flows
- reporting or policy-driven backend capabilities that may grow in complexity over time

## Rationale

This decision is based on the intended role of each technology in the system.

### Why Amplify fits the SaaS edge
Amplify is a strong fit for the application-facing layer because it accelerates delivery of common SaaS platform capabilities such as:
- web hosting
- authentication
- storage
- application data access
- lightweight server-side logic

This makes it well suited for building the first production-style version of the TaskPilot AI web application quickly and consistently.

### Why .NET remains necessary
Although Amplify is a strong fit for the SaaS edge, it should not become the default home for all backend responsibilities.

TaskPilot AI is expected to evolve toward:
- more advanced orchestration flows
- stronger operational requirements
- enterprise integrations
- future agentic AI workloads

These concerns are better handled in dedicated .NET services, where workflow structure, contracts, testing, and long-term maintainability can remain explicit and disciplined.

### Why the hybrid model is the best fit
The hybrid approach gives us both:
- fast delivery of the product-facing SaaS layer
- a clean path for enterprise backend growth

This keeps the application edge efficient while protecting the architecture from turning into a patchwork of overloaded functions and hidden coupling.

## Alternatives Considered

### Option 1 — Build everything in Amplify

#### Advantages
- faster initial setup
- fewer moving parts in the earliest phase
- simpler short-term mental model

#### Disadvantages
- weak fit for complex orchestration and enterprise workflows
- increased risk of placing too much core logic in application-edge services
- reduced clarity around system boundaries as the product grows
- harder long-term separation of concerns

### Option 2 — Build everything in .NET with custom AWS infrastructure

#### Advantages
- maximum control over backend design
- consistent backend technology stack
- strong fit for complex enterprise logic

#### Disadvantages
- slower delivery of the SaaS edge
- more infrastructure work required up front
- higher implementation cost for common frontend-facing cloud capabilities
- reduced speed for early product iteration

### Option 3 — Hybrid Amplify + .NET

#### Advantages
- fast SaaS-edge delivery
- clear path for enterprise-grade backend services
- better technology fit for both product-facing and orchestration-facing concerns
- cleaner scaling path as AI and integrations grow

#### Disadvantages
- integration complexity between layers
- need to manage two backend styles
- requires stronger interface discipline from the start

## Consequences

### Positive Consequences
- faster delivery of the first usable SaaS product shell
- cleaner ownership boundaries between product edge and backend orchestration
- better long-term support for enterprise integrations and agentic AI features
- easier evolution of backend responsibilities without overloading the frontend-facing cloud layer

### Negative Consequences
- more coordination is required across architectural boundaries
- integration contracts must be defined and maintained carefully
- observability and tracing must work across multiple layers
- developers must understand where logic belongs instead of defaulting to the nearest implementation point

## Boundary Guidance

The following implementation rule should be applied from the beginning:

### Keep logic in Amplify when it is:
- close to the frontend experience
- lightweight and request-scoped
- validation-oriented
- primarily about app-facing CRUD, storage, or identity integration

### Move logic to .NET when it is:
- orchestration-heavy
- long-running
- stateful across multiple steps
- integration-heavy
- operationally sensitive
- likely to grow into a reusable backend capability

## Initial Mapping for TaskPilot AI

### Likely Amplify Responsibilities in the first phases
- social-provider sign-in integration
- role-aware application entry
- task and project app-facing data access
- task attachment storage and secure retrieval
- lightweight validation endpoints
- basic dashboard and board-facing APIs
- feature branch preview environments

### Likely .NET Responsibilities in later phases
- AI request orchestration
- task-thread summary workflows
- next-action generation pipelines
- weekly team summary processing
- advanced operational reporting
- integration with external enterprise systems if added later

## Risks and Watchouts

The following failure modes should be actively avoided:
- treating Amplify as the universal backend by default
- allowing application-edge functions to accumulate orchestration logic
- failing to define contracts between Amplify-facing and .NET-facing layers
- hiding important workflow state in ad hoc or implicit paths
- postponing tracing and boundary discipline until after the system becomes harder to change

## Follow-Up Decisions Expected

This ADR will be followed by additional decisions, including:
- **ADR-002 Tenant Isolation**
- **ADR-003 Orchestrator Boundary**
- storage access model decisions
- role and membership enforcement decisions
- AI workflow routing decisions

## Next Steps

1. Finalize repo and folder structure
2. Bootstrap the React application
3. Bootstrap AWS Amplify Gen 2
4. Build the first SaaS application shell
5. Deploy the first hosted version of the app
6. Revisit this ADR once the first orchestration use case appears

## Summary

TaskPilot AI will use a **hybrid Amplify + .NET architecture**.

Amplify will power the **SaaS edge** and accelerate delivery of the web-facing product layer.
.NET will own the **enterprise backend boundary** for orchestration, advanced business logic, and future AI workflow growth.

This decision favors both delivery speed and long-term architectural control, which is the right balance for this product direction.

