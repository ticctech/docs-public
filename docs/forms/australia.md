# Australia Real Estate Form

**Key:** `australia` | **Steps:** 6

Australian real estate CDD form with four sub-types.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "Australia Real Estate".

Additional field:

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Form sub-type | Required | Always | **Buyers Agency**, **Residential**, **Commercial**, **Reliance DDD** | *"Please select a form type"* |

The sub-type selection determines which fields appear in later steps.

## Step 2: Property Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Buyer or seller | Conditional | **Residential** and **Commercial** sub-types only | Radio: **Buyer**, **Seller** | *"Please select Buyer or Seller"* |
| Ownership type | Required | Always | Individual, Company, Trust | *"Ownership Type is required"* |
| Property owner | Required | Always | Free text (label changes based on buyer/seller) | *"Property owner is required"* |
| Property address | Required | Always | Address lookup | *"Property address is required"* |
| Property state/territory | Required | Always | Australian states and territories | *"Property state/territory is required"* |

## Step 3: Know Your Customer

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Motivation for transaction | Required | Always | Free text | *"Motivation for transaction is required"* |
| Value of transaction | Required | Always | Number (>= 0) | *"Value of transaction is required"* |
| Ownership duration | Required | Always | Less than 1 year, 1-2 years, 2-5 years, More than 5 years | *"Ownership Duration is required"* |
| Source of funds | Required | Always | Free text | *"Source of funds is required"* |
| Source of wealth | Required | Always | Free text | *"Source of wealth is required"* |
| Risk factors | Required | Always | Checkboxes (see below) | *"Please select at least one risk factor option"* |
| Risk factors details | Conditional | When any factor other than "No risk factors" selected | Free text | *"Please provide details of the risk factors"* |
| Risk rating | Required | Always | Low, Low-Medium, Medium, Medium-High, High | *"Risk Rating is required"* |
| AMLCO declaration | Conditional | **Reliance DDD** sub-type only | Checkbox | *"AMLCO declaration is required for Delayed Due Diligence"* |

**Risk factor options** (Australia-specific):

- High-risk jurisdiction or parties from high-risk countries
- Complex ownership structures (multiple trusts, shell companies, etc.)
- Cash-intensive transaction or large cash component
- Politically Exposed Person (PEP) involvement
- High-value transaction (above threshold)
- Cryptocurrency or digital assets involved in funding
- Rapid succession of property transactions (property flipping)
- Purchase price significantly above or below market value
- Third party funding the transaction
- Reluctance to provide required documentation
- Nominee or agent acting on behalf of undisclosed principal
- Foreign buyer without clear Australian connection
- No risk factors present

## Step 4: Client Details (one step per client)

See [shared client details](overview.md#client-details).

!!! warning "Australia differences"
    - **Biometric check** is **not shown** for Australia Real Estate forms
    - Uploading ID documents is **optional** (not required)
    - AU identification types (AU Passport, AU Driver's Licence) are listed first in the ID type dropdown
    - For Trust clients, a **Simplified due diligence** toggle is shown; when enabled, the source of wealth section is hidden

## Step 5: Additional Information & Client Consent

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Additional information | Optional | Always | Free text | - |
| Can we contact your client directly? | Required | Always | Radio: Yes / No | *"Please select whether we can contact your client directly"* |
| Vendor email | Conditional | When consent enabled; **not shown** for Reliance DDD sub-type | Valid email | *"Vendor email is required"* |

## Step 6: Review

Read-only summary. No fields to fill in.
