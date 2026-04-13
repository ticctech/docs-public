# Authentication

## API Authentication

AMLify APIs use JWT-based authentication. API requests must include a valid Bearer token in the `Authorization` header:

```
Authorization: Bearer <your-token>
```

## Webhook Signature Verification

Webhook requests from AMLify include signature headers that allow you to verify the authenticity of the request.

### Verifying Signatures

Each webhook request includes the following headers:

| Header | Description |
|--------|-------------|
| `X-Webhook-Signature` | HMAC-SHA256 signature of the request body |
| `X-Webhook-Timestamp` | Unix timestamp of when the webhook was sent |

To verify a webhook:

1. Retrieve the `X-Webhook-Signature` and `X-Webhook-Timestamp` headers
2. Construct the signed payload: `{timestamp}.{request_body}`
3. Compute the HMAC-SHA256 using your webhook secret
4. Compare your computed signature with the received signature

### Example (Node.js)

```javascript
const crypto = require('crypto');

function verifyWebhook(payload, signature, timestamp, secret) {
  const signedPayload = `${timestamp}.${payload}`;
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(signedPayload)
    .digest('hex');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(expectedSignature)
  );
}
```

## Obtaining Credentials

Contact your AMLify administrator to obtain API credentials and webhook secrets for your integration.
