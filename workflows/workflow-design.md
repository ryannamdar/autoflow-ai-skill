# Workflow design playbook

## 1. Discover

Document the current process, stakeholders, trigger, volume, systems, inputs, outputs, exceptions, and business impact of failure.

## 2. Decide whether to automate

Compare the cost and risk of leaving the process manual, using native product features, deterministic scripts, no-code orchestration, or AI. Avoid automating unstable processes before clarifying ownership and rules.

## 3. Specify

Write a step-by-step flow. For each step define input, output, validation, timeout, permissions, and failure behavior. Mark which steps are deterministic and which use AI.

## 4. Design resilience

- Use idempotency keys for retried events.
- Retry transient failures with bounded exponential backoff and jitter.
- Do not retry permanent validation or authorization failures blindly.
- Use queues for asynchronous work and manual recovery.
- Define compensation actions for partial completion.
- Handle rate limits and pagination.
- Alert an owner when recovery requires intervention.

## 5. Secure

Use least privilege, managed secrets, verified webhooks, data minimization, retention controls, and audit logs. Require human approval for external, financial, destructive, or high-impact actions.

## 6. Test

Cover normal flow, invalid inputs, duplicates, timeouts, rate limits, permission errors, partial failure, malformed model output, prompt injection, and rejected approvals.

## 7. Deploy and operate

Start with a dry run or pilot. Monitor success rate, latency, cost, manual intervention, and error categories. Define an owner, runbook, rollback plan, and review schedule.
