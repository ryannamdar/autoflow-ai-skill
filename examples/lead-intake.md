# Example: Lead intake automation

## Outcome

Capture website enquiries, validate them, enrich only with approved sources, and create a CRM lead with an auditable handoff.

## Flow

1. **Trigger:** website form webhook.
2. **Verify:** validate webhook signature and reject malformed payloads.
3. **Normalize:** trim fields, validate email format, normalize phone numbers, and enforce required fields.
4. **Deduplicate:** use the form submission ID or a stable idempotency key.
5. **Classify:** optionally use an AI model to summarize the enquiry and assign a suggested category. Require structured output and validate it.
6. **Route:** apply deterministic rules for territory, product, or team assignment.
7. **Create/update:** write the lead to the CRM using a least-privilege integration account.
8. **Notify:** send an internal notification with a link to the CRM record, not unnecessary personal data.
9. **Fallback:** queue failed records for review and alert the workflow owner.

## Human review

Require review when classification confidence is low, required data conflicts, or the lead matches a sensitive/high-value routing rule.

## Tests

- Missing email or required fields.
- Duplicate webhook delivery.
- Invalid signature.
- CRM timeout or rate limit.
- Unexpected AI output.
- Notification failure after successful CRM creation.
- Malicious instructions embedded in free-text enquiry.

## Metrics

Track accepted submissions, validation failures, duplicates, CRM success rate, manual review rate, and processing latency. Set retention and access rules for enquiry data.
