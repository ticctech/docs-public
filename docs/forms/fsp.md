# Financial Service Provider (FSP) Form

**Key:** `fsp` | **Steps:** 5

CDD form for financial service providers.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "FSP".

## Step 2: FSP Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Customer name | Required | Always | Free text | *"Customer Name is required"* |
| Short summary of the nature of the transaction | Required | Always | Free text | *"Short Summary of the Nature of the Transaction is required."* |
| Nature and purpose of the business relationship | Required | Always | Free text | *"Nature and Purpose of the Firm's business relationship with the Client is required."* |

## Step 3: Client Details (one step per client)

See [shared client details](overview.md#client-details).

Additional fields for FSP:

- **Can we contact your client directly?** - Radio (Yes/No), shown within the identification section
- **Source of wealth information** and supporting files - shown for Trust clients

## Step 4: Additional Information & Client Consent

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Additional information | Optional | Always | Free text | - |
| Can we contact your client directly? | Required | Always | Radio: Yes / No | *"Please select whether we can contact your client directly"* |
| Vendor email | Conditional | When consent enabled | Valid email | - |

## Step 5: Review

Read-only summary. No fields to fill in.
