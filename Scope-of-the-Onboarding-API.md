# Scope of the Onboarding API

## Purpose
The Onboarding API standardizes the **digital establishment of a customer
relationship** (Kundenbeziehung) with a financial institution — from the first
click on a landing page through to a provisioned core-banking customer and
account. It models onboarding as a single, resumable server-side process
identified by a `processId`, so that a front end (web or mobile) and back-end
compliance systems can collaborate on one long-running flow.

## In scope
* Retail digital onboarding for the account types the API enumerates:
  `private`, `savings`, `youth`, and `business`.
* The full regulated data-collection sequence: consent, tax self-declaration,
  identity, financial profile, identity verification (KYC), AML/compliance
  screening, contract acceptance, and qualified electronic signature.
* Retrieval of the process audit trail and the core-banking integration result
  (customer ID, IBAN, card-issuance status, document archive reference).

## Out of scope
* **Post-onboarding servicing** — payments, cards, portfolio, and account
  information once the relationship exists.
* **The OAuth 2.1 / FAPI 2.0 authorization server itself.** This API records the
  *result* of consent (`grantedScopes`, `consentId`) but does not issue tokens.
* **Product catalog and pricing management.** Products are referenced by catalog
  IDs; their definition lives outside this API.
* **Corporate / legal-entity KYC beyond the `business` account type**
  (beneficial-ownership graphs, signatory matrices). Only natural-person
  onboarding and simple business accounts are modelled today.

## Provider and User of the API
* **Provider:** the financial institution (or a technical processor acting on
  its behalf) that runs the onboarding process and owns the resulting customer
  relationship. The provider integrates the KYC, AML, signature, and
  core-banking back ends behind the API.
* **User:** the onboarding front end or an orchestrating partner that drives the
  customer through the steps.

---
Next: [[Central Design Decisions]]
