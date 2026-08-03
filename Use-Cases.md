# Use Cases

The onboarding pipeline is designed around **two concrete use cases**. Both
reuse customer data that already exists at a source bank (**Bank A**) to
establish a *new* relationship at a target institution — the core promise of a
cross-industry (`branchenübergreifend`) customer relationship. They run the
identical process and endpoints; they differ only in the **requesting
institution**, the **product catalogue**, the **OAuth scopes** requested, and
**one collection step**.

| | Use Case 1 — Bank Onboarding | Use Case 2 — Life Insurance |
| --- | --- | --- |
| Requesting institution | Bank B | Insurance Company |
| Data provider (source) | Bank A | Bank A |
| `serviceType` | `accountOpening`, `loanApplication`, `investmentAccount` | `lifeInsurance` |
| Catalogue | Current / Premium account, Credit Card, Investment | Term / Whole / Universal Life |
| Scenario-specific step | Standard base-data collection | Medical assessment (underwriting) |
| Extra scopes | `financial_profile:read` (premium / card / investment) | `medical:read`, `financial_profile:read` (whole / universal life) |

## Shared foundation

In both use cases the customer **already holds an account at Bank A**. Bank A
acts as the *data provider*; the target institution is the *user* of the API.
With the customer's consent, the master data, contact details and verified
identity held at Bank A are reused instead of being re-entered and re-verified
from scratch.

Every run requests the same baseline scopes:

```
identity:read            address:read              contact:read
kyc:selfDeclaration:write   identification:read_enhanced
kyc:backgroundChecks:write  contract:write_detailed
```

Additional scopes are added on top of this baseline depending on the use case
and the products the customer selects (see below).

## Use Case 1 — Bank Onboarding

> *Opening an account at Bank B using data from Bank A.*

A customer of **Bank A** opens a new relationship at **Bank B**. After consent,
Bank B pulls the customer's identity, address and contact data from Bank A and
drives them through the pipeline to a provisioned core-banking customer and
account.

* **Service types:** `accountOpening`, `loanApplication`, `investmentAccount`.
* **Products:** Basic Current Account, Premium Account, Credit Card, Investment
  Account.
* **Scope escalation:** selecting Premium Account, Credit Card or Investment
  adds `financial_profile:read`; the Investment Account additionally triggers
  the MiFID II suitability assessment (financial-profile step).
* **Collection step:** the standard base-data / financial-profile collection.

## Use Case 2 — Life Insurance (Lebensversicherung abschliessen)

> *Applying for life insurance using bank data.*

A customer of **Bank A** applies for a life-insurance policy at an **Insurance
Company**. This is the cross-industry case: banking data is reused by an insurer.
The pipeline is the same, but underwriting replaces one collection step and the
insurer must request health data.

* **Service type:** `lifeInsurance`.
* **Policies:** Term Life (fixed term of 10 / 20 / 30 years), Whole Life
  (permanent, cash-value), Universal Life (flexible premium, investment
  component).
* **Scope escalation:** always adds `medical:read`; Whole Life and Universal
  Life additionally add `financial_profile:read`.
* **Collection step:** the base-data step is replaced by a **Medical Assessment**
  that gathers health information (height, weight, tobacco and alcohol use, etc.)
  for risk underwriting.

## Why two use cases

The two use cases show that the *same* standardized onboarding process serves
more than one industry. The regulated sequence — consent, self-declaration,
identity verification, AML/background checks, contract acceptance and qualified
signature — is invariant; only the product catalogue, the consented data scopes
and one domain-specific data step change. This is exactly the reuse a common,
cross-industry API is meant to enable: a customer's verified data at one
institution becomes, with consent, the on-ramp to a service at another.

---
Next: [[Regulatory Mapping]]
