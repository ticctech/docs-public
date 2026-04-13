# Staff Vetting Form

**Key:** `staffVetting` | **Steps:** 6

Employee verification form. Works differently from other form types: you add **exactly one** staff member - no more, no less. Company and trust entries are not used. Identification documents are not required.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "Staff Vetting".

## Step 2: Staff Vetting Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Company name | Required | Always | Free text (company requesting vetting) | *"Company name is required"* |
| Vetting type | Required | Always | Free text (e.g. "Standard", "Comprehensive") | *"Vetting type is required"* |

## Step 3: Criminal Record Check

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Do you want a criminal record check? | Required | Always | Radio: Yes / No | *"This field is required"* |
| Privacy statement consent | Conditional | When criminal check is Yes | Checkbox (must accept) | *"Privacy statement consent is required"* |
| Clean Slate Act acknowledgment | Conditional | When criminal check is Yes | Checkbox (must accept) | *"Clean Slate Act acknowledgment is required"* |
| Alternative criminal check confirmation | Conditional | When criminal check is No | Checkbox (must confirm) | *"Alternative criminal check confirmation is required"* |

## Step 4: Staff Member Details

You must add exactly one staff member.

- Error if none: *"Exactly one staff member must be provided."*
- Error if more than one: *"Only one staff member is allowed for Staff Vetting forms."*

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| First name | Required | Always | Free text | *"First name is required"* |
| Last name | Required | Always | Free text | *"Last name is required"* |
| Has other names? | Optional | Always | Toggle Yes/No | - |
| Previous name | Conditional | When has other names is Yes | Free text | *"Previous Name is required"* |
| Street address | Required | Always | Free text | *"Street address is required"* |
| Postcode | Required | Always | Free text | *"Postcode is required"* |
| Country | Required | Always | Dropdown | - |
| State (AU) | Conditional | When country is Australia | ACT, NSW, VIC, QLD, SA, WA, TAS, NT | *"State is required for Australian addresses"* |
| City/State (NZ) | Conditional | When country is NZ | Free text | *"City/State is required"* |
| City (other) | Conditional | When country is not AU or NZ | Free text | *"City is required"* |
| Email address | Conditional | Required when biometric check enabled | Valid email | *"Email address is required when biometric check is enabled"* |
| Phone number | Optional | Always | Numbers, spaces, "+" only | *"Phone number is invalid"* |

## Step 5: Additional Information & Client Consent

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Additional information | Optional | Always | Free text | - |
| Client consent | Required | Always | Checkbox (must accept) | *"Client consent is required"* |

## Step 6: Review

Read-only summary. No fields to fill in.
