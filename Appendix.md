# Appendix

## Glossary
| Term | Meaning |
| ---- | ------- |
| **Kundenbeziehung** | The customer relationship established by onboarding |
| **processId** | Immutable correlation ID for one onboarding process |
| **QEAA / EAA** | eIDAS (Qualified) Electronic Attestation of Attributes — identity trust levels |
| **QES / AES / SES** | Qualified / Advanced / Simple Electronic Signature (eIDAS) |
| **PEP** | Politically Exposed Person |
| **TIN** | Tax Identification Number (AHV/AVS in Switzerland) |
| **MRZ** | Machine Readable Zone (ICAO 9303) |
| **TSA / TSP** | Timestamping Authority / Trust Service Provider |
| **Economic beneficiary** | The person on whose behalf an account is operated |

## External standards & references
* **FAPI 2.0** — Financial-grade API security profile
* **OAuth 2.1** — authorization framework for `grantedScopes`
* **eIDAS** — EU electronic identification and trust services regulation
* **ISO 3166-1**, **ISO 4217**, **ISO 8601**, **ISO 13616 (IBAN)**, **ICAO 9303**
* **RFC 7807** — Problem Details for HTTP APIs (candidate error format)

## Open points
1. **Step count** — the `info.description` says "10-step pipeline" while eleven
   steps are defined (metadata is Step 11). Reconcile the wording.
2. **Error format** — consider migrating `Error` to RFC 7807
   `application/problem+json` with a correlation header.
3. **Response envelopes** — consider adding `500` responses and standard headers
   across steps.
4. **Pipeline diagram** — replace the ASCII placeholder on
   [[The Onboarding Pipeline]] with a rendered diagram asset.

---
Back to [[Home]]
