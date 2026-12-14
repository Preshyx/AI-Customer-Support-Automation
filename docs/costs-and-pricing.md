# Cost and Commercial Model

> **Status: Concept / Planning Stage.** All figures below are illustrative budgeting placeholders, not vendor quotes. Actual costs depend on region, provider, model, traffic, message length, retention, and support requirements.

## 1. Main cost drivers

| Cost area | What drives the cost |
|---|---|
| Application hosting | Compute size, uptime, scaling, region |
| Database | Instance size, storage, backups, availability |
| AI model usage | Input/output tokens, model choice, request volume |
| Knowledge retrieval | Embeddings, vector storage, document updates |
| Messaging channels | Provider fees, message volume, phone numbers |
| File storage | Attachments, knowledge documents, retention |
| Monitoring | Log volume, metrics, traces, retention |
| Maintenance | Support, upgrades, incident response, integrations |

## 2. Early-stage cost control

For a prototype:
- Develop locally before paying for cloud hosting.
- Use a small, non-sensitive sample knowledge base.
- Set provider budgets, alerts, quotas, and hard usage limits where supported.
- Cache stable knowledge retrieval results where safe.
- Limit model context and output length.
- Keep non-production environments stopped when not in use.
- Do not upload real customer data until privacy and security controls are approved.

## 3. Illustrative monthly planning bands

These are broad planning bands in USD for discussion only, not estimates for a defined workload:

| Stage | Illustrative monthly allowance | Assumptions |
|---|---:|---|
| Local prototype | $0–$30 | Mostly local development; limited paid API experimentation |
| Small hosted pilot | $50–$300+ | Low traffic, basic managed hosting/database, modest AI use |
| Growing production service | $300–$1,500+ | Higher traffic, stronger availability, monitoring, backups, and more AI usage |

Messaging-provider charges, taxes, implementation labour, and customer-specific enterprise requirements may be additional. A real estimate requires expected monthly tickets, average message size, channels, attachment volume, model/provider, hosting region, and uptime target.

## 4. Commercial options to test

Potential revenue models:
- **Implementation fee:** discovery, configuration, integration, and onboarding.
- **Monthly platform fee:** access to the support workspace and standard features.
- **Usage-based fee:** AI processing or message volume above an agreed allowance.
- **Custom integration fee:** CRM, helpdesk, order-management, or internal-system integrations.
- **Support and maintenance:** optional managed support and service-level commitments.

Pricing should be based on customer value, implementation complexity, operating costs, and support obligations. Do not promise a fixed percentage reduction in staffing costs or guaranteed savings without pilot evidence.

## 5. Example packaging (not final prices)

- **Starter:** one team, limited channels, ticket management, AI drafts, human approval.
- **Business:** multiple teams/channels, workflow rules, reporting, integrations.
- **Enterprise:** advanced access controls, custom integrations, retention options, audit exports, and agreed support commitments.

## 6. Information required for a defensible quote

1. Expected tickets per month and peak volume.
2. Average messages per ticket and approximate message length.
3. Required channels and their provider fees.
4. Existing CRM/helpdesk/order systems to integrate.
5. Required hosting region and data residency.
6. Required uptime, backup, and support commitments.
7. Which actions must always require human approval.

Prepare a workload model and verify current vendor pricing before proposing a binding customer quote.
