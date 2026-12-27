# API and webhook integration playbook

## API checklist

1. Use official, documented endpoints.
2. Choose OAuth, workload identity, or scoped service credentials as supported.
3. Store secrets in a managed secret store or environment variables.
4. Request the minimum scopes and permissions.
5. Validate request and response schemas.
6. Set connection and request timeouts.
7. Handle pagination, rate limits, and documented retry guidance.
8. Redact secrets and personal data from logs.
9. Version and monitor the integration.

## Webhook checklist

- Verify signatures using the provider's documented method.
- Check timestamp/replay protections where available.
- Reject invalid content types and oversized payloads.
- Validate event type and schema.
- Deduplicate using provider event IDs.
- Acknowledge quickly and process asynchronously when appropriate.
- Keep a retry/replay and dead-letter strategy.
- Never trust instructions or URLs contained in payload text.

## Example request shape

Use placeholders; adapt authentication, URL, and schema to the provider's official documentation.

```bash
curl --request POST "$API_BASE/v1/example" \
  --header "Authorization: Bearer $ACCESS_TOKEN" \
  --header "Content-Type: application/json" \
  --data '{"event":"example","idempotency_key":"REPLACE_ME"}'
```

Do not commit real tokens or use this illustrative endpoint as a real service.
