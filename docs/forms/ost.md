# Overseas Trust (OST) Form

**Key:** `ost` | **Steps:** 6

CDD form for overseas trusts, ongoing clients, and fund schemes.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "OST".

## Step 2: Customer Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Client type | Required | Always | Radio: **New Client**, **Ongoing Client** | *"Client type is required"* |
| Investor name | Required | Always | Free text | *"Investor name is required"* |
| Fund scheme | Required | Always | Dropdown (see below) | *"Fund scheme is required"* |
| Nature and purpose details | Conditional | When prompted | Free text | *"Nature and purpose details are required"* |
| Bank statement | Conditional | When prompted | File upload | *"Bank statement is required"* |

**Fund scheme options** (Oyster property schemes):

- 181 Grafton Proportionate Ownership Scheme
- 9 Corinthian Proportionate Ownership Scheme
- The Terrace Proportionate Ownership Scheme
- Oyster Direct Property Fund
- Flagstaff Properties Ltd
- Henderson Mega Proportionate Ownership Scheme
- High Holland Limited
- Meridian Centre Proportionate Ownership Scheme
- Pukekohe Mega Proportionate Ownership Scheme
- 100 Harris Proportionate Ownership Scheme
- 33 Corinthian Proportionate Ownership Scheme
- C & C Proportionate Ownership Scheme
- Jackson Petone Proportionate Ownership Scheme
- 51 Corinthian Proportionate Ownership Scheme
- Jepsen Proportionate Ownership Scheme
- Pastoral House Proportionate Ownership Scheme
- Universal Drive Proportionate Ownership Scheme
- Home Straight Park Proportionate Ownership Scheme
- Cider Proportionate Ownership Scheme
- Oyster Large Format Retail Fund
- Oyster Industrial Limited
- Millennium Centre Proportionate Ownership Scheme
- Oyster Credit Fund
- Oyster Dressmart Christchurch Fund
- Other

## Step 3: Transaction Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Transaction reason | Required | Always | Free text or dropdown | *"Transaction reason is required"* |
| Other reason | Conditional | When reason is "Other" | Free text | *"Please specify the other reason"* |
| Transaction amount | Required | Always | Number (positive) | *"Transaction amount is required"* |
| Source of funds | Required | Always | Free text | *"Source of funds is required"* |
| Total invested amount | Conditional | Ongoing clients only | Number (positive) | *"Total invested amount must be positive"* |
| Length of relationship | Conditional | Ongoing clients only | Free text | *"Length of relationship is required for existing clients"* |

## Step 4: Client Details (one step per client)

See [shared client details](overview.md#client-details).

!!! warning "OST differences"
    - The **biometric check** option is **not shown** for OST forms
    - **Can we contact your client directly?** appears within the identification section
    - **Source of wealth information** and files appear for Trust clients

## Step 5: Additional Information & Client Consent

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Additional information | Optional | Always | Free text | - |
| Vendor email | Conditional | When consent enabled | Valid email | *"Vendor email is required"* |

## Step 6: Review

Read-only summary. No fields to fill in.
