# AI agent blueprint

Use this playbook when a task genuinely benefits from an agent rather than a fixed workflow.

## Agent specification

- **Objective:** one measurable outcome.
- **Scope:** tasks the agent may and may not perform.
- **Inputs:** trusted sources, schemas, and sensitivity.
- **Tools:** exact operations and least-privilege permissions.
- **Context:** approved knowledge and bounded memory.
- **Output:** schema, evidence requirements, and validation.
- **Limits:** maximum steps, runtime, token/tool budget, and rate.
- **Stop conditions:** completion, uncertainty, repeated failure, or budget reached.
- **Escalation:** when and how a human takes over.
- **Audit:** what is logged, retained, and redacted.

## Architecture choices

Start with a single agent and deterministic orchestration. Add specialist agents only when role separation, independent context, or parallel work offers a clear advantage. Use explicit handoff contracts and shared state schemas.

## Tool safety

Validate arguments before every tool call. Restrict destinations and operations. Treat tool output as untrusted. Do not expose credentials to the model. Require confirmation before irreversible or consequential actions.

## Evaluation

Build a representative task set and measure task success, groundedness, tool correctness, policy compliance, cost, latency, and escalation quality. Include adversarial and malformed inputs. Keep a human fallback available.
