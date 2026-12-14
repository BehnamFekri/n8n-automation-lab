# n8n Automation Lab

A practical learning and reference repository for secure, observable automation patterns using n8n, databases, APIs and notifications.

## Focus Areas

- Scheduled and event-driven workflows.
- SQL Server integration patterns.
- Reporting and notification automation.
- Data-quality checks.
- API integrations.
- Reusable automation patterns for healthcare IT using synthetic or sanitized examples.

## Current Repository Status

The repository is currently a starter scaffold. The committed directories are:

- `workflows/` — workflow design and examples.
- `database/` — database integration notes and examples.
- `notifications/` — notification design and examples.

Executable workflow exports, reporting examples and additional integrations are planned; they are not claimed as implemented until committed and documented.

## Design Principles

- Keep workflows simple, observable and maintainable.
- Use explicit error paths, retries and idempotency where appropriate.
- Separate configuration from workflow logic.
- Use least-privilege credentials and never hardcode secrets.
- Sanitize payloads and logs before sharing examples.

## Security

Never commit passwords, tokens, API keys, production connection details, patient data or confidential organizational information. Use placeholders and synthetic data in public examples.

## Planned Work

1. Add one small, reproducible workflow with documented inputs and outputs.
2. Add safe SQL Server integration examples.
3. Add notification patterns with redacted payloads.
4. Document retry, failure handling and observability.
