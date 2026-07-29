# The Onboarding Pipeline

![Onboarding pipeline](#) <!-- replace with pipeline diagram asset -->

```
1 initialization ──▶ 2 product-selection ──▶ 3 consent ──▶ 4 self-declaration
        │                                                        │
        ▼                                                        ▼
5 base-data ──▶ 6 financial-profile ──▶ 7 identification ──▶ 8 background-checks
        │                                                        │
        ▼                                                        ▼
9 contract-acceptance ──▶ 10 signature ──▶ 11 metadata (result & audit trail)
```

| # | Method & path | Operation | Direction |
| - | ------------- | --------- | --------- |
| 1 | `POST /onboarding/initialization` | `createInitialization` | client → server |
| 2 | `PUT /onboarding/{processId}/product-selection` | `updateProductSelection` | client → server |
| 3 | `PUT /onboarding/{processId}/consent` | `updateConsent` | client → server |
| 4 | `PUT /onboarding/{processId}/self-declaration` | `updateSelfDeclaration` | client → server |
| 5 | `PUT /onboarding/{processId}/base-data` | `updateBaseData` | client → server |
| 6 | `PUT /onboarding/{processId}/financial-profile` | `updateFinancialProfile` | client → server |
| 7 | `PUT /onboarding/{processId}/identification` | `updateIdentification` | client → server |
| 8 | `GET /onboarding/{processId}/background-checks` | `getBackgroundChecks` | server → client |
| 9 | `PUT /onboarding/{processId}/contract-acceptance` | `updateContractAcceptance` | client → server |
| 10 | `PUT /onboarding/{processId}/signature` | `updateSignature` | client → server |
| 11 | `GET /onboarding/{processId}/metadata` | `getMetadata` | server → client |

## Step 1 — Initialize onboarding session
`POST /onboarding/initialization` → `201` with `InitializationResponse`.

Establishes the process and the legal basis for any persistence. The request
(`InitializationRequest`) requires `cookiesAccepted`, `dataProcessingConsent`
(GDPR/DSG), `selectedCountry` (determines regulatory jurisdiction), and
`serviceType` (e.g. `account_opening`, `card_application`). The response adds the
immutable **`processId`** — the correlation ID for every later step — and a
creation `timestamp`.

## Step 2 — Select banking products
`PUT .../product-selection` — `ProductSelection`.

Captures the `accountType` (`private` | `savings` | `youth` | `business`) and
`productPackage` tier, optional `additionalProducts` (catalog IDs), the priced
`selectedProducts` (monthly fee + ISO 4217 currency), and a `status`
(`productsSelected` | `pending`).

## Step 3 — Record consent
`PUT .../consent` — `Consent`.

Records the granular data-processing consent that governs the rest of the flow:
a `consentId` (UUID), the `dataCategories` authorized for collection (one per
downstream step), the `purposes` (each with a GDPR/DSG legal basis), the OAuth
2.1 `grantedScopes`, a lifecycle `status` (`active` | `revoked` | `expired`),
and `grantedAt` / `expiresAt` timestamps.

## Step 4 — Self declaration (FATCA / CRS / AML)
`PUT .../self-declaration` — `SelfDeclaration`.

The customer's regulatory self-declaration: whether they are the
`economicBeneficiary`, `taxDomicile` and all `nationalities`, US tax liability
plus a structured `fatcaDeclaration` (`non_us_person` | `us_person` |
`recalcitrant`), the `sourceOfFunds`, an optional `tin`, and a confirmed
`taxComplianceDeclaration`.

## Step 5 — Collect base data
`PUT .../base-data` — `BaseData` (composes `Identity`, `AddressData`, `Contact`).

Core personal master data: legal name, date/place of birth, `placeOfOrigin`
(Swiss Heimatort), nationality, marital status, and an optional external identity
link; residential and correspondence addresses (`AddressEntry`); and contact
channels with `verificationStatus` for phone and email.

## Step 6 — Collect financial profile (MiFID II / KYC extended)
`PUT .../financial-profile` — `FinancialProfile`.

Suitability and creditworthiness data: `totalAssets` and `income` (each as an
exact amount *or* a bracketed range), `employment`, `education`, and
`financialKnowledge` (`investmentExperience`, `riskTolerance`,
`investmentHorizon`) required for the MiFID II suitability assessment.

## Step 7 — Identity verification (KYC)
`PUT .../identification` — `Identification`.

The verified-identity evidence: `identificationMethod` (`VideoIdent` | `EID` |
`PostIdent` | `BankIdent` | `AutoIdent`), `documentData` (type, number, expiry,
MRZ, and optional `nfcData` chip verification), the achieved `verificationLevel`
(eIDAS `QEAA` | `EAA` | `self-declared`, which gates available products and
signature types), `biometricVerification` scores (liveness, face-match, document
authenticity), and an `auditTrail`.

## Step 8 — Retrieve AML / compliance results
`GET .../background-checks` → `BackgroundChecks` (read-only).

Server-produced screening results: `checksCompleted` (sanction, PEP, crime,
credit, adverse-media — each `passed` | `failed` | `pending`), `pepDetails`, the
`amlRiskClass` and a numeric `riskAssessment` (`riskScore` 0–100 with
`riskFactors`), and the gating `complianceStatus` (`approved` | `rejected` |
`pending` | `manual_review`). Only `approved` permits continuation.

## Step 9 — Accept contracts
`PUT .../contract-acceptance` — `ContractAcceptance`.

An array of `ContractItem`s (`termsAndConditions`, `dataSharingAgreement`,
`baseContract`, `productAgreement`), each with `contractId`, `version`,
`accepted`, and an `acceptanceTimestamp`. Legacy scalar fields (`termsAccepted`,
`contractType`, `contractVersion`) are **deprecated** in favour of the
`contracts` array.

## Step 10 — Digital signature
`PUT .../signature` — `Signature`.

The eIDAS electronic signature: `signatureType` (`QES` | `AES` | `SES` — `QES`
requires `QEAA` identification), `signatureStatus` (only `completed` proceeds),
the `signedContracts` list, optional `signatureData` (X.509 certificate, TSA
timestamp, device info), `legallyBinding`, and `mfaCompleted` (required for
`QES` / `AES`).

## Step 11 — Retrieve process metadata & audit trail
`GET .../metadata` → `ProcessMetadata` (read-only).

The end-to-end record: per-step `processTimestamps` (through `finalized`), the
`auditTrail` (`AuditEntry` list with originator, IP, device fingerprint,
result), the `systemIntegration` result (core-banking customer ID, IBAN,
card-issuance status, document-archive reference), and the overall terminal
`status` (`in_progress` | `completed` | `failed`).

---
Next: [[Regulatory Mapping]]
