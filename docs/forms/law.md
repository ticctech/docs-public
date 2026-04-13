# Law Form

**Key:** `law` | **Steps:** up to 15

The most complex form type. Steps vary depending on whether the client is new or ongoing, and whether CDD is required.

## Step 1: Form Type

[Shared fields](overview.md#step-1-form-type-all-forms) - select "Law". No client internal reference field.

## Step 2: Usage of Form

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Client type | Required | Always | Radio: **New Client**, **Ongoing Client** | *"Client type is required"* |
| Delayed due diligence required | Optional | Always | Toggle Yes/No | - |
| Complete MRA | Optional | Always | Toggle Yes/No | - |

## Step 3: Ongoing CDD (ongoing clients only)

This entire step only appears when "Ongoing Client" is selected in Step 2.

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Ongoing CDD factors | Required | Always (within step) | Checkboxes (see below) | *"Please select at least one Ongoing CDD option"* |
| CDD description | Conditional | When factors selected (excl. "12 months" alone) | Free text | *"Ongoing CDD Description is required"* |
| Previous case reference | Conditional | When any CDD factor selected | Free text | *"Ongoing Previous Case is required"* |

**Ongoing CDD factor options:**

- 12 months ago or longer
- Material change in beneficial ownership/effective control
- Material change in nature of relationship with client
- Other
- I do not require CDD to be carried out

## Step 4: Matter / Transaction Details

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Client name | Required | Always | Free text | *"Client name is required"* |
| Transaction type | Optional | Always | Banking/Finance, Commercial, Conveyancing - Commercial/Residential/Rural, Easements, Employment, Environmental, Estates, Family, Immigration, IP, Legal Aid, Liquidation/Bankruptcy, Pro-bono, Refinance, Relationship, Trust Administration, Use of Address, Wills and PoA, Other | - |
| Description of the matter | Required | Always | Free text | *"Matter / Transaction Description is required"* |
| Nature and purpose of relationship | Required | Always | Free text | *"Nature and Purpose of the Firm's business relationship with the Client is required"* |

## Step 5: Matter Risk Assessment

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Matter risks | Required | Always | Checkboxes (see below) | *"Matter risk is required"* |
| Is CDD required? | Conditional | Only when "None of the above" selected | Radio: Yes / No | - |
| Reason for requesting CDD | Conditional | "None of the above" AND Yes to CDD | Free text | *"Rationale for requesting Customer Due Diligence checks is required"* |

**Matter risk options:**

- Handling client funds, other than for payment of fees
- Management of accounts, securities or other assets on behalf of the client
- Formation of any new legal entity
- Arrangement for any person to act as a nominee director, nominee shareholder, or trustee
- Conveyancing of any type (including leases and easements)
- Sale of a business or of a legal entity
- A transaction on behalf of a client in relation to creating, restructuring, operating, and managing a legal entity
- None of the above

!!! info
    If any matter risk other than "None of the above" is selected, CDD is automatically required.

## Step 6: Client Risk (CDD required only)

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Client risks | Required | Always (within step) | Checkboxes (see below) | *"Client risk is required"* |
| Client risk description | Conditional | When any risk other than "None" selected | Free text | *"Client Risk Description is required"* |

**Client risk options:**

- Not known to the firm
- Unusually secretive/evasive
- The instruction is outside the nature and scope of your usual relationship
- Not a New Zealand resident
- Involved with new or developing technologies
- Involved with products that may favour anonymity
- A known PEP (Politically Exposed Person)
- You are aware of adverse information that may impact AML/CFT checks
- A company with nominee shareholder or bearer shares
- A vehicle for holding personal assets
- A complex structure
- None of the above and no red flags identified by author in terms of client risk

## Step 7: Jurisdiction Risk (CDD required only)

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Jurisdiction risks | Required | Always (within step) | Checkboxes (see below) | *"Jurisdiction Risks is required"* |
| Jurisdiction risk description | Conditional | When any risk other than "None" selected | Free text | *"Jurisdiction Risk Description is required"* |

**Options:**

- Carries out business or activities in a country that is considered to be medium or high risk
- A related party connected to a medium or high risk country
- None of the above

## Step 8: Product or Service Risk (CDD required only)

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Product/service risks | Required | Always (within step) | Checkboxes (see below) | *"Product Service Risks is required"* |
| Product/service risk description | Conditional | When any risk other than "None" selected | Free text | *"Product Service Risk Description is required"* |

**Options:**

- Complex compared to the usual services that the firm provides
- Transaction unusually large
- Unusual urgency to the transaction
- The rationale for the firm's involvement does not make sense
- Establishing a trust or other entity to hold personal assets
- Establishing a company with nominee shareholders or bearer shares
- Appears to involve aggressive tax planning
- Involves an offshore centre/tax haven
- Nature and complexity of the structure/transaction does not make sense
- None of the above

## Step 9: Delivery Risk (CDD required only)

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Delivery risks | Required | Always (within step) | Checkboxes (see below) | *"Delivery Risks is required"* |
| Delivery risk description | Conditional | When any risk other than "None" selected | Free text | *"Delivery Risk Description is required"* |

**Options:**

- Unable to meet face-to-face with the client or a person authorised to act on their behalf
- Client carries out business or activities in a country that is considered to be medium or high risk
- Dealing with an intermediary
- Intermediary based in a medium or high risk country
- None of the above

## Step 10: Level of Due Diligence Required (CDD required only)

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Simplified due diligence | Optional | Always (within step) | Checkboxes: Crown Entity, Government Department, Listed on Stock Exchange, Local Authority, NZ Police, NZ SOE, Overseas SOE, Registered Bank, Other, None of the above | - |
| Is this high risk? | Required | Always (within step) | Radio: Yes / No | - |
| High risk description | Conditional | When high risk is Yes | Free text | *"Rationale for engaging with high risk client and/or matter is required"* |

## Step 11: Exemption Form (CDD NOT required only)

This step appears instead of Steps 6-10 when "None of the above" is selected in matter risks AND CDD is not required.

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Accept exemption declaration | Required | Always (within step) | Checkbox | *"Declaration of Exemption Form is required"* |
| Reason for exemption | Required | Always (within step) | Free text | *"Reason of Exemption Form is required"* |

## Step 12: Client Details (new clients only)

Only appears when client type is "New Client". See [shared client details](overview.md#client-details).

At least one client is required when CDD is required. Error: *"At least one client is required"*

## Step 13: Additional Information

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Additional information | Optional | Always | Free text | - |

## Step 14: Client Consent

| Field | Required? | When Shown | Options / Format | Error Message |
|-------|-----------|------------|------------------|---------------|
| Can we contact your client directly? | Required | Always | Radio: Yes / No | *"Please select whether we can contact your client directly"* |
| Vendor email | Conditional | When consent enabled | Valid email | *"Vendor email is required"* |

## Step 15: Review

Read-only summary. No fields to fill in.
