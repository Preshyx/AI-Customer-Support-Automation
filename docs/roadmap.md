# Development Roadmap

> **Status: Concept / Planning Stage.** No development phase below is marked complete.

## Phase 1 — Discovery and pilot definition

- Select one pilot business and one support workflow.
- Map current enquiry-to-resolution processes.
- Identify channels, systems, data fields, user roles, and escalation policies.
- Define measurable baseline metrics and pilot success criteria.
- Confirm privacy, retention, and integration constraints.

**Exit gate:** approved requirements, data-flow map, pilot scope, and success measures.

## Phase 2 — Core ticketing foundation

- Create backend service and database schema.
- Implement tenant-aware authentication and role-based access.
- Build ticket, message, assignment, and status APIs.
- Add channel intake for the first selected source.
- Implement idempotency, retries, and audit events.

**Exit gate:** inbound requests reliably become traceable tickets; access-control tests pass.

## Phase 3 — Knowledge base and AI assistance

- Ingest approved documents and maintain source metadata.
- Implement retrieval and response drafting.
- Add intent classification and priority suggestions.
- Display evidence and uncertainty to agents.
- Build an evaluation set from customer-approved, anonymised examples.

**Exit gate:** measured response quality meets thresholds agreed with the pilot customer; unsafe or unsupported outputs are escalated.

## Phase 4 — Agent workflow and dashboard

- Build ticket queues, ticket detail, assignment, and response review.
- Add approval, escalation, and follow-up workflows.
- Add supervisor views and basic operational reporting.

**Exit gate:** support staff can complete the agreed workflow end to end.

## Phase 5 — Security, reliability, and pilot

- Complete privacy and security review.
- Test tenant isolation, permissions, failure handling, and recovery.
- Load-test expected pilot volume.
- Train users and document operating procedures.
- Launch with human approval enabled.

**Exit gate:** pilot owner approves launch and rollback procedures are ready.

## Phase 6 — Evaluate and expand

- Compare pilot metrics against baseline.
- Review agent feedback, customer feedback, and AI error categories.
- Improve retrieval, policies, and workflow rules.
- Consider additional channels or carefully bounded auto-replies only after evidence supports them.

## Suggested first pilot boundary

A practical first version should avoid trying to automate every channel and every support task. Start with one business, one or two channels, a limited approved knowledge base, ticket management, AI response suggestions, and mandatory human approval for outbound replies. Expand only after the pilot is evaluated.

## Engineering deliverables

- Source code and automated tests.
- Database migrations and environment configuration.
- Architecture and data-flow documentation.
- Threat model and privacy/data-retention notes.
- AI evaluation dataset and evaluation report.
- Deployment and rollback instructions.
- Agent and administrator guides.
