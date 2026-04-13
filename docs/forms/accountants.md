# Accountants Form

**Key:** `acct` | **Steps:** 7

Accounting services CDD form with simplified due diligence (SDD) branching.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "Accountants".

## Step 2: Customer Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Client type | Required | Always | Dropdown: **New Client**, **Ongoing Client** | *"Client type is required"* |
| Customer name | Required | Always | Free text | *"Customer name is required"* |
| Description of the matter or transaction | Required | Always | Free text | *"Matter transaction description is required"* |

## Step 3: Supporting Information

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Does the client have other risk factors? | Required | Always | Radio: Yes / No | *"Option of Having Other Risk Factors is required"* |
| Other risk factors description | Conditional | When risk factors is Yes | Free text | *"Other factors which may affect the risk rating is required"* |
| Do you have supporting documents? | Conditional | When risk factors is Yes | Radio: Yes / No | - |
| Supporting documents upload | Conditional | When both risk factors and docs are Yes | File upload | - |
| Does simplified due diligence apply? | Required | Always | Dropdown: Yes, No, Don't Know | *"Is the client an entity to which simplified due diligence applies?"* |
| SDD explanation | Conditional | When SDD is Yes | Free text | *"Please explain why Simplified Due Diligence Applies"* |
| Is this high risk / enhanced DD? | Conditional | When SDD is No or Don't Know | Radio: Yes / No | - |

## Step 4: Nature and Purpose

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Nature and purpose of the relationship | Required | Always | Free text | - |

## Step 5: Client Details (one step per client)

See [shared client details](overview.md#client-details).

Additional fields for Accountants:

- **Can we contact your client directly?** - Radio (Yes/No), shown within the identification section
- **Source of wealth information** and supporting files - shown for Trust clients

## Step 6: Additional Information & Client Consent

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Additional information | Optional | Always | Free text | - |
| Can we contact your client directly? | Required | Always | Radio: Yes / No | *"Please select whether we can contact your client directly"* |
| Vendor email | Conditional | When consent enabled | Valid email | - |

## Step 7: Review

Read-only summary. No fields to fill in.
