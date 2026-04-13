# CDD Forms Overview

AMLify provides 10 Customer Due Diligence (CDD) form types, each tailored to specific industry requirements. All forms follow a multi-step wizard format and can be accessed via a public URL.

## Form Types

| Type | Steps | Industry |
|------|-------|----------|
| [Real Estate](real-estate.md) | 6 | NZ residential property |
| [Commercial](commercial.md) | 6 | Commercial property/lease |
| [Law](law.md) | 15 | Legal services |
| [Accountants](accountants.md) | 7 | Accounting services |
| [FSP](fsp.md) | 5 | Financial service providers |
| [Overseas Trust](ost.md) | 6 | Overseas trusts and fund schemes |
| [Staff Vetting](staff-vetting.md) | 6 | Employee verification |
| [Trust Check](tck.md) | 6 | Trust verification |
| [Rural Property](rural-property.md) | 6 | Agricultural property |
| [Australia Real Estate](australia.md) | 6 | Australian property (4 sub-types) |

## Common Structure

All forms share a common structure:

### Step 1: Form Type & Requester Details

Every form begins with:

- **Form type** selection
- **Your email address** (required, valid email)
- **Your first name** (required)
- **Your last name** (required)
- **Reporting entity** (required, selected from your organisation)
- **Client internal reference** (optional, your own tracking number)

### Client Details

Most forms include client detail steps where you add one or more clients. Three client types are supported:

#### Individual

- Name, date of birth, contact details
- Residential address
- Identification (NZ/AU Driver's Licence, Passport, Certified ID, or Others)
- Optional biometric check (replaces manual ID verification)
- Previous case number (if returning client)

#### Company

- Company name and type (LLC, Partnership, Estate, etc.)
- Overseas entity indicator with structure details

#### Trust

- Trust name and type (Charitable, Discretionary, Family, etc.)
- Trust deed documentation
- Source of funds/wealth information

### Review & Submit

The final step of every form is a read-only review of all entered information. You can navigate back to any step to make corrections before submitting.

## Navigation

- You can move between steps even if there are validation errors
- You **cannot submit** until all required fields are completed correctly
- Required fields are marked and show error messages when incomplete
- Conditional fields appear/disappear based on your earlier answers

## After Submission

Once a form is submitted:

1. A compliance **case** is created in AMLify
2. **Entity records** are created for each client
3. **Identity verification** checks are initiated (if applicable)
4. You receive an **email confirmation**
5. Follow-up requests are sent automatically if additional information is needed
