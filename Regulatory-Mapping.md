# Regulatory Mapping

The onboarding sequence is designed so that each regulated obligation maps to an
explicit step and data structure. Keep this table current as the schemas evolve.

| Regulation / framework | Where it is satisfied |
| ---------------------- | --------------------- |
| **GDPR / DSG** (data-processing consent) | Step 1 `dataProcessingConsent`; Step 3 `Consent` (`purposes`, `dataCategories`, legal basis) |
| **FATCA** (US tax reporting) | Step 4 `fatcaDeclaration`, `usTaxLiability` |
| **CRS / AEOI** (tax residency) | Step 4 `taxDomicile`, `tin`, `taxComplianceDeclaration` |
| **AML** (source of funds, risk) | Step 4 `sourceOfFunds`; Step 8 `amlRiskClass`, `riskAssessment` |
| **KYC** (identity verification) | Step 5 base data; Step 7 `Identification` (document + biometric) |
| **MiFID II** (suitability) | Step 6 `financialKnowledge` (experience, risk tolerance, horizon) |
| **Sanctions / PEP screening** | Step 8 `sanctionCheck`, `pepCheck`, `pepDetails` |
| **eIDAS** (trust level & signature) | Step 7 `verificationLevel` (QEAA/EAA); Step 10 `signatureType` (QES/AES/SES) |
| **FAPI 2.0 / OAuth 2.1** (security profile) | Cross-cutting; consent scopes in Step 3 `grantedScopes` |
| **Auditability / non-repudiation** | Step 10 TSA timestamp + certificate; Step 11 `auditTrail` |

---
Next: [[Use of this spec]]
