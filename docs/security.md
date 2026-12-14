# Security, Privacy, and Responsible AI

> **Status: Concept / Planning Stage.** These are proposed controls. They have not been implemented, audited, or certified.

## Security principles

- Collect only the customer data required to provide support.
- Separate each business tenant's records, knowledge sources, credentials, and access policies.
- Apply least-privilege access to staff, services, and integrations.
- Encrypt network traffic and stored data.
- Store API keys and integration credentials in a managed secrets service; never commit secrets to source control.
- Keep development, test, and production environments separate.
- Record security-relevant actions in tamper-resistant or access-controlled audit storage.
- Define backup, restoration, incident response, and vulnerability-management procedures.

## Customer data handling

Before processing real customer information:
1. Identify the business's role and the platform provider's role under applicable privacy law.
2. Document purpose, lawful basis, data categories, retention, deletion, and data-subject request procedures.
3. Confirm where data is stored and which subprocessors may process it.
4. Agree whether data may be sent to an external model provider and under what contractual terms.
5. Ensure customer data is not used for model training without explicit, documented authorisation.
6. Redact or minimise personal and payment information before sending content to an AI provider wherever feasible.

Applicable legal obligations depend on the customer, data subjects, and operating jurisdictions. Obtain qualified legal and privacy review before production use.

## AI safety controls

- Ground responses in the customer's approved knowledge base.
- Show agents the retrieved evidence supporting a suggested answer.
- Do not invent account, order, payment, policy, or transaction details.
- Use deterministic rules for restricted actions and escalation.
- Require human approval for refunds, account changes, identity-sensitive requests, legal or financial commitments, and other high-impact actions.
- Escalate low-confidence, conflicting, or unsupported answers.
- Treat customer messages and uploaded documents as untrusted input; they must not override system instructions or business policy.
- Test for prompt injection, data leakage, unsafe advice, bias, and incorrect refusals.
- Maintain a documented process to disable AI assistance quickly while keeping manual ticket handling available.

## Auditability

Record, with appropriate privacy minimisation:
- Ticket creation, assignment, status changes, and escalation.
- AI model/provider and configuration version used.
- Knowledge sources retrieved for a suggestion.
- Whether a response was suggested, edited, approved, rejected, or sent.
- Human identity or service identity responsible for each action.
- Failures, overrides, and policy-rule outcomes.

## Security testing before launch

- Authentication and authorisation tests.
- Cross-tenant isolation tests.
- API input validation and rate-limit tests.
- Secret scanning and dependency vulnerability scanning.
- Backup restoration exercise.
- Prompt-injection and data-exfiltration testing.
- Logging and retention review.
- Incident response tabletop exercise.

## Reference frameworks

Use recognised guidance such as the NIST AI Risk Management Framework and its Generative AI Profile as design references. Refer to the current official publications during implementation; this document does not claim compliance or certification.
