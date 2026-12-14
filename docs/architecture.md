# Proposed Architecture

> **Status: Concept / Planning Stage.** This architecture is a proposal and has not been implemented or validated.

## High-level flow

```mermaid
flowchart TD
    C[Customer] --> CH[Email / Website Form / Web Chat]
    CH --> ING[Channel Adapters]
    ING --> API[API Gateway / Backend API]
    API --> AUTH[Authentication and Tenant Context]
    API --> Q[Message Queue]
    Q --> ORCH[Workflow and AI Orchestrator]
    ORCH --> CLASS[Intent and Complaint Classification]
    ORCH --> RET[Knowledge Retrieval - RAG]
    RET --> KB[(Approved Knowledge Base)]
    CLASS --> DEC{Risk and Confidence Rules}
    RET --> DEC
    DEC -->|Low risk and policy permits| DRAFT[Response Draft / Optional Approved Automation]
    DEC -->|Sensitive, uncertain, or high impact| HUMAN[Human Agent Review]
    DRAFT --> OUT[Channel Delivery Adapter]
    HUMAN --> OUT
    OUT --> C
    API --> TDB[(Ticket and Customer Data)]
    ORCH --> AUDIT[(Audit Events)]
    TDB --> DASH[Agent and Manager Dashboard]
    AUDIT --> DASH
    DASH --> METRICS[Operational Metrics]
```

## Main components

1. **Channel adapters:** validate and normalise incoming events from each supported channel. Verify provider signatures where available.
2. **API and tenant context:** authenticate requests, identify the business tenant, enforce authorisation, and apply rate limits.
3. **Message queue:** separate intake from processing, absorb bursts, and support retries and dead-letter handling.
4. **Ticket service:** manage ticket state, ownership, conversations, deadlines, and customer references.
5. **AI orchestrator:** coordinate classification, retrieval, drafting, confidence checks, and workflow decisions.
6. **Knowledge retrieval:** index approved policies, FAQs, product information, and support procedures; return relevant passages for grounding.
7. **Policy and escalation engine:** enforce deterministic rules for sensitive topics, approval requirements, and escalation.
8. **Dashboard:** provide agent workflows, supervisor controls, configuration, and reporting.
9. **Audit and observability:** record important events and operational signals without unnecessarily logging sensitive message content.

## Suggested data stores

- **PostgreSQL:** tenants, users, tickets, messages, assignments, workflow state, and audit metadata.
- **Vector index:** embeddings and references to approved knowledge documents. Could begin with a PostgreSQL-compatible vector extension if suitable.
- **Object storage:** uploaded knowledge files and attachments, with access controls and retention rules.
- **Queue:** asynchronous event processing.

## Example ticket lifecycle

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Classified
    Classified --> AwaitingAgent: Sensitive / uncertain
    Classified --> DraftReady: Grounded suggestion available
    DraftReady --> AwaitingApproval: Human approval required
    AwaitingApproval --> Sent: Approved
    AwaitingAgent --> Sent: Agent responds
    Sent --> WaitingForCustomer
    WaitingForCustomer --> InProgress: Customer replies
    InProgress --> Resolved
    Resolved --> Reopened: Customer follows up
    Reopened --> InProgress
    Resolved --> [*]
```

## Key design decisions to validate

- Which channels are required for the pilot?
- Which CRM, helpdesk, order, or identity systems must be integrated?
- Which customer data fields are necessary?
- Which cases may receive automated replies, if any?
- What are the customer's data residency, retention, and deletion requirements?
- What availability, recovery, and response-time targets are required?

## Deployment options

A cloud deployment could use managed API hosting, managed PostgreSQL, object storage, a queue, secrets management, and central monitoring. AWS is one candidate, not a fixed requirement. A local or lower-cost pilot environment may be appropriate before production deployment.

## Failure handling

- Queue failed events for retry with bounded backoff.
- Send repeatedly failing events to a dead-letter queue for investigation.
- Prevent duplicate ticket creation using provider event IDs and idempotency keys.
- If the LLM or retrieval service is unavailable, keep ticket intake working and route cases to agents.
- Do not send an unreviewed response when policy checks or required evidence fail.
