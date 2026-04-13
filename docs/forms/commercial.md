# Commercial Form

**Key:** `commercial` | **Steps:** 6

Commercial property/lease CDD form.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "Commercial".

## Step 2: Commercial Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Who is the CDD for? | Required | Always | Radio: **Vendor**, **Purchaser** | *"Please select Vender Or Purchaser"* |
| Commercial transaction type | Required | Always | Lease, Sale, Assignment of Lease, Sub Lease, Buyers Agent, Business Sale, Landlord, Sub-Landlord (Headleassor) | *"Please select Commercial Transaction Type"* |
| Ownership type | Required | Always | Individual, Company, Trust | *"Ownership Type is required"* |
| Property owner | Required | Always | Free text | *"Property owner is required"* |
| Commercial property address | Required | Always | Address lookup | *"Commercial address is required"* |

## Step 3: Know Your Customer

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Motivation for sale | Required | Always | Free text | *"Motivation for Sale is required"* |
| Value of transaction | Required | Always | Number (>= 0) | *"Value of transaction is required"* |
| Ownership duration | Required | Always | Less than 1 year, 1-2 years, 2-5 years, More than 5 years | *"Ownership Duration is required"* |
| Red flags | Required | Always | Checkboxes (see below) | *"Please select an option for red flags"* |
| Red flags details | Conditional | When "Other" selected | Free text | *"Please provide details of the red flags"* |
| Risk rating | Required | Always | Low, Low-Medium, Medium, Medium-High, High | *"Risk Rating is required"* |

**Red flag options** (includes additional commercial-specific flags):

- Vendors are wanting to sell the property under the appraised value
- It is unclear how the person acting on behalf of the transaction is involved with the vendors
- Property is being on-sold or sold in quick succession where value is increasing
- Purchase and use of commercial real estate inconsistent with nature of business and its activities
- "Sight unseen" property purchases without a logical explanation
- Business relies or operates in new technology and/or favours anonymity
- Vendors are involved in high-risk occupation/industries (money remitters, virtual assets, gambling or cash-intensive business)
- Customer has a complex business ownership structure
- Vendors are high-net worth individuals
- Other red flags not covered by the above options
- No red flags present in the transaction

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
