# No-code automation platform playbook

This guide applies broadly to visual workflow builders such as n8n, Make, and Zapier. Node names, feature availability, pricing, and configuration differ by product and version; verify details in current official documentation.

## Build sequence

1. Select the trigger and document its event schema.
2. Add input validation and normalization.
3. Add a deduplication/idempotency step.
4. Keep business rules in explicit conditional branches.
5. Add AI only for interpretation or generation tasks.
6. Validate AI output before downstream actions.
7. Add error routes, bounded retries, and manual recovery.
8. Store credentials in the platform's credential manager.
9. Add run logging, alerts, and ownership.
10. Test with sample, malformed, duplicate, and failure payloads before enabling production triggers.

## Production checklist

- [ ] Correct environment and trigger configuration.
- [ ] Least-privilege credentials.
- [ ] No secrets in node text, code, or logs.
- [ ] Duplicate event handling.
- [ ] Timeouts and rate-limit handling.
- [ ] Error notifications and recovery owner.
- [ ] Human approval for consequential actions.
- [ ] Data retention and access controls.
- [ ] Documented disable/rollback procedure.

Do not assume that a workflow export from one platform can be imported unchanged into another.
