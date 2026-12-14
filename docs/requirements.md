# Requirements and Scope

> **Status: Concept / Planning Stage.** These are proposed requirements, not implemented features.

## 1. Objective

Provide a support operations workspace that collects customer requests, helps staff understand and prioritise them, suggests policy-grounded responses, and manages tickets through resolution.

## 2. Users and roles

- **Customer:** submits an enquiry or complaint and receives updates.
- **Support agent:** reviews requests, uses suggested answers, communicates, and resolves tickets.
- **Supervisor:** manages queues, escalations, team workload, and service reporting.
- **Business administrator:** configures channels, users, policies, knowledge sources, retention, and integrations.

Access must be role-based and restricted to the minimum data needed for each role.

## 3. Functional requirements

### Intake and ticketing
- Receive requests from enabled channels (initial pilot: email and website form/chat).
- Create a ticket with a unique identifier and conversation history.
- Capture customer-provided details and channel metadata.
- Detect duplicate or related requests where practical.
- Track ticket status, owner, timestamps, priority, and resolution category.

### AI assistance
- Classify intent and distinguish enquiries from complaints.
- Suggest priority based on configured business rules and request content.
- Retrieve supporting material from approved business knowledge sources.
- Draft a response with links or references to supporting policy material where available.
- Indicate low confidence, missing evidence, or conflicting knowledge.
- Never invent order, account, policy, or transaction information.
- Escalate unsupported, ambiguous, sensitive, or high-impact cases.

### Workflow
- Route tickets by category, priority, team, or configured rules.
- Support human review and approval of AI-generated responses.
- Escalate overdue or high-priority tickets.
- Schedule and record follow-ups.
- Preserve a timeline of customer and staff actions.

### Dashboard and reporting
- Show open tickets, queues, ownership, and ageing.
- Report first response time, resolution time, backlog, escalation rate, reopen rate, and customer feedback where collected.
- Filter reports by date, channel, category, and team.
- Export reports only to authorised roles.

## 4. Non-functional requirements

- Secure authentication and role-based authorisation.
- Tenant isolation if the platform serves multiple businesses.
- Encryption in transit and at rest.
- Auditability of human and automated actions.
- Resilience to temporary provider or channel outages.
- Retry handling and idempotency for incoming events.
- Configurable retention and deletion policies.
- Accessible, responsive agent interface.
- Monitoring for availability, latency, failures, and AI quality.

Specific service-level targets must be agreed with the pilot customer; none are claimed here.

## 5. Out of scope for the first pilot

- Fully autonomous handling of financial transactions.
- Automated refunds, account changes, or irreversible customer actions.
- Voice-call automation.
- Every messaging/social channel at once.
- Training a custom foundation model.
- Guaranteed resolution or guaranteed cost savings.

## 6. Acceptance criteria for a pilot

Before launch, agree measurable thresholds with the customer. At minimum:
- Every inbound request is either recorded as a ticket or surfaced as a processing failure.
- Agents can review the source material behind an AI suggestion.
- Sensitive and low-confidence cases route to a human.
- Ticket changes and outbound messages are auditable.
- Access controls and tenant boundaries pass security tests.
- AI response quality is evaluated on a customer-approved test set before use with real customers.
