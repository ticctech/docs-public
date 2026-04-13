# Trust Check (TCK) Form

**Key:** `tck` | **Steps:** 6

Trust verification CDD form.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "TCK".

## Step 2: Property Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Who is the CDD for? | Required | Always | Radio: **Vendor**, **Purchaser** | *"Please select who the Customer Due Diligence is for"* |
| Transaction type | Required | Always | Lease, Sale, Assignment of Lease, Sub Lease, Buyers Agent, Business Sale, Landlord, Sub-Landlord (Headleassor) | *"Please select at least one Transaction Type"* |
| Ownership type | Required | Always | Individual, Company, Trust | *"Ownership Type is required"* |
| Property owner | Required | Always | Free text | *"Property owner is required"* |

## Step 3: Know Your Customer

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Motivation for sale | Required | Always | Free text | *"Motivation for Sale is required"* |
| Value of transaction | Required | Always | Number (>= 0) | *"Value of transaction is required"* |
| Ownership duration | Required | Always | Less than 1 year, 1-2 years, 2-5 years, More than 5 years | *"Ownership Duration is required"* |
| Vendor email | Required | Always | Valid email | *"Vendor email is required"* |
| Risk factors | Required | Always | Checkboxes (see below) | *"Please select at least one risk factor"* |
| Risk factors details | Conditional | When any factor other than "No risk factors" selected | Free text | *"Please provide details of the risk factors"* |
| Risk rating | Required | Always | Low, Low-Medium, Medium, Medium-High, High | *"Risk Rating is required"* |

**Risk factor options** (trust-specific):

- Complex structures
- Large debt volumes or multiple creditors beyond means of the business activity
- Unwillingness to provide information
- Changes to entity structure frequently
- Willingness to sell lower than the valuation given
- Cash intensive businesses
- No risk factors present

## Step 4: Client Details (one step per client)

See [shared client details](overview.md#client-details).

## Step 5: Additional Information & Client Consent

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Additional information | Optional | Always | Free text | - |
| Can we contact your client directly? | Required | Always | Radio: Yes / No | *"Please select whether we can contact your client directly"* |
| Vendor email | Conditional | When consent enabled | Valid email | *"Vendor email is required"* |

## Step 6: Review

Read-only summary. No fields to fill in.
