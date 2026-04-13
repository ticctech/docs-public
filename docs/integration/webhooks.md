# Webhooks

AMLify supports webhook integrations for real-time event notifications. Webhooks allow your systems to receive automatic updates when events occur in AMLify.

## Supported Events

| Event | Description |
|-------|-------------|
| `case.created` | A new case has been created |
| `case.updated` | A case status or details have changed |
| `case.completed` | A case has been completed |
| `entity.created` | A new entity (client) record has been created |
| `entity.updated` | An entity record has been updated |
| `form.submitted` | A CDD form has been submitted |

## Webhook Payload

Webhook payloads are sent as HTTP POST requests with a JSON body:

```json
{
  "event": "case.completed",
  "timestamp": "2026-01-15T10:30:00Z",
  "data": {
    "id": "case-id",
    "tenantId": "tenant-id",
    "reportingEntityId": "re-id",
    "status": "COMPLETED"
  }
}
```

## Security

Webhook requests include authentication headers to verify the request originated from AMLify. See [Authentication](authentication.md) for details on validating webhook signatures.

## Retry Policy

If your endpoint returns a non-2xx status code, AMLify will retry the delivery:

- Up to 3 retry attempts
- Exponential backoff between retries
- Failed deliveries are logged and can be inspected

## Configuration

Contact your AMLify administrator to configure webhook endpoints for your organisation.
